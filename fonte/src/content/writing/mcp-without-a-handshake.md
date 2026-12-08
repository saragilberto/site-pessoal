---
title: 'MCP without a handshake: what changes when every request carries its own context'
description: 'Notes from a course on the Model Context Protocol: what problem it solves, how host, client and server divide the work, and why the newest version drops the initialize handshake in favor of stateless requests. Includes the checklist I now use when evaluating an MCP server.'
pubDate: 2026-11-18
tags: ['MCP', 'protocols', 'AI-assisted development', 'architecture']
draft: true
---

I recently went through a course on the Model Context Protocol, and the part
that stuck was not any single feature. It was a design decision: the version
the course presents as the July 2026 release removes the `initialize`
handshake, and every request now carries what the server needs to know.
That one change touches load balancing, caching and how you read older
tutorials. This post is the map I wish I'd had before starting.

One caveat up front. I'm describing the protocol as the course presented it,
including the comparison between the earlier version and the newer one. If
you build against it, check the current spec rather than trusting my notes.

## The problem MCP solves

Without MCP, an application that uses tool calling has to do two things for
every integration. It implements a function in its own executor for each
external system, and it tells the model in the prompt which functions exist,
what they do and which parameters they take. When the model asks for one,
the executor parses the call, hits the external API, returns the result to
the model and only then answers the user.

That works, and it doesn't scale. Adding an API means changing code and
changing the function descriptions. An integration that is down can keep
being advertised to the model, because the list is hardcoded.

MCP replaces the hardcoded list with a standard interface: servers expose
what they can do, clients discover it, and the application assembles the
available set dynamically. The course compared this to USB-C, and to the
Language Server Protocol that lets one editor talk to many language
backends. Both comparisons are about the same thing: one interface, many
implementations.

## Three roles

- **Host.** The application the user talks to, such as a chat or a coding
  environment. It runs the loop with the model and decides when a call goes
  out.
- **Client.** The piece that speaks to one MCP server. One client per server
  connection, so each keeps its own protocol, auth and connection settings.
- **Server.** Exposes capabilities the host can reach through the client.

The browser analogy helps: the browser is the host, each tab is a client,
and the sites are servers. It's a simplification, but it makes the roles
distinct.

## Messages, and the handshake that went away

Everything is JSON-RPC 2.0: a **request** has a method, parameters and an
ID; a **response** reuses the ID to pair itself with the request; a
**notification** announces something and expects no reply.

In the earlier version, a session opened with `initialize`. Client and
server negotiated version and capabilities, and from then on the connection
had state.

In the newer version there is no mandatory handshake. A client can call
`server/discover` to learn what a server offers, or skip it and send a call
directly if it already knows. Since requests are independent, the client
puts the metadata in each one, including its protocol version and
capabilities.

The trade is explicit:

- **Gain.** Any instance can serve any request. Load balancing gets simpler
  and sticky sessions stop being a requirement.
- **Cost.** What used to be negotiated once now travels with every request.

If you've ever scaled a stateful service horizontally, you know which side
of that trade you'd rather be on. It also means tutorials written for the
earlier version will show an initialization flow and capability exchange
that no longer match.

## Transports

**stdio** runs the server as a local subprocess: messages in through stdin,
out through stdout. It's easy to test and debug. The one trap is that a
stray `print` to stdout corrupts the protocol stream.

**Streamable HTTP** serves a remote server to many clients and is the
production-shaped option, at the price of network concerns. In the
demonstration, headers repeated information from the body, such as version,
method and operation name. That lets routers, metrics and caches act without
parsing the payload. It also raises a point worth remembering: if a result
depends on the user, it must not sit in a public cache.

The messages are identical in both cases. The transport only decides how
they arrive.

## What a server exposes

**Tools** are actions the model can call. `tools/list` returns names,
descriptions and input/output schemas; `tools/call` runs one. Two details
matter in practice:

- An error *inside* a tool can come back as a normal result with
  `isError: true`, so the model sees the reason and can adjust the next
  call. That's different from a protocol or transport error.
- Descriptions steer the model's choices, so they can carry prompt
  injection. This is usually called tool poisoning. Treat third-party tool
  descriptions as untrusted input, and be especially careful with tools that
  modify or destroy data.

**Resources** are context the application can hand to the model, addressed
by a URI or a URI template with a parameter. Think of a list of project
codes, or the record for one ticket by ID.

**Prompts** are reusable templates, typically chosen by the *user* in the
application rather than triggered by the model. A response can contain
several messages with `user` and `assistant` roles. The `system` role is not
allowed.

The split is worth internalizing: tools are model-controlled, prompts are
user-controlled, resources are application-controlled.

## Elicitation without holding the line open

Some actions need a human answer midway, such as confirming that a ticket
should be closed. In the newer flow the server doesn't keep a connection
waiting. The first call returns `input required`, with the question and the
schema to render it. The host asks the user, and the client sends a **new
request** with a new ID, carrying the answer and a `request state`. The
server processes it and returns `complete`.

To the model this can look like one call whose result arrived late. Host and
client handle the rounds in between.

Details I'd want any implementation to get right:

- The client declares whether it supports elicitation by **form**, by
  **URL**, or both. Passwords and credentials go through URL, never a form.
- Accept, decline and cancel are three different answers. Declining is not
  an error.
- `request state` ties the rounds together and limits how long they stay
  valid, but it doesn't make the server safe against repeated answers.
  Operations that matter still need to be idempotent.

## Auth for remote servers

The remote flow is OAuth 2.1, with the MCP server acting as a resource
server and a separate (or co-located) authorization server. A request
without a token gets a **401** plus pointers to the protected-resource
metadata. The client follows the `well-known` endpoints, finds the
authorization server and runs the flow with a client ID and PKCE. Then it
sends the access token as a bearer on every request, and the server checks
signature, issuer, audience, expiry and scope.

The distinction I'd highlight is **401 versus 403**. 401 means the
authentication is missing or invalid. 403 means it's valid but not enough
for this operation. Conflating them makes clients retry the wrong thing.

None of this applies the same way to a local stdio subprocess.

## A checklist for evaluating a server

After the course, this is what I look at before trusting an MCP server:

1. **Which protocol version does it speak, and what does it do when asked
   for another?** A clean refusal that falls back to an older version is a
   good sign.
2. **Do the tool descriptions read like documentation or like instructions
   to the model?** The second kind deserves suspicion.
3. **Which tools mutate data, and are they separated from the read-only
   ones?**
4. **Are errors split properly** between tool failures (`isError`) and
   protocol failures?
5. **For remote servers: 401 and 403 used correctly, token audience
   checked, no state pinned to one instance.**
6. **For stdio servers: nothing but protocol on stdout.**

The MCP Inspector is the fastest way to answer most of these. Watching the
raw discovery, listing, execution and error messages teaches more in ten
minutes than the spec does on first read.
