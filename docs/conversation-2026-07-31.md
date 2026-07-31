# Conversation log — 2026-07-31 (Friday)

Source of truth for today's work, until the strategy doc is drafted. Carlos asked to save + create supporting docs + commit + push, so the conversation can be resumed Monday.

## Channel & timing

- **Channel:** webchat (Carlos direct chat with King Charly)
- **Started:** 11:14 COT — Carlos greeted, asked to load the Wed-night conversation
- **Ended:** 18:22 COT — Carlos asked to save + commit + push
- **Timezone:** America/Bogota (COT, UTC-5)
- **Source repo (this conversation):** https://github.com/cadiraca/sap-ai-pods-strategy
- **AI Pods Handbook repo (the source of truth):** `/home/spider/repos/aipods-handbook/`

---

## Path of the conversation

1. **11:14 — Greeting + load Wednesday conversation.** King Charly loaded `~/repos/sap-ai-pods-strategy`, confirmed the Wed-night framing: Pitch Brief v3 §1.2 is wrong (positioning, not strategy), Pod 1 = ABAP Understanding, two-track plan (External productization + Internal practice restructure), Track C = bridge. 8 open decisions in `.devstate.md`.
2. **11:17 — Carlos: double-check Vision. Include human supervision / expert refining / library growing. Is there a METHOD?**
3. **11:17 → 12:11 — Vision method.** Charly proposed **Collins & Porras** (Build to Last: Core Ideology + Envisioned Future) + **Moore's three tests** (Lighthouse / Survivability / Measurable). Drafted Vision v4 with library-first headline.
4. **12:11 — Carlos: I found a ton of info about AI PODs. Look at `~/repos/aipods-handbook`. Spawn sub-agents to read what an AI POD is, the AI Manifesto, how delivery model changed, engagement shape, setup/workflow/calibration.**
5. **12:12 → 12:14 — Five parallel sub-agents spawned.** Read assigned slices of the handbook, wrote 5 syntheses to `research/01..05`. All completed in ~60 seconds. ~8,000 words total.
6. **12:22 — Piece by piece. First Vision.** Carlos: "I like it, but I dont know where start...should I use the entire text? like Globant SAP delivers...or it start in Envisioned Future...?"
7. **12:22 → 12:29 — Vision structure clarified.** Charly: the headline IS the vision (one line, memorable, repeatable). The Core Ideology + Envisioned Future is **scaffolding** that goes in the doc, not in the vision itself. Three headline options offered: A (library-first), B (outcome-first), C (shift-first).
8. **12:29 — Carlos picked A.**
9. **12:33 — D1 shape: strategy doc. But "not a long document." Structure: what we are doing NOW, what NEXT, how SUCCESS FIRST will look.** Charly confirmed, proposed ~3-4 page structure.
10. **13:47 — Carlos: elaborate the path to 2030. Why External, why Internal, why a Bridge?**
11. **13:47 → 13:58 — Three-track logic.** Charly: External = customer as forcing function. Internal = library needs practitioners to run. Bridge = co-evolve or decay. Showed 4-config table (External only / Internal only / E+I no bridge / all three) with failure modes.
12. **13:58 — Q&A: Context Pack definition.** Carlos: "A Context Pack is all the knowledge needed to deliver a project into a customer given the regular project constrains into a specific industry?" Charly **corrected**: client-scoped (not industry-scoped); encoded execution constraints (not all knowledge). Carlos: "We need that codified so we can run in a new engagement WITHOUT the same exact experts?" Charly **major correction**: model doesn't REMOVE experts, it LEVERAGES them. eFTE concept: 1 expert → N FTEs.
13. **14:06 — Q&A: Stream / Playlist / Capability.** Carlos: "Stream is like the regular SAP Streams (MM, SD, ABAP, FI)?" Charly **corrected**: orthogonal concepts. SAP modules live in the Context Pack. Streams are delivery-capability types. Introduced **Capability** as the atomic executable unit.
14. **16:06 — Carlos: "Why I don't see Streams exactly in Stepwise? I see Capabilities and Playlist but no Streams."**
15. **16:06 → 16:17 — Streams clarified.** Charly: Streams are **portfolio/family concept, NOT a runtime entity**. Stepwise sees Capabilities + Playlists + Context Packs + Skills. Streams live in the catalog, Studio org structure, Playlist metadata, sales motion.
16. **16:17 — Q&A: Multiple DEs per Stream? Execution docs? Handoff mechanism?**
17. **16:17 → 17:36 — Confirmed: multiple DEs per Stream supported.** Execution = Stepwise → Capability → Context Pack → Skills → Agent Runtime → gate. Handoff = artifact + Carry-Forward Index + Source Fidelity Gate + cross-skill ID namespace.
18. **17:36 — Carlos: "Wait, a PR? So ME as developer make PR to a repo I don't know who created...who creates and shares? What else in the repo? Is there logging and observability?"**
19. **17:36 → 18:17 — Two-repo pattern revealed.** Charly read `docs/06-tools-platforms/06-git-branching-and-glob-ai-code-sync.md` + `docs/08-observability-metrics/01-strategic-metrics.md`. stepwise-repo (Globant, workflow, auto-commits) + code-repo (client, actual code, gitignored from stepwise-repo). Observability: 5 core metrics (Throughput, VTU, Iteration Friction, VTU Sustainability, Validation Latency) + Glob.AI flags (`overIterationFlag`, `rushedReviewFlag`).
20. **18:17 — Carlos: "What is the 95/75 rule? How can we build a Connector from Project Companion to the Stepwise Repo - Particularly to the Context Pack? Why now I'm architecting....From SPC we need to filter and read documents dropped in that repo by the AI POD Architect and DE and then we need to send approved documents to that repo as part as the context pack as a PR so the ABAP Stream can take it am I right."
21. **18:17 → 18:22 — 95/75 + Connector.** Charly read `docs/04-framework/06-human-supervision-qa.md`. Explained 95/75 confidence bands + Tri-state Filter. **Critical correction**: PR target for Context Pack changes = **CLIENT code-repo's `/ai/context-pack/`**, NOT the stepwise-repo. Showed the SPC → AI Pod Architect + DE → PR → Context Pack → ABAP Stream flow. Mapped SPC content to Context Pack files (`coding-standards.md`, `tech-policy.md`, `arch-standards.md`, `domain.md`, `security.md`, `best-practices.md`). Flagged the connector as **Track C's central artifact**.
22. **18:22 — Carlos: "Save this conversation into the same repo we created yesteday not only as a new conversation but we documents to re-take this on monday. be kind and create the corresponding mk files comit and push to the remote repo."**

---

## Decisions locked today (2026-07-31)

| # | Decision | Source |
|---|---|---|
| **L1** | Vision v1 locked (library-first headline) | Carlos 2026-07-31 |
| **L2** | Collins/Porras method + Moore's tests for vision | Charly proposed, Carlos approved |
| **L3** | AI Pods Handbook (`repos/aipods-handbook`) is source of truth for the AI Pods production model | Carlos 2026-07-31 (pointed at it) |
| **L4** | Pod 1 = ABAP Understanding reframed as a STREAM inside a larger SAP Playlist (not a Pod by itself) | Charly proposed, Carlos accepted by selecting headline A |
| **L5** | Streams = portfolio/family concept, NOT a runtime entity in Stepwise | Carlos challenged; Charly confirmed |
| **L6** | Capability = atomic executable unit (the layer between Stream and Playlist) | Charly introduced |
| **L7** | Playlist = orchestration as code (composes Capabilities) | Charly introduced |
| **L8** | Multiple Domain Experts per Stream supported and expected | Charly confirmed |
| **L9** | Context Pack = encoded execution constraints, NOT all knowledge; client-scoped, NOT industry-scoped | Charly corrected Carlos's first framing |
| **L10** | Context Pack lives in CLIENT code-repo's `/ai/context-pack/`, NOT stepwise-repo | Charly corrected initial guess |
| **L11** | 95/75 confidence band rule = the validation model (≥95% auto, 75-94% contextual, <75% mandatory human review) | Charly explained from handbook |
| **L12** | Tri-state Filter (Pass / Fail / Review) = quality classification for every artifact | Charly explained from handbook |
| **L13** | Two-repo pattern: stepwise-repo (Globant, workflow, auto-commits) + code-repo (client, actual code) | Charly explained from handbook |
| **L14** | SPC ↔ Stepwise Connector = Track C's central artifact | Carlos proposed; Charly refined |
| **L15** | PR target for Context Pack changes = client code-repo's `/ai/context-pack/` (correction from initial guess of stepwise-repo) | Charly clarified |
| **L16** | Vibe Coding = anti-pattern detected via `rushedReviewFlag` (ultra-low validation latency = quality risk) | Charly explained from handbook |
| **L17** | eFTE model: 1 expert → N FTEs (leveraged, not replaced); experts move from "doing" to "validating" | Charly corrected Carlos's "WITHOUT experts" framing |
| **L18** | Strategy doc structure = NOW (current state) / NEXT (path to 2030) / SUCCESS FIRST (leading indicators before 2030) | Charly proposed, Carlos approved |
| **L19** | Strategy doc = three tracks: External (productize SAP Pod) + Internal (restructure SAP practice) + Bridge (SPC ↔ Stepwise Connector) | Charly proposed, Carlos approved |

---

## Open questions (carried into Monday)

See `docs/open-questions.md` for the full list (D1-D13). Highlights:

- **D1** — Shape of plan deliverable (strategy doc confirmed; not "long document")
- **D2** — Working style (defaults to async)
- **D3** — Stream 2..N sequence (after ABAP Understanding)
- **D4** — Subscription pricing details (VTU + 20% efficiency guarantee + Anti-Padding + subscription fee)
- **D5** — Domain Expert role definition (certification + cohort structure + reporting line)
- **D6** — AI-first KPIs (candidates: Throughput, VTU, Iteration Friction, VTU Sustainability, Validation Latency)
- **D7** — Globant internal sequencing (political: who blesses the restructure first)
- **D8** — Counterpart / BYOAI gateway / Stepwise status (open from Pitch Brief v3 §8)
- **D9** — PR trigger pattern for Context Pack updates (manual button / auto on SPC approval / queue)
- **D10** — Versioning scheme (SPC doc ↔ Context Pack file ↔ PR commit)
- **D11** — Master SAP Context Pack templates strategy (in `aipods-agents-skills/context-packs/`?)
- **D12** — Calibration feedback loop visibility (Context Pack failures → SPC read-back?)
- **D13** — Connector direction: one-way (push only) or two-way (push + pull diffs back to SPC)?

---

## Key concepts Carlos learned today (per Carlos's own questions)

1. **Vision = headline, not full paragraph.** Scaffolding goes in the doc.
2. **Context Pack = encoded execution constraints**, not all knowledge. Client-scoped, not industry-scoped.
3. **Streams ≠ SAP modules.** Streams are delivery-capability types; SAP modules live in the Context Pack.
4. **Streams are portfolio concepts**, not runtime entities. Stepwise sees Capabilities + Playlists + Context Packs + Skills.
5. **Multiple Domain Experts per Stream.** Specialists by Capability, by sub-area, by SAP module, or apprenticeship (senior + junior).
6. **The model doesn't REMOVE experts; it LEVERAGES them.** eFTE = 1 expert → N FTEs.
7. **Context Pack lives in the CLIENT code-repo**, not in the stepwise-repo.
8. **95/75 rule = validation confidence bands.** ≥95% auto, 75-94% contextual, <75% mandatory human review.
9. **Two-repo pattern**: stepwise-repo (Globant workflow) + code-repo (client code).
10. **PR target for Context Pack changes = client code-repo** (not stepwise-repo). PR is manual today (no auto-PR, no auto-merge).
11. **SPC ↔ Stepwise Connector = the Bridge** (Track C's central artifact). Internal SAP practitioners curate Context Packs from SPC knowledge; Context Packs flow into ABAP Stream via PR.

---

## Source materials referenced today

- **AI Pods Handbook** (`/home/spider/repos/aipods-handbook/`):
  - `docs/index.md` — entry point
  - `docs/02-philosophy-principles/01-why-shift.md`, `02-operating-principles.md`
  - `docs/03-ethics-governance/01-ai-manifesto.md`, `02-human-in-the-loop.md`
  - `docs/04-framework/00-what-is-and-what-isnt.md`, `01-introduction.md`, `02-three-layer-architecture.md`, `05-context-packs.md`, `06-human-supervision-qa.md`
  - `docs/05-delivery/01-engagement-setup.md`, `02-new-delivery-model.md`, `03-engagement-lifecycle.md`, `05-three-phase-workflow.md`, `06-calibration-cycle.md`, `08-transition-onboarding.md`
  - `docs/06-tools-platforms/02-coda-stepwise.md`, `06-git-branching-and-glob-ai-code-sync.md`
  - `docs/08-observability-metrics/01-strategic-metrics.md`
  - `docs/09-sales-commercial/01-commercial-model.md`
- **5 sub-agent syntheses** (`research/01..05`):
  - 01-what-is-ai-pod.md
  - 02-ai-manifesto.md
  - 03-delivery-model-change.md
  - 04-engagement-shape.md
  - 05-calibration-process.md
- **Pitch Brief v3** (predecessor, §1.2 superseded): CrownLibrary doc `184dea67-0ae4-4081-82e2-30375e6f4ade`
- **Project Companion (SPC)**: `~/repos/spc-globant-ref/` (the app Carlos is proposing to connect via Track C)