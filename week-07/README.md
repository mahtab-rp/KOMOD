# KOMOD — Week 7: Phase Review, Testing & Wrap-Up — Review of the Planning Phase, Test Plan & Implementation Plan

**Project:** KOMOD — AI-powered digital wardrobe and personal styling platform
**Slogan:** "Wear more. Buy less. Style better."
**Repository:** [mahtab-rp/KOMOD](https://github.com/mahtab-rp/KOMOD)
**Week:** 7 — Phase review / testing & wrap-up
**Deliverables:** This document — review of Weeks 1–6, corrections to earlier weeks, test plan, consolidated deliverables, implementation plan (Impl-1 to Impl-4), and midterm exam preparation (revision summary + sample questions)
**SDLC:** Agile Scrum, 1-week sprints (see [week-01](../week-01/README.md))
**Date:** 29 November 2026
**Status:** Approved by Mahtab — uploaded 29 November 2026

---

## 1. Purpose

Weeks 1–6 planned KOMOD. Week 7 does not add a feature, a requirement, or a backlog item. It does four things, as Week 1, §6.4 and Week 3, §5.1 defined this week:

1. **Review the planning phase** — did Weeks 1–6 deliver what the course milestones, the Week 4 strategy, and the Week 5 feasibility verdict required (§2–§4)?
2. **Correct the record** — the backlog totals in Weeks 3–4 do not add up, and the Week 6 backlog decision changes numbers in Week 5. The corrections are listed here, in one place, with exact locations (§5). Nothing already uploaded is silently edited.
3. **Write the test plan and the implementation plan** — what will be tested, against which requirement, with what data and what pass mark (§6), and in which order the 98-point backlog will be built (§8).
4. **Prepare for the midterm exam** — a revision summary of the key concepts from Weeks 1–6, each with its KOMOD example, plus sample exam-style questions with short answers (§11).

> **Honest note on sources (read this before the review).** Like Weeks 5–6, this draft was written from the course milestone photo and from Weeks 1–6 themselves, not from Week 7 details Mahtab sent — no Week 7 details have been sent yet. Mahtab should check it against her course notes, especially: which test types the course expects (unit / integration / system / acceptance), whether a test report format is required, and whether the instructor expects the Week 3–4 totals to be corrected in place (as a correction commit) or only recorded here as errata (§5.4). This review was **conditional** when written: Weeks 5 and 6 were drafts awaiting approval. They were approved and uploaded on 29 November 2026, so that condition is now met — but the §5.3 fixes to Week 5 were **not** applied before its upload (see §5.4), so §5.3 is now a post-upload correction list, not a pre-upload fix list.

### 1.1 What "testing" means in Week 7

No code exists yet — implementation starts after Week 7 (Week 3, §5.1). So most tests in §6 are **planned, not executed**: each test case names its requirement, its data, its pass mark, and the sprint in which it runs. Claiming test results for software that does not exist would be dishonest, and this document does not do it.

One kind of testing **has** been executed in Week 7: document review — the traceability audit (§6.1), the totals reconciliation (§5), and the scope check against the Week 5 PSS (§2.2). Those results are reported as executed, with pass/fail, in §6.1. Everything else is marked "Planned — not yet run".

---

## 2. Phase Review — Week by Week

### 2.1 Did each week deliver its milestone?

| Week | Course topic (Week 1, §6.4) | Deliverable in the repo | Verdict |
|---|---|---|---|
| 1 | Development environment & SDLC | `week-01/README.md` — topic, SDLC (Agile Scrum), environment, Git workflow | **Done** — uploaded; Definition of Done met |
| 2 | Software sourcing | `week-02/README.md` + `week-02/RFP.md` (KOMOD-RFP-2026-01) — Make vs Buy for 11 components, RFP for Vision | **Done** — uploaded; RFP unanswered (see §9, open item O-1) |
| 3 | Project management | `week-03/README.md` — WBS, Kanban board, 28-item Product Backlog; board "KOMOD — Product Backlog & Sprint Board" (project #4) | **Done, with a correction** — uploaded; totals line wrong (§5.1); the 27 Issues (after Week 6) were created 29 Nov 2026 — 25 in Backlog, 2 in Done (§7.3) |
| 4 | Project selection & strategy | `week-04/README.md` — weighted scoring (KOMOD 4.55/5), alignment, SWOT, 4 ISP matrices | **Done, with a correction** — uploaded; repeats Week 3's wrong totals (§5.2) |
| 5 | Feasibility & BPP | `week-05/README.md` — Charter, PSS, technical + financial feasibility, GO verdict | **Uploaded 29 Nov 2026** — numbers verified in §4; the §5.3 fixes were not applied before upload, so they are now post-upload corrections (§5.4) |
| 6 | Requirements elicitation | `week-06/README.md` — 26 FRs, 12 NFRs, data model, acceptance criteria, PB-19/PB-24 decision, scope freeze | **Uploaded 29 Nov 2026** — the deferred PB-19/PB-24 decision is made; traceability complete (§6.1) |
| 7 | Phase review / testing & wrap-up | This document | **This draft** — complete when approved and committed in `week-07/README.md` |

### 2.2 Scope check — is anything in Weeks 1–6 outside the Week 5 PSS?

Checked each week's deliverable against the PSS (Week 5, §3). Result: **no out-of-scope item was added.**

- Week 6's requirements all trace to a backlog item and a PSS deliverable (Week 6, §8); no FR introduces a payment flow, a social feed, virtual try-on, or any other item the PSS lists as out of scope (Week 5, §3.4).
- The one apparent addition — FR-11, the one-line reason per outfit — is not new scope: it is the former PB-24, moved inside PB-13 (Week 6, §7.2).
- Deferred items (native apps, virtual try-on, social sharing, wearing statistics, online store) appear in no week's requirements. They remain deferred, not silently added.

### 2.3 Completeness check — is anything the milestones promised still missing?

| Promised | Status |
|---|---|
| Each week in its own README, in its own folder | Met for Weeks 1–6 (uploaded); Week 7 is a draft in the same pattern |
| Root README as a Persian summary of the project | Done — Weeks 1–6 listed; its last line still says week 7 is "در حال تکمیل". Fix with the Week 7 upload (§7.2) |
| Kanban board with labelled Issues | **Done 29 Nov 2026** — board exists with all 27 Issues (25 in Backlog, 2 in Done); see §7.3 |
| RFP sent / answered | RFP written (Week 2); no vendor response is recorded. The accuracy test it enables is an Impl-1 task, not a planning-phase failure — but it is a dependency (§9, O-1) |
| Pilot users (3–5 real users before Impl-2) | None named yet (Week 6, Q3). Open item O-3 |
| UI language decision | Not made (Week 6, Q2). Decision for Mahtab at this review (§9, D-1) |

**Review verdict: the planning phase is complete in documents, with one gap to close at upload time — the root README line (§7.2) — and three open decisions carried into implementation (§9). The board Issues (§7.3) were completed 29 Nov 2026.**

---

## 3. Strategy Re-Check — Against Week 4

Week 4, §5.4 required Week 7 to re-check the strategy with the Week 5 costs and Week 6 requirements. Result: **the strategy stands; nothing moves.**

| Check | Result |
|---|---|
| Project selection (Week 4, §2): KOMOD 4.55 vs. store 3.10 vs. social app 2.95 | Unchanged. No new alternative was costed or scored in Weeks 5–6, and none is proposed here |
| Strategic goals (Knowledge / Creativity / Decision-making) | All three still served. The PB-24 removal does not remove a goal: the explanation survives as FR-11 inside PB-13, so the Decision-making measure "Wardrobe Value score shown for every considered item" is unaffected. One correction: Week 4, §3.2 lists PB-24 under Decision-making supporting features — after Week 6 it should read "PB-23; explanation as FR-11 in PB-13" (§5.2) |
| SWOT (Week 4, §3.3) | Unchanged, except S2 now reads "19 Must items, 72 points" instead of "17 Must items, 63 points" (§5.2). W2 (no real users yet) and W3 (vision accuracy unproven) are still open — both are addressed by tests in §6, not by re-planning |
| McFarlan Strategic Grid (Week 4, §4.1) | Unchanged. No system moves quadrants: the Week 5 cash costs are too small to change a system's strategic position (Week 5, §9.1) |
| Value vs. Cost matrix (Week 4, §4.2) | Unchanged, with Week 5 costs in the cost column (Week 5, §9.1). My Closet is still the most expensive epic, Smart Shopping still the cheapest high-value epic; nothing moves into "low value / high cost". The Week 6 change (−3 points in Impl-4) is too small to move any epic |
| Business–IT alignment (Week 4, §4.3) and epic prioritisation (Week 4, §4.4) | Unchanged. Epic order is the same; Style Profile is now 1 item / 5 points instead of 2 items / 8 points, which strengthens, not weakens, its position as the last epic |
| Alignment gaps (Week 4, §5.3) | **Closed.** Both flagged items are decided in Week 6: PB-19 kept, narrowed (Week 6, §7.1); PB-24 removed as a standalone item, merged into PB-13 (Week 6, §7.2). No alignment gap remains open |

---

## 4. Feasibility Re-Check — Against Week 5

### 4.1 The two GO conditions (Week 5, §7)

| Condition | Status at Week 7 |
|---|---|
| 1. Run the RFP accuracy test in Impl-1; change the vision provider if category <85% or colour <80% | **Open — not yet run.** No code exists and no vendor response is recorded. It is test T-02 in §6.3 and the first task of Impl-1 (§8). The verdict stays conditional on it, exactly as Week 5 wrote it |
| 2. Freeze scope after Week 6; no new feature enters as a Must after Week 6 | **Met.** Recorded in Week 6, §7.3. Any new idea after this point is a change request, decided at this review or later (§9) — it is not silently added |

### 4.2 Do the Week 6 changes affect the Week 5 numbers?

The only change Week 6 makes to Week 5's inputs is the backlog: 28 items / 101 points → **27 items / 98 points** (−3 points, PB-24 removed). Effect on feasibility:

- **Cash costs: unchanged.** The $900 budget (Week 5, §2.6, §6.2) is cash, not points. Removing 3 points of work does not change any cash cost, so NPV (+$10,436.68), ROI (1,455.6%), payback (Year 1) and break-even (8 users) are all unchanged.
- **Labour sensitivity (Week 5, §6.5): improves slightly.** 98 points × ~4 hours ≈ 392 hours × $8/hour = **$3,136** (was $3,232 for 101 points). NPV with imputed labour becomes **+$7,300.68** (was +$7,204.68) and ROI with labour **246.9%** (was 238.8%). The conclusion is unchanged: the result does not depend on free labour. This correction belongs in the Week 5 draft before upload (§5.3).
- **Technical feasibility: unchanged.** No Medium criterion (T2 vision accuracy, T5 solo capacity) changes rating; T5 improves marginally (3 fewer points in Impl-4, more slack at the end).
- **Schedule feasibility: unchanged.** Must items (72 points) are still finished by the end of Impl-3; Impl-4 is now 16 points instead of 19, i.e. more slack, not less.

**Feasibility verdict at Week 7: GO stands, with condition 1 still open.** If the Impl-1 accuracy test fails, the verdict is re-opened then — not now, and not quietly.

---

## 5. Corrections — Reconciliation of Weeks 3–5

### 5.1 Week 3 — what is wrong and what is correct

Week 5, §9.1 found this; Week 7 re-counted the Week 3 table row by row and confirms it. The table is the primary data; the totals lines are the error. In Week 3, §3.4 the epic rows themselves already add up correctly — Must per epic 7 + 6 + 3 + 1 + 2 + 0 = **19**, epic points 23 + 26 + 20 + 11 + 13 + 8 = **101** — only the total row disagrees with its own rows.

| Location in Week 3 | As written (wrong) | Correct |
|---|---|---|
| §3.2, totals line (line 153) | 28 items · Must 17 · Should 8 · Could 3 · 100 pts (Must 63, Should 28, Could 9) | 28 items · Must **19** · Should **7** · Could **2** · **101** pts (Must **72**, Should **23**, Could **6**) — before Week 6 |
| §3.4, total row | 28 items · Must 17 · 100 pts | 28 items · Must **19** · **101** pts — before Week 6; after Week 6: **27** items · Must **19** · **98** pts (Style Profile 8 → **5** pts, PB-24 removed) |
| §5.2, sprint table + text | Impl-1 23 pts; Impl-4 23 pts; "Total implementation: 100 points"; "Must items (63 points) finished by Impl-3" | Impl-1 **24** pts; Impl-4 **19** pts before Week 6, **16** pts after; total **101** pts before Week 6, **98** pts after (Impl total 94 pts + 4 planning pts for PB-01/PB-02); Must items **72** points finished by Impl-3 |

### 5.2 Week 4 — what is wrong and what is correct

Week 4 repeated Week 3's totals line, so the same correction applies:

| Location in Week 4 | As written (wrong) | Correct |
|---|---|---|
| §3.3, SWOT Strength S2 | "MVP is small and buildable (17 Must items, 63 points)" | **19 Must items, 72 points** |
| §5.1, strategy statement | "We ship an MVP of 17 Must items (63 points)" | **19 Must items (72 points)** |
| §5.2, summary table | "WBS, 28-item backlog (100 points)" | 28-item backlog (**101** points) before Week 6; **27-item backlog (98 points)** after Week 6 |
| §5.3, closing line | "the MVP (63 points) is fully aligned" | the MVP (**72** points) is fully aligned. "All other 26 items map to at least one goal" stays 26 — after Week 6 the arithmetic is 26 mapping items + PB-19 (kept, narrowed) = 27 |
| §3.2, Decision-making row | Lists PB-24 among supporting features | Remove PB-24; the explanation survives as **FR-11 inside PB-13** (Week 6, §7.2) |

### 5.3 Week 5 — fixes that were meant to be made in the draft before upload

Week 5 was uploaded on 29 November 2026 **without** these fixes (verified on GitHub: the uploaded file still says "101 story points", "28 items", Impl-4 "(19 pts)", PB-24 as a Could item, and labour "$3,232"). They are therefore now post-upload corrections, to be applied as a correction commit together with the Weeks 3–4 corrections (§5.4, option (a)) — or recorded here as errata if Mahtab chooses option (b):

| Location in Week 5 | Fix |
|---|---|
| §2.1, implementation line | "101 story points" → **98 points** (27 items, after Week 6); keep the note pointing to §9.1 |
| §2.3, objective O6 | "a reviewed backlog of 28 items" → **27 items** |
| §2.7, milestones | Impl-4 "(19 pts)" → **(16 pts)** |
| §3.2, deliverable D6 | "Style Profile (PB-23–PB-24)" → **"Style Profile (PB-23 only)"**; add a note that the explanation lives as FR-11 under D3/PB-13 |
| §3.3, scope | "The 2 Could items (6 points: PB-19 and PB-24)" → **"The 1 Could item (3 points: PB-19 only)"** |
| §3.5, scope notes | The PB-19/PB-24 decision is no longer pending: PB-19 kept narrowed, PB-24 removed and merged into PB-13 (Week 6, §7) |
| §5, criterion T5 | "101 points over 4 sprints" and "Could items (PB-19, PB-24) are the buffer" → **98 points**; the buffer is now **PB-19 only** |
| §6.5, labour sensitivity row | "101 points × ~4 hours ≈ 404 hours × $8/hour = $3,232 … NPV +$7,204.68 (ROI 238.8%)" → **"98 points × ~4 hours ≈ 392 hours × $8/hour = $3,136 … NPV +$7,300.68 (ROI 246.9%)"** |
| §7, condition 2 / §8, risk F6 | Note that the freeze is now recorded (Week 6, §7.3) — condition 2 is met, condition 1 is open (§4.1) |

### 5.4 How the corrections are applied — and what is not done

- **Weeks 3–4 are already uploaded. They are not silently edited here.** The corrections above are the Week 7 errata record. Applying them means either (a) a small correction commit to `week-03/README.md` and `week-04/README.md` changing only the totals lines listed in §5.1–§5.2, or (b) leaving the uploaded files untouched and letting this Week 7 document be the correction record. Mahtab / the instructor decides; the default recommendation is (a), because a reviewer reading Week 3 alone would otherwise copy the wrong totals. Either way, the correction is explicit and dated — never a quiet edit.
- **Week 5 was uploaded without its §5.3 fixes.** Its uploaded text still contains the stale numbers (101 points, 28 items, Impl-4 19 pts, PB-24 as a Could item, labour $3,232). Applying §5.3 now means a correction commit to the uploaded `week-05/README.md` (and flipping its "Draft — awaiting approval" status line to uploaded, as for Week 6). Week 7 itself records the corrections either way, so nothing is lost if Mahtab prefers to leave Week 5 untouched — but a reviewer reading Week 5 alone would otherwise copy the wrong totals.
- **Week 6 needs no totals correction.** Its §2 already uses the row-counted figures and the post-decision totals (27 items / 98 points).

---

## 6. Test Plan

### 6.1 Tests executed in Week 7 (document review) — results

| # | Review test | Against | Result |
|---|---|---|---|
| R-01 | Every FR traces to a backlog item and a PSS deliverable; every backlog item (except removed PB-24) has an FR or acceptance criteria | Week 6, §8 | **Pass** — coverage check in Week 6, §8 verified; re-checked in this review |
| R-02 | Every Must requirement maps to a Must backlog item | Week 6, §8 | **Pass** — no orphaned FR, no unexpanded PB |
| R-03 | Backlog totals re-counted row by row (Week 3 table, Week 3 §3.4 epic rows, Week 6 §2) | Weeks 3, 6 | **Pass with corrections** — totals lines wrong, tables right; corrections in §5 |
| R-04 | Scope check: no requirement contradicts the Week 5 PSS | Week 5, §3 | **Pass** — §2.2 |
| R-05 | Strategy re-check: scoring, SWOT, ISP matrices against Week 5 costs and Week 6 requirements | Week 4 | **Pass** — §3; nothing moves |
| R-06 | Feasibility re-check: Week 5 GO conditions and numbers against the Week 6 backlog | Week 5, §7 | **Pass, condition 1 open** — §4; NPV/ROI unchanged, labour sensitivity improved (§4.2) |

### 6.2 Test approach for implementation

- **Levels:** (1) RFP/vendor test — the 100-image accuracy test, run by us where possible (Week 2, RFP §8); (2) API/unit tests — PB-25, one command, run every sprint from Impl-1 onward, failing test blocks release; (3) system tests — the cases T-01–T-20 below, run against the deployed MVP in the sprint named; (4) user acceptance / pilot test — 3–5 real users, before Impl-2 for the upload flow (T-19) and again at Impl-4 for the full journey (T-20).
- **Test data:** a 50-garment test wardrobe (Week 5, O1); seed data of 20+ garments (Week 3, §2.2); the 100-image accuracy set with known category + primary colour per image (Week 2, RFP); one pilot user account per tester, each with their own wardrobe — testers never share a closet.
- **Pass/fail rule:** a test passes only against its stated threshold (e.g. ≥85%, ≤3 s, exactly 3 outfits). "Looks right" is not a pass. A failed test is recorded with the requirement ID it breaks and the fix's sprint — it is not re-run until the fix lands.
- **What is not tested here:** load testing beyond 50 garments, payment flows (no payments exist), and native apps (no native apps exist). If the pilot grows past 200 users, NFR-01 is re-tested at that volume as a change request.

### 6.3 System test cases (planned — not yet run)

| # | Test | Requirement | Test data / steps | Pass mark | Runs in |
|---|---|---|---|---|---|
| T-01 | Digitise a real wardrobe | FR-04–FR-06, NFR-07 | Upload the 50-garment test wardrobe, one photo per garment; confirm where asked | ≥90% digitised; category ≥85%, primary colour ≥80% on the 100-image set; no unconfirmed AI guess stored as fact | Impl-1 |
| T-02 | RFP accuracy test (vendor) | NFR-07, FR-05 | Send the 100-image set to the Vision provider (or run it ourselves); score category + primary colour | Category ≥85%, colour ≥80%; below threshold → change provider (Week 5, condition 1) | Impl-1 |
| T-03 | Confirmation flow | FR-06, NFR-04 | Upload a garment with a low-confidence field | At most 3 short confirmation questions; choices, not free text; "other" allowed | Impl-1 |
| T-04 | Upload failures | FR-04, NFR-03 | Upload a non-image file; upload a >5 MB file; upload with no connection | Each fails visibly with a clear message; nothing is stored silently | Impl-1 |
| T-05 | Closet grid & filters | FR-07, NFR-01, NFR-06 | 50 garments loaded; filter by colour, season, category, alone and combined | Grid ≤3 s for 50 garments; matching count shown; a garment findable in <10 s | Impl-2 |
| T-06 | View, edit, delete a garment | FR-08, FR-02 | Edit every field of one garment; delete another; check its Cloudinary image and planner entries | Edit saves immediately; deletion removes the image, removes planner entries, marks saved outfits incomplete (not deleted) | Impl-2 |
| T-07 | Plain-language outfit request | FR-09, FR-10 | Request "for tomorrow at university, smart and comfortable"; also send an empty request and an unclear one | Exactly 3 different, complete outfits; every item exists in the closet; empty/unclear request gets one clarifying question, not a guess | Impl-2 |
| T-08 | Reason line on each outfit | FR-11 | Inspect every outfit from T-07 | Each outfit carries one validated reason line; no outfit is shown without one | Impl-2 |
| T-09 | Swap one item | FR-12 | From an outfit card, replace the shoes | Only that item changes; replacement is from the closet, same slot, validated; undo returns the original | Impl-3 |
| T-10 | Context-aware suggestions | FR-13 | Request outfits three days running; request with no usable context | No combination from the last 3 days is repeated without asking; a context-free request still returns 3 outfits; no invented weather | Impl-3 |
| T-11 | Save a favourite outfit | FR-14 | Save, list, re-open, unsave one outfit | One tap to save; unsaving does not delete garments | Impl-2 |
| T-12 | Weekly planner | FR-15, FR-16 | Place, move, remove outfits on a 7-day calendar; plan the same trousers twice within 3 days | One slot per day; empty day shows an empty slot, not an error; repetition shows a named warning before saving, and still allows saving | Impl-3 |
| T-13 | 40-day reminder | FR-17 | A garment with lastWornAt >40 days (or never worn) | Appears in the Planner with 3 new outfit ideas; in-app + optional email only; no push notification, no new service; dismissible | Impl-4 |
| T-14 | Gap report | FR-18 | A real closet with a known gap (e.g. no warm coat) | Report names the single most valuable gap first, from the real closet | Impl-3 |
| T-15 | Wardrobe Value score | FR-19 | Score a product that adds ≥3 combinations and one that adds none | Score 0–100; gap-filler scores higher; calculation explainable in one line | Impl-3 |
| T-16 | Duplicate warning | FR-20 | Consider a product similar to two owned blazers (same category + close colour) | Warning names the similar garments; never blocks the purchase | Impl-3 |
| T-17 | Style Profile learning | FR-21 | Save several outfits in one colour/style, then request new outfits | Profile shows the learned colours/styles; user can correct them; a new user with no history still gets 3 outfits | Impl-4 |
| T-18 | Auth & privacy | FR-01–FR-03, NFR-08 | Register, verify, sign in/out, reset password; try to open another user's photo URL and garment record; delete an account | Owner-only access; direct URL guessing returns nothing; HTTPS; deletion removes all user data | Impl-1 (auth), Impl-4 (full check) |
| T-19 | Phone test + pilot upload | FR-25, NFR-05, FR-04 | 3–5 pilot users upload their own clothes on a real phone (owner's iPhone included) | Upload, grid, filters and outfit cards all usable on a phone; no desktop, mouse, or horizontal scrolling needed | Before Impl-2 (upload flow); Impl-2 (full phone check) |
| T-20 | End-to-end demo (acceptance) | FR-01–FR-26 (Must) | One real user: register → upload → confirm → browse → request → save favourite → plan the week → deploy from `main` | Full journey works end-to-end on the deployed demo; API tests (FR-23) pass from one command; cash cost ≤$10/month | Impl-4 |

### 6.4 Test exit criteria (when testing is "done")

- All Must test cases (T-01–T-08, T-11, T-12, T-15, T-18, T-20) pass; any failing Should/Could case is either fixed or recorded as a known limitation with its backlog item cut in that order (Could first — PB-19 — then Should).
- The RFP accuracy test (T-02) passes or the provider is changed and re-tested — a failed T-02 blocks the Stylist work that depends on it.
- The pilot test (T-19) has happened with at least 3 real users, or the fallback is recorded: validation on the owner's own wardrobe only, with the limitation stated in the demo.

---

## 7. Consolidated Deliverables — The Planning Phase as Submitted

### 7.1 Final inventory

| # | Deliverable | Location | Status at Week 7 |
|---|---|---|---|
| 1 | Week 1 — Environment & SDLC | `week-01/README.md` | Uploaded |
| 2 | Week 2 — Software sourcing + RFP | `week-02/README.md`, `week-02/RFP.md` | Uploaded |
| 3 | Week 3 — WBS, Kanban, Product Backlog | `week-03/README.md` | Uploaded; errata in §5.1 |
| 4 | Week 4 — Selection & strategy | `week-04/README.md` | Uploaded; errata in §5.2 |
| 5 | Week 5 — Feasibility & BPP | `week-05/README.md` | Uploaded 29 Nov 2026; §5.3 corrections pending (§5.4) |
| 6 | Week 6 — Requirements | `week-06/README.md` | Uploaded 29 Nov 2026 |
| 7 | Week 7 — Phase review, test plan, implementation plan | `week-07/README.md` (this document) | Draft — upload on approval |
| 8 | Root README — Persian project summary | `README.md` | Uploaded; Weeks 1–6 listed, week 7 line to fix (§7.2) |
| 9 | Kanban board | GitHub Projects #4 | Done 29 Nov 2026 — 27 Issues created, 25 in Backlog, 2 in Done (§7.3) |
| 10 | Repo basics | `.gitignore`, `LICENSE` (MIT) | Uploaded (Week 1) |

### 7.2 Root README fix

Its last section lists Weeks 1–6 and still says week 7 is "در حال تکمیل". When Week 7 is approved, update that section to list all seven weeks as complete, with Week 7 linked the same way as Weeks 1–6. Do it in the same upload round as Week 7, not as a separate silent edit. The status lines of the uploaded Weeks 5–6 ("Draft — awaiting Mahtab's approval before upload") should be flipped to uploaded in the same round.

### 7.3 Kanban board — the remaining setup

**Done 29 Nov 2026:** all **27 Issues** were created — PB-24 was never created. PB-01 and PB-02 are in Done; the other 25 are in Backlog.

- **PB-01, PB-02 → Done** (repo and board already exist).
- **All other 25 items → Backlog**, labelled by epic, type and priority (Week 3, §4.4).
- PB-19 stays in Backlog as the only Could item and the first cut if Impl-4 runs short.

### 7.4 Final numbers (after Week 6, confirmed in this review)

- **Backlog: 27 items / 98 points** — Must 19 items / 72 pts, Should 7 items / 23 pts, Could 1 item / 3 pts (PB-19 only).
- **Implementation: 94 points** across Impl-1 to Impl-4, plus 4 planning points (PB-01, PB-02) = 98 total.
- **Budget: $900 cash** (Week 5, §2.6); **NPV +$10,436.68, ROI 1,455.6%, payback Year 1, break-even 8 users** (Week 5, §6) — unchanged by Week 6.
- **Scope: frozen after Week 6** (Week 6, §7.3). Nothing new enters as a Must without a recorded change request.

---

## 8. Implementation Plan — Impl-1 to Impl-4

### 8.1 Sprint plan (98 points total)

| Sprint | Goal | Backlog items | Points | Exit criteria |
|---|---|---|---|---|
| Impl-1 — Vertical slice | One garment end-to-end | PB-03, PB-04, PB-05, PB-06, PB-07, PB-28 | 24 | Upload → detect → confirm → closet works for one real user; RFP accuracy test (T-02) passes or provider changed; auth works (T-18, part) |
| Impl-2 — Closet & Stylist | Browse, filter, ask, save | PB-08, PB-09, PB-10, PB-11, PB-12, PB-13, PB-16, PB-27 | 25 | 3 outfits from a real closet; favourites saved; phone test passes (T-19); pilot users have tested the upload flow before this sprint (Week 5, §3.7) |
| Impl-3 — Planner & Shopping | Plan and buy wisely | PB-14, PB-15, PB-17, PB-18, PB-20, PB-21, PB-22 | 29 | Weekly calendar works; gap report and Wardrobe Value score shown; duplicate warning works |
| Impl-4 — Profile, polish & release | Learn, test, ship | PB-19, PB-23, PB-25, PB-26 | 16 | API tests pass from one command; demo deployed from `main`; Style Profile learns from saved outfits; 40-day reminder works (or PB-19 is cut first if time runs short) |
| Planning (Weeks 1–3) | Repo, board | PB-01, PB-02 | 4 | Already Done |
| **Total** | | **27 items** | **98** | |

### 8.2 Dependencies and critical path (from Week 3, §6.1)

Data model (PB-03) → Garments API → Vision (PB-06) → Stylist algorithm (PB-13) → Stylist UI → release (PB-26). Nothing in Impl-2 starts before the Impl-1 vertical slice works; the Planner (Impl-3) needs the closet and the Stylist's outfit data; the Style Profile (Impl-4) needs saved outfits to learn from, so it is last by design, not by accident.

### 8.3 If a sprint slips

Cut in this order, and only in this order: **Could (PB-19) → Should items → never a Must item.** Must items finish by the end of Impl-3, so Impl-4 is slack by design. After Impl-1, compare planned vs. completed points and re-estimate the remaining sprints (Week 3, §5.2, velocity note) — do not add scope to catch up.

### 8.4 First three actions after Week 7

1. ~~Create the 27 board Issues (§7.3) and move PB-01/PB-02 to Done.~~ **Done 29 Nov 2026** (§7.3).
2. Send / follow up the RFP (Week 2) and run the 100-image accuracy test (T-02) — it gates everything the Stylist depends on.
3. Name the 3–5 pilot users (open item O-3) and book their upload-flow test before Impl-2.

---

## 9. Open Questions, Decisions & Change Requests

### 9.1 Decisions needed from Mahtab (at this review)

| # | Decision | Options | Recommendation |
|---|---|---|---|
| D-1 | App UI language (Week 6, Q2) | English / Persian / both | **English UI first** — it matches the documentation and the code, and it is what Weeks 1–6 assumed. Persian UI is a later release, not a Week 7 change. But this is Mahtab's call: if the course demo is for a Persian-speaking audience, say so and the decision is recorded as Persian-first instead |
| D-2 | How to apply the Week 3–4 corrections (§5.4) | (a) Correction commit to the uploaded files, or (b) this Week 7 document as the errata record | **(a) Correction commit** — a reviewer reading Week 3 alone would otherwise copy the wrong totals |
| D-3 | Create the 27 board Issues now? | Yes, on approval of Week 6 / No, later | **Yes — done 29 Nov 2026**; PB-24 was not created (§7.3). |

### 9.2 Open items carried into implementation

| # | Item | Decided by / by when |
|---|---|---|
| O-1 | Vision / LLM provider — RFP unanswered | RFP responses, before Impl-1; requirements are provider-neutral on purpose (Week 6, Q1) |
| O-2 | What counts as "similar" for the duplicate warning (FR-20) | Impl-3, tested by T-16 (Week 6, Q4) |
| O-3 | 3–5 pilot users named | Mahtab, before Impl-2 (Week 6, Q3); fallback is the owner's own wardrobe, recorded as a limitation |
| O-4 | Weather source for FR-13 | Impl-2/Impl-3 provider choice; never invent a forecast (Week 6, Q5) |

### 9.3 Change requests decided in the planning phase

| # | Change | Decided in | Effect |
|---|---|---|---|
| CR-01 | PB-19 kept, narrowed: in-Planner + optional email, no push, no new service | Week 6, §7.1 | Backlog unchanged in count; only Could item left; first cut if Impl-4 runs short |
| CR-02 | PB-24 removed as a standalone item; requirement survives as FR-11 in PB-13 | Week 6, §7.2 | 28 → 27 items, 101 → 98 points; Impl-4 19 → 16 points |
| CR-03 | Totals corrections (Weeks 3–4 errata; Week 5 draft fixes) | This document, §5 | No change to scope, strategy, or feasibility verdict |
| CR-04 | Scope freeze after Week 6 | Week 6, §7.3; confirmed §4.1 | No new Must after Week 6 without a recorded change request |

---

## 10. Risks Carried Into Implementation

| # | Risk | Likelihood | Impact | Mitigation / owner |
|---|---|---|---|---|
| R1 | Vision accuracy below threshold (Week 5, F1 / Week 6, RQ2) | Medium | High | T-02 in Impl-1; user confirmation (FR-06) as fallback; swappable provider (NFR-09) |
| R2 | Pilot users do not adopt it — nobody photographs a whole wardrobe (Week 5, F3) | Medium | High | 3-tap upload; T-19 before Impl-2; demo with a real wardrobe, not seed data |
| R3 | Solo developer loses a sprint — exams, illness (Week 5, F4) | Medium | Medium | Could item is the buffer; Must items done by Impl-3; Impl-4 is slack |
| R4 | Scope creep after the freeze (Week 5, F6 / Week 6, RQ3) | Medium | High | Freeze (§9.3, CR-04); this review checks every new idea against the PSS |
| R5 | Free tiers change or end (Week 5, F2) | Low | Medium | Costs already assume paid tiers from Year 2; database stays exportable (PostgreSQL dump) |
| R6 | Requirements are assumed, not observed (Week 6, RQ1) | High | Medium | Validate with 3–5 pilot users before Impl-2; change by recorded change request, not quiet edit |

---

## 11. Midterm Exam Preparation — Revision Summary & Sample Questions

### 11.1 Key numbers to remember (the whole phase in one table)

| Figure | Value | Where it comes from |
|---|---|---|
| Backlog (final, after Week 6) | **27 items / 98 points** — Must 19 / 72, Should 7 / 23, Could 1 / 3 (PB-19 only) | Week 6, §2 |
| Implementation sprints | Impl-1 **24**, Impl-2 **25**, Impl-3 **29**, Impl-4 **16** points (+ 4 planning points = 98) | Week 6, §2.2 |
| Weighted scoring (project selection) | KOMOD **4.55** / 5 vs. clothing store 3.10 vs. social app 2.95 | Week 4, §2.3 |
| NPV / ROI / payback / break-even | NPV **+$10,436.68** (10% discount), ROI **1,455.6%**, payback **Year 1**, break-even **8 users** | Week 5, §6 |
| Cash budget | **$900** total (Year 0 $180, then $120 / $240 / $360) | Week 5, §2.6 |
| Vision accuracy thresholds | Category **≥85%**, primary colour **≥80%** on a 100-image test | Week 2, RFP |
| Requirements | **26 FRs** (FR-01–FR-26), **12 NFRs** (NFR-01–NFR-12) | Week 6, §3–§4 |
| Board | **27 Issues** (Issues #1–#27, no PB-24); 25 in Backlog, 2 in Done | §7.3 |

### 11.2 Revision notes — one concept per week, with its KOMOD example

**Week 1 — SDLC: Agile Scrum, not Waterfall.** A software development life cycle is the process model for building software. Waterfall fixes requirements, design and rules up front and discovers mistakes late; Scrum works in short iterative sprints, delivering a working increment each time, so a wrong assumption is found in the next sprint, when it is cheap to change. KOMOD chose Scrum in 1-week sprints because each course week is a sprint with a defined deliverable, and because its core value (vision accuracy, outfit suggestions) depends on things that can only be learned by testing with real clothes — Waterfall would have required fixing the outfit rules and the data model before either had been tested (Week 1, §6.2). Scrum roles are adapted for one person: mahtab-rp is Product Owner, Scrum Master and Developer; ceremonies are Sprint Planning, Sprint Review against the Definition of Done, and a Retrospective paragraph in each week's README.

**Week 2 — Software sourcing: Make vs Buy / SaaS / COTS / Outsourcing.** The rule is: build only what is the core value; buy or subscribe to everything else that is a solved problem. *Make* = build in-house (KOMOD's outfit-combination algorithm, gap/value calculation, product UX — the differentiation). *Buy (COTS)* = a ready-made product. *SaaS* = subscribe to a managed cloud service (managed PostgreSQL, managed auth, Cloudinary, Vercel/Render hosting, Vision and LLM APIs — commodities that would cost months to build and add no advantage). *Outsourcing* = contract a vendor for a defined piece (the Vision API, evaluated through RFP KOMOD-RFP-2026-01, issued 29 Nov 2026, proposals due 13 Dec 2026, accuracy ≥85% category / ≥80% colour). An RFP (Request for Proposal) states what is needed, the evaluation weights (accuracy 30%, functional fit 20%, non-functional 15%, privacy 15%, price 10%, support 10%) and the terms — it is an evaluation, not a purchase commitment.

**Week 3 — WBS, Kanban, Product Backlog.** The *WBS* (Work Breakdown Structure) breaks the whole MVP into product-oriented work packages (1 KOMOD MVP → 1.1–1.8 areas → packages → tasks), so every MVP feature maps to a package and nothing deferred (online store, virtual try-on) appears in it. The *Product Backlog* is the ordered list of work as user stories ("As a…, I want…, so that…"), prioritised with *MoSCoW* (Must = MVP cannot ship without it; Should = important, shippable without it; Could = only if time remains) and estimated in *story points* (Fibonacci 1, 2, 3, 5, 8 — relative effort, not hours). The *Kanban board* makes the work visible: columns Backlog → To Do → In Progress → In Review → Done, with WIP limits (To Do 5, In Progress 3, In Review 2) so work finishes instead of piling up; one card = one Issue = one backlog item, one PR per card.

**Week 4 — Project selection & strategy.** Projects are selected with a *weighted scoring model*: criteria chosen before scoring, weights summing to 100% (strategic fit 25%, user value 25%, feasibility 20%, cost 10%, risk 10%, learning value 10%), each candidate scored 1–5, totals compared — KOMOD 4.55 beat a clothing store (3.10) and a social app (2.95), and a sensitivity check showed the result holds under changed weights. *Strategic alignment* maps each goal (Knowledge / Creativity / Decision-making) to objectives, features and measures of success; a feature serving no goal is a candidate for removal (that is how PB-19 and PB-24 were flagged). *SWOT* lists internal Strengths/Weaknesses and external Opportunities/Threats, and implies strategies (SO/WO/ST/WT). *ISP matrices* plan the systems portfolio: the *McFarlan Strategic Grid* places each system by current vs. future impact (Strategic / High Potential / Key Operational / Support — KOMOD's built algorithm sits in Strategic, bought Vision/Auth in Key Operational); the *value-vs-cost matrix* places each section by business value against cost (Smart Shopping is the cheapest high-value epic); the *business–IT alignment matrix* shows which systems support which user processes (the Closet DB is the hub, H in 5 of 7 processes).

**Week 5 — Feasibility & BPP.** The *Project Charter* formally authorises the project (purpose, SMART objectives O1–O6, sponsor, scope, milestones, $900 budget). The *Project Scope Statement (PSS)* defines exactly what is in scope (deliverables D1–D8) and what is out (store, payments, virtual try-on, social network). The *BPP / business case* justifies the project in money terms. *Technical feasibility* scores criteria against evidence (only vision accuracy and solo capacity rated Medium, both mitigated). *Financial feasibility* uses *NPV* (Net Present Value — future cash flows discounted to today; NPV > 0 means feasible: KOMOD +$10,436.68 at 10%), *ROI* (return on investment: (14,000 − 900) ÷ 900 = 1,455.6%), *payback period* (within Year 1) and *break-even* (8 users cover the $300 build cost at $40/user/year), plus a *sensitivity analysis* (NPV stays positive even at 10% of assumed benefit, +$361.55, and with imputed labour, +$7,204.68). The verdict was GO with two conditions: the RFP accuracy test in Impl-1, and scope freeze after Week 6.

**Week 6 — Requirements elicitation.** *Functional requirements (FRs)* say what the system must do (26 FRs, e.g. FR-04 upload a photo ≤5 MB, FR-10 exactly 3 outfits per request, FR-11 one reason line per outfit); *non-functional requirements (NFRs)* say how well it must do it, with measurable targets (NFR-01 grid ≤3 s for 50 garments, NFR-07 accuracy ≥85%/80%, NFR-12 cost ≤$10/month). The *data model* defines the entities (User, Garment, Outfit, PlannerEntry) and field rules. *Acceptance criteria* state how "done" is recognised per story. *Traceability* links every requirement back to a goal and a backlog item and forward to a test (Week 6, §8) — so nothing is orphaned and nothing untested. Requirements here are *assumed until validated*: no real users were observed yet (Week 4, W2), so they must be tested with 3–5 pilot users before Impl-2. The *scope freeze* after Week 6 means no new feature enters as a Must without a recorded change request.

### 11.3 Sample exam-style questions (with short answers)

**Q1. Why was Agile Scrum chosen over Waterfall for KOMOD?**
Scrum delivers a working increment each week, so a wrong assumption about vision accuracy or outfit suggestions is found in the next sprint, when it is cheap to change. Waterfall would have required fixing the outfit rules, the data model and the scoring formula before any of them had been tested with real clothes — the riskiest option for an AI product. Scrum also maps directly onto the 7 weekly course milestones.

**Q2. KOMOD builds its outfit algorithm but buys its Vision API. Explain the sourcing rule behind that choice.**
Build only what is the core value and the differentiation; buy/subscribe to everything else that is a solved problem. The outfit algorithm, gap/value calculation and product UX are what make KOMOD different, so they are built. Vision, LLM, auth, database and hosting are commodities — building them would cost months, add risk, and add no competitive advantage — so they are bought as SaaS, with the Vision API evaluated through an RFP.

**Q3. What is a WBS, and what does WBS item 1.5.2 contain?**
The Work Breakdown Structure breaks the whole MVP into product-oriented work packages, each producing a deliverable. Item 1.5.2 is the outfit-combination algorithm, with sub-tasks 1.5.2.1 (colour-harmony & occasion rules) and 1.5.2.2 (ranking & anti-repetition rules). Deferred features (online store, virtual try-on) are not in the WBS.

**Q4. How does the weighted scoring model justify selecting KOMOD, and why is the result trustworthy?**
Six criteria with weights summing to 100% (strategic fit 25%, user value 25%, feasibility 20%, cost 10%, risk 10%, learning value 10%) were fixed before scoring. KOMOD scored 4.55/5, ahead of a clothing store (3.10) and a social outfit app (2.95). It is trustworthy because the weights were chosen before scoring (so they cannot favour a favourite) and a sensitivity check shows KOMOD still wins if strategic fit drops to 15% or its Risk score falls to 2.

**Q5. KOMOD's NPV is +$10,436.68 at a 10% discount rate. What does that mean, and what would make the project infeasible?**
NPV > 0 means the present value of the benefits ($14,000 of avoided purchases over 3 years) exceeds the present value of the costs ($900 cash) — the project is financially feasible. The sensitivity analysis shows it fails only if benefits are 0% (NPV −$757.91) — i.e. the product helps nobody, which would also fail objectives O1–O4. Even at 10% of assumed benefit, or with labour costed at $8/hour, NPV stays positive.

**Q6. Give one functional and one non-functional requirement for KOMOD, and explain how traceability connects them to testing.**
Functional: FR-10 — the system shall return exactly 3 different, complete outfits per request, every item existing in the user's closet. Non-functional: NFR-01 — the closet grid loads in ≤3 s for 50 garments. Traceability (Week 6, §8) links FR-10 → PB-13 → PSS deliverable D3 → test T-07 (exactly 3 outfits, all owned, styles differ) and NFR-01 → PB-08 → test T-05 (grid ≤3 s), so every requirement has a test and no test is orphaned.

---

## 12. Definition of Done — Week 7

Week 7 is complete when **all** of the following are true:

- [x] Weeks 1–6 are reviewed against the course milestones, the Week 4 strategy, and the Week 5 feasibility verdict (§2–§4)
- [x] The backlog totals are reconciled and the corrections are listed with exact locations (§5)
- [x] The test plan is written: review tests executed (§6.1), system tests planned with data, pass marks and sprints (§6.3), and exit criteria (§6.4)
- [x] Midterm exam preparation is written: revision summary of Weeks 1–6 with KOMOD examples and 6 sample questions with answers (§11)
- [x] Consolidated deliverables are listed (§7) and the implementation plan for Impl-1 to Impl-4 is written (§8)
- [x] Open questions, decisions and change requests are recorded (§9) and risks for implementation are carried forward (§10)
- [ ] This document is committed in `week-07/README.md` and the commit is on `main`
- [x] Weeks 5–6 are approved and uploaded first (this review was conditional on them — §1); done 29 Nov 2026. The §5.3 fixes to Week 5 were not applied before upload and are now post-upload corrections (§5.4) — the root README line is fixed with the Week 7 upload (§7.2)

---

## 13. Retrospective (Weeks 1–7)

Written at the end of the planning phase, from the evidence in Weeks 1–6 — not from memory alone.

- **What worked:**
  - **One-week sprints matched the course exactly.** Each week was a sprint with a defined deliverable and a Definition of Done, so nothing drifted: 7 weeks, 7 READMEs, all committed to `main` (Week 1, §6.3).
  - **The backlog was the single source of truth.** Every decision — Week 4's alignment check, Week 5's feasibility, Week 6's requirements — was made against the same 28 (then 27) items, so decisions stayed consistent and traceable.
  - **Buy, don't build, kept the MVP small.** Sourcing decisions (Week 2) meant the only things built are the differentiation (algorithm, gap/value score, UX); the MVP stayed at 98 points and ~$0–10/month, which is why the feasibility numbers are so strong.
  - **Traceability caught a real error.** Re-counting the Week 3 table row by row in Week 5 exposed the totals mismatch (§5) before implementation started — exactly what a planning phase is for. The error was recorded, not hidden.
  - **The board is real, not a diagram.** All 27 Issues were created and placed on the Kanban board (25 in Backlog, 2 in Done) before implementation, so Impl-1 starts from work that already exists, not from a document to be re-typed.
- **What was hard:**
  - **The totals error propagated before it was caught.** Week 3's wrong totals line (17 Must / 63 points) was copied into Week 4 and into the Week 5 draft before the re-count in Week 5, §9.1 found it. Lesson: totals are always re-counted from the table, never copied from a summary line — the table is the primary data.
  - **Requirements were written without observed users.** Week 4, W2 was never closed in the planning phase: no pilot users are named yet, so FRs and NFRs are assumed until validated. That is the correct order for a course phase, but it means the first real test of the requirements happens in Impl-1/Impl-2, not in the planning documents.
  - **One person, every role.** Product Owner, Scrum Master, Developer and tester are the same person, so a lost week (exams, illness) stops everything — the reason Impl-4 is kept as slack and the Could item is the buffer.
  - **The Vision API is still unproven.** The RFP was written but no vendor response is recorded, so the biggest technical risk (accuracy ≥85%/80%) is still open at the end of planning. It is the first test of Impl-1 for that reason.
- **What changes for implementation:**
  - **Test before building on top of it.** The RFP accuracy test (T-02) runs first in Impl-1, before the Stylist is built on the Vision API — a failed test changes the provider, not the design.
  - **Validate with real users early.** 3–5 pilot users test the upload flow before Impl-2; requirements that fail that test change by recorded change request, not by quiet edit.
  - **Re-estimate after Impl-1.** Planned vs. completed points are compared after the first sprint and the remaining sprints re-estimated; scope is never added to catch up — Could is cut first (PB-19), then Should, never a Must.
  - **Scope freeze holds.** No new Must after Week 6 (Week 6, §7.3). New ideas go in as Could or wait for a later release.

---

## 14. Next Step

**Implementation — Impl-1 (24 points):** vertical slice — database schema (PB-03), auth (PB-04), upload (PB-05), Vision detection (PB-06), user confirmation (PB-07), privacy (PB-28) — with the RFP accuracy test (T-02) first, before the Stylist is built on top of it. The planning phase ends here: 7 weekly READMEs, a reviewed backlog of **27 items / 98 points**, a test plan, and a GO verdict with one open condition.

*See also: [Week 1](../week-01/README.md) — Environment & SDLC · [Week 2](../week-02/README.md) — Software Sourcing · [Week 2 RFP](../week-02/RFP.md) — KOMOD-RFP-2026-01 · [Week 3](../week-03/README.md) — WBS, Kanban Board & Product Backlog · [Week 4](../week-04/README.md) — Project Selection & Strategy · [Week 5](../week-05/README.md) — Feasibility & BPP · [Week 6](../week-06/README.md) — Requirements Elicitation*

---

# نسخه فارسی

# KOMOD — هفته ۷: مرور فاز برنامه‌ریزی، تست و جمع‌بندی — بررسی فاز برنامه‌ریزی، پلن تست و پلن پیاده‌سازی

**پروژه:** KOMOD — پلتفرم کمد دیجیتال و استایل شخصی با هوش مصنوعی
**شعار:** "Wear more. Buy less. Style better."
**ریپازیتوری:** [mahtab-rp/KOMOD](https://github.com/mahtab-rp/KOMOD)
**هفته:** ۷ — مرور فاز برنامه‌ریزی / تست و جمع‌بندی
**خروجی‌ها:** این سند — مرور هفته‌های ۱ تا ۶، اصلاحات هفته‌های قبلی، پلن تست، خروجی‌های تجمیع‌شده، پلن پیاده‌سازی (Impl-1 تا Impl-4)، و آمادگی برای آزمون میان‌ترم (خلاصه مرور + سوالات نمونه)
**SDLC:** اسکرام چابک (Agile Scrum)، اسپرینت‌های یک‌هفته‌ای (به [هفته ۱](../week-01/README.md) مراجعه کنید)
**تاریخ:** ۲۹ نوامبر ۲۰۲۶
**وضعیت:** پیش‌نویس — در انتظار تایید مهتاب قبل از آپلود

---

## ۱. هدف

هفته‌های ۱ تا ۶ برنامه‌ریزی KOMOD بودند. هفته ۷ هیچ قابلیت، نیازمندی یا آیتم بک‌لاگی اضافه نمی‌کند. این هفته چهار کار انجام می‌دهد، همان‌طور که هفته ۱، §6.4 و هفته ۳، §5.1 این هفته را تعریف کرده بودند:

1. **مرور فاز برنامه‌ریزی** — آیا هفته‌های ۱ تا ۶ آن چیزی را که مایل‌استون‌های درس، استراتژی هفته ۴ و رای امکان‌سنجی هفته ۵ می‌خواستند، تحویل دادند (§2 تا §4)؟
2. **اصلاح سوابق** — جمع‌های بک‌لاگ در هفته‌های ۳ و ۴ با هم جور درنمی‌آیند، و تصمیم بک‌لاگ هفته ۶ اعداد هفته ۵ را تغییر می‌دهد. اصلاحات اینجا، در یک جا، با آدرس دقیق لیست شده‌اند (§5). هیچ‌چیزِ از قبل آپلودشده بی‌سروصدا ویرایش نمی‌شود.
3. **نوشتن پلن تست و پلن پیاده‌سازی** — چه چیزی تست می‌شود، در برابر کدام نیازمندی، با چه داده‌ای و با چه معیار قبولی (§6)، و بک‌لاگ ۹۸ امتیازی به چه ترتیبی ساخته می‌شود (§8).
4. **آمادگی برای آزمون میان‌ترم** — خلاصه مرور مفاهیم کلیدی هفته‌های ۱ تا ۶، هر کدام با مثال KOMOD، به اضافه سوالات نمونه به سبک امتحان با پاسخ‌های کوتاه (§11).

> **نکته صادقانه درباره منابع (قبل از مرور بخوانید).** مثل هفته‌های ۵ و ۶، این پیش‌نویس از روی عکس مایل‌استون‌های درس و از روی خود هفته‌های ۱ تا ۶ نوشته شده، نه از روی جزئیات هفته ۷ که مهتاب فرستاده باشد — هنوز هیچ جزئیاتی برای هفته ۷ فرستاده نشده است. مهتاب باید آن را با جزوه‌های درسش مقایسه کند، به‌ویژه: درس چه نوع تست‌هایی می‌خواهد (واحد / یکپارچه‌سازی / سیستمی / پذیرش)، آیا قالب گزارش تست لازم است، و آیا استاد انتظار دارد جمع‌های هفته ۳ و ۴ سر جای خود اصلاح شوند (به صورت کامیت اصلاحی) یا فقط اینجا به عنوان اصلاحیه ثبت شوند (§5.4). این مرور هنگام نوشتن **مشروط** بود: هفته‌های ۵ و ۶ پیش‌نویس‌هایی در انتظار تایید بودند. آن‌ها در ۲۹ نوامبر ۲۰۲۶ تایید و آپلود شدند، پس آن شرط حالا برآورده شده است — اما اصلاحات §5.3 روی هفته ۵ قبل از آپلود **اعمال نشدند** (به §5.4 مراجعه کنید)، پس §5.3 حالا لیست اصلاحات پس از آپلود است، نه لیست اصلاحات قبل از آپلود.

### ۱.۱ «تست» در هفته ۷ به چه معناست

هنوز کدی وجود ندارد — پیاده‌سازی بعد از هفته ۷ شروع می‌شود (هفته ۳، §5.1). پس بیشتر تست‌های §6 **برنامه‌ریزی‌شده‌اند، نه اجرا شده**: هر کیس تست نیازمندی‌اش، داده‌اش، معیار قبولیش و اسپرینتی را که در آن اجرا می‌شود، نام می‌برد. ادعای نتایج تست برای نرم‌افزاری که وجود ندارد صادقانه نیست، و این سند چنین کاری نمی‌کند.

یک نوع تست **در هفته ۷ اجرا شده است**: بررسی مدارک — حسابرسی ردیابی (§6.1)، تطبیق جمع‌ها (§5)، و بررسی اسکوپ در برابر PSS هفته ۵ (§2.2). نتایج آن‌ها به صورت اجرا‌شده، با قبولی/ردی، در §6.1 گزارش شده‌اند. بقیه موارد با برچسب «برنامه‌ریزی‌شده — هنوز اجرا نشده» مشخص شده‌اند.

---

## ۲. مرور فاز برنامه‌ریزی — هفته به هفته

### ۲.۱ آیا هر هفته به مایل‌استونش رسید؟

| هفته | موضوع درس (هفته ۱، §6.4) | خروجی در ریپازیتوری | رای |
|---|---|---|---|
| ۱ | محیط توسعه و SDLC | `week-01/README.md` — موضوع، SDLC (اسکرام چابک)، محیط، گردش کار گیت | **انجام شد** — آپلود شد؛ تعریف تکمیل برآورده شد |
| ۲ | تامین نرم‌افزار | `week-02/README.md` + `week-02/RFP.md` (KOMOD-RFP-2026-01) — ساخت در برابر خرید برای ۱۱ مولفه، RFP برای Vision | **انجام شد** — آپلود شد؛ RFP بی‌پاسخ مانده (به §9، آیتم باز O-1 مراجعه کنید) |
| ۳ | مدیریت پروژه | `week-03/README.md` — WBS، برد کانبان، بک‌لاگ محصول ۲۸ آیتمی؛ برد "KOMOD — Product Backlog & Sprint Board" (پروژه #۴) | **انجام شد، با یک اصلاح** — آپلود شد؛ خط جمع اشتباه است (§5.1)؛ ۲۷ Issue (بعد از هفته ۶) در ۲۹ نوامبر ۲۰۲۶ ساخته شدند — ۲۵ تا در Backlog، ۲ تا در Done (§7.3) |
| ۴ | انتخاب پروژه و استراتژی | `week-04/README.md` — امتیازدهی وزنی (KOMOD 4.55/5)، هم‌راستایی، SWOT، ۴ ماتریس ISP | **انجام شد، با یک اصلاح** — آپلود شد؛ جمع‌های اشتباه هفته ۳ را تکرار می‌کند (§5.2) |
| ۵ | امکان‌سنجی و BPP | `week-05/README.md` — منشور، PSS، امکان‌سنجی فنی + مالی، رای GO | **آپلود شد در ۲۹ نوامبر ۲۰۲۶** — اعداد در §4 تایید شدند؛ اصلاحات §5.3 قبل از آپلود اعمال نشدند، پس حالا اصلاحات پس از آپلود هستند (§5.4) |
| ۶ | استخراج نیازمندی‌ها | `week-06/README.md` — ۲۶ FR، ۱۲ NFR، مدل داده، معیارهای پذیرش، تصمیم PB-19/PB-24، فریز اسکوپ | **آپلود شد در ۲۹ نوامبر ۲۰۲۶** — تصمیم معلق PB-19/PB-24 گرفته شد؛ ردیابی کامل است (§6.1) |
| ۷ | مرور فاز برنامه‌ریزی / تست و جمع‌بندی | این سند | **این پیش‌نویس** — وقتی تایید و در `week-07/README.md` کامیت شود کامل می‌شود |

### ۲.۲ بررسی اسکوپ — آیا چیزی در هفته‌های ۱ تا ۶ بیرون از PSS هفته ۵ است؟

خروجی هر هفته با PSS (هفته ۵، §3) مقایسه شد. نتیجه: **هیچ آیتم خارج از اسکوپی اضافه نشده است.**

- همه نیازمندی‌های هفته ۶ به یک آیتم بک‌لاگ و یک خروجی PSS ردیابی می‌شوند (هفته ۶، §8)؛ هیچ FRای جریان پرداخت، فید اجتماعی، پرو مجازی، یا هیچ آیتم دیگری که PSS آن را خارج از اسکوپ فهرست کرده، معرفی نمی‌کند (هفته ۵، §3.4).
- تنها افزوده ظاهری — FR-11، خط دلیل یک‌خطی برای هر استایل — اسکوپ جدید نیست: همان PB-24 سابق است که داخل PB-13 منتقل شده (هفته ۶، §7.2).
- آیتم‌های به‌تعویق‌افتاده (اپ‌های نیتیو، پرو مجازی، اشتراک‌گذاری اجتماعی، آمار پوشیدن، فروشگاه آنلاین) در نیازمندی‌های هیچ هفته‌ای نیامده‌اند. آن‌ها به‌تعویق‌افتاده باقی می‌مانند، نه اینکه بی‌سروصدا اضافه شده باشند.

### ۲.۳ بررسی کامل بودن — آیا چیزی که مایل‌استون‌ها وعده داده بودند هنوز جا مانده؟

| وعده | وضعیت |
|---|---|
| هر هفته در README جدا، در پوشه خودش | برای هفته‌های ۱ تا ۶ برآورده شد (آپلود شده)؛ هفته ۷ پیش‌نویسی با همان الگوست |
| README ریشه به عنوان خلاصه فارسی پروژه | انجام شد — هفته‌های ۱ تا ۶ فهرست شده‌اند؛ خط آخرش هنوز می‌گوید هفته ۷ «در حال تکمیل» است. با آپلود هفته ۷ اصلاح می‌شود (§7.2) |
| برد کانبان با Issueهای برچسب‌خورده | **انجام شد در ۲۹ نوامبر ۲۰۲۶** — برد وجود دارد با هر ۲۷ Issue (۲۵ تا در Backlog، ۲ تا در Done)؛ به §7.3 مراجعه کنید |
| RFP ارسال‌شده / پاسخ‌داده‌شده | RFP نوشته شده (هفته ۲)؛ هیچ پاسخ وندوری ثبت نشده است. تست دقتی که RFP ممکن می‌کند یک وظیفه Impl-1 است، نه شکست فاز برنامه‌ریزی — اما یک وابستگی است (§9، O-1) |
| کاربران پایلوت (۳ تا ۵ کاربر واقعی قبل از Impl-2) | هنوز هیچ‌کدام نام برده نشده‌اند (هفته ۶، Q3). آیتم باز O-3 |
| تصمیم زبان رابط کاربری | گرفته نشده (هفته ۶، Q2). تصمیم برای مهتاب در همین مرور (§9، D-1) |

**رای مرور: فاز برنامه‌ریزی از نظر مدارک کامل است، با یک شکاف که هنگام آپلود بسته می‌شود — خط README ریشه (§7.2) — و سه تصمیم باز که به پیاده‌سازی منتقل می‌شوند (§9). Issueهای برد (§7.3) در ۲۹ نوامبر ۲۰۲۶ تکمیل شدند.**

---

## ۳. بازبینی استراتژی — در برابر هفته ۴

هفته ۴، §5.4 از هفته ۷ خواسته بود استراتژی را با هزینه‌های هفته ۵ و نیازمندی‌های هفته ۶ بازبینی کند. نتیجه: **استراتژی پابرجاست؛ هیچ‌چیز جابه‌جا نمی‌شود.**

| بررسی | نتیجه |
|---|---|
| انتخاب پروژه (هفته ۴، §2): KOMOD 4.55 در برابر فروشگاه 3.10 در برابر اپ اجتماعی 2.95 | بدون تغییر. در هفته‌های ۵ و ۶ هیچ گزینه جدیدی هزینه‌سنجی یا امتیازدهی نشد و اینجا هم هیچ گزینه‌ای پیشنهاد نمی‌شود |
| اهداف استراتژیک (دانش / خلاقیت / تصمیم‌گیری) | هر سه هنوز پوشش داده می‌شوند. حذف PB-24 هیچ هدفی را حذف نمی‌کند: توضیح به صورت FR-11 داخل PB-13 باقی مانده، پس معیار اندازه‌گیری تصمیم‌گیری «نمره Wardrobe Value برای هر آیتم بررسی‌شده نمایش داده می‌شود» دست‌نخورده است. یک اصلاح: هفته ۴، §3.2 در ردیف تصمیم‌گیری PB-24 را جزو قابلیت‌های پشتیبان فهرست می‌کند — بعد از هفته ۶ باید بخواند «PB-23؛ توضیح به صورت FR-11 در PB-13» (§5.2) |
| SWOT (هفته ۴، §3.3) | بدون تغییر، جز اینکه S2 حالا می‌خواند «19 آیتم Must، 72 امتیاز» به جای «17 آیتم Must، 63 امتیاز» (§5.2). W2 (هنوز کاربر واقعی نداریم) و W3 (دقت بینایی اثبات‌نشده) هنوز بازند — هر دو با تست‌های §6 بررسی می‌شوند، نه با برنامه‌ریزی دوباره |
| شبکه استراتژیک مک‌فارلن (هفته ۴، §4.1) | بدون تغییر. هیچ سیستمی ربع عوض نمی‌کند: هزینه‌های نقدی هفته ۵ آن‌قدر کوچک‌اند که جایگاه استراتژیک یک سیستم را تغییر نمی‌دهند (هفته ۵، §9.1) |
| ماتریس ارزش در برابر هزینه (هفته ۴، §4.2) | بدون تغییر، با هزینه‌های هفته ۵ در ستون هزینه (هفته ۵، §9.1). My Closet هنوز گران‌ترین اپیک است، Smart Shopping هنوز ارزان‌ترین اپیک با ارزش بالاست؛ هیچ‌چیز وارد «ارزش پایین / هزینه بالا» نمی‌شود. تغییر هفته ۶ (۳- امتیاز در Impl-4) آن‌قدر کوچک است که هیچ اپیکی را جابه‌جا نمی‌کند |
| هم‌راستایی کسب‌وکار–فناوری اطلاعات (هفته ۴، §4.3) و اولویت‌بندی اپیک‌ها (هفته ۴، §4.4) | بدون تغییر. ترتیب اپیک‌ها همان است؛ Style Profile حالا ۱ آیتم / ۵ امتیاز است به جای ۲ آیتم / ۸ امتیاز، که جایگاهش به عنوان آخرین اپیک را تقویت می‌کند، نه تضعیف |
| شکاف‌های هم‌راستایی (هفته ۴، §5.3) | **بسته شد.** هر دو آیتم علامت‌خورده در هفته ۶ تصمیم‌گیری شدند: PB-19 نگه داشته شد، محدودشده (هفته ۶، §7.1)؛ PB-24 به عنوان آیتم مستقل حذف و در PB-13 ادغام شد (هفته ۶، §7.2). هیچ شکاف هم‌راستایی بازی باقی نمانده است |

---

## ۴. بازبینی امکان‌سنجی — در برابر هفته ۵

### ۴.۱ دو شرط GO (هفته ۵، §7)

| شرط | وضعیت در هفته ۷ |
|---|---|
| ۱. اجرای تست دقت RFP در Impl-1؛ تعویض ارائه‌دهنده بینایی اگر دسته‌بندی <85% یا رنگ <80% باشد | **باز — هنوز اجرا نشده.** هیچ کدی وجود ندارد و هیچ پاسخ وندوری ثبت نشده است. این تست T-02 در §6.3 و اولین وظیفه Impl-1 (§8) است. رای دقیقاً همان‌طور که هفته ۵ نوشته بود، مشروط به آن باقی می‌ماند |
| ۲. فریز اسکوپ بعد از هفته ۶؛ هیچ قابلیت جدیدی بعد از هفته ۶ به عنوان Must وارد نمی‌شود | **برآورده شد.** در هفته ۶، §7.3 ثبت شده است. هر ایده جدید بعد از این نقطه یک درخواست تغییر است که در همین مرور یا بعداً تصمیم‌گیری می‌شود (§9) — بی‌سروصدا اضافه نمی‌شود |

### ۴.۲ آیا تغییرات هفته ۶ روی اعداد هفته ۵ اثر می‌گذارند؟

تنها تغییری که هفته ۶ در ورودی‌های هفته ۵ می‌دهد بک‌لاگ است: ۲۸ آیتم / ۱۰۱ امتیاز → **۲۷ آیتم / ۹۸ امتیاز** (۳- امتیاز، PB-24 حذف شد). اثر بر امکان‌سنجی:

- **هزینه‌های نقدی: بدون تغییر.** بودجه ۹۰۰ دلاری (هفته ۵، §2.6، §6.2) نقدی است، نه امتیازی. حذف ۳ امتیاز کار هیچ هزینه نقدی را تغییر نمی‌دهد، پس NPV (+$10,436.68)، ROI (1,455.6%)، دوره بازگشت (سال ۱) و نقطه سر به سر (۸ کاربر) همه بدون تغییرند.
- **حساسیت نیروی کار (هفته ۵، §6.5): کمی بهتر می‌شود.** ۹۸ امتیاز × ~۴ ساعت ≈ ۳۹۲ ساعت × ۸ دلار/ساعت = **۳٬۱۳۶ دلار** (قبلاً ۳٬۲۳۲ دلار برای ۱۰۱ امتیاز بود). NPV با نیروی کار محاسبه‌شده **+$7,300.68** می‌شود (قبلاً +$7,204.68) و ROI با نیروی کار **246.9%** (قبلاً 238.8%). نتیجه بدون تغییر است: نتیجه به نیروی کار رایگان وابسته نیست. این اصلاح متعلق به پیش‌نویس هفته ۵ قبل از آپلود است (§5.3).
- **امکان‌سنجی فنی: بدون تغییر.** هیچ معیار Medium (T2 دقت بینایی، T5 ظرفیت تک‌نفره) رتبه‌اش عوض نمی‌شود؛ T5 کمی بهتر می‌شود (۳ امتیاز کمتر در Impl-4، فضای خالی بیشتر در انتها).
- **امکان‌سنجی زمانی: بدون تغییر.** آیتم‌های Must (۷۲ امتیاز) هنوز تا پایان Impl-3 تمام می‌شوند؛ Impl-4 حالا ۱۶ امتیاز است به جای ۱۹، یعنی فضای خالی بیشتر، نه کمتر.

**رای امکان‌سنجی در هفته ۷: GO پابرجاست، با شرط ۱ که هنوز باز است.** اگر تست دقت Impl-1 رد شود، رای همان موقع دوباره باز می‌شود — نه حالا، و نه بی‌سروصدا.

---

## ۵. اصلاحات — تطبیق هفته‌های ۳ تا ۵

### ۵.۱ هفته ۳ — چه چیزی اشتباه است و چه چیزی درست است

هفته ۵، §9.1 این را پیدا کرد؛ هفته ۷ جدول هفته ۳ را سطر به سطر دوباره شمرد و تایید می‌کند. جدول داده اصلی است؛ خط‌های جمع اشتباه‌اند. در هفته ۳، §3.4 سطرهای اپیک خودشان از قبل درست جمع می‌شوند — Must هر اپیک 7 + 6 + 3 + 1 + 2 + 0 = **19**، امتیاز اپیک‌ها 23 + 26 + 20 + 11 + 13 + 8 = **101** — فقط سطر جمع با سطرهای خودش ناسازگار است.

| مکان در هفته ۳ | آن‌طور که نوشته شده (اشتباه) | درست |
|---|---|---|
| §3.2، خط جمع (خط 153) | ۲۸ آیتم · Must 17 · Should 8 · Could 3 · ۱۰۰ امتیاز (Must 63، Should 28، Could 9) | ۲۸ آیتم · Must **19** · Should **7** · Could **2** · **۱۰۱** امتیاز (Must **72**، Should **23**، Could **6**) — قبل از هفته ۶ |
| §3.4، سطر جمع | ۲۸ آیتم · Must 17 · ۱۰۰ امتیاز | ۲۸ آیتم · Must **19** · **۱۰۱** امتیاز — قبل از هفته ۶؛ بعد از هفته ۶: **۲۷** آیتم · Must **19** · **۹۸** امتیاز (Style Profile ۸ → **۵** امتیاز، PB-24 حذف شد) |
| §5.2، جدول اسپرینت + متن | Impl-1 23 امتیاز؛ Impl-4 23 امتیاز؛ «جمع پیاده‌سازی: 100 امتیاز»؛ «آیتم‌های Must (63 امتیاز) تا Impl-3 تمام می‌شوند» | Impl-1 **24** امتیاز؛ Impl-4 **19** امتیاز قبل از هفته ۶، **۱۶** امتیاز بعد از آن؛ جمع **۱۰۱** امتیاز قبل از هفته ۶، **۹۸** امتیاز بعد از آن (جمع Impl ۹۴ امتیاز + ۴ امتیاز برنامه‌ریزی برای PB-01/PB-02)؛ آیتم‌های Must **۷۲** امتیاز تا Impl-3 تمام می‌شوند |

### ۵.۲ هفته ۴ — چه چیزی اشتباه است و چه چیزی درست است

هفته ۴ خط جمع هفته ۳ را تکرار کرده، پس همان اصلاح اعمال می‌شود:

| مکان در هفته ۴ | آن‌طور که نوشته شده (اشتباه) | درست |
|---|---|---|
| §3.3، نقطه قوت S2 در SWOT | «MVP کوچک و قابل ساخت است (17 آیتم Must، 63 امتیاز)» | **19 آیتم Must، 72 امتیاز** |
| §5.1، بیانیه استراتژی | «ما یک MVP از 17 آیتم Must (63 امتیاز) تحویل می‌دهیم» | **19 آیتم Must (72 امتیاز)** |
| §5.2، جدول خلاصه | «WBS، بک‌لاگ ۲۸ آیتمی (100 امتیاز)» | بک‌لاگ ۲۸ آیتمی (**۱۰۱** امتیاز) قبل از هفته ۶؛ **بک‌لاگ ۲۷ آیتمی (۹۸ امتیاز)** بعد از هفته ۶ |
| §5.3، خط پایانی | «MVP (63 امتیاز) کاملاً هم‌راستاست» | MVP (**۷۲** امتیاز) کاملاً هم‌راستاست. «بقیه ۲۶ آیتم حداقل به یک هدف نگاشت می‌شوند» ۲۶ باقی می‌ماند — بعد از هفته ۶ حساب این است: ۲۶ آیتم نگاشت‌شده + PB-19 (نگه داشته‌شده، محدودشده) = ۲۷ |
| §3.2، ردیف تصمیم‌گیری | PB-24 را جزو قابلیت‌های پشتیبان فهرست می‌کند | حذف PB-24؛ توضیح به صورت **FR-11 داخل PB-13** باقی می‌ماند (هفته ۶، §7.2) |

### ۵.۳ هفته ۵ — اصلاحاتی که قرار بود در پیش‌نویس قبل از آپلود انجام شوند

هفته ۵ در ۲۹ نوامبر ۲۰۲۶ **بدون** این اصلاحات آپلود شد (در گیت‌هاب تایید شد: فایل آپلودشده هنوز می‌گوید «101 story points»، «28 items»، Impl-4 «(19 pts)»، PB-24 به عنوان آیتم Could، و نیروی کار «$3,232»). پس آن‌ها حالا اصلاحات پس از آپلود هستند، که باید همراه با اصلاحات هفته‌های ۳ و ۴ به صورت کامیت اصلاحی اعمال شوند (§5.4، گزینه (a)) — یا اگر مهتاب گزینه (b) را انتخاب کند، اینجا به عنوان اصلاحیه ثبت شوند:

| مکان در هفته ۵ | اصلاح |
|---|---|
| §2.1، خط پیاده‌سازی | «101 story points» → **98 امتیاز** (۲۷ آیتم، بعد از هفته ۶)؛ یادداشت ارجاع به §9.1 حفظ شود |
| §2.3، هدف O6 | «a reviewed backlog of 28 items» → **27 آیتم** |
| §2.7، مایل‌استون‌ها | Impl-4 «(19 pts)» → **(16 pts)** |
| §3.2، خروجی D6 | «Style Profile (PB-23–PB-24)» → **«Style Profile (PB-23 only)»**؛ یادداشتی اضافه شود که توضیح به صورت FR-11 زیر D3/PB-13 قرار دارد |
| §3.3، اسکوپ | «The 2 Could items (6 points: PB-19 and PB-24)» → **«The 1 Could item (3 points: PB-19 only)»** |
| §3.5، یادداشت‌های اسکوپ | تصمیم PB-19/PB-24 دیگر معلق نیست: PB-19 نگه داشته شد، محدودشده، PB-24 حذف و در PB-13 ادغام شد (هفته ۶، §7) |
| §5، معیار T5 | «101 points over 4 sprints» و «Could items (PB-19, PB-24) are the buffer» → **98 امتیاز**؛ بافر حالا **فقط PB-19** است |
| §6.5، ردیف حساسیت نیروی کار | «101 points × ~4 hours ≈ 404 hours × $8/hour = $3,232 … NPV +$7,204.68 (ROI 238.8%)» → **«98 points × ~4 hours ≈ 392 hours × $8/hour = $3,136 … NPV +$7,300.68 (ROI 246.9%)»** |
| §7، شرط ۲ / §8، ریسک F6 | یادداشت شود که فریز حالا ثبت شده است (هفته ۶، §7.3) — شرط ۲ برآورده شده، شرط ۱ باز است (§4.1) |

### ۵.۴ اصلاحات چطور اعمال می‌شوند — و چه چیزی انجام نمی‌شود

- **هفته‌های ۳ و ۴ از قبل آپلود شده‌اند. اینجا بی‌سروصدا ویرایش نمی‌شوند.** اصلاحات بالا سند اصلاحیه هفته ۷ هستند. اعمال آن‌ها یعنی یا (a) یک کامیت اصلاحی کوچک به `week-03/README.md` و `week-04/README.md` که فقط خط‌های جمع فهرست‌شده در §5.1–§5.2 را تغییر می‌دهد، یا (b) دست‌نخورده گذاشتن فایل‌های آپلودشده و اینکه همین سند هفته ۷ سند اصلاحیه باشد. مهتاب / استاد تصمیم می‌گیرند؛ توصیه پیش‌فرض (a) است، چون بازبینی‌کننده‌ای که فقط هفته ۳ را بخواند در غیر این صورت جمع‌های اشتباه را کپی می‌کند. به هر حال، اصلاح صریح و تاریخ‌دار است — هرگز یک ویرایش بی‌سروصدا نیست.
- **هفته ۵ بدون اصلاحات §5.3 آپلود شد.** متن آپلودشده‌اش هنوز اعداد قدیمی را دارد (۱۰۱ امتیاز، ۲۸ آیتم، Impl-4 ۱۹ امتیاز، PB-24 به عنوان آیتم Could، نیروی کار ۳٬۲۳۲ دلار). اعمال §5.3 حالا یعنی یک کامیت اصلاحی به `week-05/README.md` آپلودشده (و برگرداندن خط وضعیت «Draft — awaiting approval» آن به آپلودشده، مثل هفته ۶). هفته ۷ به هر حال اصلاحات را ثبت می‌کند، پس اگر مهتاب ترجیح دهد هفته ۵ دست‌نخورده بماند چیزی از دست نمی‌رود — اما بازبینی‌کننده‌ای که فقط هفته ۵ را بخواند در غیر این صورت جمع‌های اشتباه را کپی می‌کند.
- **هفته ۶ به هیچ اصلاح جمعی نیاز ندارد.** §2 آن از قبل از ارقام شمرده‌شده سطر به سطر و جمع‌های پس از تصمیم استفاده می‌کند (۲۷ آیتم / ۹۸ امتیاز).

---

## ۶. پلن تست

### ۶.۱ تست‌های اجرا‌شده در هفته ۷ (بررسی مدارک) — نتایج

| # | تست بررسی | در برابر | نتیجه |
|---|---|---|---|
| R-01 | هر FR به یک آیتم بک‌لاگ و یک خروجی PSS ردیابی می‌شود؛ هر آیتم بک‌لاگ (به جز PB-24 حذف‌شده) یک FR یا معیار پذیرش دارد | هفته ۶، §8 | **قبول** — بررسی پوشش در هفته ۶، §8 تایید شد؛ در این مرور دوباره بررسی شد |
| R-02 | هر نیازمندی Must به یک آیتم بک‌لاگ Must نگاشت می‌شود | هفته ۶، §8 | **قبول** — نه FR یتیم، نه PB گسترش‌نیافته |
| R-03 | جمع‌های بک‌لاگ سطر به سطر دوباره شمرده شدند (جدول هفته ۳، §3.4 سطرهای اپیک هفته ۳، هفته ۶ §2) | هفته‌های ۳، ۶ | **قبول با اصلاحات** — خط‌های جمع اشتباه، جدول‌ها درست؛ اصلاحات در §5 |
| R-04 | بررسی اسکوپ: هیچ نیازمندی با PSS هفته ۵ در تضاد نیست | هفته ۵، §3 | **قبول** — §2.2 |
| R-05 | بازبینی استراتژی: امتیازدهی، SWOT، ماتریس‌های ISP در برابر هزینه‌های هفته ۵ و نیازمندی‌های هفته ۶ | هفته ۴ | **قبول** — §3؛ هیچ‌چیز جابه‌جا نمی‌شود |
| R-06 | بازبینی امکان‌سنجی: شرایط GO هفته ۵ و اعداد آن در برابر بک‌لاگ هفته ۶ | هفته ۵، §7 | **قبول، شرط ۱ باز است** — §4؛ NPV/ROI بدون تغییر، حساسیت نیروی کار بهتر شد (§4.2) |

### ۶.۲ رویکرد تست برای پیاده‌سازی

- **سطوح:** (۱) تست RFP/وندور — تست دقت ۱۰۰ تصویری، تا جای ممکن توسط خودمان اجرا می‌شود (هفته ۲، RFP §8)؛ (۲) تست‌های API/واحد — PB-25، یک دستور، از Impl-1 به بعد هر اسپرینت اجرا می‌شود، تست ناموفق انتشار را متوقف می‌کند؛ (۳) تست‌های سیستمی — کیس‌های T-01 تا T-20 زیر، در برابر MVP مستقرشده در اسپرینت نام‌برده اجرا می‌شوند؛ (۴) تست پذیرش کاربر / پایلوت — ۳ تا ۵ کاربر واقعی، قبل از Impl-2 برای جریان آپلود (T-19) و دوباره در Impl-4 برای سفر کامل (T-20).
- **داده تست:** یک کمد تست ۵۰ لباسی (هفته ۵، O1)؛ داده بذر ۲۰+ لباس (هفته ۳، §2.2)؛ مجموعه دقت ۱۰۰ تصویری با دسته‌بندی + رنگ اصلیِ مشخص برای هر تصویر (هفته ۲، RFP)؛ یک حساب کاربر پایلوت برای هر تست‌کننده، هر کدام با کمد خودش — تست‌کننده‌ها هرگز کمدشان را با هم به اشتراک نمی‌گذارند.
- **قانون قبولی/ردی:** یک تست فقط در برابر آستانه گفته‌شده‌اش قبول می‌شود (مثلاً ≥85%، ≤3 ثانیه، دقیقاً ۳ استایل). «به نظر درست می‌رسد» قبولی نیست. یک تست ناموفق با شناسه نیازمندی‌ای که می‌شکند و اسپرینت اصلاح ثبت می‌شود — تا وقتی اصلاح نرسیده دوباره اجرا نمی‌شود.
- **چه چیزی اینجا تست نمی‌شود:** تست بار فراتر از ۵۰ لباس، جریان‌های پرداخت (هیچ پرداختی وجود ندارد)، و اپ‌های نیتیو (هیچ اپ نیتیوی وجود ندارد). اگر پایلوت از ۲۰۰ کاربر بیشتر شود، NFR-01 در آن حجم به عنوان درخواست تغییر دوباره تست می‌شود.

### ۶.۳ کیس‌های تست سیستمی (برنامه‌ریزی‌شده — هنوز اجرا نشده)

| # | تست | نیازمندی | داده / مراحل تست | معیار قبولی | اجرا در |
|---|---|---|---|---|---|
| T-01 | دیجیتالی کردن یک کمد واقعی | FR-04 تا FR-06، NFR-07 | کمد تست ۵۰ لباسی را آپلود کنید، یک عکس برای هر لباس؛ هر جا پرسیده شد تایید کنید | ≥90% دیجیتالی‌شده؛ دسته‌بندی ≥85%، رنگ اصلی ≥80% روی مجموعه ۱۰۰ تصویری؛ هیچ حدس تاییدنشده هوش مصنوعی به عنوان واقعیت ذخیره نشود | Impl-1 |
| T-02 | تست دقت RFP (وندور) | NFR-07، FR-05 | مجموعه ۱۰۰ تصویری را به ارائه‌دهنده Vision بفرستید (یا خودمان اجرا کنیم)؛ دسته‌بندی + رنگ اصلی را امتیازدهی کنید | دسته‌بندی ≥85%، رنگ ≥80%؛ پایین‌تر از آستانه → تعویض ارائه‌دهنده (هفته ۵، شرط ۱) | Impl-1 |
| T-03 | جریان تایید | FR-06، NFR-04 | لباسی با یک فیلد کم‌اطمینان آپلود کنید | حداکثر ۳ سوال تایید کوتاه؛ انتخاب‌ها، نه متن آزاد؛ گزینه «دیگر» مجاز است | Impl-1 |
| T-04 | خطاهای آپلود | FR-04، NFR-03 | یک فایل غیرتصویری آپلود کنید؛ یک فایل >5 مگابایت آپلود کنید؛ بدون اتصال آپلود کنید | هر کدام با پیام واضح به‌صورت آشکار خطا می‌دهند؛ هیچ‌چیز بی‌سروصدا ذخیره نمی‌شود | Impl-1 |
| T-05 | گرید کمد و فیلترها | FR-07، NFR-01، NFR-06 | ۵۰ لباس بارگذاری‌شده؛ فیلتر بر اساس رنگ، فصل، دسته‌بندی، به‌تنهایی و ترکیبی | گرید ≤3 ثانیه برای ۵۰ لباس؛ تعداد تطبیق نمایش داده شود؛ یک لباس در <10 ثانیه پیدا شود | Impl-2 |
| T-06 | مشاهده، ویرایش، حذف یک لباس | FR-08، FR-02 | همه فیلدهای یک لباس را ویرایش کنید؛ لباس دیگری را حذف کنید؛ تصویر Cloudinary و ورودی‌های پلنر آن را بررسی کنید | ویرایش فوراً ذخیره می‌شود؛ حذف تصویر را حذف می‌کند، ورودی‌های پلنر را حذف می‌کند، استایل‌های ذخیره‌شده را ناقص علامت می‌زند (نه حذف) | Impl-2 |
| T-07 | درخواست استایل به زبان ساده | FR-09، FR-10 | درخواست کنید «برای فردا در دانشگاه، شیک و راحت»؛ همچنین یک درخواست خالی و یک درخواست نامشخص بفرستید | دقیقاً ۳ استایل متفاوت و کامل؛ هر آیتم در کمد وجود دارد؛ درخواست خالی/نامشخص یک سوال شفاف‌ساز می‌گیرد، نه یک حدس | Impl-2 |
| T-08 | خط دلیل روی هر استایل | FR-11 | همه استایل‌های T-07 را بررسی کنید | هر استایل یک خط دلیل تاییدشده دارد؛ هیچ استایلی بدون آن نمایش داده نمی‌شود | Impl-2 |
| T-09 | تعویض یک آیتم | FR-12 | از روی کارت استایل، کفش‌ها را جایگزین کنید | فقط همان آیتم عوض می‌شود؛ جایگزین از کمد است، همان جایگاه، تاییدشده؛ بازگشت (undo) اصل را برمی‌گرداند | Impl-3 |
| T-10 | پیشنهادهای آگاه از زمینه | FR-13 | سه روز پشت سر هم درخواست استایل بدهید؛ درخواستی بدون زمینه قابل‌استفاده بدهید | هیچ ترکیبی از ۳ روز گذشته بدون پرسیدن تکرار نمی‌شود؛ درخواست بدون زمینه هنوز ۳ استایل برمی‌گرداند؛ هیچ آب‌وهوای ساخته‌شده‌ای نیست | Impl-3 |
| T-11 | ذخیره استایل محبوب | FR-14 | یک استایل را ذخیره، فهرست، دوباره باز و از حالت ذخیره خارج کنید | ذخیره با یک ضربه؛ خارج کردن از حالت ذخیره لباس‌ها را حذف نمی‌کند | Impl-2 |
| T-12 | پلنر هفتگی | FR-15، FR-16 | استایل‌ها را روی تقویم ۷ روزه بگذارید، جابه‌جا کنید، حذف کنید؛ همان شلوار را دو بار در ۳ روز برنامه‌ریزی کنید | یک جایگاه در هر روز؛ روز خالی یک جایگاه خالی نشان می‌دهد، نه خطا؛ تکرار قبل از ذخیره یک هشدار نام‌برده نشان می‌دهد و باز هم اجازه ذخیره می‌دهد | Impl-3 |
| T-13 | یادآور ۴۰ روزه | FR-17 | لباسی با lastWornAt بیش از ۴۰ روز (یا هرگز پوشیده‌نشده) | در پلنر با ۳ ایده استایل جدید ظاهر می‌شود؛ فقط داخل اپ + ایمیل اختیاری؛ بدون اعلان پوش، بدون سرویس جدید؛ قابل رد کردن | Impl-4 |
| T-14 | گزارش شکاف | FR-18 | یک کمد واقعی با یک شکاف مشخص (مثلاً بدون پالتوی گرم) | گزارش ارزشمندترین شکاف را اول نام می‌برد، از روی کمد واقعی | Impl-3 |
| T-15 | نمره Wardrobe Value | FR-19 | به محصولی که ≥3 ترکیب اضافه می‌کند و محصولی که هیچ ترکیبی اضافه نمی‌کند نمره بدهید | نمره ۰ تا ۱۰۰؛ پرکننده شکاف نمره بالاتری می‌گیرد؛ محاسبه در یک خط قابل توضیح است | Impl-3 |
| T-16 | هشدار تکراری | FR-20 | محصولی شبیه به دو بلیزر موجود را در نظر بگیرید (همان دسته‌بندی + رنگ نزدیک) | هشدار لباس‌های مشابه را نام می‌برد؛ هرگز خرید را مسدود نمی‌کند | Impl-3 |
| T-17 | یادگیری Style Profile | FR-21 | چند استایل را در یک رنگ/سبک ذخیره کنید، بعد استایل‌های جدید درخواست کنید | پروفایل رنگ‌ها/سبک‌های یادگرفته‌شده را نشان می‌دهد؛ کاربر می‌تواند آن‌ها را اصلاح کند؛ کاربر جدید بدون سابقه هنوز ۳ استایل می‌گیرد | Impl-4 |
| T-18 | احراز هویت و حریم خصوصی | FR-01 تا FR-03، NFR-08 | ثبت‌نام، تایید، ورود/خروج، بازنشانی رمز؛ تلاش برای باز کردن URL عکس و رکورد لباس کاربر دیگر؛ حذف حساب | فقط دسترسی مالک؛ حدس مستقیم URL چیزی برنمی‌گرداند؛ HTTPS؛ حذف همه داده کاربر را حذف می‌کند | Impl-1 (احراز هویت)، Impl-4 (بررسی کامل) |
| T-19 | تست گوشی + آپلود پایلوت | FR-25، NFR-05، FR-04 | ۳ تا ۵ کاربر پایلوت لباس‌های خودشان را روی یک گوشی واقعی آپلود می‌کنند (آیفون مالک هم شامل می‌شود) | آپلود، گرید، فیلترها و کارت‌های استایل همه روی گوشی قابل‌استفاده‌اند؛ بدون دسکتاپ، ماوس، یا اسکرول افقی | قبل از Impl-2 (جریان آپلود)؛ Impl-2 (بررسی کامل گوشی) |
| T-20 | دمو سرتاسری (پذیرش) | FR-01 تا FR-26 (Must) | یک کاربر واقعی: ثبت‌نام → آپلود → تایید → مرور → درخواست → ذخیره محبوب → برنامه‌ریزی هفته → استقرار از `main` | سفر کامل سرتاسری روی دموی مستقرشده کار می‌کند؛ تست‌های API (FR-23) از یک دستور قبول می‌شوند؛ هزینه نقدی ≤10 دلار/ماه | Impl-4 |

### ۶.۴ معیارهای خروج تست (وقتی تست «تمام» است)

- همه کیس‌های تست Must (T-01 تا T-08، T-11، T-12، T-15، T-18، T-20) قبول می‌شوند؛ هر کیس Should/Could ناموفق یا اصلاح می‌شود یا به عنوان محدودیت شناخته‌شده با آیتم بک‌لاگش ثبت می‌شود، که به همان ترتیب حذف می‌شود (اول Could — PB-19 — بعد Should).
- تست دقت RFP (T-02) قبول می‌شود یا ارائه‌دهنده عوض و دوباره تست می‌شود — یک T-02 ناموفق کار استایلستی را که به آن وابسته است متوقف می‌کند.
- تست پایلوت (T-19) با حداقل ۳ کاربر واقعی انجام شده باشد، یا جایگزین ثبت شود: اعتبارسنجی فقط روی کمد خود مالک، با محدودیت گفته‌شده در دمو.

---

## ۷. خروجی‌های تجمیع‌شده — فاز برنامه‌ریزی به صورت ارائه‌شده

### ۷.۱ فهرست نهایی

| # | خروجی | مکان | وضعیت در هفته ۷ |
|---|---|---|---|
| ۱ | هفته ۱ — محیط و SDLC | `week-01/README.md` | آپلود شد |
| ۲ | هفته ۲ — تامین نرم‌افزار + RFP | `week-02/README.md`، `week-02/RFP.md` | آپلود شد |
| ۳ | هفته ۳ — WBS، کانبان، بک‌لاگ محصول | `week-03/README.md` | آپلود شد؛ اصلاحیه در §5.1 |
| ۴ | هفته ۴ — انتخاب و استراتژی | `week-04/README.md` | آپلود شد؛ اصلاحیه در §5.2 |
| ۵ | هفته ۵ — امکان‌سنجی و BPP | `week-05/README.md` | آپلود شد در ۲۹ نوامبر ۲۰۲۶؛ اصلاحات §5.3 در انتظار (§5.4) |
| ۶ | هفته ۶ — نیازمندی‌ها | `week-06/README.md` | آپلود شد در ۲۹ نوامبر ۲۰۲۶ |
| ۷ | هفته ۷ — مرور فاز، پلن تست، پلن پیاده‌سازی | `week-07/README.md` (این سند) | پیش‌نویس — آپلود با تایید |
| ۸ | README ریشه — خلاصه فارسی پروژه | `README.md` | آپلود شد؛ هفته‌های ۱ تا ۶ فهرست شده‌اند، خط هفته ۷ برای اصلاح (§7.2) |
| ۹ | برد کانبان | GitHub Projects #4 | انجام شد در ۲۹ نوامبر ۲۰۲۶ — ۲۷ Issue ساخته شد، ۲۵ تا در Backlog، ۲ تا در Done (§7.3) |
| ۱۰ | اصول ریپازیتوری | `.gitignore`، `LICENSE` (MIT) | آپلود شد (هفته ۱) |

### ۷.۲ اصلاح README ریشه

بخش آخر آن هفته‌های ۱ تا ۶ را فهرست می‌کند و هنوز می‌گوید هفته ۷ «در حال تکمیل» است. وقتی هفته ۷ تایید شد، آن بخش را به‌روز کنید تا هر هفت هفته را به صورت کامل فهرست کند، با هفته ۷ که مثل هفته‌های ۱ تا ۶ لینک شده باشد. این کار را در همان دور آپلود هفته ۷ انجام دهید، نه به صورت یک ویرایش جداگانه بی‌سروصدا. خط‌های وضعیت هفته‌های ۵ و ۶ آپلودشده («Draft — awaiting Mahtab's approval before upload») هم باید در همان دور به آپلودشده برگردند.

### ۷.۳ برد کانبان — تنظیمات باقی‌مانده

**انجام شد در ۲۹ نوامبر ۲۰۲۶:** هر **۲۷ Issue** ساخته شد — PB-24 هرگز ساخته نشد. PB-01 و PB-02 در Done هستند؛ ۲۵ تای دیگر در Backlog هستند.

- **PB-01، PB-02 → Done** (ریپازیتوری و برد از قبل وجود دارند).
- **بقیه ۲۵ آیتم → Backlog**، برچسب‌خورده بر اساس اپیک، نوع و اولویت (هفته ۳، §4.4).
- PB-19 در Backlog به عنوان تنها آیتم Could و اولین حذف اگر Impl-4 وقت کم بیاورد باقی می‌ماند.

### ۷.۴ اعداد نهایی (بعد از هفته ۶، در این مرور تایید شد)

- **بک‌لاگ: ۲۷ آیتم / ۹۸ امتیاز** — Must ۱۹ آیتم / ۷۲ امتیاز، Should ۷ آیتم / ۲۳ امتیاز، Could ۱ آیتم / ۳ امتیاز (فقط PB-19).
- **پیاده‌سازی: ۹۴ امتیاز** در Impl-1 تا Impl-4، به اضافه ۴ امتیاز برنامه‌ریزی (PB-01، PB-02) = جمع ۹۸.
- **بودجه: ۹۰۰ دلار نقدی** (هفته ۵، §2.6)؛ **NPV +$10,436.68، ROI 1,455.6%، بازگشت سال ۱، نقطه سر به سر ۸ کاربر** (هفته ۵، §6) — بدون تغییر در اثر هفته ۶.
- **اسکوپ: فریز شده بعد از هفته ۶** (هفته ۶، §7.3). هیچ‌چیز جدیدی بدون یک درخواست تغییر ثبت‌شده به عنوان Must وارد نمی‌شود.

---

## ۸. پلن پیاده‌سازی — Impl-1 تا Impl-4

### ۸.۱ پلن اسپرینت (جمع ۹۸ امتیاز)

| اسپرینت | هدف | آیتم‌های بک‌لاگ | امتیاز | معیارهای خروج |
|---|---|---|---|---|
| Impl-1 — برش عمودی | یک لباس سرتاسری | PB-03، PB-04، PB-05، PB-06، PB-07، PB-28 | ۲۴ | آپلود → تشخیص → تایید → کمد برای یک کاربر واقعی کار می‌کند؛ تست دقت RFP (T-02) قبول می‌شود یا ارائه‌دهنده عوض می‌شود؛ احراز هویت کار می‌کند (T-18، بخشی) |
| Impl-2 — کمد و استایلست | مرور، فیلتر، پرسیدن، ذخیره | PB-08، PB-09، PB-10، PB-11، PB-12، PB-13، PB-16، PB-27 | ۲۵ | ۳ استایل از یک کمد واقعی؛ محبوب‌ها ذخیره می‌شوند؛ تست گوشی قبول می‌شود (T-19)؛ کاربران پایلوت جریان آپلود را قبل از این اسپرینت تست کرده‌اند (هفته ۵، §3.7) |
| Impl-3 — پلنر و خرید | برنامه‌ریزی و خرید هوشمندانه | PB-14، PB-15، PB-17، PB-18، PB-20، PB-21، PB-22 | ۲۹ | تقویم هفتگی کار می‌کند؛ گزارش شکاف و نمره Wardrobe Value نمایش داده می‌شوند؛ هشدار تکراری کار می‌کند |
| Impl-4 — پروفایل، پرداخت و انتشار | یادگیری، تست، انتشار | PB-19، PB-23، PB-25، PB-26 | ۱۶ | تست‌های API از یک دستور قبول می‌شوند؛ دمو از `main` مستقر می‌شود؛ Style Profile از استایل‌های ذخیره‌شده یاد می‌گیرد؛ یادآور ۴۰ روزه کار می‌کند (یا PB-19 اول حذف می‌شود اگر وقت کم بیاید) |
| برنامه‌ریزی (هفته‌های ۱ تا ۳) | ریپازیتوری، برد | PB-01، PB-02 | ۴ | از قبل انجام شده |
| **جمع** | | **۲۷ آیتم** | **۹۸** | |

### ۸.۲ وابستگی‌ها و مسیر بحرانی (از هفته ۳، §6.1)

مدل داده (PB-03) → Garments API → Vision (PB-06) → الگوریتم استایلست (PB-13) → رابط کاربری استایلست → انتشار (PB-26). هیچ‌چیز در Impl-2 قبل از اینکه برش عمودی Impl-1 کار کند شروع نمی‌شود؛ پلنر (Impl-3) به کمد و داده استایل استایلست نیاز دارد؛ Style Profile (Impl-4) به استایل‌های ذخیره‌شده برای یادگیری نیاز دارد، پس به عمد آخر است، نه تصادفی.

### ۸.۳ اگر یک اسپرینت عقب بیفتد

به این ترتیب حذف کنید، و فقط به این ترتیب: **Could (PB-19) → آیتم‌های Should → هرگز یک آیتم Must.** آیتم‌های Must تا پایان Impl-3 تمام می‌شوند، پس Impl-4 به عمد فضای خالی است. بعد از Impl-1، امتیازهای برنامه‌ریزی‌شده را با امتیازهای تکمیل‌شده مقایسه کنید و اسپرینت‌های باقی‌مانده را دوباره تخمین بزنید (هفته ۳، §5.2، یادداشت سرعت) — برای جبران عقب‌ماندگی اسکوپ اضافه نکنید.

### ۸.۴ سه اقدام اول بعد از هفته ۷

1. ~~ساختن ۲۷ Issue برد (§7.3) و انتقال PB-01/PB-02 به Done.~~ **انجام شد در ۲۹ نوامبر ۲۰۲۶** (§7.3).
2. ارسال / پیگیری RFP (هفته ۲) و اجرای تست دقت ۱۰۰ تصویری (T-02) — این تست دروازه همه چیزی است که استایلست به آن وابسته است.
3. نام بردن ۳ تا ۵ کاربر پایلوت (آیتم باز O-3) و رزرو تست جریان آپلود آن‌ها قبل از Impl-2.

---

## ۹. سوالات باز، تصمیم‌ها و درخواست‌های تغییر

### ۹.۱ تصمیم‌های موردنیاز از مهتاب (در همین مرور)

| # | تصمیم | گزینه‌ها | توصیه |
|---|---|---|---|
| D-1 | زبان رابط کاربری اپ (هفته ۶، Q2) | انگلیسی / فارسی / هر دو | **اول رابط انگلیسی** — با مستندات و کد هماهنگ است و همان چیزی است که هفته‌های ۱ تا ۶ فرض کرده بودند. رابط فارسی یک انتشار بعدی است، نه تغییر هفته ۷. اما این تصمیم مهتاب است: اگر دموی درس برای مخاطب فارسی‌زبان است، بگویید و تصمیم به صورت فارسی‌اول ثبت می‌شود |
| D-2 | چطور اصلاحات هفته ۳ و ۴ اعمال شوند (§5.4) | (a) کامیت اصلاحی به فایل‌های آپلودشده، یا (b) همین سند هفته ۷ به عنوان سند اصلاحیه | **(a) کامیت اصلاحی** — بازبینی‌کننده‌ای که فقط هفته ۳ را بخواند در غیر این صورت جمع‌های اشتباه را کپی می‌کند |
| D-3 | ۲۷ Issue برد حالا ساخته شوند؟ | بله، با تایید هفته ۶ / خیر، بعداً | **بله — انجام شد در ۲۹ نوامبر ۲۰۲۶**؛ PB-24 ساخته نشد (§7.3). |

### ۹.۲ آیتم‌های باز که به پیاده‌سازی منتقل می‌شوند

| # | آیتم | تصمیم‌گیرنده / تا کی |
|---|---|---|
| O-1 | ارائه‌دهنده Vision / LLM — RFP بی‌پاسخ | پاسخ‌های RFP، قبل از Impl-1؛ نیازمندی‌ها عمداً ارائه‌دهنده‌خنثی هستند (هفته ۶، Q1) |
| O-2 | چه چیزی برای هشدار تکراری «مشابه» محسوب می‌شود (FR-20) | Impl-3، تست‌شده با T-16 (هفته ۶، Q4) |
| O-3 | نام بردن ۳ تا ۵ کاربر پایلوت | مهتاب، قبل از Impl-2 (هفته ۶، Q3)؛ جایگزین کمد خود مالک است که به عنوان محدودیت ثبت می‌شود |
| O-4 | منبع آب‌وهوا برای FR-13 | انتخاب ارائه‌دهنده در Impl-2/Impl-3؛ هرگز پیش‌بینی ساخته نمی‌شود (هفته ۶، Q5) |

### ۹.۳ درخواست‌های تغییر که در فاز برنامه‌ریزی تصمیم‌گیری شدند

| # | تغییر | تصمیم در | اثر |
|---|---|---|---|
| CR-01 | PB-19 نگه داشته شد، محدودشده: داخل پلنر + ایمیل اختیاری، بدون پوش، بدون سرویس جدید | هفته ۶، §7.1 | بک‌لاگ از نظر تعداد بدون تغییر؛ تنها آیتم Could باقی‌مانده؛ اولین حذف اگر Impl-4 وقت کم بیاورد |
| CR-02 | PB-24 به عنوان آیتم مستقل حذف شد؛ نیازمندی به صورت FR-11 در PB-13 باقی ماند | هفته ۶، §7.2 | ۲۸ → ۲۷ آیتم، ۱۰۱ → ۹۸ امتیاز؛ Impl-4 ۱۹ → ۱۶ امتیاز |
| CR-03 | اصلاحات جمع (اصلاحیه هفته‌های ۳ و ۴؛ اصلاحات پیش‌نویس هفته ۵) | این سند، §5 | بدون تغییر در اسکوپ، استراتژی، یا رای امکان‌سنجی |
| CR-04 | فریز اسکوپ بعد از هفته ۶ | هفته ۶، §7.3؛ تایید شده در §4.1 | هیچ Must جدیدی بعد از هفته ۶ بدون یک درخواست تغییر ثبت‌شده |

---

## ۱۰. ریسک‌هایی که به پیاده‌سازی منتقل می‌شوند

| # | ریسک | احتمال | اثر | کاهش / مالک |
|---|---|---|---|---|
| R1 | دقت بینایی پایین‌تر از آستانه (هفته ۵، F1 / هفته ۶، RQ2) | متوسط | بالا | T-02 در Impl-1؛ تایید کاربر (FR-06) به عنوان جایگزین؛ ارائه‌دهنده قابل تعویض (NFR-09) |
| R2 | کاربران پایلوت آن را نمی‌پذیرند — هیچ‌کس از یک کمد کامل عکس نمی‌گیرد (هفته ۵، F3) | متوسط | بالا | آپلود ۳ ضربه‌ای؛ T-19 قبل از Impl-2؛ دمو با یک کمد واقعی، نه داده بذر |
| R3 | توسعه‌دهنده تک‌نفره یک اسپرینت را از دست می‌دهد — امتحان، بیماری (هفته ۵، F4) | متوسط | متوسط | آیتم Could بافر است؛ آیتم‌های Must تا Impl-3 تمام می‌شوند؛ Impl-4 فضای خالی است |
| R4 | گسترش اسکوپ بعد از فریز (هفته ۵، F6 / هفته ۶، RQ3) | متوسط | بالا | فریز (§9.3، CR-04)؛ این مرور هر ایده جدید را با PSS مقایسه می‌کند |
| R5 | سطح‌های رایگان تغییر می‌کنند یا تمام می‌شوند (هفته ۵، F2) | پایین | متوسط | هزینه‌ها از قبل سطح‌های پولی را از سال ۲ فرض کرده‌اند؛ دیتابیس قابل خروجی باقی می‌ماند (PostgreSQL dump) |
| R6 | نیازمندی‌ها فرضی‌اند، نه مشاهده‌شده (هفته ۶، RQ1) | بالا | متوسط | اعتبارسنجی با ۳ تا ۵ کاربر پایلوت قبل از Impl-2؛ تغییر با درخواست تغییر ثبت‌شده، نه ویرایش بی‌سروصدا |

---

## ۱۱. آمادگی برای آزمون میان‌ترم — خلاصه مرور و سوالات نمونه

### ۱۱.۱ اعداد کلیدی برای به خاطر سپردن (کل فاز در یک جدول)

| عدد | مقدار | منبع |
|---|---|---|
| بک‌لاگ (نهایی، بعد از هفته ۶) | **۲۷ آیتم / ۹۸ امتیاز** — Must 19 / 72، Should 7 / 23، Could 1 / 3 (فقط PB-19) | هفته ۶، §2 |
| اسپرینت‌های پیاده‌سازی | Impl-1 **24**، Impl-2 **25**، Impl-3 **29**، Impl-4 **16** امتیاز (+ ۴ امتیاز برنامه‌ریزی = ۹۸) | هفته ۶، §2.2 |
| امتیازدهی وزنی (انتخاب پروژه) | KOMOD **4.55** / 5 در برابر فروشگاه لباس 3.10 در برابر اپ اجتماعی 2.95 | هفته ۴، §2.3 |
| NPV / ROI / بازگشت / نقطه سر به سر | NPV **+$10,436.68** (تخفیف ۱۰%)، ROI **1,455.6%**، بازگشت **سال ۱**، نقطه سر به سر **۸ کاربر** | هفته ۵، §6 |
| بودجه نقدی | **۹۰۰ دلار** جمعاً (سال ۰ ۱۸۰ دلار، بعد ۱۲۰ / ۲۴۰ / ۳۶۰ دلار) | هفته ۵، §2.6 |
| آستانه‌های دقت بینایی | دسته‌بندی **≥85%**، رنگ اصلی **≥80%** در تست ۱۰۰ تصویری | هفته ۲، RFP |
| نیازمندی‌ها | **۲۶ FR** (FR-01 تا FR-26)، **۱۲ NFR** (NFR-01 تا NFR-12) | هفته ۶، §3 تا §4 |
| برد | **۲۷ Issue** (Issueهای #۱ تا #۲۷، بدون PB-24)؛ ۲۵ تا در Backlog، ۲ تا در Done | §7.3 |

### ۱۱.۲ یادداشت‌های مرور — یک مفهوم برای هر هفته، با مثال KOMOD

**هفته ۱ — SDLC: اسکرام چابک، نه آبشاری.** چرخه حیات توسعه نرم‌افزار مدل فرآیندی ساخت نرم‌افزار است. آبشاری نیازمندی‌ها، طراحی و قوانین را از قبل تثبیت می‌کند و اشتباهات را دیر کشف می‌کند؛ اسکرام در اسپرینت‌های کوتاه و تکرارشونده کار می‌کند و هر بار یک افزایشِ در حال کار تحویل می‌دهد، پس یک فرض اشتباه در اسپرینت بعدی پیدا می‌شود، وقتی تغییرش ارزان است. KOMOD اسکرام را در اسپرینت‌های یک‌هفته‌ای انتخاب کرد چون هر هفته درس یک اسپرینت با یک خروجی مشخص است، و چون ارزش اصلی آن (دقت بینایی، پیشنهادهای استایل) به چیزهایی وابسته است که فقط با تست با لباس‌های واقعی می‌شود یاد گرفت — آبشاری می‌خواست قوانین استایل و مدل داده را قبل از اینکه هیچ‌کدام تست شده باشند تثبیت کند (هفته ۱، §6.2). نقش‌های اسکرام برای یک نفر تطبیق داده شده‌اند: mahtab-rp مالک محصول، اسکرام مستر و توسعه‌دهنده است؛ مراسم‌ها برنامه‌ریزی اسپرینت، بازبینی اسپرینت در برابر تعریف تکمیل، و یک پاراگراف رتروسپکتیو در README هر هفته هستند.

**هفته ۲ — تامین نرم‌افزار: ساخت در برابر خرید / SaaS / COTS / برون‌سپاری.** قانون این است: فقط چیزی را بسازید که ارزش اصلی است؛ بقیه چیزهایی را که مسئله حل‌شده‌ای هستند بخرید یا اشتراک بگیرید. *ساخت (Make)* = ساخت داخلی (الگوریتم ترکیب استایل KOMOD، محاسبه شکاف/ارزش، تجربه کاربری محصول — عامل تمایز). *خرید (COTS)* = یک محصول آماده. *SaaS* = اشتراک یک سرویس ابری مدیریت‌شده (PostgreSQL مدیریت‌شده، احراز هویت مدیریت‌شده، Cloudinary، میزبانی Vercel/Render، APIهای Vision و LLM — کالاهایی که ساختنشان ماه‌ها طول می‌کشد و هیچ مزیتی اضافه نمی‌کنند). *برون‌سپاری (Outsourcing)* = قرارداد با یک وندور برای یک قطعه مشخص (API بینایی، ارزیابی‌شده از طریق RFP KOMOD-RFP-2026-01، صادرشده در ۲۹ نوامبر ۲۰۲۶، مهلت پیشنهادها ۱۳ دسامبر ۲۰۲۶، دقت ≥85% دسته‌بندی / ≥80% رنگ). یک RFP (درخواست پیشنهاد) بیان می‌کند چه چیزی لازم است، وزن‌های ارزیابی (دقت ۳۰%، تناسب عملکردی ۲۰%، غیرعملکردی ۱۵%، حریم خصوصی ۱۵%، قیمت ۱۰%، پشتیبانی ۱۰%) و شرایط — یک ارزیابی است، نه تعهد خرید.

**هفته ۳ — WBS، کانبان، بک‌لاگ محصول.** *WBS* (ساختار شکست کار) کل MVP را به بسته‌های کاری محصول‌محور می‌شکند (۱ MVP کومود → ۱.۱ تا ۱.۸ حوزه‌ها → بسته‌ها → وظایف)، پس هر قابلیت MVP به یک بسته نگاشت می‌شود و هیچ‌چیز به‌تعویق‌افتاده‌ای (فروشگاه آنلاین، پرو مجازی) در آن نیست. *بک‌لاگ محصول* فهرست مرتب کار به صورت داستان کاربر («به عنوان یک…، می‌خواهم…، تا…») است، اولویت‌بندی‌شده با *MoSCoW* (Must = بدون آن MVP نمی‌تواند منتشر شود؛ Should = مهم، بدون آن هم قابل انتشار است؛ Could = فقط اگر وقت بماند) و تخمین‌زده‌شده با *استوری پوینت* (فیبوناچی ۱، ۲، ۳، ۵، ۸ — تلاش نسبی، نه ساعت). *برد کانبان* کار را قابل‌مشاهده می‌کند: ستون‌های Backlog → To Do → In Progress → In Review → Done، با محدودیت کار در جریان (WIP) (To Do 5، In Progress 3، In Review 2) تا کار تمام شود به جای اینکه انباشته شود؛ یک کارت = یک Issue = یک آیتم بک‌لاگ، یک PR برای هر کارت.

**هفته ۴ — انتخاب پروژه و استراتژی.** پروژه‌ها با *مدل امتیازدهی وزنی* انتخاب می‌شوند: معیارها قبل از امتیازدهی انتخاب می‌شوند، وزن‌ها جمعاً ۱۰۰% می‌شوند (تناسب استراتژیک ۲۵%، ارزش کاربر ۲۵%، امکان‌سنجی ۲۰%، هزینه ۱۰%، ریسک ۱۰%، ارزش یادگیری ۱۰%)، هر کاندیدا ۱ تا ۵ امتیاز می‌گیرد، جمع‌ها مقایسه می‌شوند — KOMOD 4.55 از یک فروشگاه لباس (3.10) و یک اپ اجتماعی استایل (2.95) جلوتر بود، و یک بررسی حساسیت نشان داد نتیجه با تغییر وزن‌ها پابرجا می‌ماند. *هم‌راستایی استراتژیک* هر هدف (دانش / خلاقیت / تصمیم‌گیری) را به اهداف، قابلیت‌ها و معیارهای موفقیت نگاشت می‌کند؛ قابلیتی که به هیچ هدفی خدمت نمی‌کند کاندید حذف است (به همین شکل PB-19 و PB-24 علامت خوردند). *SWOT* نقاط قوت/ضعف داخلی و فرصت‌ها/تهدیدهای خارجی را فهرست می‌کند و استراتژی‌هایی را نتیجه می‌دهد (SO/WO/ST/WT). *ماتریس‌های ISP* سبد سیستم‌ها را برنامه‌ریزی می‌کنند: *شبکه استراتژیک مک‌فارلن* هر سیستم را بر اساس اثر فعلی در برابر اثر آینده جای می‌دهد (استراتژیک / پتانسیل بالا / عملیاتی کلیدی / پشتیبان — الگوریتم ساخته‌شده KOMOD در استراتژیک، Vision/Auth خریداری‌شده در عملیاتی کلیدی)؛ *ماتریس ارزش در برابر هزینه* هر بخش را بر اساس ارزش کسب‌وکار در برابر هزینه جای می‌دهد (Smart Shopping ارزان‌ترین اپیک با ارزش بالاست)؛ *ماتریس هم‌راستایی کسب‌وکار–فناوری اطلاعات* نشان می‌دهد کدام سیستم‌ها کدام فرآیندهای کاربر را پشتیبانی می‌کنند (دیتابیس کمد هاب است، H در ۵ مورد از ۷ فرآیند).

**هفته ۵ — امکان‌سنجی و BPP.** *منشور پروژه* پروژه را به‌طور رسمی مجاز می‌کند (هدف، اهداف SMART با O1 تا O6، حامی، اسکوپ، مایل‌استون‌ها، بودجه ۹۰۰ دلاری). *بیانیه اسکوپ پروژه (PSS)* دقیقاً تعریف می‌کند چه چیزی در اسکوپ است (خروجی‌های D1 تا D8) و چه چیزی بیرون است (فروشگاه، پرداخت، پرو مجازی، شبکه اجتماعی). *BPP / مورد کسب‌وکار* پروژه را به زبان پول توجیه می‌کند. *امکان‌سنجی فنی* معیارها را در برابر شواهد امتیازدهی می‌کند (فقط دقت بینایی و ظرفیت تک‌نفره Medium رتبه گرفتند، هر دو کاهش‌یافته). *امکان‌سنجی مالی* از *NPV* (ارزش فعلی خالص — جریان‌های نقدی آینده که به امروز تخفیف خورده‌اند؛ NPV > 0 یعنی امکان‌پذیر: KOMOD +$10,436.68 با ۱۰%)، *ROI* (بازگشت سرمایه: (14,000 − 900) ÷ 900 = 1,455.6%)، *دوره بازگشت* (در سال ۱) و *نقطه سر به سر* (۸ کاربر هزینه ساخت ۳۰۰ دلاری را با ۴۰ دلار/کاربر/سال پوشش می‌دهند)، به اضافه *تحلیل حساسیت* (NPV حتی با ۱۰% از منفعت فرض‌شده مثبت می‌ماند، +$361.55، و با نیروی کار محاسبه‌شده، +$7,204.68) استفاده می‌کند. رای GO بود با دو شرط: تست دقت RFP در Impl-1، و فریز اسکوپ بعد از هفته ۶.

**هفته ۶ — استخراج نیازمندی‌ها.** *نیازمندی‌های عملکردی (FR)* می‌گویند سیستم باید چه کاری انجام دهد (۲۶ FR، مثلاً FR-04 آپلود عکس ≤5 مگابایت، FR-10 دقیقاً ۳ استایل برای هر درخواست، FR-11 یک خط دلیل برای هر استایل)؛ *نیازمندی‌های غیرعملکردی (NFR)* می‌گویند چقدر خوب باید آن را انجام دهد، با اهداف قابل اندازه‌گیری (NFR-01 گرید ≤3 ثانیه برای ۵۰ لباس، NFR-07 دقت ≥85%/80%، NFR-12 هزینه ≤10 دلار/ماه). *مدل داده* موجودیت‌ها (User، Garment، Outfit، PlannerEntry) و قوانین فیلدها را تعریف می‌کند. *معیارهای پذیرش* بیان می‌کنند «تمام» بودن برای هر داستان چطور شناخته می‌شود. *ردیابی* هر نیازمندی را به یک هدف و یک آیتم بک‌لاگ برمی‌گرداند و به یک تست جلو می‌برد (هفته ۶، §8) — پس هیچ‌چیز یتیم و هیچ‌چیز تست‌نشده نیست. نیازمندی‌ها اینجا *تا زمان اعتبارسنجی فرضی‌اند*: هنوز هیچ کاربر واقعی مشاهده نشده است (هفته ۴، W2)، پس باید قبل از Impl-2 با ۳ تا ۵ کاربر پایلوت تست شوند. *فریز اسکوپ* بعد از هفته ۶ یعنی هیچ قابلیت جدیدی بدون یک درخواست تغییر ثبت‌شده به عنوان Must وارد نمی‌شود.

### ۱۱.۳ سوالات نمونه به سبک امتحان (با پاسخ‌های کوتاه)

**سوال ۱. چرا اسکرام چابک به جای آبشاری برای KOMOD انتخاب شد؟**
اسکرام هر هفته یک افزایشِ در حال کار تحویل می‌دهد، پس یک فرض اشتباه درباره دقت بینایی یا پیشنهادهای استایل در اسپرینت بعدی پیدا می‌شود، وقتی تغییرش ارزان است. آبشاری می‌خواست قوانین استایل، مدل داده و فرمول امتیازدهی را قبل از اینکه هیچ‌کدام با لباس‌های واقعی تست شده باشند تثبیت کند — پرریسک‌ترین گزینه برای یک محصول هوش مصنوعی. اسکرام همچنین مستقیماً روی ۷ مایل‌استون هفتگی درس نگاشت می‌شود.

**سوال ۲. KOMOD الگوریتم استایلش را می‌سازد اما API بینایی‌اش را می‌خرد. قانون تامین پشت این انتخاب را توضیح دهید.**
فقط چیزی را بسازید که ارزش اصلی و عامل تمایز است؛ بقیه چیزهایی را که مسئله حل‌شده‌ای هستند بخرید/اشتراک بگیرید. الگوریتم استایل، محاسبه شکاف/ارزش و تجربه کاربری محصول همان چیزی‌اند که KOMOD را متفاوت می‌کنند، پس ساخته می‌شوند. Vision، LLM، احراز هویت، دیتابیس و میزبانی کالا هستند — ساختنشان ماه‌ها طول می‌کشد، ریسک اضافه می‌کند و هیچ مزیت رقابتی اضافه نمی‌کند — پس به صورت SaaS خریداری می‌شوند، و API بینایی از طریق یک RFP ارزیابی می‌شود.

**سوال ۳. WBS چیست و آیتم WBS با شماره 1.5.2 چه چیزی را در بر می‌گیرد؟**
ساختار شکست کار کل MVP را به بسته‌های کاری محصول‌محور می‌شکند که هر کدام یک خروجی تولید می‌کنند. آیتم 1.5.2 الگوریتم ترکیب استایل است، با زیر وظایف 1.5.2.1 (قوانین هارمونی رنگ و مناسبت) و 1.5.2.2 (قوانین رتبه‌بندی و ضدتکرار). قابلیت‌های به‌تعویق‌افتاده (فروشگاه آنلاین، پرو مجازی) در WBS نیستند.

**سوال ۴. مدل امتیازدهی وزنی چطور انتخاب KOMOD را توجیه می‌کند و چرا نتیجه قابل اعتماد است؟**
شش معیار با وزن‌هایی که جمعاً ۱۰۰% می‌شوند (تناسب استراتژیک ۲۵%، ارزش کاربر ۲۵%، امکان‌سنجی ۲۰%، هزینه ۱۰%، ریسک ۱۰%، ارزش یادگیری ۱۰%) قبل از امتیازدهی تثبیت شدند. KOMOD امتیاز 4.55/5 گرفت، جلوتر از یک فروشگاه لباس (3.10) و یک اپ اجتماعی استایل (2.95). قابل اعتماد است چون وزن‌ها قبل از امتیازدهی انتخاب شدند (پس نمی‌توانند به نفع یک گزینه محبوب باشند) و یک بررسی حساسیت نشان می‌دهد KOMOD هنوز برنده است حتی اگر تناسب استراتژیک به ۱۵% برسد یا امتیاز ریسکش به ۲ برسد.

**سوال ۵. NPV کومود +$10,436.68 است با نرخ تخفیف ۱۰%. این یعنی چه و چه چیزی پروژه را غیرممکن می‌کند؟**
NPV > 0 یعنی ارزش فعلی منافع (۱۴٬۰۰۰ دلار خریدهای اجتناب‌شده در ۳ سال) از ارزش فعلی هزینه‌ها (۹۰۰ دلار نقدی) بیشتر است — پروژه از نظر مالی امکان‌پذیر است. تحلیل حساسیت نشان می‌دهد فقط در صورتی رد می‌شود که منافع ۰% باشد (NPV −$757.91) — یعنی محصول به هیچ‌کس کمک نکند، که آن هم اهداف O1 تا O4 را رد می‌کند. حتی با ۱۰% از منفعت فرض‌شده، یا با نیروی کار با نرخ ۸ دلار/ساعت، NPV مثبت می‌ماند.

**سوال ۶. یک نیازمندی عملکردی و یک نیازمندی غیرعملکردی برای KOMOD بدهید و توضیح دهید ردیابی آن‌ها را چطور به تست وصل می‌کند.**
عملکردی: FR-10 — سیستم باید دقیقاً ۳ استایل متفاوت و کامل برای هر درخواست برگرداند، که هر آیتم در کمد کاربر وجود دارد. غیرعملکردی: NFR-01 — گرید کمد در ≤3 ثانیه برای ۵۰ لباس بارگذاری می‌شود. ردیابی (هفته ۶، §8) FR-10 را به PB-13 → خروجی PSS با D3 → تست T-07 (دقیقاً ۳ استایل، همه مالکیت‌دار، سبک‌ها متفاوت) و NFR-01 را به PB-08 → تست T-05 (گرید ≤3 ثانیه) وصل می‌کند، پس هر نیازمندی یک تست دارد و هیچ تستی یتیم نیست.

---

## ۱۲. تعریف تکمیل — هفته ۷

هفته ۷ وقتی کامل است که **همه** موارد زیر درست باشند:

- [x] هفته‌های ۱ تا ۶ در برابر مایل‌استون‌های درس، استراتژی هفته ۴ و رای امکان‌سنجی هفته ۵ مرور شدند (§2 تا §4)
- [x] جمع‌های بک‌لاگ تطبیق داده شدند و اصلاحات با آدرس دقیق فهرست شدند (§5)
- [x] پلن تست نوشته شد: تست‌های بررسی اجرا شدند (§6.1)، تست‌های سیستمی با داده، معیار قبولی و اسپرینت برنامه‌ریزی شدند (§6.3)، و معیارهای خروج (§6.4)
- [x] آمادگی آزمون میان‌ترم نوشته شد: خلاصه مرور هفته‌های ۱ تا ۶ با مثال‌های KOMOD و ۶ سوال نمونه با پاسخ (§11)
- [x] خروجی‌های تجمیع‌شده فهرست شدند (§7) و پلن پیاده‌سازی Impl-1 تا Impl-4 نوشته شد (§8)
- [x] سوالات باز، تصمیم‌ها و درخواست‌های تغییر ثبت شدند (§9) و ریسک‌های پیاده‌سازی به جلو منتقل شدند (§10)
- [ ] این سند در `week-07/README.md` کامیت شده و کامیت روی `main` است
- [x] هفته‌های ۵ و ۶ اول تایید و آپلود شدند (این مرور مشروط به آن‌ها بود — §1)؛ انجام شد در ۲۹ نوامبر ۲۰۲۶. اصلاحات §5.3 روی هفته ۵ قبل از آپلود اعمال نشدند و حالا اصلاحات پس از آپلود هستند (§5.4) — خط README ریشه با آپلود هفته ۷ اصلاح می‌شود (§7.2)

---

## ۱۳. رتروسپکتیو (هفته‌های ۱ تا ۷)

در پایان فاز برنامه‌ریزی نوشته شد، از روی شواهد هفته‌های ۱ تا ۶ — نه فقط از روی حافظه.

- **چه چیزی خوب پیش رفت:**
  - **اسپرینت‌های یک‌هفته‌ای دقیقاً با درس هماهنگ بودند.** هر هفته یک اسپرینت بود با یک خروجی مشخص و یک تعریف تکمیل، پس هیچ‌چیز منحرف نشد: ۷ هفته، ۷ README، همه کامیت‌شده به `main` (هفته ۱، §6.3).
  - **بک‌لاگ تنها منبع حقیقت بود.** هر تصمیم — بررسی هم‌راستایی هفته ۴، امکان‌سنجی هفته ۵، نیازمندی‌های هفته ۶ — در برابر همان ۲۸ (بعد ۲۷) آیتم گرفته شد، پس تصمیم‌ها سازگار و قابل ردیابی ماندند.
  - **خریدن به جای ساختن، MVP را کوچک نگه داشت.** تصمیم‌های تامین (هفته ۲) یعنی تنها چیزهایی که ساخته می‌شوند عامل تمایزند (الگوریتم، نمره شکاف/ارزش، تجربه کاربری)؛ MVP با ۹۸ امتیاز و ~۰ تا ۱۰ دلار/ماه باقی ماند، و به همین دلیل اعداد امکان‌سنجی این‌قدر قوی‌اند.
  - **ردیابی یک خطای واقعی را گرفت.** شمردن دوباره جدول هفته ۳ سطر به سطر در هفته ۵ عدم تطابق جمع‌ها را (§5) قبل از شروع پیاده‌سازی آشکار کرد — دقیقاً کاری که فاز برنامه‌ریزی برای آن است. خطا ثبت شد، نه پنهان.
  - **برد واقعی است، نه یک نمودار.** هر ۲۷ Issue ساخته و روی برد کانبان قرار گرفتند (۲۵ تا در Backlog، ۲ تا در Done) قبل از پیاده‌سازی، پس Impl-1 از کاری شروع می‌شود که از قبل وجود دارد، نه از سندی که باید دوباره تایپ شود.
- **چه چیزی سخت بود:**
  - **خطای جمع قبل از اینکه گرفته شود پخش شد.** خط جمع اشتباه هفته ۳ (17 Must / 63 امتیاز) قبل از اینکه شمارش دوباره در هفته ۵، §9.1 آن را پیدا کند، به هفته ۴ و به پیش‌نویس هفته ۵ کپی شده بود. درس: جمع‌ها همیشه از روی جدول دوباره شمرده می‌شوند، هرگز از روی یک خط خلاصه کپی نمی‌شوند — جدول داده اصلی است.
  - **نیازمندی‌ها بدون کاربران مشاهده‌شده نوشته شدند.** W2 هفته ۴ هرگز در فاز برنامه‌ریزی بسته نشد: هنوز هیچ کاربر پایلوتی نام برده نشده، پس FRها و NFRها تا زمان اعتبارسنجی فرضی‌اند. این ترتیب درستی برای یک فاز درسی است، اما یعنی اولین تست واقعی نیازمندی‌ها در Impl-1/Impl-2 اتفاق می‌افتد، نه در مدارک برنامه‌ریزی.
  - **یک نفر، همه نقش‌ها.** مالک محصول، اسکرام مستر، توسعه‌دهنده و تست‌کننده همان یک نفرند، پس یک هفته از دست‌رفته (امتحان، بیماری) همه‌چیز را متوقف می‌کند — دلیلی که Impl-4 به عنوان فضای خالی نگه داشته شده و آیتم Could بافر است.
  - **API بینایی هنوز اثبات‌نشده است.** RFP نوشته شد اما هیچ پاسخ وندوری ثبت نشده، پس بزرگ‌ترین ریسک فنی (دقت ≥85%/80%) هنوز در پایان برنامه‌ریزی باز است. به همین دلیل اولین تست Impl-1 است.
- **برای پیاده‌سازی چه چیزی عوض می‌شود:**
  - **قبل از ساختن روی آن، تست کنید.** تست دقت RFP (T-02) اول در Impl-1 اجرا می‌شود، قبل از اینکه استایلست روی API بینایی ساخته شود — یک تست ناموفق ارائه‌دهنده را عوض می‌کند، نه طراحی را.
  - **زود با کاربران واقعی اعتبارسنجی کنید.** ۳ تا ۵ کاربر پایلوت جریان آپلود را قبل از Impl-2 تست می‌کنند؛ نیازمندی‌هایی که آن تست را رد کنند با درخواست تغییر ثبت‌شده عوض می‌شوند، نه با ویرایش بی‌سروصدا.
  - **بعد از Impl-1 دوباره تخمین بزنید.** امتیازهای برنامه‌ریزی‌شده با امتیازهای تکمیل‌شده بعد از اولین اسپرینت مقایسه می‌شوند و اسپرینت‌های باقی‌مانده دوباره تخمین زده می‌شوند؛ اسکوپ هرگز برای جبران اضافه نمی‌شود — اول Could حذف می‌شود (PB-19)، بعد Should، هرگز Must.
  - **فریز اسکوپ پابرجاست.** هیچ Must جدیدی بعد از هفته ۶ (هفته ۶، §7.3). ایده‌های جدید به عنوان Could وارد می‌شوند یا برای انتشار بعدی می‌مانند.

---

## ۱۴. قدم بعدی

**پیاده‌سازی — Impl-1 (۲۴ امتیاز):** برش عمودی — اسکیمای دیتابیس (PB-03)، احراز هویت (PB-04)، آپلود (PB-05)، تشخیص Vision (PB-06)، تایید کاربر (PB-07)، حریم خصوصی (PB-28) — با تست دقت RFP (T-02) اول، قبل از اینکه استایلست روی آن ساخته شود. فاز برنامه‌ریزی اینجا تمام می‌شود: ۷ README هفتگی، یک بک‌لاگ بررسی‌شده با **۲۷ آیتم / ۹۸ امتیاز**، یک پلن تست، و یک رای GO با یک شرط باز.

*همچنین ببینید: [هفته ۱](../week-01/README.md) — محیط و SDLC · [هفته ۲](../week-02/README.md) — تامین نرم‌افزار · [RFP هفته ۲](../week-02/RFP.md) — KOMOD-RFP-2026-01 · [هفته ۳](../week-03/README.md) — WBS، برد کانبان و بک‌لاگ محصول · [هفته ۴](../week-04/README.md) — انتخاب پروژه و استراتژی · [هفته ۵](../week-05/README.md) — امکان‌سنجی و BPP · [هفته ۶](../week-06/README.md) — استخراج نیازمندی‌ها*
