# 04 — How an Engagement Now Looks

## TL;DR

An AI Pods engagement is a human-led, AI-executed delivery system. The client purchases an intelligent delivery system — not hours — and steers via specifications while Domain Experts validate every AI output against quality gates. Setup runs through four readiness gates in parallel, followed by a diagnostic Sprint 0 and a 5-sprint Shadow Mode calibration period before steady-state value delivery begins. For existing clients, a 5-phase transition process (2–4 months) converts the current model before standard setup kicks in. Context Packs — curated bundles of client-coded knowledge living at `/ai/context-pack/` — are the primary control surface; weak context quietly degrades everything downstream.

---

## Engagement setup (internal view)

- **Playlist & Stream Selection:** Choose from the catalog (Modernize, Accelerate, Data Foundations, Precision Delivery, Sustain). Inspect each stream's required vs. optional inputs. Output: stream-level input checklist.

- **Gate 1 — Role Commitment (Day 0–3):** Name AI Pod Shadow (AI Studio), Activator (AI Pods Studio), Domain Experts per stream, Delivery Expert, Context Pack Owner. All access requests initiated. "Named" means real people with authority to say stop.

- **Gate 2 — Staffing & Dosage Feasibility:** Validate actual time availability of named people. Label each stream Feasible / At risk / Not feasible. Proposal dosage marked "Assumed — Pending Measurement."

- **Gate 3 — Tooling & Environment Readiness:** Validate Glob.AI deployment, dedicated workspace, RBAC, TRiSM controls, observability, token monitoring. Stepwise configured. Agent Runtime installed and authenticated. Domain Expert workstations operational.

- **Gate 4 — Delivery System Configuration:** Initialize AI Pods config repository (forked from template). Define Streams, compose Playlist, configure dosage hypotheses, instantiate AI Pods-as-Code, connect client repo.

- **Context Pack Assembly:** Bundle client-specific knowledge at `/ai/context-pack/`. Minimum: `coding-standards.md`, `tech-policy.md`, `arch-standards.md`. If docs don't exist, use Legacy Insights stream + CIA agent to extract. All auto-generated context is untrusted until human-validated.

- **Backlog Validation:** `complete_backlog.md` must exist and be human-validated before playlist initialization. If missing, activate Product Definition Stream first.

- **Sprint 0 — The Ignite Sprint:** Smallest end-to-end real scope exercise. Mandatory outputs: working pipeline, baseline metrics (token consumption, artifact throughput, validation latency, rework rate), Calibration Backlog. Measure actual vs. assumed dosage; approve executable dosage.

- **Shadow Mode (Sprints 1–5):** AI Pod Shadow leads; Activator coaches. Plan → Execute → Validate → Measure → Calibrate. Exit criteria: Shadow orchestrates independently, Domain Experts validate consistently, dosage stable, no uncontrolled cost/quality drift.

---

## Engagement setup (client view)

- The client has purchased an **intelligent delivery system**, not a team of hours. They are the driver; Globant is the engine.

- **Week 1 (Execution Ignite):** Context Packs are configured — teaching AI agents the client's coding standards, security rules, architectural patterns. Client provides repository access, documentation, and a few hours with technical leads to capture tribal knowledge. Output: configured Playlist ready for shadow testing.

- **Weeks 2–4 (Shadow Mode):** Work begins with heavy human scrutiny. AI agents run in parallel with human validation. High volume of AI questions is normal during this calibration period. Output: calibrated delivery engine producing artifacts matching client standards.

- **Week 5+ (Steady State):** Token consumption stabilizes, artifact throughput increases. Consistent delivery of validated features, documentation, and tests.

- The client does not micromanage tasks. They **steer the outcome** — telling the pod what to build and why, with focus on clear specifications. Domain Experts (the client's own technical leads) manage agents.

- Progress is measured by **Capacity** (token consumption as "RPM of the engine"), **Artifacts Validated** (units of value passing quality checks), and **Validation Rate** (how often AI outputs are accepted without rework).

- Through Stepwise web UI (`http://localhost:3000`), the client sees: active sessions, quality gate inbox (blocking review queue across all sessions), and Context Pack editor.

- At quality gates, the client's Domain Expert approves, iterates (with structured feedback), discards (no charge), or refines (AI-assisted editing). "An artifact approved at planning becomes the contract for implementation."

---

## Transition & onboarding

- Transition converts an **existing engagement** into the AI Pods model. Unlike greenfield, it must account for existing team structures, legacy workflows, and client constraints.

- **Phase 1 — Discovery (As-Is, ~2 weeks):** Understand team structure, nature of work, pain points, metrics (Jira tickets, velocity), tools, additional costs. Inputs: kick-off meeting, AI Activation Questionnaire, account team interviews. Output: `#D01` Assessment Document.

- **Phase 2 — Strategy & Constraints (~1 week):** Define target-state vision and constraints. Actively challenge declared constraints — distinguish real restrictions (contractual, regulatory, structural) from operational inertia. Output: `#D02` Scope Document.

- **Phase 3 — To-Be Model (~1 week):** Map work to a playlist offering. Run `engagement-economics` capability in Stepwise for full estimation: scope baseline, token budget, supervision sizing, proposal generation. Three human review gates during iteration. Output: `#D03` Solution Document (volumetrics, VTUs, expert team).

- **Phase 4 — Transition Plan (~1 week):** Use Transition Agent to generate scenarios from Solution Document + constraints + as-is state. Account team reviews and selects. Outputs: `#D04` Transition Plan, `#D05` Commercial Proposal.

- **Phase 5 — Execution (~2–4 months, overlapping):** Standard engagement setup runs alongside calibration. Determine if existing ways of working map as-is or need new streams. Evaluate current Globers for Domain Expert readiness (ready / needs training / does not fit). Proceed through Context Pack Assembly → Backlog Validation → Playlist Initialization → Sprint 0 → Shadow Mode. Setup (1–2 months) and calibration (1–2 months) run in parallel; waiting for 100% setup before measuring is unnecessary.

---

## Context Packs — role in the engagement

- Context Packs are "the **single most important control surface** in AI Pods." They are the encoded reality agents operate inside — not documentation, not prompts, not a dump of every client document.

- They live at **`/ai/context-pack/`** at the root of the application repository. Context travels with the code; forks inherit rules automatically.

- **Minimum required files:** `coding-standards.md` (patterns, linters, conventions), `tech-policy.md` (platforms, versions, constraints), `arch-standards.md` (architectural principles and decisions). Optional: `domain.md`, `security.md`, `best-practices.md`, `constraints.md`, `config-management-rules.md`.

- **Core components:** Tech stack standards (approved languages, frameworks, versions); coding guidelines (explicit patterns and anti-patterns); Architecture Decision Records (ADRs — why past decisions were made); Domain Dictionary (canonical business definitions); Security & Compliance Rules.

- **How they are used:** Loaded explicitly at execution time via Glob.AI, injected at the start of each Stepwise session, isolated per Pod and Stream. If context is not explicitly loaded, the execution is invalid. Format: Markdown. Agents: Read-only. Domain Experts: Read/Write.

- **When to update:** Primary trigger is **repeated validation failure**. "If a Domain Expert has to say the same thing twice, the system — not the agent — needs to change." Triggers include recurrent style violations, repeated logic misunderstandings, security/compliance misses, WLNK artifacts degrading downstream quality.

- **How updates propagate:** Domain Expert updates the file, commits to Git, diff is auditable, Stepwise immediately picks up the new reality — creating compounding improvement rather than manual correction.

- **Calibration principle:** Before changing prompts, agent logic, or playlists, always ask: "Is the agent missing context, or is the system misdesigned?" In most cases, the answer is context.

- **Weakest Link Principle (WLNK):** Shape Context Packs by the weakest validated artifact. Identify where validation friction is highest; encode clarity there first. Let improvements propagate downstream.

---

## Typical engagement timeline / shape

1. **Weeks 1–3 (parallel readiness gates):** Role assignment (Gate 1), staffing validation (Gate 2), tooling & environment setup (Gate 3), delivery system config (Gate 4). Non-negotiable: all four gates must be green before Sprint 0 starts.

2. **Week 1–3 (concurrently):** Context Pack Assembly — curate 10–50 focused files; human-validate all content; auto-generated context is untrusted until signed off.

3. **Week 1–3 (concurrently):** Backlog Validation — `complete_backlog.md` must exist and be human-validated. If missing, activate Product Definition Stream first.

4. **End of Gates:** Playlist Initialization — all mandatory stream inputs confirmed, folder structure correct, Stepwise configured, corporate platform access ready.

5. **Sprint 0 (1–2 weeks):** Smallest end-to-end real scope piece. Working pipeline produced. Baseline metrics captured. Calibration Backlog created. Measured dosage validated vs. proposal assumptions.

6. **Sprints 1–5 (Shadow Mode, ~5–10 weeks):** AI Pod Shadow leads; Activator coaches. Plan → Execute → Validate → Measure → Calibrate. Build autonomy. Reduce Activator dependency.

7. **Week 5+ (Steady State):** AI Pod Shadow operates independently. Domain Experts validate consistently. Dosage stable. Escalation paths defined. Client sees consistent validated artifact delivery.

8. **For existing engagements:** Add 2–4 months (Phases 1–4 + Phase 5 setup) before Sprint 0. Phases 1–4 run sequentially; Phase 5 setup and calibration overlap intentionally.

---

## Source files

- `docs/05-delivery/01-engagement-setup.md` — Operational guide for standing up and launching an AI Pod: playlist selection, four readiness gates, context pack assembly, backlog validation, project structure, Sprint 0, Shadow Mode, human alignment.
- `docs/05-delivery/08-transition-onboarding.md` — 5-phase transition process (Discovery → Strategy → To-Be Model → Transition Plan → Execution) for converting existing engagements to AI Pods; 2–4 month typical duration with overlapping phases.
- `docs/04-framework/05-context-packs.md` — Context Pack as primary control surface: what it is/isn't, core components, repository location `/ai/context-pack/`, runtime usage via Glob.AI, versioning/evolution, WLNK principle.
- `docs/13-for-clients/01-getting-started.md` — Client-facing 30-day view: Week 1 (Context Pack setup), Weeks 2–4 (Shadow Mode calibration), Week 5+ (Steady State); role as steering committee; capacity/throughput/validation-rate metrics.
- `docs/13-for-clients/02-stepwise-end-user-guide.md` — Stepwise web UI guide for business users: quality gate actions (Approve / Iterate / Discard / Refine), Quality Gates Inbox, Context Pack updates, approval checklist, troubleshooting.
