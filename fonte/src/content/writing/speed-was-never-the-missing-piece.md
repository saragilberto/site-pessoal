---
title: 'Speed was never the missing piece'
description: 'Notes from a community discussion on "AI builders": why a squad with no fixed roles got faster for a month and then drifted back to the old ones, what that says about the product manager and the engineer, and why the answer to unsafe internal tools is a sandbox rather than a ban.'
pubDate: 2026-12-08
tags: ['AI-assisted development', 'product engineering', 'team structure', 'security']
draft: false
---

I joined a community discussion this week about "AI builders": the idea that,
with agents in the loop, product managers, designers and engineers collapse
into one role that simply builds. Most of the conversation was anecdote, and
a good part of it was relayed second-hand, so I'll mark what is a report and
not a measurement. Even so, a few of the points held up well against how my
own team works.

## The experiment that reverted

One company tried squads with no fixed roles. PMs and designers were renamed
builders, in a structure modeled on how AI labs organize. The first weeks
felt faster. About a month later, people had drifted back to their previous
functions.

The reading the group landed on is the interesting part: speed was not the
constraint. What was missing was direction on what to build, and someone
paying attention to whether the result was good. Agents made producing
output cheap. They did nothing for deciding which output was worth producing.

A caution that I'd keep attached to this story: a failed experiment is not
proof that the old model was the right one. It can just as easily show that
the transition was badly staged. Nobody in the discussion claimed to know how
these roles will evolve, and I'd distrust anyone who does.

## Why big and small companies feel it differently

In a large company, the PM's job is largely translation: taking planning
that lives a few levels up and turning it into direction a squad can act on,
while coordinating other areas and aligning stakeholders. That can fill a
week by itself. When the clarity isn't there, the person with product
experience naturally picks the work back up.

In a small company, overlap between product, engineering and design is more
workable, although people still keep a primary specialty. The cost shows up
somewhere else: it gets hard to evaluate someone whose role has no formal
specialty to measure against.

There was also a warning against copying an AI lab's structure and metrics
wholesale. They can have the capital, the model access and the freedom to
assemble a team from scratch. An existing company has to make the change with
the people it already has, who adopt at different speeds.

## The PM as the owner of decision speed

The framing I liked most: the PM doesn't need to decide everything for the
team. The job is to structure context so that people with technical, design
and product knowledge can decide quickly. If the team is blocked for lack of
information or direction, filling that gap is the PM's problem.

The opposite pattern turns the PM into the bottleneck: managing every card,
specifying every feature, centralizing tactical prioritization. The
alternative is to set direction and hypotheses, then let the team choose how
to implement them and in what order to test the MVP.

The worst case described was a recruiting product where PMs interviewed users
and tried to build the solution themselves, while engineers waited for
direction and then had to review what came back. Meanwhile the strategic
questions stayed open: larger companies or independent recruiters? How big is
the market? What is the difference from the incumbent? Those answers come
before features. Skipping them leaves everyone's most important
responsibility undiscovered.

## Engineers closer to the center

Related trend: engineers taking part in product decisions and working end to
end, especially in technical products. That's not a recipe for every sector.
Where the domain is heavy, as in banking, business knowledge still matters a
lot, and handing construction to people with no technical context creates
execution problems.

But the reverse is also true. Technical people with clear direction and
access to user interviews can propose the MVP, the delivery order and the
implementation path. The point isn't removing overlap between roles. It's
using the overlap without assuming everyone is about to share one specialty.

This matches what I wrote about in
[the agent that writes the code never checks it](/writing/the-agent-that-writes-does-not-check/):
people decide, agents execute and verify. The agent doesn't remove the need
for someone to define what "good" means. It makes that definition the scarce
thing.

## Unsafe internal tools: sandbox, don't just ban

The security thread was the most practical. It was reported, not verified,
that a large bank restricted coding tools for traders and bankers after staff
built many internal tools with possible security problems. A related pattern
came up: someone rebuilds an existing tool because its interface is bad, but
without knowing the infrastructure, the sensitive data or the rules needed to
put it in production.

Two paths were discussed: restrict access, or build a controlled place to
experiment. The second includes:

- a sandbox for experiments;
- MCP servers with scoped permissions;
- masking of sensitive data;
- internal infrastructure;
- APIs that keep the business rules intact even when the interface is
  custom.

A ban was seen as a defensible emergency measure in a regulated institution,
but hard to hold as a permanent answer once people are under pressure to
learn the tools. That tracks with my experience: people route around a block
and end up with less visibility, not more.

The idea of hosting open models internally to cut the cost of simple-software
experiments came up too, with an estimate of covering 80 to 90 percent of
cases. That was an expectation, not a result anyone showed. For smaller
companies, direct access to internal data speeds up answers and prototypes
but still needs care with permissions and sensitive information.

## What I take from it

- **Roles are about responsibilities, not titles.** Direction, context and
  judgment have to belong to someone, whatever they are called.
- **Don't import a lab's org chart.** Make the change with the team you have
  and at the speed they can adopt.
- **Experiments that revert are data, not verdicts.** Ask what was missing
  before deciding the model failed.
- **Give people a safe place to build.** A sandbox with real guardrails
  beats a prohibition that pushes the work out of sight.

The discussion closed with an invitation to experiment and share workflows
without treating current practice as final. A practice turns into an
anti-pattern when it's applied without regard for the problem, the scale or
what the latest models can do. I'd add that the same holds for the
conclusions in this post.
