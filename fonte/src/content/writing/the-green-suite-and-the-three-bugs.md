---
title: 'The suite was green and three bugs were still in it: what an independent verifier found'
description: 'A feature built as 34 small tasks, each with tests, still shipped a select box nobody could use, a silent no-op, and a record key built from a masked document number. None of the three was a failing test. All three were found by a reviewer that did not write the code.'
pubDate: 2026-11-11
tags: ['testing', 'code review', 'Laravel', 'workflow']
draft: true
---

A feature I built last week was split into 34 small tasks. Each task had its
own commit and its own tests, and a full run of the module's suite ended with
almost three thousand passing tests and no failures. By any definition I had
been using, it was done.

Then an independent reviewer — a separate agent with a different brief — went
through it and found three things the suite had no opinion about. This post is
about those three, and about what they have in common.

## The setup

The feature was a batch-notification flow for tax documents: a library of
standard templates, issuing a document from a template, generating a batch
file for an external system, and recording the acknowledgement that comes back.
Planned as tasks T1 to T34, each small enough to commit alone with its tests.

The reviewer's contract is the part that matters. It gets the spec, the code
and a running copy of the application, and it produces findings with a
priority. Its work includes an end-to-end browser test of the real screens. The
author of the code does not get to grade it.

## Finding one: a select box with four empty options

The P0. On the screen that issues a document, the "how will the taxpayer be
notified" field rendered four `<option>` elements with no value and no text.
You could open the dropdown. You could not pick anything.

The cause was a type mismatch across a boundary. The backend method that
builds the options returned an associative array — `value => label` — which
the framework serialises to the frontend as a JSON **object**. The component
on the other side expected an **array** of `{value, label}`. Iterating an
object as if it were an array gives you elements that have neither property.

Two things about this bug are worth stating plainly:

- It was not new, and it was not specific to the feature. It affected issuing
  *any* of the 13 document types. The feature only exposed it, because the new
  flow was the first to *require* choosing the electronic option.
- Every backend test passed, because the backend did exactly what it was
  written to do. Every frontend unit test passed, because they fed the
  component an array. The two sides were individually correct and jointly
  broken, and no test stood where they met.

The fix added a second method returning a list instead of a map and switched
the two call sites that build that field. The original method stayed, since
nothing else used it. The e2e test that had been written as an *expected*
failure for this finding was then turned into a normal assertion — which is a
nice property of recording a known bug as a test first: the fix has somewhere
to land.

## Finding two: a rule that failed by doing nothing

A P2. Nothing stopped you from generating the batch file, or recording a
submission, for a document whose notification channel was not electronic.

That sounds like a missing validation, and it is, but the interesting part is
the failure mode. The service that recalculates the deadline after a submission
only recalculates it for the electronic channel. For any other channel it does
not raise, does not warn and does not log. The document would be marked as
submitted, and its deadline would simply never move.

A bug that throws gets found on day one. A bug that quietly leaves a date
unchanged gets found when someone is late. The fix was to refuse both
operations, with a specific message, if any selected document is not on the
electronic channel — following the pattern the module already used for other
batch preconditions.

## Finding three: a key made from a mask

The two high-severity findings came from a second review round, on a different
feature: bulk reconciliation of small-business taxpayers.

The frontend built the record's key by taking the digits out of the formatted
tax-id string on screen. That works when the taxpayer is linked to a person
record. When it is not, the formatting method returns a **masked** document —
`**.***.***/****-XX` — and stripping the non-digits from that leaves two real
digits. The code saved a reconciliation under a two-digit key. Two different
taxpayers could collide on it, and reading the record back by the full
document could never find it again.

The second half of the same finding: the three endpoints only checked that the
caller had the permission, not that the key they received belonged to a real
taxpayer. Any string was accepted as a taxpayer id.

The fix moved the contract. The endpoints now receive the taxpayer's internal
id, validate that it exists, and resolve the real document from the model on
the server — in one query for a batch, not one per row. The client stopped
being trusted to supply a key at all.

## What the three have in common

None of them is a failing test, and none of them would have become one without
someone asking a different question than "does my code do what I wrote?"

- The select box was correct on both sides of an interface and broken between
  them.
- The silent no-op was correct code for the case it handled and silent about the
  ones it didn't.
- The masked key was derived from a presentation string — a value that exists
  for people to read, reused as an identifier.

Each is a place where the author's mental model and the code agree, and the
world disagrees. An author is badly placed to see that, because the author wrote
both sides of the agreement.

## What I changed

Three small rules, none of which is "be more careful":

1. **Record the finding as a test before fixing it.** The select-box bug was
   captured as an expected-failure test first, so the fix replaced a known red
   with a green instead of just disappearing.
2. **Never derive an identifier from a display string.** If a value was
   formatted for a human, it is not a key.
3. **A guard that can only say "no" loudly is better than a service that can say
   "nothing" quietly.** If an operation depends on a precondition, check it
   where the operation starts.

The other lesson is about the suite. Almost three thousand green tests said one
true thing: the code does what its authors meant. It was the reviewer's job to
find out whether that was enough.
