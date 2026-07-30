# SAP AI Pods Strategy — Practice Restructure Plan

**Owner:** Carlos Diego Ramírez (cadiraca)
**Status:** Planning · resume from `docs/conversation-2026-07-29.md` tomorrow
**GitHub:** https://github.com/cadiraca/sap-ai-pods-strategy
**CrownLibrary source:** doc `184dea67-0ae4-4081-82e2-30375e6f4ade` (Pitch Brief v3, §1.2 is what triggered this)

## What's in this repo

| File | Purpose |
|---|---|
| `README.md` | This file — orientation |
| `.devstate.md` | Cheap-resume file. Read THIS first on next session (~200 tokens) |
| `docs/conversation-2026-07-29.md` | Full conversation log from the night this started. The source of truth until the plan is drafted. |
| `docs/plan-to-draft.md` | Skeleton of the plan to draft tomorrow. Three tracks (A/B/C), placeholders for each section. |
| `docs/pod-1-abap-understanding.md` | Pod 1 spec as Carlos defined it on 2026-07-29. |

## The shape (one-paragraph summary)

The plan has **two parallel tracks, coupled by a bridge**:

- **Track A — Productize the Pods (external, customer-facing).** Pod 1 = ABAP Understanding. Outcome + subscription pricing. Pods 2..N to be sequenced.
- **Track B — AI-first practice restructure (internal).** Every Globant SAP project runs AI-first. New roles (Pod Operator, SME Reviewer), new KPIs, new incentives, new training cadence.
- **Track C — The bridge.** Internal Pod runs become proof points for external pitches. Internal practitioners become first SME reviewers. Internal data becomes the case-study bank.

Vision (kept from Pitch Brief v3 §1.2, Carlos said it's fine): *"Globant SAP delivers every SAP project through a library of reusable AI Pods — pre-trained capabilities our consultants run on every engagement, in any SAP environment, delivering outcomes the customer engages without owning the underlying tools."*

## Open questions for tomorrow (see `.devstate.md` for the cheap resume list)

1. Shape of the plan — strategy doc, Globant SVP deck, or working paper?
2. Working style — async (I propose, you react), whiteboard (we talk, I capture), or interview mode (I ask, you answer, I draft)?
3. Pod 2..N sequence (likely Spec Discovery next, paired with Pod 1 — but not decided)
4. Subscription pricing model details (per-bundle fee + ongoing subscription = what exactly?)
5. SME Reviewer role definition (which band? dedicated or rotation? reporting line?)
6. AI-first KPIs — which 3-4 metrics actually move the needle for the practice?
7. Globant internal politics / sequencing — who needs to bless the restructure before it's announced?
8. Counterpart, BYOAI gateway, Stepwise — current live status (existing open questions from Pitch Brief §8)

## Conventions

- This is **personal repo** (`cadiraca`), not work. SSH key `~/.ssh/id_ed25519`, host `github.com`.
- Spec-Driven Development applies. SPECIFY → PLAN → TASKS → IMPLEMENT → VERIFY.
- Secrets stay in CrownVault. Never paste API keys here.
- When we resume tomorrow, read `.devstate.md` first (~200 tokens), not the whole repo.
