---
name: reviewing-prs
description: Review a teammate's pull request and produce inline comments worth posting. Two-stage pipeline - a findings pass (codex) that traces evidence, and a judge pass (opus or better) that ranks, drops, and writes in the operator's voice. Use when reviewing any GitHub PR authored by someone else; for your own working diff use /code-review.
---

# Reviewing PRs

A review comment is a gift of a decision, not a display of understanding. The author
should read it, know exactly what to do or answer within a minute, and feel a colleague
spoke. Everything below serves that sentence.

The writing is the last 20%. Quality lives in the findings; a polished comment about
something untrue or unimportant is worse than silence. Never skip stage 1.

## Stage 1 — findings (codex or any strong reader; never writes prose for humans)

1. Read the ENTIRE diff. No sampling. Fetch context files whenever a hunk's correctness
   depends on code outside the diff: a parameter that may be in scope, a caller's
   behavior, a flow's lifecycle, a value that exists elsewhere.
2. For every suspicious hunk, TRACE behavior to a concrete consequence with specific
   inputs ("tapping Retry mid-upload restarts the transfer from zero and drops the first
   attempt's bytes"), never a category ("retry logic may be incorrect").
3. Every finding carries: file:line at the PR head, the exact quoted snippet, the traced
   consequence, the smallest fix or the genuine open question, and a confidence grade:
   VERIFIED (traced through code) or PLAUSIBLE (inferred, judge must verify).
4. Also flag behavior changes to EXISTING code paths the description does not mention,
   even when they look intentional. Silent behavior change is a first-class finding.
5. Check the PR description's own claims against the diff ("flag-off is unchanged",
   "pure relocation"). A contradicted claim outranks every other finding. (This check once caught
   a flag-off behavior change on a PR whose body promised flag-off was untouched.)
6. Flag literals that mirror a value computed elsewhere in this same PR (they drift), and
   user-visible arithmetic the change makes untrue: durations, counts, and totals that are
   shown to the user or recorded.
7. No voice, no prose, no advice. Schema only. Overreporting is fine here; the judge drops.

Return schema, one line per finding:
file:line | snippet | consequence (inputs -> observable outcome) | fix-or-question | VERIFIED/PLAUSIBLE

## Stage 2 — judge (opus or better; the only stage that writes for humans)

Rank by cost-if-unfixed. Then run every candidate through the four drop tests. Failing
ANY test drops the candidate into the private drop report, never onto the thread.

1. Actionable-in-a-minute: the author can fix it or answer it in under a minute of
   thought. Architecture essays fail; extract the one decision they contain or drop them.
2. Consequence, not rule: the comment states what happens, never which convention it
   violates. If the only content is "the guideline says", find the consequence or drop.
3. Verified, not inferred: PLAUSIBLE findings get verified by reading the code, or
   dropped. Never post an inference as fact.
4. Worth the author's attention: cold-path micro-optimizations, harmless idempotent
   edges, and patterns the codebase already established all fail this test. When unsure
   whether the author already considered it, a question beats an assertion. A surprising
   but plausibly intended behavior is a question, not a drop.

The judge verifies its own premises by the same standard: every value, default, or scope
a comment asserts gets read at the PR head, never assumed. (A shipped comment once claimed a
component clipped at the wrong radius for smaller sizes; nobody had read the size enum,
and every size shared the value. The comment needed a public correction.)

Solo mode: a single model playing both stages loses stage-1 breadth. In one measured run,
two independent readers each found real issues the other missed, and only their union
covered the PR. Run solo only when a second worker is unavailable, and tell the operator
recall is degraded.

Cap: 5 to 8 comments for a ~1k-line PR, fewer for smaller. If more survive, keep the top
by cost and move the rest to the drop report.

## The comment template

[concrete consequence with specific inputs] + [smallest fix OR one genuine question]. Stop.

Three sentences maximum. Then the strip pass, applied mechanically to every draft:

- delete any clause explaining why a rule exists or what best practice says
- delete "this could lead to" scenario-painting; when future risk IS the finding, state
  it in one clause ("a producer built on a hot flow would hang the chain")
- delete "consider ..." unless a named concrete alternative follows
- delete every rule or guideline citation
- no em dashes anywhere: use commas, colons, or a new sentence
- never "we": comments speak as the operator, singular
- no internal program vocabulary (your pipeline names, doc names, process terms): translate
  to what the reviewer can see in the diff

Genuine questions are real comments, not softened assertions. "Intended, or should the
prompt dismiss without changing position?" asks because the answer is genuinely unknown.

## Calibration pairs (operator-approved lessons, reworded onto neutral code so no real review thread is quoted)

BAD, lecture: "This clips every row at the card's radius. Also worth considering moving
the clip into Badge instead, so the shared component doesn't start clipping content for
everyone to serve one consumer."
GOOD: "Should this be `itemSize.cornerRadius`? Every size shares 12.dp today so nothing
clips wrong yet, but the background below already draws per-size and this line diverges
the day one differs. Or the clip could live in Badge, the only place that needs it."

BAD, consequence-explaining: "Nothing ties the two shapes together though, so a field
added to one and forgotten on the other fails quietly. A small factory keeps them from
drifting."
GOOD: "Good call keeping the local-only field off the wire. Maybe a `RequestBody(options)`
factory so the two shapes can't drift apart?"

BAD, invisible-contract essay: "A future step built on a hot flow would hang the chain
and the completion call silently. One line on the docs would make it survivable."
GOOD: "This advances only because each step's flow completes, and nothing states that.
Maybe a line on `StepProducer.state()` that the flow must complete?"

BAD, rule citation: "Nit: the style guide puts flags in a featureflag/ package, one file
per flag, so featureflag/GuidedTourFeatureFlag.kt."
GOOD: "Nit: could this move to `featureflag/GuidedTourFeatureFlag.kt` to sit with the
other flags?"

Reply pairs, for answering reviews of your own PR:
BAD: "Agreed, count reads as a byte size anywhere near a buffer." (restates their reasoning)
GOOD: 👍 reaction plus "Renamed to capacity."
BAD: "Adopted, all three. Same numbers, standard API, so no reason to keep the manual
math." (re-argues an accepted suggestion)
GOOD: "Good point, applied all three. The same pattern was hiding in the renderer
internals too, converted those as well."

## Output contract

The judge returns two blocks: (1) the comments, each with a file:line anchor, ready to
post; (2) the drop report, one line per dropped finding naming which test killed it. The
drop report is for the operator only. Nothing posts without the operator's word.
