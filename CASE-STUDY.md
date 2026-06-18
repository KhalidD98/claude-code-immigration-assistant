# Running a Real Immigration Application with Claude Code

*A case study in using Claude Code agents and skills to manage a high-stakes, document-heavy, zero-error-tolerance process — a Canadian family-class (spousal) sponsorship application.*

> **Note on privacy.** This write-up uses a sanitized persona — **Applicant A** (the principal applicant, living abroad) and **Sponsor B** (a Canadian citizen). The real application data lives outside version control. What's published here is the *system* I built, not the personal data it processed.

---

## The problem

A Canadian spousal sponsorship application is deceptively brutal:

- **8+ interlocking forms** — IMM 0008, 5406, 5669, 5562 (online portal) plus IMM 1344, 5532, 5287, 5533 (fillable PDFs).
- **The same fact appears a dozen times.** A name, a date of birth, a marriage date, a UCI number, a travel history — each is re-entered across multiple forms. One mismatch between two forms is a red flag to an IRCC officer and can delay or sink an application.
- **Continuous histories with no gaps.** Address, travel, and employment histories must be unbroken. A forgotten two-week trip is a real problem.
- **Dozens of supporting documents** that must be named, sorted, translated where required, and matched against official checklists.
- **One irreversible Submit button.**

This is exactly the kind of work that rewards a system: structured intake, a single source of truth, automated cross-checking, and a hard pre-flight gate. So I built one with Claude Code.

---

## The architecture

I split the work into **three agents** (autonomous, multi-step workers) and **four skills** (focused, on-demand procedures). The agents do the heavy lifting; the skills are the checks and reports I run between steps.

```
                    ┌──────────────────────┐
                    │   intake-interviewer │  asks me everything,
                    │        (agent)       │  writes clean answer files
                    └──────────┬───────────┘
                               │ answer-data files
                               ▼  (single source of truth)
        ┌──────────────────────┴──────────────────────┐
        │                                              │
┌───────▼────────┐                          ┌──────────▼─────────┐
│  form-filler   │  types answers into       │ document-organizer │  names files,
│    (agent)     │  the live IRCC portal     │      (agent)       │  builds the fact
│ via Claude-in- │  & PDFs, field-by-field   │                    │  table, finds
│    Chrome      │                           │                    │  every conflict
└───────┬────────┘                          └──────────┬─────────┘
        │                                              │
        └───────────────────┬──────────────────────────┘
                            ▼
        Skills I run between steps:
        • progress-report      → where am I, what's next
        • consistency-check    → is what I just entered correct & consistent
        • checklist-audit      → which documents are still missing
        • submission-readiness → go / no-go before I hit Submit
```

### The three agents

| Agent | What it does | Why an agent |
|-------|--------------|--------------|
| **`intake-interviewer`** | Walks each form section-by-section, asks one question at a time in plain language, validates every answer against IRCC formatting rules, and writes the result to clean answer-data files. Never guesses — unknowns are recorded as `⚠️ UNCONFIRMED`. | Filling forms well is an *interview*, not a form-dump. It needs memory of what's already answered and judgment about what to ask next. |
| **`form-filler`** | Drives the **Claude-in-Chrome** browser extension to enter the collected answers into the live IRCC portal and the fillable PDFs — one field at a time, re-reading each field to confirm it matches the source. It fills drafts but **never clicks Submit**. | Data entry across a live portal is mechanical but error-prone for a human. Automating it — with per-field verification — removes typos while keeping a human on the trigger. |
| **`document-organizer`** | Maintains the document tracker, enforces a strict `Lastname-Firstname-DocType-N` naming convention, and builds a **canonical fact table** — one authoritative value per fact, with a list of every form that must match it. Then it diffs every occurrence and reports conflicts. | Consistency across dozens of files is impossible to hold in a human head. This agent is the application's librarian and auditor. |

### The four skills

| Skill | Question it answers |
|-------|--------------------|
| **`progress-report`** | "Where am I?" — % complete per form, current blockers, the next 3–5 highest-leverage actions. |
| **`consistency-check`** | "Is what I just entered both *correct* (matches the source document) and *consistent* (same everywhere)?" Emits a PASS/FAIL. |
| **`checklist-audit`** | "Which required documents am I still missing?" — cross-checks what I have against IMM 5287/5533, including conditional requirements (e.g. translations). |
| **`submission-readiness`** | "Can I safely hit Submit?" — a seven-point go/no-go gate that defaults to **NO** until every form, signature, document, and conflict is cleared. |

---

## Design principles I leaned on

1. **One source of truth.** Answers live in files, not in chat. Every agent reads from and writes to those files, so there's exactly one place a fact can be wrong — and one place to fix it.
2. **Separation of intake and entry.** The agent that *gathers* a fact is not the agent that *types* it. That boundary means I can re-verify between the two, and a missing value stops the pipeline instead of getting invented.
3. **Verification is a first-class step.** Both the `form-filler` and `consistency-check` re-read what was written and compare it character-for-character to the source. "Entered" is not "verified."
4. **Conservative gates.** `submission-readiness` defaults to NO-GO. A single failed check blocks submission. For an irreversible action with a months-long cost of error, that asymmetry is the whole point.
5. **Never invent, never silently delete.** Unknowns become `⚠️ UNCONFIRMED`; conflicts are surfaced for a human decision rather than auto-resolved.

---

## What this demonstrates

- **Agent/skill design** in Claude Code — when to reach for an autonomous multi-step agent vs. a focused on-demand skill, and how to give each one a single clear responsibility, a defined interface (the data files), and isolated tooling.
- **Tool integration** — using the Claude-in-Chrome extension to act on a live web portal, scoped to exactly the browser tools the job needs.
- **Real-world judgment** — encoding domain rules (continuous histories, name-as-in-passport, authoritative-source ordering, irreversible-action gating) into prompts so the system fails safe.
- **Privacy-aware engineering** — the repository is structured so the *tooling* is publishable while the *personal data* never enters version control (see `.gitignore`).

---

## How to read this repo

| Path | What's there |
|------|--------------|
| `.claude/agents/` | The three agent definitions (`intake-interviewer`, `form-filler`, `document-organizer`). |
| `.claude/skills/` | The four skills (`progress-report`, `consistency-check`, `checklist-audit`, `submission-readiness`). |
| `CASE-STUDY.md` | This document. |
| `.gitignore` | The boundary that keeps personal data out of the published repo. |

*Built with Claude Code (Opus 4.x). The agents and skills here are the actual definitions used to run the application; only the personal data has been withheld.*
