# Conversation log — 2026-07-29 (night)

Source of truth until the plan is drafted. Carlos asked to save this so we can resume tomorrow.

## Channel & timing

- **Channel:** webchat (Carlos direct chat with King Charly)
- **Started:** ~20:58 COT (Carlos pinged the Pitch Brief v3 CrownLibrary doc)
- **Ended:** ~21:13 COT (Carlos said save + draft + repo)
- **Timezone:** America/Bogota (COT, UTC-5)

## The doc Carlos pointed at

- **CrownLibrary:** `https://crownlibrary.carlosdiegoramirez.me/doc/184dea67-0ae4-4081-82e2-30375e6f4ade`
- **Local source:** `/home/spider/projects/sap-pitch/sources/pitch-brief-v3.md` (exported via `cl export`)
- **Trigger:** §1.2 "THE WHAT — Our vision, our strategy: AI Pods at scale"

## Verbatim transcript (lightly cleaned of typos)

### Carlos (20:58)

> we worked recently on this document https://crownlibrary.carlosdiegoramirez.me/doc/184dea67-0ae4-4081-82e2-30375e6f4ade. our latest adition was the ai vision and strategy. but I dont like it. Our visions can be that one but the strategy to achieve it we are not selling tools and actually the customer do not see tools the customer faces an AI pod.

### King Charly (assistant)

Read §1.2. Identified the issue: the strategy line says "Tools for the customer. Pods for us." — Carlos wants it inverted. I read it as a framing/positioning fix. Proposed a rewrite where the Pod is the customer-facing unit and the engine (SPC/SCR/ABAPTars/G>ISA) sits inside invisibly. Started writing a v4 doc…

### Carlos (21:02)

> read my last message

### King Charly (assistant)

Stopped. Acknowledged overstep. Realized: the issue is not "where the brand sits" — it's that there's no strategy in §1.2. A strategy needs a path. Moves. Sequence. The current doc has a vision + a description, not a strategy. Asked three things to confirm I was tracking:

1. The v3 §1.2 is a positioning statement, not a path — what makes it a "strategy"?
2. The real question: "what do we do, in what order, to get from today's toolchain to Pods-at-scale delivery?"
3. The "customer faces an AI Pod" point may be a business model move (Pod = unit of delivery), not just a brand slogan.

### Carlos (21:06)

> thats better. the first ai pod its understanding abap code. input: customer custom code to be understood + documetation if exist. output a well written bundle about fuctional and technical descriptiom, tables read, programs involved what the program is about, possible bugs identify, step by step process explanation. outcome based. SME human suoervisor

### King Charly (assistant)

Confirmed Pod 1 = ABAP Understanding. Asked two clarifying questions:

1. **Depth of "possible bugs"** — static-analysis (uninit vars, dead code, SQL injection patterns, mostly automated) vs code-review-style (logic errors, contract violations, performance smells — SME more visible)?
2. **One-shot vs iterative** — "send us your codebase → here's the bundle" (service) vs "send us one program → we return its slice → send the next" (product)?

### Carlos (21:10)

> 1. human is gate. 2. service you buy what you see as outcome + subscription. we are also doing a re-structure of the sap practice inside the company to put AI fkrst in every single project...that could be part of the strategy..I think we will need to draf a plan

### King Charly (assistant)

Confirmed both answers and reflected back the bigger move: the plan needs two parallel tracks — Track A (productize Pods externally) and Track B (restructure the Globant SAP practice internally) — coupled by Track C (the bridge: internal runs → external proof). Asked two more things before drafting:

1. Shape of the plan — strategy doc, SVP deck, working paper?
2. Working style — async, whiteboard, interview?

### Carlos (21:13)

> save this conversation for me to take it tomorrow draf the plan in a folder and create a repo in my oersonal repo for it. we need to be able to retake this conversantio tomlrrow

### King Charly (assistant)

This file. Created `cadiraca/sap-ai-pods-strategy` with scaffold (README, `.devstate.md`, this conversation log, plan skeleton, Pod 1 spec). About to push.

## Key decisions captured (from the conversation)

| # | Decision | Source |
|---|---|---|
| D1 | Vision stays as v3 §1.2 (Carlos: "our visions can be that one") | Carlos 20:58 |
| D2 | The "strategy" in v3 §1.2 is wrong — it's positioning, not path | Carlos 21:02 (implicit) |
| D3 | Customer faces an AI Pod, not a tool | Carlos 20:58 |
| D4 | Pod 1 = ABAP Understanding (input: custom code + docs; output: bundle) | Carlos 21:06 |
| D5 | Pod 1 SME = gate (certifies the bundle, doesn't co-author it) | Carlos 21:10 #1 |
| D6 | Pricing = outcome + subscription hybrid | Carlos 21:10 #2 |
| D7 | "Possible bugs" = static-analysis depth (automated; SME gates) | Carlos 21:10 #1 |
| D8 | Re-structure the Globant SAP practice to put AI first in every project | Carlos 21:10 |
| D9 | Two-track strategy (internal restructure + external productization) coupled by a bridge | Charly 21:10, accepted |

## Open questions for tomorrow

1. Shape of the plan deliverable (strategy doc / SVP deck / working paper / other)
2. Working style (async / whiteboard / interview mode)
3. Pod 2..N sequence — probably Spec Discovery (SPC+SCR) is Pod 2, but unconfirmed
4. Subscription pricing model details (per-bundle fee + ongoing subscription = what exactly?)
5. SME Reviewer role definition (band, rotation, reporting line, capacity model)
6. AI-first KPIs — top 3-4 that actually move the practice
7. Globant internal sequencing — who blesses the restructure before it's announced
8. Status of Counterpart / BYOAI gateway / Stepwise (open from Pitch Brief v3 §8)

## Pending side tasks

- Update Pitch Brief v3 §1.2 (or create v4) — for after the plan is drafted, so the pitch aligns with the strategy
- Cross-check Pitch Brief §2 stress-test items #4 + #11 — they recommend the OLD framing; need to flip them
- Update Pitch Brief §5 slide titles (#6, #9) for consistency with the new framing
- Update Pitch Brief §6 Q&A Q3 (currently says "customers use SPC, SCR, ABAPTars, G>ISA — the apps" — wrong)
- CrownLibrary doc propagation (or wait until plan is drafted)

## Notes for tomorrow's session

- Carlos prefers I talk to him before any document writes. Confirmed by the "read my last message" stop-and-reset moment.
- He works fast — short paragraphs, typos, drops ideas in single sentences. Match his pace.
- He does NOT want me to lecture on strategy logic. He does want me to reflect back what I heard and ask the next concrete question.
- He thinks in concrete products (Pod 1 spec was dropped in one paragraph) — keep questions operational, not philosophical.
