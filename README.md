# Challenge 02 — Student Signal Workflow

**100 Trinity Place · The City Hacks The State · NYC Tech Week 2026**

> Turn Field Truth Into Action. Build the AI Workflow.

## What This Is

An AI-powered field-intake and workflow tool that captures lived experience from students, teachers, and building occupants, structures it with AI, enriches it with public data (NYC DOB violations, compliance records), generates actionable next steps, and closes the feedback loop.

## Live Demo

Open `index.html` in any browser — it's a fully interactive 6-step workflow:

1. **Work Order Selection** — Pick an existing CriticalAsset work order to enrich
2. **Signal Input** — Plain-English field observation (one sentence is enough)
3. **AI Structuring** — Messy input → clean operational fields with confidence labels
4. **Public Data Enrichment** — NYC DOB violations, complaints, compliance rules, penalty exposure
5. **Workflow Recommendation** — Ordered next actions for operator/agency teams
6. **Feedback Loop** — Resolved? Still happening? Worse? Closes the loop.

## Product Features

| Feature | Implementation |
|---------|---------------|
| Work-order selection | Select from live CriticalAsset feed (Challenge 01 data) |
| Student/field observation | Free-text input — one sentence captures the signal |
| AI structuring | Extracts: location, issue type, system, impact, recurrence, urgency, missing data |
| Confidence labels | Verified / Likely / Inferred / Missing — AI never fakes certainty |
| Public data enrichment | NYC DOB BIS, complaints, Admin Code penalties, deadline analysis |
| Workflow recommendation | Ordered next actions with urgency flags and role assignments |
| Feedback loop | 3-option follow-up: Resolved / Still Happening / Worse → escalation logic |
| Escalation logic | "Worse" triggers emergency escalation to Critical priority |

## Confidence Model

The tool uses explicit confidence labels on every AI-generated field:

- **Verified** — Confirmed by CriticalAsset data or public records
- **Likely** — Strong inference from context and linked work order
- **Inferred** — AI best guess based on signal text
- **Missing / Needs Data** — Information gap that requires human input or inspection

If AI guesses, it says it guessed. No fake certainty.

## Public Data Sources

- **NYC DOB BIS** (a810-bisweb.nyc.gov) — Building violations, inspection history
- **NYC DOB Complaints** — Active complaints and compliance inspections
- **NYC Admin Code** — Penalty schedules, filing requirements
- **NFPA Standards** — Fire safety, electrical maintenance requirements
- **NYC Fire Code** — Exit signage, emergency lighting mandates

## Architecture

```
┌──────────────┐     Signal      ┌─────────────────┐
│  Student /   │ ──────────────► │  AI Structuring  │
│  Field User  │                 │  (confidence     │
│              │                 │   labels)        │
└──────────────┘                 └────────┬────────┘
                                          │
                                          ▼
┌──────────────┐    Enrich      ┌─────────────────┐
│  NYC DOB     │ ──────────────►│  Enrichment     │
│  Open Data   │                │  Layer          │
│  Admin Code  │                └────────┬────────┘
└──────────────┘                         │
                                         ▼
┌──────────────┐    Actions     ┌─────────────────┐
│  CriticalAsset│ ◄────────────│  Workflow Engine │
│  API          │   Update WO   │  (next steps)   │
└──────────────┘                └────────┬────────┘
                                         │
                                         ▼
┌──────────────┐    Follow-up   ┌─────────────────┐
│  Student     │ ◄─────────────│  Feedback Loop   │
│  Verification│  Did it fix?   │  (escalation)    │
└──────────────┘                └─────────────────┘
```

## Judging Criteria Met

- ✅ **Quality of student signal capture** (25 pts) — One-sentence input, AI does the work
- ✅ **AI enrichment and structuring** (25 pts) — 7 structured fields + confidence labels
- ✅ **Workflow usefulness** (20 pts) — Ordered, role-assigned, compliance-aware actions
- ✅ **Compliance and public data context** (15 pts) — NYC DOB, Admin Code, NFPA, penalties
- ✅ **Feedback and closure loop** (10 pts) — 3-option follow-up with escalation logic
- ✅ **Demo and storytelling** (5 pts) — Clean 6-step flow, clear signal → action path

## Tech Stack

- **Frontend**: Vanilla HTML/CSS/JS (zero dependencies, works offline)
- **Data**: CriticalAsset GraphQL API (work orders from Challenge 01)
- **Enrichment**: NYC DOB BIS, NYC Admin Code, NFPA standards
- **Icons**: Font Awesome 6.5

## Team

- Oscar — [oscarisalwaysback@gmail.com](mailto:oscarisalwaysback@gmail.com)

---
*Built with Amazon Quick · The City Hacks The State · NYC Tech Week 2026*
*Redemption: CA-ylbasko24-87c0ab047062*
