---
name: checklist-audit
description: Use to cross-check the documents you've gathered against the official IRCC required-document checklists (IMM 5287 for the sponsor, IMM 5533 for the spouse/applicant) and flag what's missing, what's extra, and what still needs review. Triggers include "audit my documents", "what documents am I missing", "check against the checklist".
---

# Checklist Audit

Compare the documents actually on hand against what IRCC's checklists **require**, and produce a gap report. This is how you know the package is complete before the `submission-readiness` gate.

## Source checklists

- **IMM 5533** — Document Checklist: Spouse/Partner (applicant side).
- **IMM 5287** — Document Checklist: Sponsor side.

Read the required-item list from the project's checklist files (`imm5533-answers.md` and the sponsor checklist) and, when in doubt about a current requirement, fetch the live list from canada.ca (note the form version).

## Steps

1. **Build the required list.** Extract every required document from IMM 5533 and IMM 5287, including conditionals (e.g. "if previously married, include divorce certificate"). Resolve conditionals against the applicant's actual situation from the answer-data files.
2. **Build the have list.** Inventory `evidence-tracker.md` plus the document folders (`uploads-ready/`, `Uploaded to Portal/`, `sponsor-documents/`, `relationship/`, `identity/`). Note each document's status.
3. **Match.** Map each required item to a held document. Mark: ✅ present & ready, 🟡 present but `needs review`/unsorted, 🔴 missing, ➕ extra (held but not required — keep for reference, don't upload noise).
4. **Check conditionals.** Make sure every conditional requirement triggered by the applicant's facts is satisfied (translations + affidavits for non-English/French docs, proof of relationship categories, financial evidence if applicable).
5. **Report.**

## Output format

```
# Document Checklist Audit — <date>

## Applicant (IMM 5533)
✅ Passport (bio page) .................. uploads-ready/
✅ Marriage certificate ................. Uploaded to Portal/
🟡 Photos ............................... need organizing/ (not renamed/sorted)
🔴 Police certificate ................... MISSING
🔴 IMM 5287 (sponsor checklist) ......... MISSING

## Sponsor (IMM 5287)
✅ Proof of citizenship ................. sponsor-documents/
🔴 Notice of Assessment (current year) .. MISSING — have 2025, need most recent

## Conditionals
- Non-English documents present → require certified translation + affidavit:
  🔴 [list any untranslated]

## Summary
N required · X present · Y need review · Z missing.
Top blockers to upload-ready: …
```

A 🟡 or 🔴 anywhere means the package is **not** complete. List each gap as an actionable fetch/translate/sort task. Hand the result to `submission-readiness`.
