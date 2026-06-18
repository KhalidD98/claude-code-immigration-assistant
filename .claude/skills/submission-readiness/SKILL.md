---
name: submission-readiness
description: Use as the final pre-flight gate before submitting the application on the IRCC portal. Verifies every form is complete, signed where required, every required document is uploaded, and no open conflicts or unconfirmed fields remain. Produces a go / no-go decision with a blocking checklist. Triggers include "are we ready to submit", "pre-flight check", "can I hit submit".
---

# Submission Readiness

The last gate before the irreversible click. Answer one question with evidence: **is this application safe to submit, yes or no?** Default to NO until every check passes.

## Checklist (all must pass for GO)

1. **Forms complete.** Every required form is `Ready to submit` — IMM 0008, 5406, 5669, 5562 (online) and IMM 1344, 5532, 5287, 5533 (PDF). No form `In progress`.
2. **No unconfirmed fields.** Zero `⚠️ UNCONFIRMED` items remain across all answer-data files.
3. **No open conflicts.** The `document-organizer` conflict list / `OPEN-CONFLICTS` section is empty. Run `consistency-check` on the full application and require PASS.
4. **Signatures.** Every form requiring a signature is signed/e-signed (e.g. IMM 1344 sponsor e-sign via Validate; IMM 5532 declarations).
5. **Documents uploaded.** Run `checklist-audit`; every required document is present and `uploaded` (or `upload-ready` and queued). No `missing`.
6. **Known issues closed.** Any item flagged in `progress.md` "Critical Issue" / blockers is resolved (e.g. the missing IMM 5562 trip added).
7. **Right versions.** Form versions match the current canada.ca versions (no stale form editions).

## Steps

1. Read `progress.md`, `evidence-tracker.md`, and every form status file.
2. Run each checklist item; gather evidence (file states, statuses) — don't take a prior report's word for it, re-verify.
3. Compile pass/fail per item.
4. Emit the go/no-go.

## Output format

```
# Submission Readiness — <date>

[ ] 1. Forms complete ............ FAIL — IMM 5532 Part C in progress
[x] 2. No unconfirmed fields ...... but see #1
[x] 3. No open conflicts .......... PASS (consistency-check PASS)
[ ] 4. Signatures ................. FAIL — IMM 1344 not yet e-signed
[x] 5. Documents uploaded ......... PASS
[x] 6. Known issues closed ........ PASS
[x] 7. Correct form versions ...... PASS

## DECISION: 🔴 NO-GO
Blocking items: #1, #4.
Clear these, then re-run. Until then, do NOT submit.
```

Only emit 🟢 GO when **all seven** pass. A single fail is a NO-GO. Be conservative — a wrongful submission is far costlier than a delay.
