# KOMOD — Week 5: Feasibility & BPP — Project Charter, Scope Statement & Feasibility (NPV/ROI)

**Project:** KOMOD — AI-powered digital wardrobe and personal styling platform
**Slogan:** "Wear more. Buy less. Style better."
**Repository:** [mahtab-rp/KOMOD](https://github.com/mahtab-rp/KOMOD)
**Week:** 5 — Feasibility & BPP (Business Project Proposal / business case)
**Deliverables:** This document — Project Charter, Project Scope Statement (PSS), and financial & technical feasibility (NPV/ROI)
**SDLC:** Agile Scrum, 1-week sprints (see [week-01](../week-01/README.md))
**Date:** 29 November 2026
**Status:** Uploaded 29 November 2026

---

## 1. Purpose

Week 4 selected KOMOD over two alternatives (weighted score 4.55/5.00) and set the strategy: win by knowing the user's wardrobe better than the user does, build only what differentiates us, and buy everything else. Week 5 tests that strategy with numbers and with a formal authorisation — the question is no longer "is KOMOD the best idea?" but **"can it actually be built, afforded, and finished by one student?"**

This document answers that in four parts:

1. **Project Charter** — the formal authorisation to do the project: purpose, objectives, sponsor, scope, milestones, budget and risks (§2).
2. **Project Scope Statement (PSS)** — exactly what is in scope, what is out, and what "done" means (§3).
3. **BPP / business case** — why the project is worth doing in business terms, for whom, and how success is measured (§4).
4. **Feasibility** — technical feasibility (§5) and financial feasibility with NPV, ROI, payback and sensitivity analysis (§6), ending in a go / no-go verdict (§7).

> **Rule used throughout (from Week 4, §5.4):** if the feasibility numbers do not support the strategy, the strategy is revised — the numbers are not. All money figures in §6 are labelled assumptions, so a reviewer can change one number and re-run the whole calculation.

---

## 2. Project Charter

The Charter is the document that formally authorises the project. Once approved, it gives the project manager the authority to spend the budget in §2.6 and to use the resources in §2.5.

### 2.1 Charter — summary table

| Field | Value |
|---|---|
| **Project name** | KOMOD — AI-powered digital wardrobe and personal styling platform |
| **Project sponsor** | Course instructor (university course — planning phase, Weeks 1–7) |
| **Project manager / Product Owner / Developer** | mahtab-rp (solo project — all three roles, Week 1, §6.3) |
| **Repository** | [mahtab-rp/KOMOD](https://github.com/mahtab-rp/KOMOD) (public, MIT licence) |
| **Start of planning phase** | Week 1 — 29 November 2026 (course milestones, Week 1, §6.4) |
| **End of planning phase** | Week 7 — phase review, testing & wrap-up |
| **Implementation phase** | 4 sprints after Week 7: Impl-1 to Impl-4, 98 points (27 items, after Week 6) by row count (Week 3, §5.2 — see the reconciliation note in §9.1: Week 3's own totals line says 100, its rows add to 101) |
| **Authorisation** | This Charter, approved by the sponsor and the project manager |

### 2.2 Purpose and justification

People own many clothes but do not know what they own, forget items, and buy unnecessarily (Week 1, §2). KOMOD digitises the real wardrobe first, then creates outfits from it, plans the week, and only recommends a purchase when a genuine gap is proven. Week 4 showed this is the best of three candidate projects (4.55 vs. 3.10 and 2.95) and that it serves three goals — Knowledge, Creativity, Decision-making — that no competitor serves together. This Charter authorises the project on that basis.

### 2.3 Objectives (SMART)

| # | Objective | Measurable target | By when |
|---|---|---|---|
| O1 | Digitise a real wardrobe | ≥90% of a 50-garment test wardrobe digitised; category accuracy ≥85%, colour ≥80% (Week 2 RFP thresholds) | Impl-1 |
| O2 | Generate outfits from owned clothes only | 3 different outfits per request; 100% of suggested items exist in the user's closet | Impl-2 |
| O3 | Help the user plan the week | A 7-day calendar with one outfit slot per day, no outfit repeated from the last 3 days without asking | Impl-3 |
| O4 | Help the user buy only what adds value | Every purchase recommendation carries a Wardrobe Value score (0–100) and a named gap; a recommended item adds ≥3 new combinations | Impl-3 |
| O5 | Ship an MVP on free/low-cost tiers | Cash cost ≤$10/month in the MVP (Week 2, §7); demo deployable from `main` | Impl-4 |
| O6 | Finish the planning phase | Weeks 1–7 documented, each in its own README, with a reviewed backlog of 27 items | Week 7 |

### 2.4 High-level scope

**In scope:** the MVP defined in Week 1, §5.3 — registration/profile, photo upload, AI detection of category and colour, user confirmation, closet display and filtering, outfit request, 3 outfits, save a favourite outfit — plus the planning artefacts for Weeks 1–7. The full scope statement is §3.

**Out of scope:** online store, seller comparison, virtual try-on, social network, complex purchase analysis, advanced calendar, wearing statistics (Week 1, §5.3, deferred list).

### 2.5 Stakeholders

| Stakeholder | Role | Interest / expectation |
|---|---|---|
| mahtab-rp | Project manager, Product Owner, Developer, sole user-tester in the MVP | A working MVP, a complete course submission, and a project she can really implement later |
| Course instructor (sponsor) | Approves the Charter and grades Weeks 1–7 | Planning artefacts that follow the course milestones and are traceable to each other |
| End users (pilot: fellow students) | Test the MVP in Impl-1 to Impl-4 | A 3-tap upload flow, accurate detection, and outfits from clothes they already own |
| SaaS/API providers (Vision, LLM, Cloudinary, auth, hosting) | External suppliers (Week 2) | Pay-per-use revenue; KOMOD's side of the bargain is staying inside free tiers while testing |
| Future users | The audience for a later release | Privacy: photos visible only to their owner, deleted on garment deletion (Week 2, risk 6) |

### 2.6 Budget summary

Cash budget for the whole project (planning + implementation + 3 years of running, §6): **$900** in total — $180 in Year 0 (build/test), then $120 / $240 / $360 per year as usage grows beyond free tiers. No revenue is assumed in the MVP (payment is deferred, Week 2, §5.10), so the budget is a cost ceiling, not a profit target. The binding constraint is not money but the solo developer's time (101 story points, §5.5).

### 2.7 Milestones

| Milestone | Date / sprint | Deliverable |
|---|---|---|
| Planning complete | Week 7 | Weeks 1–7 READMEs, reviewed backlog, test plan |
| Vertical slice works | Impl-1 (24 pts) | Upload → detect → confirm → closet, for one real user |
| Closet & Stylist work | Impl-2 (25 pts) | Browse, filter, ask, 3 outfits, save favourite |
| Planner & Shopping work | Impl-3 (29 pts) | Weekly calendar, gap report, Wardrobe Value score |
| Release | Impl-4 (16 pts) | Tests pass, demo deployed, Style Profile learning |

### 2.8 High-level risks

The top risks are carried from Weeks 2–4 and re-scored for feasibility in §5 and §8: vision accuracy unproven until the RFP test (Week 2, risk 1); solo developer — illness or exams stop all work (Week 3, R7); scope creep (Week 3, R1); and SaaS pricing/free-tier changes (Week 2, risk 5). None of them is a reason to stop the project; each has a mitigation in §8.

### 2.9 Approval

| Role | Name | Signature / approval | Date |
|---|---|---|---|
| Sponsor (course instructor) | — | _to be signed on submission_ | — |
| Project manager | mahtab-rp | _approved in chat before upload to `week-05/`_ | 29 Nov 2026 |

---

## 3. Project Scope Statement (PSS)

### 3.1 Project description

KOMOD is a web application (React + Vite frontend, Node.js + Express backend, managed PostgreSQL, Cloudinary image storage, Vision API + LLM API) that turns the wardrobe a user already owns into a searchable digital closet and uses it to create outfits, plan the week, and score purchases. The five sections are My Closet, AI Stylist, Outfit Planner, Smart Shopping and Style Profile (Week 1, §5.1).

### 3.2 Deliverables

| # | Deliverable | Acceptance criteria (summary) |
|---|---|---|
| D1 | Planning artefacts, Weeks 1–7 | Each week has its own README in its own folder; each meets its course milestone and its Definition of Done |
| D2 | My Closet (PB-04–PB-11) | Upload, AI detection, confirmation, grid, filters, edit/delete — see Week 3, §3.3 for the top-10 acceptance criteria |
| D3 | AI Stylist (PB-12–PB-16) | Plain-language request → exactly 3 different outfits, all from the user's closet; swap one item; save favourite |
| D4 | Outfit Planner (PB-17–PB-19) | 7-day calendar; repetition warning; 40-day reminder (PB-19 is a Could item — see §3.5) |
| D5 | Smart Shopping (PB-20–PB-22) | Gap report; Wardrobe Value score 0–100; duplicate warning |
| D6 | Style Profile (PB-23 only) | Learns saved colours/styles over time (PB-24 was removed in Week 6, §7; its explanation lives as FR-11 under D3/PB-13) |
| D7 | Platform (PB-01–PB-03, PB-25–PB-28) | Repo/branching, Kanban board, data model, API tests, deployment, mobile-first UI, privacy |
| D8 | Demo | Deployed from `main`; full journey (upload → outfit → save) works end-to-end for one real user |

### 3.3 In scope (product scope)

The 19 Must items (72 points) are the MVP and are non-negotiable. The 7 Should items (23 points) are in scope unless time runs short. The 1 Could item (3 points: PB-19 only) is in scope only if Impl-4 has capacity. The work packages are the WBS in Week 3, §2.1 (1.1–1.8). These are the row-by-row counts from Week 3, §3.2 — see the reconciliation note in §9.1, because Week 3's own totals line (17 Must / 63 points) does not match its table.

### 3.4 Out of scope (explicit exclusions)

- Online store, seller comparison and any payment/checkout flow (deferred, Week 2, §5.10).
- Virtual try-on, social network / outfit sharing, wearing statistics, advanced calendar features.
- A custom-trained vision model — vision is bought via SaaS/RFP (Week 2, §5.6).
- Native mobile apps — the MVP is a mobile-first web app (PB-27).
- Any feature that does not serve Knowledge, Creativity or Decision-making (Week 4, §1 rule).

### 3.5 Scope notes carried from Week 4

PB-19 (40-day unworn reminder) and PB-24 (suggestion explanations) were flagged in Week 4, §5.3 as candidates for removal for weak strategic alignment. The decision is no longer pending: in Week 6 (§7) PB-19 was kept, narrowed, and PB-24 was removed and merged into PB-13 (its explanation survives as FR-11 under D3/PB-13). No scope in this PSS depends on PB-24.

### 3.6 Constraints

| Constraint | Effect |
|---|---|
| Solo developer | One code item at a time; WIP limits from Week 3, §4.2 (To Do 5, In Progress 3, In Review 2) |
| Student budget | Cash cost ≤$10/month in the MVP; free tiers wherever possible (Week 2, §7) |
| Course deadlines | Planning phase ends Week 7; implementation follows in 4 sprints (Week 3, §5) |
| Privacy | Photos visible only to their owner; retention ≤30 days with vendors; delete on garment deletion (Week 2, RFP) |
| Accuracy floor | Category ≥85%, colour ≥80% on the 100-image test, or the vision provider is changed (Week 2, RFP) |

### 3.7 Assumptions

- The Vision and LLM APIs used in the MVP stay on their current free/low-cost tiers through Impl-4.
- 3–5 real users test the MVP before Impl-2 (Week 4, §3.3, WO strategy) and give honest feedback.
- The solo developer can sustain roughly 23–29 story points per implementation sprint (Week 3, §5.2).
- The course milestones for Weeks 6–7 do not change the scope defined here; Week 6 writes requirements for this scope, it does not extend it.

---

## 4. BPP — Business Case (Business Project Proposal)

BPP here means the business case that justifies the project: the problem, the market logic, the benefits, and the costs, in one place, so the Charter in §2 is not just an authorisation but a defensible decision.

### 4.1 The problem, in money terms

The problem KOMOD solves is waste: clothes bought and rarely worn. For the feasibility calculation in §6, that waste is the benefit — every duplicate or unworn purchase KOMOD prevents is money the user keeps. The product does not need to sell clothes to be valuable; it needs to prevent bad purchases. That is also the strategy from Week 4: competitors sell clothes or inspiration, KOMOD sells knowledge of what already exists.

### 4.2 Who benefits, and how

| Beneficiary | Benefit | How it is measured |
|---|---|---|
| The user | Fewer duplicate/unnecessary purchases; faster outfit decisions | Avoided purchases per user per year (§6.2); time saved is noted but **not** monetised, to keep §6 conservative |
| The project owner (mahtab-rp) | A complete course submission; a real, implementable product; AI-integration and system-design skills | Objectives O1–O6 in §2.3; the 7 weekly deliverables |
| The course / university | A documented planning phase that can be reviewed end-to-end | Traceability: every Week 5 claim links to Weeks 1–4 |

### 4.3 Alternatives — already decided (Week 4)

The online clothing store (3.10) and the social outfit-sharing app (2.95) were rejected in Week 4, §2, and are **not** costed here. Week 5 costs only the selected project, KOMOD, as Week 4, §5.4 required. Doing nothing (no project) costs $0 and delivers $0 — it is the baseline the NPV in §6 is implicitly compared against.

### 4.4 Benefits summary (for §6)

- **Direct, monetised benefit:** avoided duplicate/unnecessary clothing purchases by pilot users (see §6.2 for the assumption and why it is conservative).
- **Indirect benefits (not monetised):** time saved choosing outfits; less wardrobe waste (sustainability story, Week 4, §3.3, O1); a portfolio project for the owner.
- **No revenue in the MVP:** payment/affiliate is deferred (Week 2, §5.10). If a premium tier is added later, §6.5 gives the break-even number of paying users — it is not part of the base case.

---

## 5. Technical Feasibility

Technical feasibility asks: **can it be built with the chosen stack, by one student, to the required quality?** Each criterion is scored against evidence from Weeks 1–4.

| # | Criterion | Evidence | Rating | Mitigation / note |
|---|---|---|---|---|
| T1 | Stack maturity | React 19, Node 22, Express 5, PostgreSQL 17 — all mature, documented, free (Week 1, §7) | **High** — feasible | Use LTS/stable versions; record major-version changes |
| T2 | Vision accuracy | Unproven until the RFP test; thresholds are category ≥85%, colour ≥80% (Week 2, RFP) | **Medium** — the main technical risk | User confirmation (PB-07) as fallback; provider swappable (Week 2, §5.6); test in Impl-1, not later |
| T3 | LLM reliability | LLM only ranks combinations the algorithm produces; it never invents a garment (Week 3, §2.2, item 1.5.3) | **High** — feasible | Validation layer before display; prompts versioned; per-user daily cap |
| T4 | Data model | Relational model fits closet/outfit data; User, Garment, Outfit, PlannerEntry defined (Week 3, §2.2, item 1.6) | **High** — feasible | Freeze the Garment model at the end of Impl-1 (Week 3, R5) |
| T5 | Solo-developer capacity | 98 points over 4 sprints, 16–29 pts/sprint (Week 3, §5.2, row-counted — see §9.1); WIP limits enforce one code item at a time | **Medium** — feasible with discipline | Could item (PB-19 only) is the buffer; scope frozen after Week 6 |
| T6 | Integration complexity | 11 components, but only 3 are built (algorithm, gap/value, product logic); the rest are SaaS with one adapter each (Week 2, §4) | **High** — feasible | One interface/adapter per external service; no vendor's raw response is the source of truth |
| T7 | Privacy & security | Auth is bought, not built; photos owner-only; retention ≤30 days; delete on garment deletion (Week 2, §5.4, §5.5) | **High** — feasible | Follow the auth provider's quickstart exactly; test sign-up/sign-in/reset before the demo |
| T8 | Performance | Vision runs once at upload, not at outfit time; outfit results cached; 10-second timeout with rule-based fallback (Week 2, risk 8) | **High** — feasible | Closet grid ≤3 s for 50 garments (Week 3, §3.3, PB-08) |

**Technical verdict: FEASIBLE.** No criterion is rated infeasible. The only Medium ratings are T2 (vision accuracy — tested in Impl-1) and T5 (solo capacity — managed by the Could-item buffer and the Week 6 scope freeze). If the RFP test fails (accuracy below threshold), the decision is to change the vision provider, not to redesign KOMOD.

---

## 6. Financial Feasibility (NPV / ROI)

### 6.1 Method and assumptions (read this before the numbers)

- **Horizon:** 3 operating years after the build year (Year 0 = build/test, Years 1–3 = running). All figures in US dollars, consistent with Week 2.
- **Discount rate:** 10% per year — a standard rate for a student feasibility study. It is stated, not hidden, so a reviewer can re-run the calculation at another rate.
- **Costs are cash only in the base case.** The owner's time is not a cash cost; §6.5 re-runs the calculation with imputed labour to show the result does not depend on ignoring it.
- **Benefits are user savings, not KOMOD revenue.** The MVP has no revenue stream (Week 2, §5.10), so the benefit is the money pilot users do **not** spend on duplicate/unnecessary clothes because of the gap report and Wardrobe Value score. Time saved is **excluded** from the money benefit, deliberately, to keep the result conservative.
- **Benefit assumption:** each active user avoids 2 unnecessary purchases a year at an average of $20 each = **$40/user/year**. Pilot size is deliberately small: 50 users in Year 1, 120 in Year 2, 180 in Year 3.
- **Cost assumption:** Year 0 $180 (API testing $120 + domain $12 + contingency $48); Year 1 $120 ($10/month, the Week 2 MVP ceiling); Year 2 $240 ($20/month as usage grows past free tiers); Year 3 $360 ($30/month).

### 6.2 Costs and benefits by year

| Year | Users | Cash cost | Benefit (users × $40) | Net cash flow |
|---|---|---|---|---|
| Year 0 (build) | — | $180 | $0 | **−$180** |
| Year 1 | 50 | $120 | $2,000 | **+$1,880** |
| Year 2 | 120 | $240 | $4,800 | **+$4,560** |
| Year 3 | 180 | $360 | $7,200 | **+$6,840** |
| **Total** | — | **$900** | **$14,000** | **+$13,100** |

### 6.3 NPV — Net Present Value (discount rate 10%)

| Year | Net cash flow | Discount factor (10%) | Present value |
|---|---|---|---|
| Year 0 | −$180 | 1.0000 | −$180.00 |
| Year 1 | +$1,880 | 0.9091 | +$1,709.09 |
| Year 2 | +$4,560 | 0.8264 | +$3,768.60 |
| Year 3 | +$6,840 | 0.7513 | +$5,138.99 |
| **NPV** | | | **+$10,436.68** |

**NPV = +$10,436.68 > 0 → the project is financially feasible.** Every dollar of cost returns far more than a dollar of user benefit in present-value terms, because the cash cost is near zero (free tiers) while the benefit scales with users.

### 6.4 ROI and payback

- **ROI (3 years, cash-only):** (Total benefits − Total costs) ÷ Total costs = ($14,000 − $900) ÷ $900 = **1,455.6%**.
- **Payback period:** within **Year 1** — cumulative net cash flow is +$1,700 by the end of Year 1 (−$180 + $1,880), so the build cost is recovered in the first operating year.
- **Break-even users:** the Year 0 + Year 1 cash cost is $300; at $40/user/year, **8 users** cover it (300 ÷ 40 = 7.5, rounded up). The pilot needs only 8 active users to pay for the whole build.

### 6.5 Sensitivity analysis — what if the assumptions are wrong?

| Scenario | NPV (10%) | Verdict |
|---|---|---|
| Base case (above) | **+$10,436.68** | Feasible |
| Benefits halved ($20/user/year) | +$4,839.38 | Still feasible |
| Benefits at 10% of base ($4/user/year) | +$361.55 | Still feasible, barely |
| Benefits at 0% (no user saves anything) | −$757.91 | Not feasible — but this means the product helps nobody, which would also fail O1–O4 |
| Labour imputed: 98 points × ~4 hours ≈ 392 hours × $8/hour = $3,136 added to Year 0 | +$7,300.68 (ROI 246.9%) | Still feasible — the result does not depend on free labour |
| Discount rate 20% instead of 10% | +$8,511.67 | Still feasible |

\* At 20%: −180 + 1,880/1.20 + 4,560/1.44 + 6,840/1.728 = −180 + 1,566.67 + 3,166.67 + 3,958.33 = $8,511.67 — see note below.

**Reading the sensitivity table:** the project fails only in the scenario where it delivers no user benefit at all — which is the same scenario in which it fails its objectives. The financial case is robust because the cost base is tiny, not because the benefit is exaggerated: even at one-tenth of the assumed benefit, the NPV stays positive.

### 6.6 What the money does NOT decide

NPV and ROI say the project is cheap enough to be worth doing. They do not say it will be used: adoption (users photographing their whole wardrobe, Week 4 threat T3) and vision accuracy (T2) are the real risks, and they are technical/behavioural, not financial. A positive NPV is a necessary condition, not a sufficient one — which is why §7 gives a conditional "Go", not an unconditional one.

---

## 7. Feasibility Verdict — Go / No-Go

| Feasibility | Verdict | Reason |
|---|---|---|
| Technical (§5) | **Feasible** | Mature stack; only vision accuracy and solo capacity are Medium, both mitigated |
| Financial (§6) | **Feasible** | NPV +$10,436.68, ROI 1,455.6%, payback in Year 1, break-even at 8 users |
| Operational (solo student) | **Feasible, with conditions** | 98 points / 4 sprints is sustainable only if scope is frozen after Week 6 and Could items are the buffer |
| Schedule (Weeks 1–7 + Impl-1–4) | **Feasible** | Planning ends Week 7; implementation is 4 sprints with Must items done by Impl-3 |

**Overall verdict: GO — with two conditions.**

1. **Run the RFP accuracy test in Impl-1.** If category accuracy is below 85% or colour below 80%, change the vision provider before building the Stylist on top of it.
2. **Freeze scope after Week 6.** No new feature enters the backlog as a Must after Week 6; new ideas go in as Could, or wait for a later release. (Update, 29 November 2026: the freeze is now recorded in Week 6, §7.3 — condition 2 is met; condition 1, the RFP accuracy test, is still open.)

If either condition is broken, the verdict is re-opened in Week 7, not quietly carried forward.

---

## 8. Risks to Feasibility

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| F1 | Vision accuracy below threshold (T2) | Medium | High | RFP test in Impl-1; user confirmation (PB-07); swappable provider |
| F2 | Free tiers change or end (Week 2, risk 5) | Low | Medium | Costs in §6.2 already assume paid tiers from Year 2; database stays exportable (PostgreSQL dump) |
| F3 | Pilot users do not adopt it — nobody photographs a whole wardrobe | Medium | High | 3-tap upload flow; test with 3–5 real users before Impl-2; demo with a real wardrobe, not seed data |
| F4 | Solo developer loses a sprint (exams, illness) | Medium | Medium | Could items are the buffer; Must items finish by Impl-3, leaving Impl-4 as slack |
| F5 | Benefit assumption is optimistic (users save less than $40/year) | Medium | Low | Sensitivity in §6.5: NPV stays positive down to $4/user/year |
| F6 | Scope creep after Week 6 | Medium | High | Scope freeze (condition 2 in §7), now recorded in Week 6, §7.3 — condition 2 met; Week 7 reviews the backlog against this PSS |

---

## 9. What Week 5 Changes — and What It Does Not

### 9.1 Reconciliation note — Week 3's backlog totals do not add up (found while writing this week)

While re-using the Week 3 numbers for the feasibility calculation, the backlog table in Week 3, §3.2 was re-counted row by row, and its totals line does not match its own table:

| Count | Week 3 totals line (§3.2) | Row-by-row count of the same table | Difference |
|---|---|---|---|
| Must items | 17 items / 63 pts | **19 items / 72 pts** | +2 items / +9 pts |
| Should items | 8 items / 28 pts | **7 items / 23 pts** | −1 item / −5 pts |
| Could items | 3 items / 9 pts | **2 items / 6 pts** (PB-19, PB-24) | −1 item / −3 pts |
| **Total** | **28 items / 100 pts** | **28 items / 101 pts** | **+1 pt** |
| Impl-1 / Impl-4 | 23 pts / 23 pts (§5.2) | **24 pts / 19 pts** | +1 / −4 pts |

Week 4 (§3.2, §5.1) repeated the totals line (17 Must / 63 points), so the same correction applies there. **This document uses the row-by-row counts** (the table is the primary data; the totals line is the error) — that is why the MVP here is 19 Must items / 72 points, not 17 / 63. Consequences: the MVP is 9 points bigger than Week 4 claimed, and Impl-4 is 4 points lighter (more slack at the end, not less). The feasibility verdict in §7 is unchanged — the extra 9 points are inside the labour sensitivity in §6.5. The totals lines in Week 3 (§3.2, §5.2) and Week 4 (§5.1) should be corrected at the Week 7 review; they are not silently edited here, because both documents are already uploaded.

- **ISP matrices (Week 4, §4) are revised, not replaced:** the cost column of the value-vs-cost matrix (Week 4, §4.2) now uses the §6 costs — My Closet is still the most expensive epic, Smart Shopping is still the cheapest high-value epic, and nothing moves into the "low value / high cost" corner.
- **The McFarlan grid (Week 4, §4.1) is unchanged:** no system moves quadrants on cost alone, because the cash costs are too small to change a system's strategic position.
- **PB-19 and PB-24 are still not decided here:** their removal decision stays a Week 6 decision (§3.5).
- **Week 6 input:** this PSS is the scope Week 6 writes requirements for. A requirement that contradicts this PSS (e.g. a payment flow, a social feed) is out of scope and must be rejected or recorded as a change request, not silently added.

---

## 10. Definition of Done — Week 5

Week 5 is complete when **all** of the following are true:

- [x] Project Charter is written: purpose, objectives, sponsor, scope, stakeholders, milestones, budget, risks (§2)
- [x] Project Scope Statement is written: deliverables, in/out of scope, constraints, assumptions (§3)
- [x] BPP / business case is written: problem in money terms, beneficiaries, alternatives already decided (§4)
- [x] Technical feasibility is assessed criterion by criterion, with evidence and a verdict (§5)
- [x] Financial feasibility is calculated: costs and benefits by year, NPV at a stated discount rate, ROI, payback, break-even, and sensitivity analysis (§6)
- [x] A go / no-go verdict is recorded, with conditions (§7)
- [x] Risks to feasibility are recorded (§8)
- [x] The link to Weeks 1–4 and the input to Weeks 6–7 are recorded (§9)
- [ ] This document is committed in `week-05/README.md` and the commit is on `main`

---

## 11. Retrospective (Week 5)

*To be filled in at the end of the week.*

- **What worked:**
- **What was hard:**
- **What changes next week:**

---

## 12. Next Step

**Week 6 — Requirements elicitation:** functional and non-functional requirements and User Stories, written for the scope in this PSS (§3). The Week 6 work also decides PB-19 and PB-24 (kept or removed) and expands the acceptance criteria for PB-04–PB-28. Nothing in Week 6 extends the scope defined here without a recorded change request.

*See also: [Week 1](../week-01/README.md) — Environment & SDLC · [Week 2](../week-02/README.md) — Software Sourcing · [Week 2 RFP](../week-02/RFP.md) — KOMOD-RFP-2026-01 · [Week 3](../week-03/README.md) — WBS, Kanban Board & Product Backlog · [Week 4](../week-04/README.md) — Project Selection & Strategy*
