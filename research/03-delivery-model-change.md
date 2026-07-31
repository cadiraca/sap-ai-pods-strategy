# 03 — The Delivery Model Change

## TL;DR

The Globant AI Pods delivery model shifts from selling **human hours** (T&M) to selling **guaranteed outcome capacity** (subscription). In the OLD model, senior engineers wrote code directly and pace was constrained by human throughput; in the NEW model, AI agents execute while humans act exclusively as **Architects** and **Editors** — defining problems and validating outputs rather than generating boilerplate. The OLD model measured throughput in billed hours and inadvertently incentivized inefficiency; the NEW model measures throughput in **Validated Throughput Units (VTUs)** and incentivizes token efficiency. The commercial model guarantees the client a fixed monthly fee that is structurally **20% lower** than equivalent T&M cost, while Globant absorbs the risk (and upside) of AI efficiency gains. A three-phase workflow (Research → Planning → Implementation) enforces that no code is written without a human-validated understanding and plan, turning delivery into a calibrated, auditable system rather than an effort-tracking exercise.

---

## OLD Model vs NEW Model

| Dimension | OLD (T&M / pre-AI-Pod) | NEW (AI Pod) |
|---|---|---|
| **Billing unit** | Human Hours | VTUs (Validated Throughput Units) |
| **Who executes** | Senior engineers write code from scratch | AI agents execute; humans validate only |
| **Who supervises** | Human code review at output stage | Human validates *understanding* (Research) and *intent* (Plan) before execution proceeds |
| **Capacity scaling** | Linear — add more humans | Exponential — add compute/agents within fixed subscription |
| **Quality model** | Human review of human-written code | Tri-state filter (Fail / Patch / Pass); only Pass artifacts reach the client bill |
| **Throughput metric** | Hours billed | Token Efficiency — value extracted per 1M tokens |
| **Sales motion** | Sell time (rate card × hours) | Sell capacity (subscription fee, guaranteed X VTUs/month) |
| **Pricing** | Rate Card × Hours | Monthly Subscription Fee, structured 20% below equivalent T&M |
| **Risk** | Client bears risk of inefficiency | Globant bears risk of inefficiency via the Anti-Padding Guarantee |
| **Incentive** | Work slower → bill more | Work faster → extract more value within fixed capacity, improving margin |

The **Token Efficiency** metric — how much value can be extracted from 1 million tokens — replaces hours-per-week as the primary measure of delivery health. In the OLD model, the incentive structure was inverted: slower work generated higher bills. In the NEW model, efficiency directly improves margin within the fixed subscription.

---

## Three-Phase Workflow

The **Three-Phase Workflow** is the universal execution pattern for all AI Pod Streams and is not a suggestion — it is the **control system** that keeps AI execution reliable at scale. The governing rule is:

> **No implementation without a validated understanding and a validated plan.**

The mental model is: Research proves understanding; Planning proves correctness; Implementation proves consistency.

- **Phase 1 — Research**
  - *Entry criterion:* Ticket or request description + Context Pack (standards, constraints, domain rules) available; codebase access (read-only) granted.
  - *What happens:* Agent acts as **Researcher**, scans the codebase for relevant patterns, reads and applies Context Pack rules, identifies dependencies, constraints, and risk areas, flags ambiguities or missing information.
  - *Output:* **Research Summary (Markdown)** — documents what needs to change, where it lives, why it matters, what is unclear or risky.
  - *Quality gate:* Human Domain Expert validates **understanding** — catching a misunderstanding here costs minutes; catching it in code costs orders of magnitude more.
  - *Exit criterion:* Research Summary approved by Domain Expert. If the Research Summary is wrong, nothing else proceeds.

- **Phase 2 — Planning**
  - *Entry criterion:* Validated Research Summary + explicit goals and constraints.
  - *What happens:* Agent acts as **Architect**, decomposes work into atomic steps, identifies files to create/modify/delete, defines tests and checkpoints, sequences actions to minimize risk.
  - *Output:* **Stepwise Plan (YAML/JSON)** — deterministic, executable without interpretation.
  - *Quality gate:* Human Domain Expert approves explicitly: yes on right files, correct logic, alignment with architecture and standards.
  - *Exit criterion:* Plan approved. If the plan is flawed, implementation quality is irrelevant.

- **Phase 3 — Implementation**
  - *Entry criterion:* Approved Stepwise Plan — thinking is already done.
  - *What happens:* Agent acts as **Coder**, generates code step by step, runs tests and linters continuously, self-corrects mechanical errors (syntax, imports, formatting).
  - *Output:* **Pull Request / Delivery Artifact** ready for final validation.
  - *Quality gate:* Automated (CI/CD, linters, tests must pass) + human final sanity check. Because Research and Planning were validated, this review should take minutes, not hours.
  - *Exit criterion:* PR/artifact passes automated gates and human sanity check.

**Why this workflow scales:** The pattern separates cognition from execution. Agents do not improvise mid-execution (preventing rabbit holes). Humans validate intent and understanding rather than writing boilerplate (maximizing human leverage). Tokens are spent executing the right plan, not exploring wrong paths (reducing waste). Quality becomes predictable because errors are caught where they are cheapest to fix.

---

## Engagement Lifecycle

Five explicit stages, each with a clear owner, concrete objective, and exit condition. Delivery accountability is intentionally split: **AI Pod Studio** owns methodology, technical integrity, platform stability, and escalation paths; **AI Studio** owns the client relationship, business understanding, and commercial success. Neither succeeds alone — the model only works when both sides stay engaged through the full lifecycle.

- **Stage 1 — PRESALES (Pipeline)**
  - *Objective:* Convert interest into a qualified opportunity — education and fit, not commitments.
  - *Activities:* Educate client technical stakeholders on the capacity model; run demos and sample Playlists; qualify budget and urgency; identify decision-makers; position AI Pods against real client pain.
  - *Exit:* Client understands the subscription capacity model; concrete use case identified; budget and timeline realistic. **Outcome:** A qualified opportunity with a real need for AI-orchestrated capacity.

- **Stage 2 — SOLUTIONING (Proposal)**
  - *Objective:* Design the right delivery system for the problem — where optimism meets physics.
  - *Activities:* Lead technical solutioning; map scope to offering categories (Modernize, Accelerate, Data Foundations, Precision Delivery, Sustain); design Playlist orchestration; produce a VTU demand model using the **8-Step Estimation Process**; produce the **Token P&L**.
  - *Exit:* Technical solution approved by both Studios; commercial proposal aligned with capacity economics; clear path to booking. **Outcome:** A proposal that guarantees efficiency without promising magic.

- **Stage 3 — BOOKING (Contract)**
  - *Objective:* Turn intent into a launch-ready commitment — removing risk before execution, not after.
  - *Activities:* Confirm platform readiness (Glob.AI, agents, observability); validate security and compliance prerequisites; assign the Activator for Ignite; finalize commercial contract; secure Domain Experts from the Practitioner List; confirm environments and access.
  - *Exit:* Contract signed; roles named and accepted; environments and access ready. **Outcome:** A booked engagement that can actually start.

- **Stage 4 — EXECUTION IGNITE (Launch)**
  - *Objective:* Turn a contract into a calibrated delivery engine — Sprint 0 + Sprints 1–5 in Shadow Mode. A calibration phase, not steady-state delivery.
  - *Activities:*
    1. Readiness Gates (role commitment, staffing feasibility, tooling, delivery configuration) — run in parallel, converge before Sprint 0.
    2. Sprint 0 — The Ignite Sprint: smallest end-to-end slice of real scope; produces baseline metrics: token consumption, artifact throughput, validation latency, rework rate.
    3. Shadow Mode (Sprints 1–5): Activator leads execution while training the local AI Pod Architect; responsibility shifts sprint by sprint; by Sprint 5, the local Architect runs the system independently.
    4. Calibration: Agents tuned to the client's Context Pack and standards.
  - *Exit:* Stable throughput across multiple sprints; validation effort predictable; no uncontrolled cost or quality drift; local team operating autonomously. **Outcome:** A delivery system that's proven, not assumed.

- **Stage 5 — STEADY STATE (Execution)**
  - *Objective:* Deliver reliable, scalable capacity — and grow it.
  - *Activities:* APMO monitors token economics, throughput, and quality trends, enforces standards, provides SWAT support for at-risk patterns; AI Studio runs day-to-day delivery, manages client expectations and satisfaction, identifies expansion and evolution opportunities.
  - *Exit (ongoing):* Capacity commitments consistently met; quality gates respected; tokens within expected ranges; client sees business impact. **Outcome:** Renewals, expansions, and a client who trusts the model.

**The Double-Count Incentive:** Revenue is double-counted — credited to **AI Studio** for sales and relationship ownership, and to **AI Pod Studio** for platform and capability excellence. This ensures both sides stay invested from first conversation to renewal, not just at signing.

**The Mental Model:** Presales tests fit → Solutioning designs the system → Booking removes risk → Ignite proves reality → Steady State delivers and scales. Skip a stage, and the system forces you to revisit it — usually at higher cost.

---

## Commercial / Pricing Model

The core innovation is commercial, not just technical: Globant stops selling hours and starts selling **guaranteed capacity**.

- **Unit of sale:** **VTU (Validated Throughput Unit)** — a verifiable unit of work (e.g., a User Story, Test Case, Migration Module) that passed the Tri-state Filter. Only verified value delivered is billed. The structural difference from alternatives: input and resource metrics (tokens, ACUs) create perverse incentives — an inefficient agent that loops 100× is more expensive than a smart agent solving in one pass, but both produce the same value. VTU measures what passed the validation gate; waste never reaches the client's bill.
- **Subscription model:** Fixed monthly fee guarantees delivery of X VTUs/month. The commitment is: "We guarantee to deliver X VTUs per month for a fixed fee Y." The fee Y is structured to be **20% lower** than the cost of delivering the same X units via traditional T&M.
- **Anti-Padding Guarantee:** The vendor absorbs wasted tokens. Artifacts that fail the Tri-state Filter ("Fail") never reach the client's bill. A **Circuit Breaker** triggers review when approaching the subscription cap — not automatic overage. This aligns incentives: Globant is penalized for inefficiency, not the client.
- **Token P&L:** Produced during Solutioning; tracks token consumption vs. VTU output to ensure capacity economics hold.
- **Equal FTE (eFTE):** Translates AI Pod output into a unit procurement teams already understand. Formula: `eFTEs = expert_count × multiplier`. The capability multiplier bridges two views: eFTEs measure delivery output (client/procurement audience, question: "How much will you deliver?"); VTUs measure validation capacity (delivery team audience, question: "Can our experts handle this?"). A multiplier on Product Delivery means 1 real expert produces the equivalent of that many traditional FTEs — because AI handles generation and the human only validates. Procurement benchmarks this against existing FTE contracts.
- **VTU vs. market alternatives:**
  - Token-based: measures compute usage (input); low client alignment — pays for consumption.
  - Agent Compute Units (ACU): measures agent processing time (resource); low client alignment — pays for effort.
  - Run-based: measures task execution count (process); medium alignment — pays for steps.
  - Flow-based: measures cycle latency (flow); medium alignment — optimizes speed.
  - VTU: measures verified value delivered (outcome); high alignment — pays for results.
- **Who owns what:** AI Pod Studio owns platform, methodology, and capability excellence. AI Studio owns client relationship and commercial success. Both are accountable through the double-count model.

---

## Source Files

1. `docs/05-delivery/02-new-delivery-model.md` — Core paradigm shift from Hours to Capacity and from Maker to Supervisor/Editor; token efficiency as the key delivery metric; Scrum modifications for AI Pods (Daily Calibration replaces standup, goal-based planning replaces task estimation, continuous demo replaces sprint review).
2. `docs/05-delivery/05-three-phase-workflow.md` — Full three-phase execution pattern: Research (validates understanding) → Planning (validates correctness) → Implementation (executes approved plan); complete entry/exit criteria and human quality gate model for each phase.
3. `docs/05-delivery/03-engagement-lifecycle.md` — Five engagement stages with owners, objectives, and exit criteria; double-counting revenue model; split accountability between AI Pod Studio and AI Studio across all lifecycle stages.
4. `docs/09-sales-commercial/01-commercial-model.md` — Commercial model: VTU definition, subscription vs T&M comparison table, Equal FTE concept and formula, Anti-Padding Guarantee, Circuit Breaker, VTU vs market alternatives benchmark table, 20% efficiency guarantee structure.
