# Pod 1 — ABAP Understanding

**Defined by Carlos on 2026-07-29.** First AI Pod. The one we productize first.

## One-line summary

Give us your custom ABAP code. We give you back a bundle that tells you what it does, where it lives in your system, what could break, and how it works end-to-end. SME-certified before you see it.

## Inputs

- Customer custom ABAP code (Z-programs, includes, function groups, classes, reports — anything in the customer's namespace)
- Any existing documentation the customer happens to have (may be absent or incomplete — the Pod has to handle "no docs" cases)

## Outputs (the bundle)

A single document per engagement, well-written, covering:

1. **Functional description** — what the code is meant to do from the user's perspective
2. **Technical description** — how it's built (architecture, key patterns, dependencies)
3. **Tables read** — every database table the code touches (read + write)
4. **Programs involved** — the list of programs/units that compose the functionality, with one paragraph each on what each one does
5. **Possible bugs identified** — flagged at static-analysis depth (uninitialized vars, dead code, SQL injection patterns, etc.)
6. **Step-by-step process explanation** — end-to-end flow: trigger → input → processing → output → side effects

## Pricing model

**Outcome + subscription hybrid.**

- **Outcome fee:** one-time payment per bundle delivered. Priced per scope (codebase size, language mix, complexity).
- **Subscription:** ongoing. Continuous re-analysis as the codebase changes, retained ABAP Understanding as a living artifact, SME access for follow-up questions.

## Human role

**SME (Subject Matter Expert) = gate.**

- AI does the drafting (static analysis + LLM synthesis via the BYOAI gateway)
- SME reviews the bundle, certifies it, signs off
- SME does NOT co-author — they certify
- Static-analysis depth for "possible bugs" = mostly automated; SME gates, doesn't re-do

## Why this is Pod 1

- **Upstream dependency:** you can't Spec-Discover (Pod 2), can't Realize-migrate, can't decommission legacy, without first knowing what's there
- **Engine already exists:** ABAPTars (static analysis) + BYOAI gateway (LLM drafting). Lowest cost to productize of all Pods.
- **Painful today:** manual code review is the slowest, most expensive, most consultant-dependent step in any brownfield S/4 story
- **Outcome-priced cleanly:** a "bundle" is a discrete, auditable, deliverable unit

## Engine (internal, never named to the customer)

- **ABAPTars** — static analysis of ABAP code (programs, includes, tables, dependencies, static-analysis findings)
- **BYOAI gateway** — LLM drafting of natural-language sections (functional desc, technical desc, process explanation). Model-agnostic via the gateway.
- **SAP Customizing Reader (SCR)** — optional input, if customer wants the ABAP Understanding tied to IMG/customizing context

## Open questions (for tomorrow)

- Output format — Markdown bundle? PDF? Both?
- Bundle language — English default, Spanish/French/Portuguese variants?
- Codebase size limits per bundle — engagement-by-engagement or fixed tiers?
- Confidentiality / IP / customer data isolation — needs a separate note (in Track B governance)
- SME capacity model — 1 SME per bundle? 1 SME per N bundles? Pool?

## Pricing TBD (working numbers to discuss)

- Outcome fee: ??? per codebase size tier (small <10K LOC, medium 10K-100K LOC, large >100K LOC)
- Subscription: ??? per month per codebase
- SME-hours: included in outcome fee, capped per bundle

## Status

- [x] Pod definition (Carlos, 2026-07-29)
- [ ] Pricing model details
- [ ] SME role definition
- [ ] Engine readiness check (ABAPTars + BYOAI gateway)
- [ ] First internal engagement (Track B kickoff)
- [ ] First external engagement (Track A kickoff)
