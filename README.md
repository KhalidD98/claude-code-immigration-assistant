# Claude Code Immigration Assistant

A small system of **Claude Code agents and skills** for running a Canadian family-class (spousal) sponsorship application — turning a high-stakes, document-heavy, zero-error process into a reliable pipeline: **structured intake → automated form-filling → consistency auditing**, with on-demand status, verification, and a hard go/no-go gate before submission.

> **Privacy:** this repository contains only the *tooling*. The real application data was never committed — examples use a synthetic persona (Applicant A / Sponsor B). See [`.gitignore`](.gitignore) for the boundary, and [`CASE-STUDY.md`](CASE-STUDY.md) for the full write-up.

## Architecture

```
            intake-interviewer  ──  asks every question, writes clean answer files
                     │
                     ▼  (answer-data files = single source of truth)
        ┌────────────┴────────────┐
   form-filler              document-organizer
   types answers into       canonical fact table,
   IRCC portal & PDFs       naming + conflict detection
   (never clicks Submit)
                     │
        skills run between steps:
   progress-report · consistency-check · checklist-audit · submission-readiness
```

## Agents (`.claude/agents/`)

| Agent | Role |
|-------|------|
| [`intake-interviewer`](.claude/agents/intake-interviewer.md) | Interviews the applicant section-by-section across all 8 IMM forms, validates each answer to IRCC rules, writes clean answer-data files. Never guesses — unknowns are flagged `⚠️ UNCONFIRMED`. |
| [`form-filler`](.claude/agents/form-filler.md) | Uses the Claude-in-Chrome extension to type answers into the live IRCC portal and PDFs, field-by-field with per-field verification. Fills drafts only — **never clicks Submit**. |
| [`document-organizer`](.claude/agents/document-organizer.md) | Maintains the document tracker, enforces a naming convention, and builds a canonical fact table to catch any contradiction across forms and files. |

## Skills (`.claude/skills/`)

| Skill | Question it answers |
|-------|--------------------|
| [`progress-report`](.claude/skills/progress-report/SKILL.md) | "Where am I?" — % per form, blockers, next actions. |
| [`consistency-check`](.claude/skills/consistency-check/SKILL.md) | "Is what I just entered correct *and* consistent everywhere?" → PASS/FAIL. |
| [`checklist-audit`](.claude/skills/checklist-audit/SKILL.md) | "Which required documents am I missing?" vs. IMM 5287/5533. |
| [`submission-readiness`](.claude/skills/submission-readiness/SKILL.md) | "Can I safely hit Submit?" — 7-point go/no-go, defaults to NO-GO. |

## Design principles

1. **One source of truth** — answers live in files, not chat; every agent reads/writes those files.
2. **Intake ≠ entry** — the agent that gathers a fact isn't the one that types it, so a missing value halts the pipeline instead of being invented.
3. **Verification is first-class** — entries are re-read and compared character-for-character to the source.
4. **Conservative gates** — the irreversible Submit defaults to NO-GO; a single failed check blocks it.
5. **Never invent, never silently delete** — unknowns are flagged; conflicts are surfaced for a human decision.

## Using it

Open this folder in [Claude Code](https://claude.com/claude-code). The agents appear via the `Agent` tool and the skills via the `Skill` tool. Point them at your own working files; the `.gitignore` keeps your personal data out of version control.

## License

[MIT](LICENSE) — built with Claude Code.
