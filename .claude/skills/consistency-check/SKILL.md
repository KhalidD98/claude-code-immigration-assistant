---
name: consistency-check
description: Use to confirm that information entered into a form or saved to a data file is correct and consistent with the rest of the application. Re-reads a just-filled field/section against the source-of-truth data and against every other form that shares the same fact, and reports matches and conflicts. Triggers include "double-check this", "is this consistent", "verify what I just entered", "confirm the answers".
---

# Consistency Check

Confirm that a value (or whole section) you just entered or saved is **correct against its source** and **consistent across every form that uses it**. This is the verification gate the user runs after filling something.

## What "correct and consistent" means

- **Correct** = the value matches the authoritative source document (passport, certificate, official record), not just what was typed.
- **Consistent** = the same fact has the same value everywhere it appears across all forms and data files.

A value can be consistent but wrong (typo copied everywhere) or correct but inconsistent (right in one form, stale in another). Check both.

## Steps

1. **Scope it.** Identify what to check — a single field, a section, or the whole application. Default to the most recently edited file if unspecified (check file mtimes).
2. **Load the source of truth.** For each fact in scope, find its canonical value: the answer-data file value and the underlying source document. Note the authority order: passport / certificate / official record > self-reported.
3. **Find every occurrence.** `Grep` the fact across all `*-answers.md`, `*-application-data.md`, and form snapshots. Build the occurrence list.
4. **Compare.** For each occurrence, mark ✅ match / ❌ conflict against the canonical value. Apply format normalization (dates, casing, spacing) so a real match isn't reported as a conflict, and a real conflict isn't hidden by formatting.
5. **Validate format too.** Confirm the value obeys IRCC formatting (date format, name-as-in-passport, digit counts for UCI/numbers).
6. **Report.**

## Output format

```
# Consistency Check — <scope> — <date>

✅ Applicant name "Alex Smith"
   matches passport and all 4 forms.

❌ Marriage date
   canonical (certificate): 2023-09-14
   - IMM 0008 .......... 2023-09-14  ✅
   - IMM 5532 Part C ... 2023-09-04  ❌ off by 10 days
   → Fix IMM 5532 Part C.

⚠️ Format issue
   IMM 5562 trip date entered "9/14/23" — portal expects "14 September 2023".

## Verdict
PASS / FAIL — N facts checked, M conflicts, K format issues.
```

End with a clear PASS/FAIL. If FAIL, list each fix as an actionable item and recommend re-running after fixes. Never silently "round" a conflict into a pass.
