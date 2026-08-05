# Open Questions — SAP AI Pods Strategy

**Status:** Living document. Updated as decisions are made.
**Owner:** Carlos Diego Ramírez (cadiraca)

The list of decisions still pending. Each one is a candidate for the next conversation. Some are technical (Stream sequence, pricing details), some are organizational (Globant politics), some are product (PR trigger pattern).

---

## Strategy doc — shape & style

### D1 — Shape of plan deliverable

- ✅ **Resolved (narrowed):** Strategy doc, NOT a long document.
- **Structure:** NOW (current state, ~2026 H2) / NEXT (path to 2030, three tracks) / SUCCESS FIRST (leading indicators before 2030).
- **Target length:** ~3-4 pages of markdown. Tight.

### D2 — Working style

- **Default:** Async (I propose, you react). We're already doing it.
- **Options if needed:** Whiteboard (you talk, I capture) / Interview (I ask one Q, you answer, I draft).

---

## Track A — External SAP Pod productization

### D3 — Stream 2..N sequence (after ABAP Understanding)

- **Question:** What Streams ship after ABAP Understanding (Stream 1)?
- **Likely candidates:** Spec Discovery (SPC + SCR), Code Modernization (Clean Core migration), Testing, Architecture, Product Definition.
- **Blocker:** Need Stream-by-Stream market validation. What SAP pain do customers articulate first?
- **Default if no input:** ABAP Understanding first (Carlos's original Pod 1), then Spec Discovery (SPC + SCR pairing).

### D4 — Subscription pricing model details

- **Question:** What exactly does the customer buy?
- **Known from handbook:** VTU (Validated Throughput Unit) = unit of sale. Subscription = fixed monthly fee, 20% below equivalent T&M. Anti-Padding Guarantee = vendor absorbs wasted tokens. eFTE concept for procurement translation.
- **Unknowns:**
  - Per-Stream subscription or bundled Playlist subscription?
  - Minimum commitment (months)?
  - Volume tiers (X VTUs/month, Y VTUs/month, Z VTUs/month)?
  - What happens at the Circuit Breaker threshold?
- **Blocker:** Need pilot customer data to calibrate.

---

## Track B — Internal SAP practice restructure

### D5 — Domain Expert role definition

- **Question:** What band? Dedicated or rotation? Reporting line? Capacity model?
- **Known from handbook:** DE is certified on a **Stream**, not on individual Capabilities. Multiple DEs per Stream (specialization by Capability, sub-area, SAP module, or apprenticeship).
- **Unknowns:**
  - **Band:** Senior SAP consultants (current "Lead" / "Architect" level) or new band?
  - **Dedication:** 100% on AI Pod validation? Or X% validation + Y% billable client work?
  - **Reporting line:** To SAP Studio Head? To AI Pod Studio Head? Matrix?
  - **Capacity model:** VTU ceiling per DE per month? (Handbook says <70% comfortable, 70-85% sustainable, 85-95% tight, >95% unsustainable.)
- **Blocker:** Globant HR / practice leadership alignment.

### D6 — AI-first KPIs (top 4-5)

- **Candidates from observability docs:**
  1. **Throughput** — validated Deliverable Artifacts count
  2. **Value Delivery (VTU)** — total VTUs delivered
  3. **Iteration Friction** — `iterationCount` + `wastedTokens`
  4. **VTU Sustainability** — expert utilization vs. ceiling
  5. **Validation Latency** — `humanReviewDurationMs` (with `rushedReviewFlag` alert)
- **Question:** Which 4-5 actually move the practice needle? Which do we report weekly vs. monthly vs. quarterly?
- **Anti-pattern KPIs to AVOID:** hours billed, velocity points, sprint burndown (the OLD model).
- **Default if no input:** Throughput + VTU + Iteration Friction + VTU Sustainability.

### D7 — Globant internal sequencing

- **Question:** Who blesses the restructure first? Practice Head? Studio Partner? AI Pod Studio Head? HR?
- **Blocker:** Political. Cannot resolve without Carlos's org context.

### D8 — Status of Counterpart / BYOAI gateway / Stepwise

- **From:** Pitch Brief v3 §8 (open questions inherited).
- **Question:** Are these live, beta, planned, or deprecated?
- **Blocker:** Need current status check.

---

## Track C — SPC ↔ Stepwise Connector

See `docs/architecture-connector.md` for the full architecture. Open questions specific to the connector:

### D9 — PR trigger pattern for Context Pack updates

- **Options:** Manual button by DE / Auto on SPC approval / Approval queue with DE sign-off
- **Default:** Manual button + audit log. Avoid auto-PR (handbook is explicit about human gates).

### D10 — Versioning scheme

- **Question:** How do SPC doc versions, Context Pack file versions, and PR commits relate?
- **Default:** Git tags + commit ref. Each Context Pack file gets `version:` in frontmatter, traced to source SPC doc ID.

### D11 — Master SAP Context Pack templates

- **Question:** Who owns SAP-default templates in `aipods-agents-skills/context-packs/`?
- **Default:** AI Pod Studio owns; SAP practice proposes. Templates fork per client.

### D12 — Calibration feedback loop visibility

- **Question:** When a DE rejects with `@calibration:hallucination`, does that flow back to SPC as a "needs better context" signal?
- **Default:** Yes — this closes the loop. The handbook says Context Packs get updated from validation failures; the connector should make this visible.

### D13 — Connector direction

- **Question:** One-way (push only) or two-way (also pull Context Pack diffs back into SPC)?
- **Default:** One-way for MVP. Two-way later for visibility.

---

## How to use this doc

When resuming on Monday:
1. Read `.devstate.md` first (~200 tokens — orientation)
2. Read `docs/direction.md` (~600 tokens — locked headline + scaffolding)
3. Read `docs/open-questions.md` (this file — what to decide next)
4. Pick ONE open question to resolve per session
5. Update this doc as decisions are made (mark RESOLVED with date + decision)
6. Update `.devstate.md` to reflect progress
7. Update `docs/conversation-YYYY-MM-DD.md` with the resolution

---

## Decision log (cross-reference)

For full provenance of every decision, see:
- `docs/conversation-2026-07-29.md` — Decisions D1-D8 (original Wed-night open questions)
- `docs/conversation-2026-07-31.md` — Decisions L1-L19 (today's locked decisions)