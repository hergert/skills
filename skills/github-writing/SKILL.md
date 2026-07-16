---
name: github-writing
description: "Use when writing a git commit message, a pull request title or body, a GitHub issue, or a code review reply or comment, or posting or editing them via gh."
metadata:
  surfaces: "claude codex"
---

# GitHub Writing

The general voice applies here too. REQUIRED BACKGROUND: the writing skill. This adds only what is specific to git and GitHub. Repo-level writing rules (AGENTS.md or a repo-local github-writing skill) win over this file where they conflict.

## Voice rules (binding, all artifacts)

- **No em-dashes. Ever.** Use a colon, a comma, or a new sentence.
- **Verdict first, mechanics second.** Open with the conclusion, then the why.
- **Short sentences. One idea per sentence.** Blank line between thoughts. Density reads as AI; air reads as human.
- **No speculation, no hedging.** State what happened, not what might have. "Closed by #248 (hold capped at 20s)", never "likely fixed by #248".
- **Plain language.** No promotional adjectives, no filler, no jargon a scanning reader has to decode.

## Commit messages

- Single line. No body. No Co-Authored-By, no generated-by footer, no emojis. Under ~72 chars.
- Match the repo's existing history for casing and prefixes. If history has no conventional-commit prefixes (`fix:`, `feat:`), do not introduce them, and strip them when retitling bot branches.
- Name the behavior change, not the mechanics: "Credit rep count from observed session progress", not "Add telemetry_progress_sec column and CASE update".
- No secrets or PII in the message.

## PR titles and bodies

- Title = the commit headline. Behavior, not mechanics. No tool labels (`[codex]`), no prefixes.
- Body: flat and short. What changed, why, how it was checked, and what you deliberately did not change.
- Lead with a one-or-two-sentence TLDR when the body runs past a couple of paragraphs.
- A changed contract is shown, not described: one trimmed example, link the fixture or spec for the rest.
- Name the alternative you rejected and why. It saves the same proposal resurfacing later.
- For a wide diff, tell the reviewer where to start reading.
- The body should read in about 30 seconds; depth lives in what it links.
- No `Summary`/`Why`/`Validation` scaffolding, no pasted gate output, no "Generated with" footer. The harness nudges toward these; strip them.
- `Fixes #N` when it closes an issue. Link the thread or ticket that drove the work.
- When the approach changed mid-PR, describe the current approach only. History lives in commits.

## GitHub issues

- The problem or outcome, where it shows, and the concrete acceptance check. No template fluff.

## Comments and review replies

For a multi-topic reply:

1. One line: address the person, acknowledge the specific thing they contributed. "Good catch on the GTM line" beats "great work!". One sentence of warmth, zero filler after.
2. One line promising the shape: "Here is where each one landed."
3. A **bold header** per topic. Under each: verdict sentence ("Not a regression." / "Adopted, in this PR." / "Skip for now."), then 1-3 short paragraphs.
4. Code identifiers in `backticks`. When one line of code IS the evidence or the answer, show it in a fenced block.
5. **Never reject without an alternative.** Name the mechanism that achieves the same goal ("same goal, better mechanism: `posthog.identify(email)`").
6. **Own corrections explicitly** in the visible text: "with a correction to what I wrote earlier". Credibility comes from self-correction.
7. Explain mechanisms as cause-and-effect chains a reader can verify: "the directory grows with every signup, sweeps get slower over time, the tag list becomes useless for marketing."
8. End each section with the trade or principle, stated plainly. No closing summary section.

For inline review threads (a reviewer's suggestion or question on your PR), the multi-topic format above does not apply. Per-thread rules, with user-approved exemplars (2026-07-14):

- Never restate the reviewer's reasoning back to them. "Agreed, that name reads as opacity" re-argues their own point; "same numbers, standard idiom" re-justifies a suggestion already accepted.
- Ack briefly, then add only what they cannot see: what was done beyond the suggestion, where else the pattern was fixed. "Good point, applied all three. The same pattern was hiding in the renderer internals too, converted those as well."
- Mechanical adopts: a 👍 reaction on their comment plus a two-word confirmation. "Done." "Renamed to capacity." "Makes sense, inlined."
- Real questions get real answers, still short: "Yes, avoiding the boxing and the per-call list. One reused buffer, one native batch call."
- Deferrals name the arriving consumer, not an apology: "Neither is driven in this PR, so both left the signature. They come back with the feature that drives them."

For a closing or triage comment: one or two sentences, factual, link the PR or commit that is the source of truth. Nothing else.

## Mechanics

- **Edit your own recent comment in place** instead of stacking corrections:
  `gh api -X PATCH repos/<owner>/<repo>/issues/comments/<id> -f body='...'`
- New comments: `gh pr comment <n> --repo <owner>/<repo> --body '...'`.
- Cross-repo references: write `owner/repo#631`, not `#631`, when the repo is not obvious from context.
- Before posting, scan the draft for em-dashes and hedge words (might, probably, looks like, I think). Fix, then post.
- Posting is publishing: verify behavior claims against the code first. A wrong claim in a thread needs a visible correction later.

## Exemplar: review reply (user-approved)

````markdown
@reviewer Good catch on the GTM line, and thanks for digging into the options. Here is where each one landed.

**GTM_ID**

Not a regression. This branch was cut before #7 merged, so the hardcoded line you saw was old context in the diff. I rebased onto master, and the env-driven version is what ships:

```ts
const GTM_ID = process.env.NEXT_PUBLIC_GTM_ID;
```

**distinct_id as a `ph:` tag**

Same goal, but there is a better mechanism. The problem with the tag version is on the API side: the sync sweeps list Kit's entire tag directory on every run. A unique tag per lead means the directory grows with every signup, sweeps get slower over time, and the tag list becomes useless for marketing.

PostHog can do this join natively, one line at submit:

```ts
posthog.identify(email);
```

**Cookie vs sessionStorage**

Skip for now, with a correction to what I wrote earlier: our PostHog init uses `persistence: 'memory'`, so each visit is a fresh anonymous person. Cross-day attribution is simply not something we capture today, and that is by design.
````

Why it works: specific acknowledgment, verdict-first sections, one-line code as evidence, a rejection that hands back a better mechanism, a visible self-correction.

## Red flags (stop and rewrite)

- A commit body or any footer line.
- `Summary:` or `Overview:` headers, a checklist of generic validation commands, generated-by lines.
- A PR body that narrates the journey instead of the current state.
- An em-dash or a hedge word anywhere in the draft.

## Principles

- The reader triages at scan speed. Optimize for "what is the verdict, what do I do".
- Air over density. Headers, blank lines, short sentences.
- Alternatives over refusals. Corrections over silence.
- Verify before publishing; correct visibly when wrong.
