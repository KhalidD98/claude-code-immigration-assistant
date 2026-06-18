---
name: progress-report
description: Use when you want a status update on the immigration application — how complete each form is, what's blocking submission, and what to do next. Reads the tracker and progress files and produces a dated snapshot. Triggers include "where am I", "what's left", "progress update", "status".
---

# Progress Report

Produce a clear, current snapshot of where the immigration application stands. This skill **reports**; it does not change form data.

## Steps

1. **Gather state.** Read `CONTEXT.md`, `progress.md`, `evidence-tracker.md`, and each form's progress/answer file (`imm5532-progress.md`, `imm1344-status.md`, `imm5533-answers.md`, etc.).
2. **Compute completion.** For each form, classify as `Not started` / `In progress` / `Ready to submit` / `Submitted`, and estimate a % from fields answered vs. fields required.
3. **Find blockers.** Pull every `⚠️ UNCONFIRMED`, open conflict, missing document, and unmet dependency. These are what stand between the applicant and submission.
4. **Determine next actions.** The 3–5 highest-leverage things to do next, in order, each tied to the agent/skill that does it (e.g. "Fill IMM 5532 Part C → `form-filler`").
5. **Report.**

## Output format

```
# Immigration Progress — <today's date>

## Forms
| Form | Status | % | Note |
|------|--------|---|------|
| IMM 0008  | Ready to submit | 100% | deep-verified |
| IMM 5532  | In progress | 70% | Part C outstanding |
| IMM 5533  | In progress | 60% | doc list incomplete |
| IMM 1344  | Not started | 0% | awaiting sponsor e-sign |

## Blockers (must clear before submission)
1. ⚠️ Missing trip Mar 3–17 2023 not yet added to IMM 5562.
2. ⚠️ IMM 5532 UCI field UNCONFIRMED.
3. Missing document: IMM 5287 (Sponsor checklist).

## Next actions
1. … (owner: agent/skill)
2. …

## Headline
One sentence: are we on track, and what's the single most important next move.
```

Keep it scannable. Lead with the headline if the user just wants the gist. Convert any relative dates in the source files to absolute dates in the report.
