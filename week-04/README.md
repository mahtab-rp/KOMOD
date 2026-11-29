# KOMOD — Week 4: Project Selection & Strategy — Strategic Alignment & ISP Matrices

**Project:** KOMOD — AI-powered digital wardrobe and personal styling platform
**Slogan:** "Wear more. Buy less. Style better."
**Repository:** [mahtab-rp/KOMOD](https://github.com/mahtab-rp/KOMOD)
**Week:** 4 — Project Selection & Strategy
**Deliverables:** This document — project selection rationale, strategic alignment analysis, and initial ISP (Information Systems Planning) matrices
**SDLC:** Agile Scrum, 1-week sprints (see [week-01](../week-01/README.md))
**Date:** 29 November 2026
**Status:** Complete

---

## 1. Purpose

Weeks 1–3 built the project: the environment and SDLC (Week 1), the sourcing decisions and the vision-API RFP (Week 2), and the WBS, Kanban board and 28-item Product Backlog (Week 3). Week 4 steps back and asks the question a course, an investor, or a manager would ask first: **why this project, and not another one?**

This document answers that in four parts:

1. **Selection** — a weighted scoring model comparing KOMOD with two realistic alternative project ideas (§2).
2. **Alignment** — how KOMOD's goals support a strategy, and where it is strong and weak (§3).
3. **ISP matrices** — the first Information Systems Planning views of KOMOD's systems: where each system sits strategically, what it is worth versus what it costs, and how well it supports the business (§4).
4. **Decision** — what Week 4 decides for Weeks 5–7, and which backlog items do not align (§5).

> **Rule used throughout:** a feature, epic, or backlog item that does not serve one of KOMOD's three goals (Knowledge, Creativity, Decision-making — Week 1, §4) is a candidate for removal, not for a sprint.

---

## 2. Project Selection — Weighted Scoring Model

### 2.1 The candidates

Three project ideas were considered at the start of the course. All three are in the same domain (clothing/fashion) so the comparison is fair; they differ in what problem they solve.

| # | Candidate | One-line idea |
|---|---|---|
| A | **KOMOD** (selected) | AI-powered digital wardrobe and personal styling from the clothes the user already owns. |
| B | Online clothing store | A generic e-commerce shop selling clothes, with catalogue, cart and checkout. |
| C | Social outfit-sharing app | Users post daily outfits, follow each other, like and comment — a social network for fashion. |

### 2.2 Criteria and weights

Six criteria, chosen before scoring so the weights cannot be tuned to favour a favourite. Weights sum to 100%.

| Criterion | Weight | What it measures |
|---|---|---|
| Strategic fit | 25% | How well the idea serves KOMOD's three goals and the course's planning theme. |
| User value | 25% | How big and how real the user's problem is, and how much the solution helps. |
| Technical feasibility | 20% | Can a solo student build a working MVP in one course phase with available tools? |
| Cost (low = good) | 10% | Money needed to build and run the MVP (free tiers, SaaS, APIs). |
| Risk | 10% | Likelihood of failure: accuracy, adoption, scope creep, dependency on others. |
| Learning value | 10% | What the project teaches: AI integration, system design, planning methods. |

Scores are 1–5 (1 = poor, 5 = excellent). Cost and Risk are scored as "5 = cheapest / least risky" so that a higher total always means a better project.

### 2.3 Scoring

| Criterion (weight) | A — KOMOD | B — Clothing store | C — Social outfit app |
|---|---|---|---|
| Strategic fit (25%) | 5 | 2 | 3 |
| User value (25%) | 5 | 3 | 3 |
| Technical feasibility (20%) | 4 | 5 | 3 |
| Cost (10%) | 4 | 3 | 4 |
| Risk (10%) | 3 | 4 | 2 |
| Learning value (10%) | 5 | 2 | 3 |
| **Weighted total (max 5.00)** | **4.55** | **3.10** | **2.95** |

Worked example (KOMOD): 5×0.25 + 5×0.25 + 4×0.20 + 4×0.10 + 3×0.10 + 5×0.10 = 1.25 + 1.25 + 0.80 + 0.40 + 0.30 + 0.50 = **4.55**. Store: 0.50 + 0.75 + 1.00 + 0.30 + 0.40 + 0.20 = **3.10**. Social app: 0.75 + 0.75 + 0.60 + 0.40 + 0.20 + 0.30 = **2.95**.

### 2.4 Why KOMOD wins — and why the others lose

**KOMOD (4.55) — selected.** It is the only candidate that scores 5 on both strategic fit and user value: it directly serves all three goals (Knowledge, Creativity, Decision-making) and solves a real, everyday problem — people own clothes they never wear because they cannot see or combine them. It is also the strongest learning project: it combines computer vision, an LLM, a recommendation algorithm and a full web stack, which is exactly what this course phase is for. Its one weak score is Risk (3): vision accuracy is uncertain — but Week 2 already mitigates this with user confirmation (PB-07), a swappable provider, and the RFP's 85%/80% accuracy thresholds.

**Clothing store (3.10) — rejected.** Technically the easiest (5) and low-risk (4), but it solves nothing new: it is a solved problem (Shopify, WooCommerce), it scores 2 on strategic fit because it teaches nothing about AI or planning, and it adds a problem KOMOD deliberately avoids — inventory, payments and shipping — which are out of scope for a student MVP.

**Social outfit app (2.95) — rejected.** It has the highest risk (2): a social network is worthless without users, so the MVP cannot be tested with one person; it also needs moderation, which is out of scope. It scores only 3 on user value because it encourages buying and showing off new outfits — the opposite of "Wear more. Buy less."

**Sensitivity check:** the result is robust. KOMOD still wins if strategic fit is cut from 25% to 15% (total 4.35 vs. store 3.10) or if its Risk score falls to 2 (total 4.45). The store would only win if user value were weighted below 10% — which would mean the project is not judged on helping users at all.

**Decision recorded:** KOMOD is selected as the project for this course and for implementation after Week 7. Alternatives B and C are documented here and closed; they are not kept as "maybe later" scope.

---

## 3. Strategic Alignment Analysis

### 3.1 KOMOD's strategy in one paragraph

KOMOD's strategy is **differentiation through knowledge of what already exists**. Competitors sell clothes or sell inspiration; KOMOD sells neither. It turns the wardrobe the user already owns into a searchable, combinable asset, and only then — when a genuine gap is proven — helps the user buy. The three goals from Week 1, §4 are the strategy in operational form: **Knowledge** (know what you own), **Creativity** (create outfits from it), **Decision-making** (buy only what adds value).

### 3.2 Goal alignment map

| Strategic goal | KOMOD objective | Supporting features / backlog items | Measure of success |
|---|---|---|---|
| **Knowledge** — the user knows what they really own | Every garment digitised, searchable and accurate | My Closet: upload (PB-05), AI detection (PB-06), confirmation (PB-07), grid (PB-08), filters (PB-09), edit/delete (PB-10, PB-11) | ≥90% of a test wardrobe digitised; category accuracy ≥85%, colour ≥80% (Week 2 RFP); a garment findable in <10 seconds |
| **Creativity** — new outfits from the same clothes | Three different, wearable outfits per request, from the user's own closet only | AI Stylist: plain-language request (PB-12), 3 outfits (PB-13), swap one item (PB-14), context-aware suggestions (PB-15), favourites (PB-16); Outfit Planner (PB-17, PB-18, PB-19) | ≥80% of suggestions use only owned garments; user saves ≥1 outfit per week; no outfit repeats the last 3 days' combination |
| **Decision-making** — buy only what adds value | Every purchase recommendation backed by a gap and a score | Smart Shopping: gap report (PB-20), Wardrobe Value score (PB-21), duplicate warning (PB-22); Style Profile learning (PB-23) | A recommended purchase adds ≥3 new combinations; duplicates are flagged before purchase; Wardrobe Value score is shown for every considered item |

**Alignment verdict:** all 6 epics and all 28 backlog items map to at least one goal (see §5.2 for the two exceptions that do not). No epic exists only because it is fashionable; every epic is justified by a goal and a measure.

### 3.3 SWOT analysis

| | Helpful | Harmful |
|---|---|---|
| **Internal** | **Strengths** — S1: Solves a real, everyday problem with a clear slogan. S2: MVP is small and buildable (19 Must items, 72 points). S3: AI is bought (Vision/LLM SaaS), only the outfit algorithm is built — see Week 2. S4: Single owner, fast decisions, no coordination overhead. S5: Free-tier hosting and storage keep MVP cost at ~$0–10/month (Week 2). | **Weaknesses** — W1: Solo developer; illness or exams stop all work (Week 3, R7). W2: No real users yet; requirements are assumed, not observed. W3: Vision accuracy is unproven until the RFP test runs. W4: No design or marketing skill in-house; Figma wireframes are a first attempt. W5: Data model changes are expensive once the API is built (Week 3, R5). |
| **External** | **Opportunities** — O1: Sustainability / "buy less" is a growing trend; the slogan fits it. O2: Vision and LLM APIs get cheaper and better every year. O3: University demo and course submission give a real deadline and audience. O4: Later expansion is natural (virtual try-on, social sharing) once the core works — all deferred, not in the MVP. | **Threats** — T1: Big wardrobe apps (e.g. Whering, Smart Closet) already exist. T2: AI providers change prices, limits or terms (Week 2 risk). T3: Users will not photograph their whole wardrobe — onboarding friction. T4: Privacy concern: photos of personal clothes on a cloud service. T5: Scope creep from "just one more feature" (Week 3, R1). |

**Strategy implied by the SWOT (SO / WO / ST / WT):**

- **SO — use strengths to take opportunities:** lead with the sustainability story (S1 + O1) in the demo and the README; build the MVP on free tiers (S5 + O2) so cost never blocks progress.
- **WO — fix weaknesses to take opportunities:** test with 3–5 real users before Impl-2 (W2 + O3); run the RFP accuracy test in Impl-1 (W3 + O2).
- **ST — use strengths to blunt threats:** differentiate on "from your own clothes" (S1 + T1) — competitors sell clothes, KOMOD does not; keep the provider swappable (S3 + T2); delete photos on garment deletion and state retention ≤30 days (S3 + T4, Week 2 RFP).
- **WT — defend:** freeze scope after Week 6 (W1 + T5); make upload a 3-tap flow with confirmation questions, not a form (W2 + T3).

---

## 4. Initial ISP Matrices

ISP (Information Systems Planning) matrices are the planning views that turn strategy into a systems portfolio. These are **initial** matrices: they are built from the Week 1–3 outputs and will be revised in Week 5 (feasibility) and Week 6 (requirements).

### 4.1 Matrix 1 — McFarlan Strategic Grid

The McFarlan grid places each system by its impact on current operations (vertical) and its impact on future strategy (horizontal). Four quadrants: **Strategic** (high now, high future), **High Potential** (low now, high future), **Key Operational** (high now, low future), **Support** (low now, low future).

| Quadrant | Systems / components | Why it sits here |
|---|---|---|
| **Strategic** — critical now and for the future | Outfit-combination algorithm (1.5.2); LLM Stylist integration (1.5.3); Wardrobe-gap / Wardrobe Value calculation (1.5.4) | These are KOMOD's differentiation: the only parts built, not bought (Week 2). Without them KOMOD is a photo album. They decide whether the strategy works. |
| **High Potential** — not critical yet, may become strategic | Style Profile learning (PB-23); Outfit Planner (PB-17–PB-19) | Learning and planning become the moat over time — the more the system knows the user, the harder it is to replace — but the MVP ships without them being mature. |
| **Key Operational** — critical now, not a differentiator | Vision API integration (1.5.1); Garments API (1.4.3); PostgreSQL data model (1.6.1); Cloudinary image storage (1.6.3); Auth (1.4.2) | The MVP cannot run without them, but they are bought SaaS (Week 2) and any competitor can buy the same. Their job is to work reliably, not to differentiate. |
| **Support** — useful, low strategic impact | Email (Resend/SendGrid); deployment (Vercel + Render/Railway); Figma design artefacts; documentation (week-01 … week-07) | Necessary for running the project, but no user ever chooses KOMOD because of its email provider or its hosting. |

**Reading the grid:** KOMOD's portfolio is healthy for a student MVP — the "build" effort sits in Strategic, the "buy" effort sits in Key Operational, and nothing expensive sits in Support. The warning sign to watch: if the Vision API (Key Operational) ever becomes the differentiator — e.g. a custom-trained model — it must move to Strategic and be budgeted as such.

### 4.2 Matrix 2 — Application Portfolio: Value vs. Cost

Each of the five sections plus the platform is placed by **business value** (how much it serves the three goals) against **cost to build and run** (story points from Week 3, §3.2, plus SaaS cost). High value / low cost is built first; low value / high cost is cut first.

| Section / system | Value (H / M / L) | Cost (points) | Position | Decision |
|---|---|---|---|---|
| My Closet (PB-04–PB-11) | **High** — without it there is no wardrobe to style | 26 pts | High value / medium cost | **Build first** (Impl-1, Impl-2) |
| AI Stylist (PB-12–PB-16) | **High** — the core promise: 3 outfits from your own clothes | 20 pts | High value / medium cost | **Build first** (Impl-2) |
| Smart Shopping (PB-20–PB-22) | **High** — the only section that directly serves Decision-making | 13 pts | High value / low cost | **Build early** (Impl-3); cheapest high-value epic |
| Outfit Planner (PB-17–PB-19) | **Medium** — useful, but a calendar is not why users come | 11 pts | Medium value / low cost | **Build after the core** (Impl-3, Impl-4) |
| Style Profile (PB-23–PB-24) | **Medium** — value grows over time, low on day one | 8 pts | Medium value / low cost | **Build last** (Impl-4); Could items are the buffer |
| Platform & Setup (PB-01–PB-03, PB-25–PB-28) | **High** (enabler) — no platform, no product | 23 pts | High value / medium cost | **Build throughout**; PB-25–PB-26 (tests, deployment) in Impl-4 |

**Reading the matrix:** nothing sits in the "low value / high cost" corner, which is the quadrant that kills projects. The cheapest high-value work is Smart Shopping (13 points for the whole Decision-making goal) — it is the best return on effort in the backlog. The most expensive epic is My Closet (26 points), but it is also the foundation; its cost is justified because every other section depends on it (Week 3, §6.1).

### 4.3 Matrix 3 — Business–IT Alignment: Processes vs. Systems

Rows are the user's business processes (what the user does); columns are the information systems (what the software provides). **H** = the system fully supports the process, **M** = partially supports it, **L** = little or no support, **—** = not applicable. A row with no H is a process the system does not serve; a column with no H is a system with no user.

| Business process \ System | Closet DB | Vision API | Outfit algorithm | LLM Stylist | Planner | Gap / Value | Auth |
|---|---|---|---|---|---|---|---|
| Digitise a garment (photo → record) | H | H | — | — | — | — | M |
| Find a garment (search / filter) | H | — | — | — | — | — | M |
| Ask for an outfit | M | — | H | H | — | — | M |
| Choose and save an outfit | H | — | M | M | — | — | M |
| Plan the week's outfits | H | — | M | — | H | — | M |
| Decide whether to buy something | H | — | — | — | — | H | — |
| Learn the user's taste over time | H | — | M | M | M | M | — |

**Reading the matrix:**

- **Every process has at least one H.** No user process is left unsupported — the MVP covers the whole journey from photographing a garment to deciding on a purchase.
- **The Closet DB is the hub:** it scores H in 5 of 7 processes. This confirms the Week 3 critical path (data model → Garments API → Vision → algorithm → Stylist UI → deployment): the database is the dependency everything else hangs on, so it is built first (Impl-1) and frozen at the end of Impl-1 (Week 3, R5).
- **The LLM Stylist never scores H alone:** it always pairs with the outfit algorithm (H in "ask for an outfit", M elsewhere). This is deliberate — the LLM ranks combinations the algorithm produces and must never invent a garment (Week 3, §2.2, item 1.5.3). If the LLM ever scored H without the algorithm, that would be a design smell.
- **Auth scores M everywhere and H nowhere:** correct for a support system. It enables every process but is never the reason a process exists — consistent with its place in Support/Key Operational in Matrix 1.
- **Gap:** "Decide whether to buy something" has only one H (Gap / Value). That is acceptable for the MVP, but it means the shopping decision rests on a single system — if the gap calculation is wrong, the advice is wrong. Week 6 requirements will add acceptance criteria for the score (already sketched in Week 3, §2.2, item 1.5.4).

### 4.4 Matrix 4 — Epic Prioritisation (MoSCoW × Dependency)

A compact view used to order the implementation sprints (Week 3, §5.2). Read top-to-bottom for build order.

| Priority | Epic | Depends on | Sprint | Rationale |
|---|---|---|---|---|
| Must (build first) | Platform & Setup | — | Impl-1 | Foundation; nothing else runs without it |
| Must | My Closet | Platform | Impl-1, Impl-2 | Foundation for every other epic |
| Must | AI Stylist | My Closet | Impl-2 | The core promise; needs a populated closet |
| Must | Smart Shopping | My Closet | Impl-3 | Cheapest high-value epic (Matrix 2) |
| Must / Should | Outfit Planner | AI Stylist | Impl-3 | Needs saved outfits to plan with |
| Should / Could | Style Profile | All of the above | Impl-4 | Needs history to learn from; value grows over time |

---

## 5. Strategy Statement, Roadmap Link & Alignment Gaps

### 5.1 Strategy statement

> **KOMOD will win by knowing the user's wardrobe better than the user does, and by turning that knowledge into outfits — not into more shopping.** We build only what differentiates us (the outfit algorithm, the stylist, the gap/value calculation) and buy everything else (vision, LLM, auth, hosting, storage). We ship an MVP of 19 Must items (72 points) and cut Could items first if time runs short. We measure success by outfits created from owned clothes, not by items sold.

### 5.2 How Weeks 1–3 feed this analysis

| Week | Output | Used here as |
|---|---|---|
| Week 1 | SDLC (Agile Scrum), three goals, tech stack, repo structure | The goals are the alignment standard (§3.2); the stack defines what is bought vs. built (§4.1) |
| Week 2 | Sourcing decisions, 11-component decision table, RFP KOMOD-RFP-2026-01 | Determines which systems sit in Key Operational (bought) vs. Strategic (built) in Matrix 1 |
| Week 3 | WBS, 28-item backlog (101 points) (27 items / 98 points after Week 6), Kanban board, sprint plan, critical path | Supplies the cost column of Matrix 2, the dependency column of Matrix 4, and the items checked for alignment below |

### 5.3 Backlog items that do NOT align — candidates for removal

Week 3, §9 promised this check. Two items are flagged; neither is removed yet — removal is a Week 6 decision, when requirements are written, and the final call is recorded there.

| Item | Why it is flagged | Verdict |
|---|---|---|
| **PB-19** — Reminder for clothes not worn in 40 days, with 3 new outfit ideas (Could, 3 pts, Impl-4) | Serves Creativity weakly and adds a notification system the MVP does not otherwise need; it is the only item that implies push notifications, which are not in the stack (Week 1, §7) and not in any other story. | **Candidate for removal.** Keep in the backlog as Could; cut first if Impl-4 runs short. If kept, it must reuse the planner, not add a notification service. |
| **PB-24** — Explanation of suggestions ("I suggested this because…") (Could, 3 pts, Impl-4) | Serves no goal directly: it explains a decision rather than improving Knowledge, Creativity or Decision-making. It is a trust feature, not a goal feature. | **Candidate for removal.** Keep as Could; cut before any Should item. If kept, it is a one-line template on the outfit card, not a separate system. |

All other 26 items map to at least one goal (see §3.2). No Must item is flagged: the MVP (72 points) is fully aligned.

### 5.4 What Week 4 decides for Weeks 5–7

- **Week 5 (feasibility & BPP):** test whether the strategy is affordable — Project Charter, Project Scope Statement, and the financial/technical feasibility table (NPV/ROI) for the selected project only. The rejected alternatives (store, social app) are not costed.
- **Week 6 (requirements):** write functional and non-functional requirements and expand the User Stories. The alignment gaps in §5.3 are decided there: PB-19 and PB-24 are kept or removed, and their acceptance criteria are written only if kept.
- **Week 7 (phase review):** review the whole planning phase against this strategy — did Weeks 1–6 deliver what the strategy needs? The McFarlan grid (§4.1) and the portfolio matrix (§4.2) are re-checked with the Week 5 costs and Week 6 requirements; anything that moved quadrants is re-planned before implementation starts.

---

## 6. Risks to the Strategy

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| S1 | The strategy is right but the vision accuracy is wrong — users get bad detections and stop uploading | Medium | High | User confirmation (PB-07) as fallback; RFP test in Impl-1; provider stays swappable (Week 2) |
| S2 | A competitor ships the same "from your own clothes" idea first | Low | Medium | Differentiation is the algorithm + gap/value score, not the idea; ship the MVP, do not add features to catch up |
| S3 | The scoring model was biased — the criteria were chosen to favour KOMOD | Low | Medium | Sensitivity check in §2.4 shows KOMOD wins under changed weights; the decision and the losers are documented here for review |
| S4 | Strategy drift: Weeks 5–7 add features that do not serve the three goals | Medium | High | Every new item must map to a goal (§1 rule); Week 7 reviews the backlog against this document |
| S5 | The ISP matrices are built on estimates, not measurements (points, not hours; assumed accuracy) | High | Medium | Matrices are labelled "initial" and are revised in Weeks 5 and 6 with real costs and requirements; no implementation decision rests on them alone |
| S6 | Solo developer: the strategy assumes one person can do strategy, design, code and testing | Medium | Medium | Scope is frozen after Week 6; Could items (PB-19, PB-24) are the buffer; the demo needs only the Must items |

---

## 7. Definition of Done — Week 4

Week 4 is complete when **all** of the following are true:

- [x] Project selection is justified with a weighted scoring model: criteria, weights summing to 100%, KOMOD scored against 2 alternatives, with a clear winner and a sensitivity check (§2)
- [x] Strategic alignment is analysed: goals mapped to objectives, features and measures of success (§3.2)
- [x] SWOT analysis is written, with a strategy implied by it (SO / WO / ST / WT) (§3.3)
- [x] At least 3 initial ISP matrices are written as tables with explanations: McFarlan Strategic Grid (§4.1), value-vs-cost portfolio (§4.2), business–IT alignment (§4.3), plus an epic prioritisation matrix (§4.4)
- [x] A strategy statement is written and the link to Weeks 1–3 outputs is recorded (§5.1–§5.2)
- [x] Backlog items that do not align are identified as candidates for removal (§5.3)
- [x] Decisions for Weeks 5–7 are recorded (§5.4)
- [x] Risks to the strategy are recorded (§6)
- [ ] This document is committed in `week-04/README.md` and the commit is on `main`

---

## 8. Retrospective (Week 4)

*To be filled in at the end of the week.*

- **What worked:**
- **What was hard:**
- **What changes next week:**

---

## 9. Next Step

**Week 5 — Feasibility & BPP:** Project Charter, Project Scope Statement (PSS), and the financial/technical feasibility table (NPV/ROI) for KOMOD — the project selected here. The feasibility work tests the strategy in §5.1 with numbers: if the NPV/ROI does not support the strategy, the strategy is revised, not the numbers.

*See also: [Week 1](../week-01/README.md) — Environment & SDLC · [Week 2](../week-02/README.md) — Software Sourcing · [Week 2 RFP](../week-02/RFP.md) — KOMOD-RFP-2026-01 · [Week 3](../week-03/README.md) — WBS, Kanban Board & Product Backlog*
