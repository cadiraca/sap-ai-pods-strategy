# Plan to draft — skeleton

> **Status:** placeholder. Filled in tomorrow after Carlos confirms shape + working style.
> **Three tracks:** A (external Pods), B (internal practice), C (bridge between them).

## 0. Title (TBD)

Working title: *"SAP AI Pods — Productization & AI-first Practice Restructure"*

## 1. Context & trigger (why this plan exists)

- Pitch Brief v3 §1.2 had a vision + positioning statement. Carlos flagged it: not a strategy, no path.
- 2026-07-29 conversation defined Pod 1 (ABAP Understanding), pricing model (outcome + subscription), and the bigger move (restructure the Globant SAP practice to be AI-first).
- Two parallel tracks, coupled by a bridge, are the answer.

## 2. Vision (kept from Pitch Brief v3 §1.2)

> Globant SAP delivers every SAP project through a library of reusable AI Pods — pre-trained capabilities our consultants run on every engagement, in any SAP environment, delivering outcomes the customer engages without owning the underlying tools.

## 3. Track A — Productize the Pods (external)

### 3.1 Pod 1: ABAP Understanding

(See `pod-1-abap-understanding.md` for full spec.)

- **Input:** customer custom code + any docs they have
- **Output bundle:** functional desc, technical desc, tables read, programs + purpose, possible bugs, step-by-step process flow
- **Pricing:** outcome + subscription hybrid
- **Human:** SME = gate (static-analysis depth; SME certifies)
- **Engine:** ABAPTars + BYOAI gateway (both exist)
- **Status:** productize first

### 3.2 Pod 2..N — sequence TBD

- Likely candidate for Pod 2: **Spec Discovery** (engine = SPC + SCR)
- Likely candidate for Pod 3: **ABAP Build** (engine = ABAPTars + SPC specs)
- Likely candidate for Pod 4: **Integration Design** (engine = G>ISA)
- Possible Pod 5: **Delivery Orchestration** (engine = Stepwise, wraps the others)
- **Open:** confirm sequence with Carlos

### 3.3 Pricing model (outcome + subscription hybrid)

- **Outcome fee:** per-bundle delivered, fixed price per scope (codebase size, languages, complexity)
- **Subscription:** ongoing — continuous re-analysis as code changes, SME access, retained artifact
- **Open:** exact pricing tiers, contract structure, renewal cadence

### 3.4 Go-to-market motion

- **Internal pitches first:** Globant SAP practice sells Pods into existing engagements
- **External pitches:** existing customer base, then partner-led expansion
- **No tool licensing:** customer never buys a tool, buys a Pod

## 4. Track B — AI-first practice restructure (internal)

### 4.1 The shift: every project runs AI-first

- Every project kicks off with a Pod run (Pod 1 = ABAP Understanding is the natural first step)
- Pods are the default; manual work is the exception
- Manual work requires justification + escalation

### 4.2 New roles

- **Pod Operator** — runs the Pod, manages the inputs/outputs, monitors quality
- **SME Reviewer** — certifies Pod output before client delivery (gate role)
- **Open:** band level, reporting line, capacity model, dedicated vs rotation

### 4.3 New KPIs (top 3-4 TBD with Carlos)

- Pod-runs-per-engagement
- % of project delivered via Pod (vs manual)
- SME-gate pass rate (catches the SME as bottleneck risk)
- Outcome-based revenue share (vs billable-hour revenue)

### 4.4 New incentives

- Reward efficiency gains (outcome delivered / hours spent) over billable hours
- SME gate quality rewards (zero-defect deliveries)
- Pod-productization rewards (engineers who turn tools into Pods)

### 4.5 Training

- Scale the 9-engineer-Wednesday cadence so every project team is Pod-fluent
- New-hire onboarding: every new consultant runs a Pod before touching a client
- SME certification path

### 4.6 Governance

- Pod outputs go through SME gate before client delivery
- Audit trail per Pod run (input, output, SME signature, customer signoff)
- Quarterly Pod-effectiveness review

## 5. Track C — The bridge

### 5.1 How Track A and Track B reinforce each other

- Internal Pod runs → proof points for external pitches
- Internal data → case studies (hours saved, defect rate, customer satisfaction)
- Internal practitioners → first SME reviewers + Pod operators
- The restructure makes the Pods **sellable**, not just buildable

### 5.2 Sequence

1. **First:** Track B kicks off — practice starts running AI-first on existing projects
2. **Second:** Track B generates Track A material — internal runs become the proof
3. **Third:** Track A starts selling externally — Pods-with-evidence

### 5.3 The compounding moat

- Each Pod that runs sharpens the Pod (training data, edge cases, prompt refinement)
- Each engagement adds to the institutional knowledge base
- New practitioners onboard faster (they learn from past Pod runs, not from senior consultants re-explaining)

## 6. Sequencing & milestones (12-month view TBD)

- **Month 0-2:** Internal launch — first Pod runs on existing Globant SAP projects
- **Month 2-4:** First 10 internal engagements + case-study material
- **Month 4-6:** First external customer wins with Pod 1
- **Month 6-9:** Pod 2 productized (likely Spec Discovery)
- **Month 9-12:** Practice fully AI-first on brownfield; Pod 3-4 productized

## 7. Risks & open questions

- **Risk:** SME gate becomes bottleneck as engagement volume scales
- **Risk:** Customer pricing model (outcome + sub) creates accounting/commercial complexity
- **Risk:** Globant internal politics — restructure needs executive buy-in
- **Risk:** Pod 1 quality in early engagements defines customer trust
- **Open:** see `.devstate.md` decision list

## 8. Appendix

- Pitch Brief v3 (CrownLibrary doc `184dea67-0ae4-4081-82e2-30375e6f4ade`)
- 6-month MOAT doc (CrownLibrary — referenced from Pitch Brief §2)
- Stepwise validation doc (CrownLibrary — referenced from Pitch Brief §1.3)
- All existing CrownLibrary SAP source docs
