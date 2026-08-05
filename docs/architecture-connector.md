# Architecture — SPC ↔ Stepwise Connector (Track C central artifact)

**Status:** DRAFT — 2026-07-31
**Owner:** Carlos Diego Ramírez (cadiraca)
**Track:** C — The Bridge (internal SAP runs → external proof)
**Origin:** Friday conversation, 18:17 COT

---

## TL;DR

A connector app that pulls curated SAP knowledge from **Project Companion (SPC)**, routes it through human approval by **AI Pod Architect + Domain Experts**, and ships it as a **PR to the CLIENT code-repo's `/ai/context-pack/` directory** so the **ABAP Stream** (or any Stream) can load it as the Context Pack at execution time.

This connector IS Track C. Without it, internal SAP practitioners can't feed the library. Without the library, external productization is vapor.

---

## The flow

```
┌─────────────────────────────────────────────────────────┐
│  SPC (SAP Project Companion)                            │
│  ~/repos/spc-globant-ref/                                │
│  - Coding guidelines        - Architecture docs         │
│  - Tech policy              - Business glossary         │
│  - Security policies        - SAP playbooks             │
└────────────────────┬────────────────────────────────────┘
                     │
                     │  Connector READS by category
                     ▼
┌─────────────────────────────────────────────────────────┐
│  AI Pod Architect + Domain Expert                       │
│  - Filter: which SPC docs apply to THIS client         │
│  - Curate: format into Context Pack files              │
│  - Approve: human gate at 95/75 thresholds              │
│  - Submit: open PR to client code-repo                 │
└────────────────────┬────────────────────────────────────┘
                     │
                     │  PR opens against client code-repo
                     │  (NOT the stepwise-repo)
                     ▼
┌─────────────────────────────────────────────────────────┐
│  Client code-repo                                       │
│  /ai/context-pack/                                      │
│  ├── coding-standards.md   ← from SPC                  │
│  ├── tech-policy.md        ← from SPC                  │
│  ├── arch-standards.md     ← from SPC + ADRs           │
│  ├── domain.md             ← from SPC business glossary│
│  ├── security.md           ← from SPC security         │
│  └── best-practices.md     ← from SPC playbooks        │
└────────────────────┬────────────────────────────────────┘
                     │
                     │  Glob.AI loads at execution time
                     ▼
┌─────────────────────────────────────────────────────────┐
│  ABAP Stream (Stepwise playlist run)                    │
│  - Loads Context Pack                                   │
│  - Research → Planning → Implementation                │
│  - Gates enforce ≥95% auto / 75-94% review / <75% human│
└─────────────────────────────────────────────────────────┘
```

---

## 🔴 CRITICAL: PR target = CLIENT code-repo, NOT stepwise-repo

From the AI Pods Handbook (verbatim):
> *"Active Context Packs live at `/ai/context-pack/` at the root of the client repository, not in the central repo."*
> *"Context travels with the code; forks inherit rules automatically."*

| Repo | Owner | Holds Context Pack? |
|---|---|---|
| **stepwise-repo** | Globant (engagement team) | NO — holds **reference templates only** |
| **code-repo** | The SAP customer | **YES** — `/ai/context-pack/` is where Context Pack files live |

The stepwise-repo's `context-pack/` directory is for templates. The live, client-specific Context Pack lives in the client code-repo. PRs for Context Pack changes target the **client code-repo**, not the stepwise-repo.

---

## Two-repo pattern (from `docs/06-tools-platforms/06-git-branching-and-glob-ai-code-sync.md`)

```text
<stepwise-repo>/          ← Globant-side (created per engagement, forked from template)
├── stepwise.config.yaml
├── workflow/             ← capabilities, session state, artifacts
├── context-pack/         ← REFERENCE TEMPLATES ONLY
├── .gitignore            ← excludes "source/"
└── source/               ← gitignored from stepwise-repo
    └── <code-repo>/      ← CLIENT'S actual SAP source code
        └── ai/context-pack/    ← LIVE Context Pack lives here
```

**What Stepwise auto-does** (when `features.git_functionalities.enabled: true`):
- Every playlist run → its own branch (`feat/<session-name>`)
- Every completed step → auto-commit + push to stepwise-repo branch
- Every approved gate → auto-commit + push
- Token vending for Git push (Gitea / Glob.ai-issued GitHub tokens / env var / local creds — in priority order)

**What stays manual today:**
- ❌ No automatic PR. Opening a PR back to client's main branch is on you.
- ❌ No automatic merge-back. Session branches accumulate.
- ❌ No automatic branch cleanup.

---

## SPC content → Context Pack file mapping

| Context Pack file | SPC source | Curation work |
|---|---|---|
| `coding-standards.md` | SPC coding guidelines + linter configs | Extract SAP-specific patterns; remove project-specific noise |
| `tech-policy.md` | SPC platform/tech policy docs | Pin to client SAP version + clean core rules |
| `arch-standards.md` | SPC architecture docs + ADRs | Mine ADRs from past decisions; format per handbook |
| `domain.md` | SPC business glossary / domain dictionary | Map SAP module terms (MM/SD/FI) to canonical business definitions |
| `security.md` | SPC security policies | Extract SAP-specific security baselines |
| `best-practices.md` | SPC playbooks | Curate generalizable patterns (not customer-specific) |

Minimum required per handbook: `coding-standards.md`, `tech-policy.md`, `arch-standards.md`. Optional: `domain.md`, `security.md`, `best-practices.md`, `constraints.md`, `config-management-rules.md`.

---

## 95/75 rule applied to Context Pack curation

The same validation model applies to Context Pack PRs:

| Confidence band | Action on Context Pack PR |
|---|---|
| **≥95%** | Auto-approve (e.g., minor version bumps, formatting fixes, no semantic change) |
| **75-94%** | DE review by exception (e.g., adds a new coding standard section) |
| **<75%** | Mandatory human review by AI Pod Architect + relevant DE (e.g., new security baseline, new SAP module rules) |

The **Tri-state Filter** classifies the PR:
- **Pass** — files meet Context Pack schema, ready to merge
- **Fail** — schema violation, file rejected (e.g., wrong frontmatter, missing required section)
- **Review** — needs iteration (e.g., incomplete `domain.md`, partial coverage)

The **Automation Complacency Bias** warning applies: a PR from SPC that "looks right" can pass superficial review while missing subtle SAP module nuances. Domain Experts are the gate.

---

## Why this is Track C

| Track | What it produces | Connector role |
|---|---|---|
| **Track A** — External SAP Pod productization | The ABAP Stream + Playlist, priced in VTU | The connector ENABLES this (the library is populated through it) |
| **Track B** — Internal practice restructure | Trained AI Pod Architects + Domain Experts in SAP practice | The connector USES this (humans are the gate) |
| **Track C** — Bridge (= THIS connector) | SPC → Context Pack pipeline. Internal practitioners curate Context Packs from SPC knowledge. Internal Context Packs → external Playlists. Internal runs → external case studies. | **The connector IS Track C** |

Without the connector, Tracks A and B have no physical mechanism to interact. The library doesn't grow. The practice doesn't improve. The pitch has no proof.

---

## Architectural questions to resolve before building

| # | Question | Default to investigate |
|---|---|---|
| **Q1** | Connector direction: **one-way** (push only) or **two-way** (also pull Context Pack diffs back into SPC for visibility)? | Two-way is more useful — DEs can see Context Pack as the customer sees it. But adds complexity. |
| **Q2** | PR trigger: **manual button by DE**? **Auto on SPC approval**? **Approval queue** with DE sign-off? | Manual button + audit log. Avoid auto-PR (the handbook is explicit about human gates). |
| **Q3** | Versioning: how do **SPC doc versions**, **Context Pack file versions**, and **PR commits** relate? | Git tags + commit ref. Each Context Pack file gets `version:` in frontmatter, traced to source SPC doc ID. |
| **Q4** | Master templates: who owns the **SAP-default Context Pack templates** in `aipods-agents-skills/context-packs/`? | AI Pod Studio owns; SAP practice proposes. Templates fork per client. |
| **Q5** | Calibration feedback loop: when a DE rejects AI output with `@calibration:hallucination`, does that flow back to SPC as a **"needs better context" signal**? | Yes — this closes the loop. The handbook says Context Packs get updated from validation failures; the connector should make this visible. |
| **Q6** | Multi-tenancy: how are **multiple clients** isolated? Each gets its own code-repo + Context Pack. The connector must handle N concurrent clients without cross-contamination. | Per-client PR target. SPC content is filtered by client applicability before curating. |
| **Q7** | Audit trail: every Context Pack change must be **traceable to a human approver + source SPC doc + PR commit**. | Standard — required by the AI Manifesto (accountability is always human). |

---

## What gets built (Track C scope)

**Minimum viable:**
- Read SPC docs by category (Connector READ API)
- Filter + curate UI for AI Pod Architect + DE
- Generate Context Pack files in correct format
- Open PR to client code-repo's `/ai/context-pack/`
- Audit log: who approved what, when, from which SPC doc

**Nice-to-have (later):**
- Auto-suggest Context Pack updates based on `@calibration:` tags
- Two-way sync (Context Pack diffs back to SPC for visibility)
- Calibration dashboard: where in the Context Pack are we failing most?
- Multi-tenant orchestration (N concurrent clients)
- Webhook from SPC on doc approval → trigger DE review queue

---

## Success criteria (Track C KPIs)

- **Adoption:** X Globant SAP engagements using the Connector to populate Context Packs by [date]
- **Coverage:** Y% of Context Pack files per engagement sourced from SPC vs ad-hoc
- **Velocity:** Z PRs/week to client code-repos
- **Quality:** W% of Context Pack PRs pass Tri-state Filter on first review (no iteration)
- **Calibration impact:** Reduction in `@calibration:<category>` tags after Context Pack update (closes the loop)

---

## Source materials

- **Conversation log:** `docs/conversation-2026-07-31.md` (sections 18-21, 18:17-18:22)
- **AI Pods Handbook:**
  - `docs/04-framework/05-context-packs.md`
  - `docs/04-framework/06-human-supervision-qa.md` (95/75 + Tri-state Filter)
  - `docs/06-tools-platforms/06-git-branching-and-glob-ai-code-sync.md` (two-repo pattern)
  - `docs/05-delivery/06-calibration-cycle.md` (`@calibration` tags, Context Pack updates)
- **Direction:** `docs/direction.md` (the headline + scaffolding)
- **Decision log:** see `docs/conversation-2026-07-31.md` → Decisions locked L14, L15