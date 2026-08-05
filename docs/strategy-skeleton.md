# Strategy Doc — Skeleton

**Status:** SKELETON — 2026-07-31. Awaiting draft on Monday.
**Target length:** ~3-4 pages. Tight. Not a long document.

---

## Proposed structure

```markdown
# SAP AI Pods Strategy — Plan to 2030

## Direction
[one line — the locked headline]

> Globant SAP delivers every project through the AI Pods production system
> — a living library of Streams, gated by Domain Experts, calibrated by every run.

## NOW — Where we stand (2026 H2)
3-5 bullets. The starting baseline.
  - AI Pods production system exists (handbook, 73 docs, Glob.AI, Stepwise).
  - SAP-specific application = not formalized. Pitch Brief §1.2 was wrong.
  - SAP practice has AI tools (SPC, SCR, ABAPTars) but no AI Pods model adoption.
  - Internal Globant practitioners are already trained as Architects/Domain Experts in other domains.
  - Open: status of Counterpart / BYOAI gateway / Stepwise (Pitch Brief §8).

## NEXT — The path to 2030
Three tracks, each with goal + rough milestones.

  ### Track A — External SAP Pod productization
  Package the AI Pods production system for SAP customers.
  Milestones:
    2027 Q1 — Stream 1 (ABAP Understanding) GA, VTU-priced subscription live
    2027 Q3 — Stream 2 (Spec Discovery, SPC + SCR) GA
    2028 Q1 — First SAP Playlist (multi-Stream) GA
    2028 Q3 — [D3 — depends on Stream 2..N sequence]
  Owner: SAP Studio + AI Pod Studio (joint)
  KPIs: VTU delivered per month, customer count, NRR

  ### Track B — Internal SAP practice restructure
  Adopt AI Pods model across the SAP practice.
  Milestones:
    2026 Q4 — First SAP pilot engagement runs end-to-end via AI Pods model
    2027 Q1 — First cohort of X SAP consultants certified as AI Pod Architects
    2027 Q2 — First cohort of Y SAP Domain Experts certified
    2027 Q4 — [D5 — Domain Expert role definition needed]
    2028 Q1 — N SAP engagements running through AI Pods model
  Owner: SAP Studio Head + Practice HR
  KPIs: see [D6 — AI-first KPIs TBD]

  ### Track C — Bridge — SPC ↔ Stepwise Connector
  Internal SAP runs → external proof. Context Packs → Playlists.
  See: docs/architecture-connector.md
  Milestones:
    2026 Q4 — Connector MVP: read SPC, curate, PR to client code-repo
    2027 Q1 — First SAP engagement uses Connector for Context Pack population
    2027 Q2 — Calibration feedback loop live (D12)
    2027 Q3 — Two-way sync (D13)
  Owner: SAP Studio + SPC team
  KPIs: PRs/week to client code-repos, % Context Pack files sourced from SPC

## SUCCESS FIRST — Leading indicators (before 2030)
3-5 wins that prove the model works for SAP. Verifiable, dated.

  1. First SAP engagement runs end-to-end via AI Pods production model
     (date: by 2026 Q4)
  2. First SAP Stream (ABAP Understanding) ships with certified Domain Experts
     (date: by 2027 Q1)
  3. First SAP customer signs VTU-priced subscription
     (date: by 2027 Q2)
  4. First internal SAP Context Pack feeds an external customer engagement
     (date: by 2027 Q3)
  5. First measurable reduction in `@calibration:` tags after Context Pack update
     (date: by 2027 Q4)

## How we measure
Top 4-5 KPIs (candidate list — see [D6]):
  - Throughput (validated Deliverable Artifacts)
  - VTU (total VTUs delivered)
  - Iteration Friction (iterationCount + wastedTokens)
  - VTU Sustainability (expert utilization vs ceiling)
  - Validation Latency (with rushedReviewFlag alert)

## What we won't compromise (Core Ideology)
[from direction.md]
  - AI executes; humans validate. Not the other way around.
  - Globant SAP's expertise is the asset. The library compounds it.
  - Tools serve the library; the library never serves a tool.
  - Speed and quality beat time.
  - The library grows every run.

## Open decisions (carried)
See: docs/open-questions.md
  - D3 — Stream 2..N sequence
  - D4 — Subscription pricing details
  - D5 — Domain Expert role definition
  - D6 — AI-first KPIs (final selection)
  - D7 — Globant internal sequencing
  - D8 — Counterpart / BYOAI / Stepwise status
  - D9-D13 — Connector specifics

## Cross-references
  - Direction: docs/direction.md
  - Connector architecture: docs/architecture-connector.md
  - Open questions: docs/open-questions.md
  - Conversations: docs/conversation-2026-07-29.md, docs/conversation-2026-07-31.md
  - Source materials: AI Pods Handbook (/home/spider/repos/aipods-handbook/)
```

---

## What to do on Monday

1. Read `.devstate.md` (orientation)
2. Read `docs/direction.md` (the locked headline + scaffolding)
3. Read this skeleton (`docs/strategy-skeleton.md`)
4. Read `docs/open-questions.md` — pick ONE to resolve
5. Draft the strategy doc by filling in this skeleton
6. Update `.devstate.md` and `docs/open-questions.md` as decisions are made
7. Commit + push

---

## Source

Built from today's conversation (Fri 2026-07-31). See `docs/conversation-2026-07-31.md` for full provenance.