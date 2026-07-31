# 01 — What an AI Pod Is (and Isn't)

## TL;DR

An AI Pod is a supervised, agent-orchestrated production system that delivers validated outcomes to clients as committed, token-measured capacity—replacing time-and-materials billing with a capacity subscription model. AI agents execute the substantive work (research, planning, implementation) while human Domain Experts validate, decide, and calibrate at mandatory quality gates embedded in the execution flow. All delivery logic—Streams, Playlists, rules, and context constraints—is encoded as versioned code, not scattered across prompts, wikis, or tribal knowledge. Running on Glob.AI infrastructure under AI Pods Studio standards, an AI Pod is a system you operate inside, not a team you staff. Anything less—Glob.AI alone, copilots, custom agents outside Studio governance, or humans helping AI execute—**is not an AI Pod**.

---

## What an AI Pod IS

- **A production system, not a team structure.** It changes delivery from time-and-materials (billing hours) to capacity and outcomes (delivering validated results). That shift is structural, not cosmetic. *(index.md)*
- **AI executing at scale, with humans supervising where judgment matters most.** This is not "AI assisting humans"—it's a fundamentally different delivery model. *(index.md)*
- **An orchestrated ecosystem** where AI agents execute the work (research, planning, implementation) and human experts validate, guide, and decide—but do not execute alongside the AI. *(index.md)*
- **Guaranteed capacity** (not estimated effort), **elastic scale** (without linear headcount growth), **systematic calibration** (not heroics), and **quality protected** by concentrating human attention at the highest-leverage points. *(index.md)*
- **Measured in tokens**—the metabolic unit of work representing cognitive effort, reasoning complexity, artifact volume, and cost of execution at scale. Tokens are a system health signal, not a billing artifact. *(00-what-is-and-what-isnt.md)*
- **Encoded and versioned via AI Pods-as-Code.** Streams, Playlists, and rules are defined as code; changes go through configuration updates, not tribal knowledge or ad-hoc prompts. *(00-what-is-and-what-isnt.md)*
- **Structurally enforced Human-in-the-Loop.** Validation gates are mandatory; Domain Experts have explicit veto authority; Stepwise blocks progress without approval. Human supervision is system-enforced, not optional. *(00-what-is-and-what-isnt.md)*
- **Glob.AI-governed.** Runs inference through Glob.AI, inheriting Studio-defined security and TRiSM controls, producing auditable execution trails with named human accountability. *(00-what-is-and-what-isnt.md)*
- **Practitioner-defined.** Requires trained, certified AI Pod Architects and Domain Experts operating in defined roles—not improvised orchestration, validation, or configuration. *(00-what-is-and-what-isnt.md)*
- **Built from three cleanly separated layers** (AI Pods, Playlists, Streams) that each solve a different delivery problem and deliberately avoid solving the others. *(02-three-layer-architecture.md)*
- **Composable via Streams and Playlists.** Streams are atomic, standalone capabilities; Playlists are orchestration configurations that connect them into end-to-end delivery programs. Any Stream is viable standalone—a client can subscribe to one only. *(02-three-layer-architecture.md)*
- **Elastic by design.** Capacity scales by adjusting Stream dosage, not by adding or removing people mid-flight. *(02-three-layer-architecture.md)*

---

## What an AI Pod IS NOT

- **Not a team using Glob.AI directly.** Glob.AI is infrastructure; AI Pods is a governed delivery system on top of it. *(00-what-is-and-what-isnt.md)*
- **Not a team using Copilots or Assistants.** AI-assisted humans ≠ agent-executed delivery. *(00-what-is-and-what-isnt.md)*
- **Not custom agents built outside Studio standards**, even if they "work"—if they bypass Studio configs, ignore orchestration patterns, or skip validation discipline. *(00-what-is-and-what-isnt.md)*
- **Not a team claiming AI Pods without trained roles.** Tools do not make a Pod; practitioners do. *(00-what-is-and-what-isnt.md)*
- **Not hours-based delivery.** Estimating in hours, tracking success via velocity or utilization as primary metrics, or lacking per-Stream execution metrics—these are signals you are not running an AI Pod. *(00-what-is-and-what-isnt.md)*
- **Not a toolset.** AI Pods is a production system, not a collection of tools. *(01-introduction.md)*
- **Not traditional staff augmentation.** You don't staff individuals—you deploy a system that produces validated artifacts. The unit of value is validated outcomes, not hours worked. *(01-introduction.md, 02-three-layer-architecture.md)*
- **Not an engagement where humans "help the AI do the work."** Humans do not execute alongside the AI; they validate and decide. *(00-what-is-and-what-isnt.md)*
- **Not ad-hoc prompts, chat threads, or manual coordination driving execution.** If execution is not orchestrated via Streams and Playlists, it is not an AI Pod—even if agents are involved. *(00-what-is-and-what-isnt.md)*
- **Not context living in people's heads, Slack threads, or disconnected Wiki pages.** Context must live in Context Packs, versioned alongside the code. *(00-what-is-and-what-isnt.md)*
- **Not operating blind on AI.** Using AI without token visibility is "operating blind." *(00-what-is-and-what-isnt.md)*

---

## Canonical Definition

The most precise and comprehensive definition in the docs:

> **"An AI Pod is a supervised, agent-orchestrated production system that delivers outcomes through governed capacity, measured with tokens, enforced human validation, approved agents and tools, and delivery logic encoded and evolved under AI Pods Studio standards."**
> — `00-what-is-and-what-isnt.md`

A parallel formulation from `01-introduction.md` foregrounds the operational triad:

> **"AI Pods is an ecosystem where: AI agents execute the work; Domain Experts validate quality and correctness; Capacity is delivered industrially, measured in tokens rather than hours."**

These two definitions are fully consistent. The first is the structural definition (what components must be present); the second is the operational definition (what the system does day-to-day). The docs do not present competing definitions—only varying emphasis across files.

---

## Three-Layer Architecture

The docs describe a **three-layer architecture** (`02-three-layer-architecture.md`) that separates concerns cleanly so the system scales without collapsing under complexity.

Note: `01-introduction.md` describes a "four-layer" model that adds Execution as a distinct layer atop Streams. Both framings are present; the three-layer naming is the more established convention in the framework docs.

### Layer 1: AI Pods — The Framework / Subscription Layer

This is the outer container and commercial contract.

- Defines how capacity is sold and subscribed, not how individual tasks are performed.
- Sets operating rules, governance standards, and accountability distribution across Studios and roles.
- Clients buy **committed delivery capacity**—not people, not roles, not hours.
- This layer is **not customized per engagement**. Practitioners operate *inside* it, not outside it.
- Key properties: "Production systems, not teams"; token-measured capacity; elastic by design (scale via Stream dosage, not headcount).

### Layer 2: Playlists — The Orchestration Layer

The configuration that connects Streams into a working delivery system.

- Defined as code (AI Pods-as-Code), making it reusable, tunable, and reviewable.
- A Playlist defines four things:
  1. **Composition** — which Streams are active, and which are not.
  2. **Artifact Flow** — how outputs from one Stream become inputs for the next.
  3. **Dosage** — the relative capacity assigned to each Stream based on risk, complexity, and priorities.
  4. **Quality Gates** — the validation criteria that must be met before artifacts move downstream.
- "If Streams are capabilities, Playlists are the delivery program." *(01-introduction.md)*
- Examples: Application Modernization Playlist, Greenfield MVP Playlist.
- Misalignment at this layer is the most common cause of delivery feeling "stuck."

### Layer 3: Streams — The Capability Units

The atomic units where work actually happens.

- Each Stream is a self-contained, enterprise-grade capability designed to do one domain-specific job extremely well.
- Mental model: a Stream behaves like a **virtual department**, packaged with its own tools, experts, and operating rhythm.
- Every Stream has the same internal structure:
  1. **The Process** — a standardized Research → Planning → Implementation flow. Most quality issues are prevented or created here.
  2. **The Agents** — domain-specific AI agents configured to execute the work defined by the Process.
  3. **The Domain Expert** — the human owner of quality; validates outputs, resolves edge cases, and decides when artifacts advance.
  4. **The Context Pack** — client-specific constraints (standards, compliance rules, architectural guardrails) that keep agents grounded in the client's reality.
- **Standalone viability principle**: any Stream must be valuable on its own. Clients can subscribe to one Stream only (e.g., only a Legacy Insights Stream to document a mainframe system).
- Examples: Product Definition, Architecture, Code Development, Testing, Legacy Insights.

### Layer Interaction Summary

| Layer | What it is | Who owns it | Client experience |
|---|---|---|---|
| **AI Pod** | Commercial + operating contract | Client Partner | "My subscription" |
| **Playlist** | Orchestration logic (as code) | AI Pod Architect | "My delivery strategy" |
| **Stream** | Execution capability | Domain Expert | "My weekly outputs" |

---

## Key Terms / Glossary

- **AI Pod:** Supervised, agent-orchestrated production system delivering governed capacity as validated outcomes, measured in tokens. Non-negotiable components: approved agents/tools, encoded delivery logic, structural HITL, Glob.AI enforcement, trained practitioners. *(00-what-is-and-what-isnt.md)*
- **Stream:** Atomic, self-contained delivery capability with its own Process, Agents, Domain Expert, and Context Pack. Behaves like a virtual department. Standalone-viable. *(02-three-layer-architecture.md)*
- **Playlist:** Orchestration configuration (as code) defining which Streams are active, how artifacts flow between them, dosage per Stream, and mandatory quality gates. *(02-three-layer-architecture.md)*
- **Context Pack:** Client-specific constraints—standards, compliance rules, architectural guardrails—bundled with a Stream, versioned alongside the code. *(02-three-layer-architecture.md)*
- **Domain Expert:** Human quality owner for a Stream; validates outputs, resolves edge cases, decides artifact advancement; holds explicit veto authority. *(00-what-is-and-what-isnt.md / 02-three-layer-architecture.md)*
- **AI Pod Architect:** Certified practitioner responsible for orchestrating, configuring, and evolving the Pod within AI Pods Studio standards. *(00-what-is-and-what-isnt.md)*
- **Quality Gate:** Mandatory validation checkpoint enforced structurally via Stepwise; blocks progress without human approval. *(00-what-is-and-what-isnt.md)*
- **Human-in-the-Loop (HITL):** Structural, system-enforced requirement for Domain Expert validation at gates. Non-negotiable; not optional supervision. *(00-what-is-and-what-isnt.md, 01-introduction.md)*
- **Token:** Metabolic unit of work—cognitive effort, reasoning complexity, artifact volume, and execution cost. System health signal and capacity metric, not a billing unit. *(00-what-is-and-what-isnt.md)*
- **Glob.AI:** Secure execution boundary and inference infrastructure for AI Pods; provides security, TRiSM controls, and auditable execution trails. *(00-what-is-and-what-isnt.md)*
- **AI Pods Studio:** The body that defines standards, agents, tools, and configurations governing all official AI Pods. *(00-what-is-and-what-isnt.md)*
- **AI Pods-as-Code:** The principle that Streams, Playlists, and rules are encoded, versioned, and reviewable as code—not tribal knowledge, ad-hoc prompts, or chat threads. *(00-what-is-and-what-isnt.md)*
- **Stepwise:** The execution environment where Capabilities are triggered and run; enforces quality gates and blocks progress without approval. *(00-what-is-and-what-isnt.md)*
- **Capability:** A discrete unit of executable work within a Stream's Process (Research, Planning, or Implementation). Tracked via token consumption. *(referenced across handbook)*

---

## Source Files

1. **`/home/spider/repos/aipods-handbook/docs/index.md`** — Entry point and orientation: AI Pods as production system vs. team structure; execution vs. supervision model; capacity subscription value props; who the handbook is for; quick-start by role.
2. **`/home/spider/repos/aipods-handbook/docs/04-framework/00-what-is-and-what-isnt.md`** — Canonical definition; nine conditions for an official AI Pod; what is / is not an AI Pod fast diagnostic; Glob.AI, Studio, and token measurement governance.
3. **`/home/spider/repos/aipods-handbook/docs/04-framework/01-introduction.md`** — Framework framing; core ecosystem definition; four-layer architecture note; fundamental triad (artifacts, tokens, supervision); Law of Equilibrium; delivery model comparison table.
4. **`/home/spider/repos/aipods-handbook/docs/04-framework/02-three-layer-architecture.md`** — Three-layer architecture (AI Pods / Playlists / Streams); anatomy of each layer and who owns it; standalone viability principle; layer interaction table; playlist composition.
