---
title: 'Three audit trails, one package: the privacy fix that only existed in one copy'
description: 'Three products each grew their own audit trail from the same idea, and each copy learned something the others did not. Merging them into one shared package took four releases in five days — and the last one shipped a search-privacy fix that existed in only one of the copies.'
pubDate: 2026-11-11
tags: ['Laravel', 'architecture', 'audit', 'shared packages']
draft: true
---

Every product I work on has an audit trail. Not one audit trail — one per
product, written by whoever needed it first, copied into the next product
when it needed one too. By the time I sat down to merge them there were three
implementations that agreed on the shape and disagreed on the details.

This is what the merge looked like, release by release, and the one finding
that justified doing it.

## Three copies, three different good ideas

The copies had drifted in useful directions. One had the cleanest event model
and a query service for the audit screen, so it became the base. Another had
learned that recording an audit event inside a transaction that later rolls
back writes a lie to the log, and had a `deferUntilCommit` option for it. The
third had a list of entity types to hide from the trail, because some tables
produce events that make sense to a developer and none to a person reading the
screen.

None of those three ideas was in the other two copies. That is the real cost
of copy-paste reuse: it is not that the code is duplicated, it is that every
copy accumulates private lessons.

So `v0.3` of the shared package took the first copy as a base and added the
other two ideas on top, rather than picking a winner. It also brought the
access log along — login, failed login and logout listeners, plus a publishable
migration — and wired the access events into the same filtered trail the audit
events already used.

## The release that was about coupling, not features

`v0.4` is the one that looks boring and mattered most. The audit service in
the base copy called into a service that only exists in some of the products —
the one that handles support-staff context. In a package, that is a hard
dependency on something the package cannot assume.

The fix was the usual one: put an interface in the package
(`SupportContextResolver`), ship a real implementation that talks to the
support service, and ship a null implementation that answers "no support
context here". The service provider binds with `bindIf`, so a product that has
the support service gets the real resolver, and a product without it gets the
null one without configuring anything. One of the products has no support service at all, and it adopted the
package without a stub.

`v0.4.1` was a smaller addition: the base migration class got helpers for
"blameable" columns and their foreign keys, lifted from the product that had
them first. It changed no existing method, which is what made it safe to ship
separately instead of folding it into something bigger.

## The finding

`v0.4.2` is the reason this post exists. The commit message reads, in part:

> CPF only enters the search when the term is a complete document, by equality
> (before: LIKE with a fragment). Fix that existed only in one product.

The trail has a free-text search box. Before the fix, a fragment typed there
was matched with `LIKE` against the personal-document column, so a few digits
could match every person whose document contained them. Read that way, a search
box lets someone probe other people's documents a fragment at a time. One copy
had already changed it: a document only
participates in the search when the term is a complete one, and the match is
by equality.

That fix lived in exactly one repository. The others kept the fragment search
until the package existed and absorbed the fix — which is the
whole argument for the package, in one line. A bug fix with no shared code to
land in is a bug fix for one product.

## Four releases in five days, five adopters

The order, by commit date:

1. The product whose copy became the base adopted `v0.3` first, the same
   morning it shipped.
2. The template that new products start from adopted it that afternoon, so
   nothing new would start with its own copy again.
3. The product without a support service adopted `v0.4` — the case the null
   resolver exists for.
4. Four days later, three more products moved to `^0.4`, and one product's
   PHP constraint was raised to `^8.4` to match the package's and its image.

Three small things bit me along the way, all in version plumbing rather than
in the audit logic:

- A migration in the package failed the products' architecture test because it
  lacked `declare(strict_types=1)`. The products require it for any migration
  dated after a certain day, and the package had not been told.
- The package's `branch-alias` still said `0.2.x-dev` two minors after the
  version moved on, and the README still told people to install `^0.2`.
- One product's `composer.lock` carried a `content-hash` computed from a
  documentation branch, which did not match its `composer.json` on `dev`.
  Nothing was wrong with the dependencies; the lock just no longer described
  the file next to it.

## What I would do differently

I would have written the extraction checklist before the first copy existed:
which behaviours are product-specific, which are shared, and where the seam
goes. I did it backwards, by reading three diffs and arguing with them. It
worked, but the `v0.4` coupling problem was visible in the first read and I
only dealt with it in the second release.

And I would have asked, earlier, a question that costs nothing: when two copies
of a piece of code differ, is the difference a decision, or is it a fix one
copy never received? In this case it was a fix — and that one happened to
protect people's documents.
