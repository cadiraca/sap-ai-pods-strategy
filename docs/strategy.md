# SAP AI Pods Strategy — Plan to 2030

**Status:** DRAFT v1 — 2026-08-04 (awaiting Carlos review)
**Owner:** Carlos Diego Ramírez (cadiraca)
**Repo:** https://github.com/cadiraca/sap-ai-pods-strategy
**Format:** NOW / NEXT / SUCCESS FIRST (~3 pages)
**Companion docs:** [`direction.md`](direction.md) · [`architecture-connector.md`](architecture-connector.md) · [`open-questions.md`](open-questions.md)

---

## Direction

> **Globant SAP delivers every project through the AI Pods production system — a living library of Streams, gated by Domain Experts, calibrated by every run.**

The Direction (one line) is in `direction.md`. This doc is the **plan to implement it**.

---

## NOW — Where we stand (2026 H2)

- **AI Pods production system exists** (Globant policy). 73-doc handbook, Glob.AI runtime, Stepwise CLI all shipped.
- **SAP-specific application = not formalized.** Pitch Brief v3 §1.2 attempted it; Carlos rejected 2026-07-29 (positioning, not strategy). This doc replaces that.
- **Adjacent SAP tools exist but no AI Pods adoption.** SPC deployed (Track C source). SCR + ABAPTars in flight. No Stream catalog, no Context Packs, no certified SAP Domain Experts yet.
- **Stepwise CLI complete** (CT `cmngnmf0`, 18/18 tasks, 2026-04-02). Ready to wrap Streams around it.
- **Cross-practice capability is real.** Globant practitioners are already AI-trained as Architects / DEs in other domains. Formalization for SAP is the gap, not the training.
- **TBD:** status of Counterpart / BYOAI gateway / Stepwise deployment scope in SAP (D8 — needs Carlos to confirm).

---

## NEXT — The path to 2030

Three tracks, coupled. Tracks A and B cannot stand alone — A needs the library populated; B needs the product to be real. **Track C is the physical mechanism that links them.**

### Track A — External SAP Pod productization

Package the AI Pods production system as a SAP customer offering. Sell Streams + Playlists, priced in VTU.

| When | Milestone |
|---|---|
| 2027 Q1 | Stream 1 (ABAP Understanding) GA, VTU-priced subscription live |
| 2027 Q3 | Stream 2 (Spec Discovery, SPC + SCR pairing) GA |
| 2028 Q1 | First SAP Playlist (multi-Stream, ABAP + Spec Discovery) GA |
| 2028 Q3 | Stream 3 (Code Modernization, Clean Core) GA |
| 2029 Q1 | Stream 4 (Testing) + Stream 5 (Architecture) GA |
| 2030 | Library at 6+ Streams; every Globant SAP delivery runs through it |

**Owner:** SAP Studio + AI Pod Studio (joint). **KPIs:** VTU delivered/month, customer count, NRR.

> **D3 — DRAFT CALL:** Stream sequence ABAP → Spec Discovery → Code Modernization → Testing → Architecture → Product Definition. *Carlos to challenge.*
> **D4 — DRAFT CALL:** Pricing = bundled per Playlist (not per-Stream), 12-month min commitment, 3 tiers (SMB / Mid / Enterprise), Anti-Padding Guarantee + Circuit Breaker at 2× weekly average. *Carlos to challenge.*

### Track B — Internal SAP practice restructure

Adopt the AI Pods model across the SAP practice. New roles, new KPIs, new training cadence.

| When | Milestone |
|---|---|
| 2026 Q4 | First SAP pilot engagement runs end-to-end via AI Pods model (Track C feeds it) |
| 2027 Q1 | First cohort of SAP consultants certified as AI Pod Architects (DRAFT 8–12) |
| 2027 Q2 | First cohort of SAP Domain Experts certified (DRAFT 12–20 across Streams 1–2) |
| 2027 Q4 | DE role definition finalized, capacity model locked |
| 2028 Q1 | 5+ SAP engagements running through AI Pods model |

**Owner:** SAP Studio Head + Practice HR + AI Pod Studio. **KPIs:** see [How we measure](#how-we-measure) below.

> **D5 — DRAFT CALL:** DE role = same band as Lead / Architect SAP consultants, 60% validation + 40% billable, matrix report to AI Pod Studio Head, capacity ceiling 75% (per handbook). *Carlos to confirm band, reporting line.*
> **D7 — DRAFT CALL:** Internal sequencing = Practice Head → AI Pod Studio Head → Studio Partner. *Carlos to confirm org politics.*

### Track C — Bridge — SPC ↔ Stepwise Connector

The physical mechanism. Without it, Tracks A and B have no way to interact. Full design in [`architecture-connector.md`](architecture-connector.md).

| When | Milestone |
|---|---|
| 2026 Q4 | Connector MVP: read SPC, curate, PR to client code-repo `/ai/context-pack/` |
| 2027 Q1 | First SAP engagement uses Connector for Context Pack population |
| 2027 Q2 | Calibration feedback loop live (D12 — DE `@calibration:*` rejections flow back to SPC) |
| 2027 Q3 | Two-way sync (D13 — Context Pack diffs visible in SPC) |

**Owner:** SAP Studio + SPC team. **KPIs:** PRs/week to client code-repos, % Context Pack files sourced from SPC, reduction in `@calibration:` tags after Context Pack update.

> D9–D13 defaults applied (manual PR button + audit log · git tags + version frontmatter · AI Pod Studio owns SAP-default templates · calibration feedback loop live · one-way MVP, two-way later). See `open-questions.md`.

---

## SUCCESS FIRST — Leading indicators (before 2030)

Dated, verifiable wins. These are the proof — read top-down to see the model land.

| # | Indicator | Date |
|---|---|---|
| 1 | First SAP engagement runs end-to-end via AI Pods model | 2026 Q4 |
| 2 | First SAP Stream (ABAP Understanding) ships with certified Domain Experts | 2027 Q1 |
| 3 | First SAP customer signs VTU-priced subscription | 2027 Q2 |
| 4 | First internal SAP Context Pack feeds an external customer engagement | 2027 Q3 |
| 5 | First measurable reduction in `@calibration:` tags after Context Pack update | 2027 Q4 |
| 6 | First multi-Stream SAP Playlist (ABAP + Spec Discovery) ships | 2028 Q2 |
| 7 | Library has 5+ SAP Streams; 80%+ of new SAP engagements use AI Pods | 2029 Q4 |

---

## How we measure

> **D6 — DRAFT CALL.** Final selection from observability docs. *Carlos to challenge.*

**Primary KPIs** (report weekly + monthly):

| KPI | What it measures | Why it's AI-first |
|---|---|---|
| **Throughput** | Validated Deliverable Artifacts count | Replaces "story points done" |
| **Value Delivery (VTU)** | Total VTUs delivered | Replaces "hours billed" |
| **Iteration Friction** | `iterationCount` + `wastedTokens` | Replaces "defect rate" |
| **VTU Sustainability** | Expert utilization vs ceiling (target <75%) | Replaces "utilization %" |

**Secondary alert (not a primary KPI):** Validation Latency with `rushedReviewFlag`. Quality alarm — surfaces Vibe Coding anti-pattern. Report but don't optimize.

**Anti-pattern KPIs** (report for visibility, never optimize): hours billed, velocity points, sprint burndown. These belong to the OLD delivery model.

---

## Operating Principles (from `direction.md`)

- **AI executes; humans validate.** Not the other way around. Humans decide; AI proposes.
- **Globant SAP's expertise is the asset.** The library compounds it.
- **Tools serve the library; the library never serves a tool.**
- **Speed and quality beat time.**
- **The library grows every run.** Practitioners refine what they use.

---

## Open decisions carried

DRAFT calls above (D3, D4, D5, D6, D7) are **my best judgment, awaiting Carlos's challenge**. See [`open-questions.md`](open-questions.md) for full status. Open items not addressed in this draft:

- **D8** — Status of Counterpart / BYOAI gateway / Stepwise deployment scope in SAP (Carlos to confirm)
- D9–D13 — Connector specifics, defaults applied (see `architecture-connector.md`)

---

## Cross-references

- **Direction:** [`docs/direction.md`](direction.md)
- **Connector architecture (Track C):** [`docs/architecture-connector.md`](architecture-connector.md)
- **Open questions:** [`docs/open-questions.md`](open-questions.md)
- **Conversations:** [`docs/conversation-2026-07-29.md`](conversation-2026-07-29.md), [`docs/conversation-2026-07-31.md`](conversation-2026-07-31.md)
- **AI Pods Handbook (source of truth for the production model):** `/home/spider/repos/aipods-handbook/`
- **Research syntheses:** `research/01..05` (5 docs, ~8,000 words from Friday)