# 05 — Setup, Workflow, Calibration

## TL;DR

An AI Pod capability begins as a bounded, version-controlled delivery system defined in YAML with explicit inputs, outputs, steps, and human quality gates. Each step maps to a `SKILL.md` file that encodes Globant's domain expertise as hardened, headless execution patterns — Write-Flush-Forget, Carry-Forward Index, BUILD/REPAIR modes, and Source Fidelity Gates. The Context Pack (tech-stack, coding-standards, domain, security) travels with the client repo and constrains all agent behavior. After each engagement, validation failures tagged with `@calibration:<category>` are aggregated by the AI Pod Architect, encoded into the Context Pack, and tested in Shadow Mode before commit. Good local fixes that are domain-general are contributed upstream to the Blueprints Library. Frequent Intentional Compaction (FIC) keeps agent context in the Optimal zone (40–60%) through proactive artifact distillation, preventing the degradation that reactive resets cause.

---

## AI Pod as Code — structure

- All operational definitions live in the `aipods-agents-skills` repository — "the source code of delivery, not documentation."
- Top-level directories: `capabilities/` (how a Stream runs), `playlists/` (how capabilities combine), `skills/` (how tools are applied), `tools/` (bash/MCP execution primitives), `context-packs/` (reference templates only — never client-specific).
- Active Context Packs live at `/ai/context-pack/` at the root of the client repository, not in the central repo.
- A capability is defined by `capability_<name>.yaml` using a declarative schema with `apiVersion`, `kind: "Capability"`, `metadata`, and `spec` (context_pack, parameters, steps).
- Steps are either `execution_mode: automated` (Agent Runtime executes a skill headlessly) or `execution_mode: manual` (pipeline blocks for human decision).
- A skill is structured as `skills/<name>/SKILL.md` (orchestrator: metadata, parameters, phase loop) + `skills/<name>/references/phase-a.md`, etc. (detailed phase instructions loaded on demand).
- SKILL.md implements hardened patterns: Write-Flush-Forget, Carry-Forward Index, BUILD/REPAIR modes, Source Fidelity Gates.
- The Context Pack standard structure: `tech-stack.md`, `coding-standards.md`, `domain.md`, `security.md`.
- Version discipline: Capabilities evolve by new version — never mutated in place.

---

## Creating a capability

1. **Phase A — Design**: Identify the capability as a bounded delivery system with a single responsibility. Validate it delivers value standalone and is safely reusable. Define all outputs (explicit, structured, versionable), inputs (typed, stable), and the Context Pack that constrains execution. Rule: "A capability must be valuable in isolation before it is composable."
2. **Phase B — Process & Workflow**: Decompose into an ordered sequence of atomic steps. Each step maps to exactly one Skill. Identify mandatory human quality gates (non-delegable decision points) using the standard `human-quality-gate` skill. Rule: "AI proposes. Humans decide. Systems enforce."
3. **Phase C — Tool & Agent Design**: Inventory existing tools first; reuse before creating. Classify each operation as agentic (model-driven) or deterministic (scripts/APIs). Rule: "New tools are introduced only when reuse is insufficient."
4. **Phase D — Implementation (AI Pods as Code)**: Write the Capability YAML (metadata, parameters, context_pack, ordered steps, skill mapping). Write each `SKILL.md` with explicit description, execution mode, required tools, parameters, and phase execution steps. Implement tools as bash scripts or MCP integrations. Perform full parameter cross-check — every Skill parameter must exist in the Capability.
5. **Phase E — Validation**: Run Stepwise validation to confirm YAML integrity, step wiring, and parameter propagation. Conduct structural consistency review and overengineering check (is each step required? can scope be reduced?).
6. **Phase F — Execution & Testing**: Deploy from a feature branch. Configure agent runtime with working examples and correct parameter syntax. Execute end-to-end, validate human gate enforcement and output correctness. Set timeouts accounting for model latency (typical: 240s, 600s).
7. **Phase G — Capacity Definition**: After stability is confirmed, analyze artifacts to define capacity metrics and throughput expectations. Rule: "Capacity is defined after stability, never before."
8. **Readiness gates**: Intrinsic value delivered → explicit inputs/outputs → Context Pack defined → Skills aligned → tools reused or justified → human gates enforced → YAML validates → Stepwise passes → execution tested → capacity defined.

---

## Calibration cycle — the loop

- **Trigger**: "If a Domain Expert has to give the same feedback twice, it's no longer feedback. It's a calibration issue." Any repeatable validation failure initiates the loop.
- **Issue Identification**: Separate noise from signal. Four failure categories: Hallucination (fix: update Tech Stack Context), Style Violation (fix: update Coding Standards), Logic Error (fix: update Domain Dictionary), Compliance/Security Risk (fix: update Security Context).
- **Tagging with `@calibration`**: Rejections use `@calibration:<category> - <short description>` in PR comments, Jira tickets, or Slack. Domain Experts tag at rejection time; AI Pod Architect reviews weekly. "If calibration work never makes it into a backlog, it never happens."
- **Update the Context Pack first**: Calibration fixes always start local. Modify `tech-stack.md`, `coding-standards.md`, `domain.md`, or `security.md`. Rule: "Be explicit — if humans can interpret it three ways, agents will interpret it ten."
- **Shadow Mode Testing**: Re-run the same task that failed, using the updated Context Pack, in isolation — not full production. Pass criteria: correct output without human guidance, validation gate passes, no new regressions. Rule: "If it doesn't pass in Shadow Mode, it doesn't ship."
- **Commit with reference**: Commit the Context Pack change to `/.ai/context-pack/`, reference calibration tags in the commit message.
- **Escalate when Context isn't enough**: When the agent misunderstands intent despite clear rules, the issue spans multiple clients, or the fix requires prompt/skill/tool changes — log to Calibration Backlog and escalate to AI Pod Studio.
- **Contribute upstream**: Domain-general fixes (e.g., Java security patterns appearing across engagements) submit a PR to the Blueprints Library with problem pattern, Context Pack change, and evidence of improved outcomes.
- **Mental model**: "Validation finds reality → Calibration encodes reality → Context Packs enforce reality → Blueprints scale reality."

---

## Frequent Intentional Compaction (FIC)

- **What it is**: A proactive context management methodology — compact information into structured artifacts at regular intervals rather than allowing context windows to fill to exhaustion.
- **Core principle**: "Proactive compaction over reactive recovery." The difference is between an agent that degrades gracefully and one that crashes unpredictably.
- **The 40-60% Rule**: Target Optimal zone (40–60% context utilization). Warning zone is 60–80% — trigger compaction here. Critical (80–100%) means degraded performance and failure risk.
- **Why 40–60%**: Sufficient working memory + compaction headroom + recovery buffer for unexpected large outputs + quality preservation.
- **Compaction trigger**: Compact at Warning (60%), not Critical (80%+). "If you wait until Critical, quality has already degraded."
- **High-cost operations and strategies**: File Discovery (distill to file list + relevance → `research.md`), Code Reading (extract key patterns/interfaces → `research.md`), Flow Tracing (summarize call chains → `research.md`), Build/Test Output (extract failures/key messages → `progress.md`).
- **Mental model**: "Context is a resource. Manage it like one." "Compaction is a feature, not overhead. It is part of the work, not an interruption to it."

---

## Skill Engineering playbook (key points)

- **Zero Invention**: "If information does not exist in the upstream artifact, it must not be invented." Use `[PENDING INPUT]`, `[Gap-Detected]`, or `[Assumption]` as explicit abstention tokens. Research motivation: LLMs are trained to be "good test-takers" — standard evaluations penalize abstention and reward guessing, creating post-training bias toward fabrication. Explicit abstention tokens bypass this at instruction level.
- **Atomic Execution**: Skills operate in small execution units. Correct pattern: `FOR EACH epic: generate stories → write file → flush memory`. Incorrect: `Generate all user stories` as one large-scope instruction.
- **Write-Flush-Forget**: Generate → Write file immediately → Update index → Flush memory → Continue. Anti-pattern: generate multiple sections then write everything at end. Rationale: prevents context overflow, reduces timeout risk, ensures recoverability.
- **Carry-Forward Index**: A lightweight index (IDs, titles, references, status flags only — never full content) maintained after each memory flush. It is "the sole contract between phases" — enables downstream execution without reloading upstream content, resume after interruption, and surgical repair targeting by ID.
- **BUILD vs REPAIR modes**: BUILD creates a new artifact folder for first-time generation. REPAIR updates existing artifacts in place, rewrites files surgically, preserves unchanged sections, never creates a new session folder. Rule: "Global regeneration is not a repair — it is a rebuild."
- **Source Fidelity Gate**: Before writing any artifact, validate ID format matches upstream exactly (`FR-001` not `FR-1`), scope matches parent domain, no technology names absent from ADRs, stated counts match actual items. Halts on any violation — does not write the artifact.
- **Cross-Skill ID consistency**: Single ID namespace across the pipeline. IDs are inherited from source artifacts, never invented by downstream skills. Format: `FR-XXX`, `EPIC-XXX`, `US-XX-NN`, `BC-XX`, `ADR-NNN`, `TC_EPICXX_NN`.
- **Progressive reference loading**: Reference files (`phase-a.md`, etc.) are read only at execution time, not at session start. This controls context consumption and prevents memory pressure.
- **Design checklist areas**: Architecture (SKILL.md present, reference split by phase, progressive loading), Execution (Write-Flush-Forget, Carry-Forward index, chunking), Integrity (Source loading enforced, Fidelity gate, summary verification), Recovery (REPAIR mode, progress tracker, index persistence).

---

## Source files

1. `/home/spider/repos/aipods-handbook/docs/05-delivery/06-calibration-cycle.md` — Defines the calibration loop: issue tagging with `@calibration`, Context Pack updates, Shadow Mode testing, upstream contribution to Blueprints Library, and the four-category failure taxonomy.
2. `/home/spider/repos/aipods-handbook/docs/04-framework/07-ai-pod-as-code-structure.md` — Defines the repo structure (capabilities, playlists, skills, tools, context-packs), the Capability YAML schema, SKILL.md standard format, and the Context Pack location/ownership at `/ai/context-pack/` in the client repo.
3. `/home/spider/repos/aipods-handbook/docs/04-framework/08-creating-a-capability.md` — Seven-phase end-to-end procedure for designing, implementing, validating, and operationalizing a Capability Stream, from conceptual design through capacity definition and the final readiness checklist.
4. `/home/spider/repos/aipods-handbook/docs/04-framework/09-frequent-intentional-compaction.md` — FIC methodology: the 40-60% optimal zone rule, four context utilization levels, compaction triggers at Warning (60%) not Critical (80%+), and per-operation compaction strategies targeting `research.md` and `progress.md`.
5. `/home/spider/repos/aipods-handbook/docs/04-framework/10-skill-engineering-playbook.md` — Hardened skill engineering patterns: Zero Invention abstention tokens, Atomic Execution, Write-Flush-Forget, Carry-Forward Index, BUILD/REPAIR modes, Source Fidelity Gate validation checks, and cross-skill ID namespace consistency.
