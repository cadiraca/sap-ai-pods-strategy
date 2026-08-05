# SAP AI Pods Strategy — Practice Restructure Plan

**Owner:** Carlos Diego Ramírez (cadiraca)
**Status:** Plan · direction locked · strategy doc drafted (awaiting Carlos review)
**GitHub:** https://github.com/cadiraca/sap-ai-pods-strategy
**CrownLibrary source (predecessor):** Pitch Brief v3 doc `184dea67-0ae4-4081-82e2-30375e6f4ade`

---

## What's in this repo

| File | Purpose |
|---|---|
| `README.md` | This file — orientation |
| `.devstate.md` | **Cheap-resume file. Read THIS first on next session (~200 tokens)** |
| `docs/direction.md` | **LOCKED v1.** Direction (one line) + Operating Principles (policy-derived) + 2030 Target. SAP practitioners implement policy, not author vision. |
| `docs/conversation-2026-07-29.md` | Wed-night conversation log. Source of truth for original framing. |
| `docs/conversation-2026-07-31.md` | Fri conversation log. Source of truth for Friday work (Vision method, AI Pods Handbook intake, layer model, Context Packs, repos, 95/75 rule, Connector). |
| `docs/architecture-connector.md` | **Track C central artifact.** SPC ↔ Stepwise Connector design with two-repo pattern + 95/75 rule applied + open architectural questions. |
| `docs/strategy.md` | **DRAFT v1 — 2026-08-04.** The plan to 2030. NOW / NEXT / SUCCESS FIRST. DRAFT calls flagged on D3, D4, D5, D6, D7 awaiting Carlos review. |
| `docs/open-questions.md` | D1-D13 standing list of pending decisions. Pick ONE per session. |
| `docs/plan-to-draft.md` | Original Wed-night plan skeleton. **Superseded by `strategy-skeleton.md`.** Kept for reference. |
| `docs/pod-1-abap-understanding.md` | Wed-night Pod 1 spec. **Superseded** (ABAP Understanding is now Stream 1, not Pod 1). Kept for reference. |
| `research/01-what-is-ai-pod.md` | Sub-agent synthesis: What an AI Pod is (and isn't). |
| `research/02-ai-manifesto.md` | Sub-agent synthesis: AI Manifesto + operating philosophy. |
| `research/03-delivery-model-change.md` | Sub-agent synthesis: OLD vs NEW delivery model. |
| `research/04-engagement-shape.md` | Sub-agent synthesis: How an engagement now looks. |
| `research/05-calibration-process.md` | Sub-agent synthesis: Setup, workflow, calibration. |

---

## The shape (one-paragraph summary)

**Direction (locked):** Globant SAP delivers every project through the AI Pods production system — a living library of Streams, gated by Domain Experts, calibrated by every run.

**Three tracks:**
- **Track A — External SAP Pod productization.** Package the AI Pods production system for SAP customers. Stream 1 = ABAP Understanding.
- **Track B — Internal SAP practice restructure.** Adopt the AI Pods model across the SAP practice. New roles (AI Pod Architect, Domain Expert), new KPIs (VTU, token efficiency, validation rate), new training cadence.
- **Track C — Bridge = SPC ↔ Stepwise Connector.** Internal SAP practitioners curate Context Packs from SPC knowledge. Context Packs flow into Streams via PR. Internal Context Packs → external Playlists. Internal runs → external case studies.

**Target:** 2030 — every Globant SAP delivery in every engagement, in any SAP environment, runs through the reusable AI Pod library.

---

## Conventions

- Personal repo (`cadiraca`), not work. SSH key `~/.ssh/id_ed25519`, host `github.com`.
- Spec-Driven Development applies. SPECIFY → PLAN → TASKS → IMPLEMENT → VERIFY.
- Secrets stay in CrownVault. Never paste API keys here.
- When resuming, read `.devstate.md` first (~200 tokens), not the whole repo.
- Direction is locked in `docs/direction.md`. Do not edit without Carlos.

---

## How to resume Monday

```bash
cd ~/repos/sap-ai-pods-strategy
git pull --rebase
# Read .devstate.md
# Read docs/direction.md (LOCKED)
# Read docs/open-questions.md — pick ONE to resolve
# Read docs/strategy-skeleton.md — outline to fill in
# Read docs/architecture-connector.md — Track C design
# Read docs/conversation-2026-07-31.md — only if you need full context
```