# KOMOD — Week 6: Requirements Elicitation — Functional & Non-Functional Requirements and User Stories

**Project:** KOMOD — AI-powered digital wardrobe and personal styling platform
**Slogan:** "Wear more. Buy less. Style better."
**Repository:** [mahtab-rp/KOMOD](https://github.com/mahtab-rp/KOMOD)
**Week:** 6 — Requirements elicitation
**Deliverables:** This document — functional requirements, non-functional requirements, data requirements, and expanded User Stories with acceptance criteria for the whole backlog
**SDLC:** Agile Scrum, 1-week sprints (see [week-01](../week-01/README.md))
**Date:** 29 November 2026
**Status:** Draft — awaiting Mahtab's approval before upload

---

## 1. Purpose

Weeks 1–5 decided what KOMOD is, why it is worth building, and what is in scope. Week 6 writes down, precisely enough to build and test from, **what the system must do** — so that implementation (Impl-1 to Impl-4, after Week 7) is not a matter of re-reading the project idea and guessing.

This document answers four questions:

1. **What must the system do?** — functional requirements (§3), each traced to a backlog item and to the Week 5 Scope Statement.
2. **How well must it do it?** — non-functional requirements (§4): performance, usability, security, reliability, maintainability and compatibility, each with a measurable target where one exists.
3. **What data does it hold?** — the data model for User, Garment, Outfit and PlannerEntry (§5), so the Vision API response maps cleanly onto it (Week 2, §9, step 3).
4. **How will we know it is done?** — expanded User Stories with acceptance criteria (§6) for every backlog item not already detailed in Week 3, §3.3, plus the traceability matrix (§8) that Week 7 will test against.

> **Honest note on elicitation (read this before the requirements).** There are no observed users yet — Week 4, weakness W2. These requirements were elicited from the project idea document, the Week 3 backlog and WBS, the Week 2 RFP thresholds, and the Week 5 Charter / Scope Statement, not from interviews. That is the correct order for this course phase, but it means the requirements are **assumed until validated**: the validation step is testing with 3–5 real users before Impl-2 (Week 4, §3.3, WO strategy; Week 5, §3.7), and any requirement that fails that test is changed by a recorded change request (§7.3), not by a quiet edit. Nothing in this document extends the Week 5 scope: a requirement that contradicts the PSS is out of scope and is recorded as a change request, not silently added.

### 1.1 Elicitation method

| Source | What it contributed |
|---|---|
| Project idea document (shared ChatGPT page) | The five sections, the MVP flow, and the "3-tap upload, no 15-field form" rule (Week 1, §5.2) |
| Week 3 backlog (PB-01–PB-28) and WBS | The 28 user stories, their MoSCoW priorities, points and sprints — the skeleton of §3 and §6 |
| Week 2 RFP (KOMOD-RFP-2026-01) | The measurable accuracy thresholds (category ≥85%, colour ≥80%) and the confirmation fallback |
| Week 5 Charter & PSS (§2–§3) | The scope boundary: deliverables D1–D8, in/out of scope, constraints and assumptions — every requirement below is checked against it |
| Week 4 alignment analysis (§5.3) | The two flagged items, PB-19 and PB-24 — decided in §7, not carried forward undecided |

### 1.2 How to read a requirement

- **ID** (FR- / NFR- / DR-) is stable: later weeks refer to it, never to a paragraph number.
- **Priority** is MoSCoW, inherited from the backlog item it serves: Must = the MVP cannot ship without it; Should = important, shippable without it; Could = only if time remains.
- **Trace** names the backlog item(s) and the PSS deliverable, so any requirement can be followed back to scope and forward to a test.

---

## 2. Requirements at a Glance — and the Week 6 Backlog Decision

### 2.1 Corrected totals (row-counted, as in Week 5, §9.1)

Week 3's totals line (17 Must / 63 points, 100 points total) does not match its own table. Week 5 re-counted row by row and this document uses the same row-counted figures — the table is the primary data, the totals line is the error. The totals lines in Week 3 (§3.2, §3.4, §5.2) and Week 4 (§3.3, §5.1, §5.3) are **not** silently edited here; they are corrected at the Week 7 review, as Week 5, §9.1 proposed.

| Count | Before Week 6 (row-counted) | After the §7 decision | Change |
|---|---|---|---|
| Items | 28 | **27** | −1 (PB-24 removed, merged into PB-13) |
| Must | 19 items / 72 pts | **19 items / 72 pts** | none — no Must item is touched |
| Should | 7 items / 23 pts | **7 items / 23 pts** | none |
| Could | 2 items / 6 pts | **1 item / 3 pts** (PB-19 only) | −1 item / −3 pts |
| **Total** | **28 items / 101 pts** | **27 items / 98 pts** | **−3 pts** |

### 2.2 Implementation sprints after the decision

| Sprint | Items | Points | Change vs. Week 3, §5.2 (row-counted) |
|---|---|---|---|
| Planning (Weeks 1–3) | PB-01, PB-02 | 4 | none |
| Impl-1 — Vertical slice | PB-03, PB-04, PB-05, PB-06, PB-07, PB-28 | 24 | none |
| Impl-2 — Closet & Stylist | PB-08, PB-09, PB-10, PB-11, PB-12, PB-13, PB-16, PB-27 | 25 | none |
| Impl-3 — Planner & Shopping | PB-14, PB-15, PB-17, PB-18, PB-20, PB-21, PB-22 | 29 | none |
| Impl-4 — Profile, polish & release | PB-19, PB-23, PB-25, PB-26 | **16** | −3 (PB-24 removed) |
| **Total** | **27 items** | **98 pts** | **−3 pts** |

Impl-4 is now 3 points lighter — more slack at the end, not less. The Must items (72 points) are still finished by the end of Impl-3, and the Week 5 feasibility verdict (GO, with scope frozen after Week 6) is unchanged: the change is inside the labour sensitivity in Week 5, §6.5.

### 2.3 Epic totals after the decision

| Epic | Items | Points |
|---|---|---|
| Platform & Setup | 7 | 23 |
| My Closet | 8 | 26 |
| AI Stylist | 5 | 20 |
| Outfit Planner | 3 | 11 |
| Smart Shopping | 3 | 13 |
| Style Profile | **1 (PB-23 only)** | **5** |
| **Total** | **27** | **98** |

---

## 3. Functional Requirements

### 3.1 Auth, profile and privacy (PSS D7)

| ID | Requirement | Priority | Trace |
|---|---|---|---|
| FR-01 | The system shall let a user register with an email address and password (via the managed auth provider, Week 2, §5.4), verify the email, sign in, sign out, and reset a forgotten password. | Must | PB-04 · D7 |
| FR-02 | The system shall keep each user's photos and garments visible only to that user, and shall delete a garment's Cloudinary image when the garment is deleted. | Must | PB-28, PB-11 · D7 |
| FR-03 | The system shall let a user view and edit their profile (name, preferences used by the Stylist) and delete their account and all their data. | Should | PB-04 · D7 |

### 3.2 My Closet (PSS D2)

| ID | Requirement | Priority | Trace |
|---|---|---|---|
| FR-04 | The system shall let a user upload a clothing photo (JPEG/PNG, ≤5 MB) from a phone, store it in Cloudinary, and create a garment record holding only its URL + public ID. | Must | PB-05 · D2 |
| FR-05 | The system shall call the Vision API once per upload and return, for a single-garment photo: category, primary colour, secondary colours, pattern, season and formality, each with a confidence score. | Must | PB-06 · D2 |
| FR-06 | The system shall ask the user at most 3 short confirmation questions (choices, not free text; "other" allowed) for any field below the confidence threshold, and shall store the confirmed values — never the AI's unconfirmed guess as fact. | Must | PB-07 · D2 |
| FR-07 | The system shall display the user's garments as a grid (image, category, primary colour) and let the user filter by colour, season and category, alone or combined, showing a count of matching items. | Must | PB-08, PB-09 · D2 |
| FR-08 | The system shall let a user view one garment's details, edit any field, and delete the garment (with its photo, FR-02). | Should | PB-10, PB-11 · D2 |

### 3.3 AI Stylist (PSS D3)

| ID | Requirement | Priority | Trace |
|---|---|---|---|
| FR-09 | The system shall accept a plain-language outfit request (occasion + style + constraints, free text) and, if the request is empty or unclear, ask one clarifying question instead of guessing. | Must | PB-12 · D3 |
| FR-10 | The system shall return exactly 3 different, complete outfits per request, each differing in style (not just by one item), and every item in every outfit shall exist in the user's closet. | Must | PB-13 · D3 |
| FR-11 | Each suggested outfit shall carry a one-line reason (e.g. "warm colours, which you usually save") — generated by the LLM and validated before display. This is the former PB-24, merged into PB-13 (§7.2); it is a template line on the outfit card, not a separate system. | Must | PB-13 (ex PB-24) · D3 |
| FR-12 | The system shall let a user swap one item in an outfit ("I don't like these shoes") while keeping the rest of the outfit unchanged. | Should | PB-14 · D3 |
| FR-13 | The system shall consider occasion, weather, season and what the user wore recently when suggesting outfits, and shall not repeat a combination from the last 3 days without asking. | Should | PB-15 · D3 |
| FR-14 | The system shall let a user save a favourite outfit with one tap, list saved outfits, re-open one, and unsave it without deleting its garments. | Must | PB-16 · D3 |

### 3.4 Outfit Planner (PSS D4)

| ID | Requirement | Priority | Trace |
|---|---|---|---|
| FR-15 | The system shall show a 7-day outfit calendar (one outfit slot per day) and let a user place, move or remove an outfit on a day; a day with no outfit shows an empty slot, not an error. | Must | PB-17 · D4 |
| FR-16 | The system shall warn the user if the same garment (e.g. the same trousers) is planned twice within 3 days. | Should | PB-18 · D4 |
| FR-17 | The system shall surface, inside the Planner (and optionally by email — the existing email SaaS, Week 2, §5.9), garments not worn in 40 days, each with 3 new outfit ideas reusing the Stylist algorithm. It shall **not** add push notifications or a notification service. | Could | PB-19 · D4 |

### 3.5 Smart Shopping (PSS D5)

| ID | Requirement | Priority | Trace |
|---|---|---|---|
| FR-18 | The system shall compute a wardrobe-gap report from the real closet (variety per category: high / medium / limited) and name the single most valuable gap first. | Must | PB-20 · D5 |
| FR-19 | The system shall compute a Wardrobe Value score (0–100) for a product the user is considering, and the score shall increase when the product adds ≥3 new combinations. | Must | PB-21 · D5 |
| FR-20 | The system shall warn the user before a duplicate purchase (e.g. "you already have two similar blazers"). | Should | PB-22 · D5 |

### 3.6 Style Profile (PSS D6)

| ID | Requirement | Priority | Trace |
|---|---|---|---|
| FR-21 | The system shall learn, from the outfits and garments a user saves, which colours and styles they save most, and shall use that history to make later suggestions more personal. | Should | PB-23 · D6 |

### 3.7 Platform (PSS D7)

| ID | Requirement | Priority | Trace |
|---|---|---|---|
| FR-22 | The system shall store its data in the relational model of §5 (User, Garment, Outfit, PlannerEntry), with migrations that run cleanly on a fresh database and seed data of 20+ garments. | Must | PB-03 · D7 |
| FR-23 | The system shall provide API tests for garments, outfits and planner, so that a change does not silently break the MVP. | Must | PB-25 · D7 |
| FR-24 | The system shall deploy from GitHub — frontend on Vercel, backend on Render/Railway — with a demo deployable from `main`. | Must | PB-26 · D7 |
| FR-25 | The system shall work well on a phone (mobile-first): upload, closet browsing and outfit checking shall all be usable on a small screen. | Must | PB-27 · D7 |
| FR-26 | The repository, branching, `.gitignore` and LICENSE shall be set up, and the Kanban board with labelled Issues shall exist — both already done in Weeks 1–3 (PB-01, PB-02 are Done). | Must | PB-01, PB-02 · D7 |

---

## 4. Non-Functional Requirements

Each requirement states a measurable target where one already exists in Weeks 1–5; where no target exists yet, the requirement states how it will be measured in Week 7 testing instead of inventing a number.

| ID | Category | Requirement | Target / measure | Trace |
|---|---|---|---|---|
| NFR-01 | Performance | Closet grid loads fast enough to browse without waiting. | ≤3 s for 50 garments on a normal connection | PB-08 · Week 3, §3.3 |
| NFR-02 | Performance | Outfit generation does not leave the user staring at a spinner. | Vision runs once at upload, not at outfit time; outfit results cached; 10 s timeout with a rule-based fallback (top 3) | Week 2, risk 8 |
| NFR-03 | Performance | Uploads fail visibly, never silently. | Upload completes or fails with a visible state; non-image / >5 MB files are rejected with a clear message | PB-05 · Week 3, §3.3 |
| NFR-04 | Usability | Adding a garment is a 3-tap flow, not a form. | At most 3 short confirmation questions per garment; no screen needs a 15-field form | Week 1, §5.2 · Week 3, §2.2 |
| NFR-05 | Usability | The app is usable on the device the user actually carries. | Mobile-first; all MVP pages render and are usable on a phone | PB-27 · FR-25 |
| NFR-06 | Usability | The user can find a garment quickly. | A garment findable in <10 s (Week 4, §3.2, Knowledge measure) | Week 4, §3.2 |
| NFR-07 | Accuracy | AI detection is good enough to trust, and honest about what it does not know. | Category accuracy ≥85%, primary-colour accuracy ≥80% on the 100-image test set; every field carries a confidence score | Week 2, RFP · PB-06 |
| NFR-08 | Security & privacy | Photos and wardrobe data belong to their owner only. | Owner-only access; HTTPS everywhere; vendor retention ≤30 days; delete on garment deletion; no passwords stored by KOMOD itself (managed auth) | PB-28 · Week 2, §5.4–§5.5 |
| NFR-09 | Reliability | A single provider failure does not break the product. | Vision provider behind one swappable adapter; LLM never invents a garment — every item is validated against the closet before display | Week 2, §5.6–§5.7 |
| NFR-10 | Maintainability | The codebase stays changeable by one developer. | One adapter per external service; no vendor's raw response is the source of truth; canonical garment data is KOMOD's own | Week 2, risk 4 · Week 5, §5 (T6) |
| NFR-11 | Compatibility | The MVP runs on the stack chosen in Week 1. | React 19 + Vite, Node 22, Express 5, PostgreSQL 17, Cloudinary (Week 1, §7.1); major-version changes recorded | Week 1, §7 |
| NFR-12 | Cost | The MVP stays affordable on free tiers. | Cash cost ≤$10/month in the MVP (Week 2, §7; Week 5, §2.6) | Week 5, §2.6 |

**What is deliberately not a requirement:** native mobile apps, virtual try-on, social sharing, wearing statistics, an online store and payments (all deferred, Week 1, §5.3; Week 5, §3.4). If any of them is requested later, it enters as a change request after the Week 6 scope freeze (§7.3), not as a requirement here.

---

## 5. Data Requirements

### 5.1 Entities

| Entity | Purpose | Key fields |
|---|---|---|
| User | The owner of a wardrobe | id, email, name, password — **not** stored by KOMOD (managed auth provider holds it; KOMOD stores only the provider's user ID), style preferences, createdAt |
| Garment | One item of clothing in a closet | id, userId, imageUrl, cloudinaryPublicId, category, primaryColour, secondaryColours, pattern, material (probable, with confidence), fit, season, formality/style, confidence scores per AI field, confirmed (bool), usageCount, lastWornAt, createdAt |
| Outfit | A saved combination of garments | id, userId, garmentIds (≥2, all belonging to that user), occasion, season, reasonLine (FR-11), isFavourite, createdAt |
| PlannerEntry | One outfit planned for one day | id, userId, outfitId, date, createdAt |

### 5.2 Field rules

- **Garment.category** is required and must come from a fixed list (e.g. blazer, trousers, coat, top, dress, shoes, accessory); an AI value outside the list is rejected and asked of the user (FR-06).
- **Garment.primaryColour** is required; **secondaryColours** is a list, possibly empty. Colour values come from a fixed palette so filtering (FR-07) works — free-text colours are normalised at confirmation time.
- **Material and fit are "probable", never certain:** the AI returns them with a confidence score, and the UI must show them as a suggestion ("probably cotton") rather than a fact — Week 1, §5.2: the AI must not pretend to know fabric and fit with certainty from a photo.
- **confidence scores** are stored per AI-detected field, not as one score per garment, so low-confidence fields can be re-asked without re-running detection.
- **An Outfit must reference only garments belonging to the same user** (FR-10, NFR-09); the API rejects an outfit containing another user's garment, or a garment ID that does not exist.
- **Deleting a Garment** deletes its Cloudinary image (FR-02) and removes it from any saved Outfit / PlannerEntry that referenced it — the outfit is kept, marked as incomplete, not silently deleted.
- **PlannerEntry.date + userId is unique:** one outfit slot per user per day (FR-15); moving an outfit is an update, not a second entry.
- **usageCount / lastWornAt** are updated when an outfit is planned or marked worn; they are the data FR-16 (repetition warning) and FR-17 (40-day reminder) read — neither feature keeps its own copy of "when was this worn".

### 5.3 Data volumes (for NFR-01 and testing)

- Test wardrobe: 50 garments (Week 5, O1); seed data: 20+ garments (Week 3, §2.2, item 1.6).
- Accuracy test set: 100 images (Week 2, RFP) — the set NFR-07 is measured on.

---

## 6. User Stories — Expanded Acceptance Criteria

Week 3, §3.3 already wrote detailed acceptance criteria for the top 10 stories: **PB-05, PB-06, PB-07, PB-08, PB-09, PB-12, PB-13, PB-16, PB-17, PB-20**. They are not repeated here; the two additions to them are FR-11 (the one-line reason, merged from PB-24) on PB-13, and the field rules in §5.2. This section expands the remaining stories, as Week 3, §3.3 promised.

### PB-01 — Repo, branching, `.gitignore` and LICENSE (Must, 2 pts, Done — Week 1)
- Repo `mahtab-rp/KOMOD` is public, default branch `main`, MIT LICENSE and Node `.gitignore` (incl. `.env`) are committed.
- Branching (`main` / `develop` / `feature/*`) and Conventional Commits are documented in Week 1, §9.4 and followed for every later week.
- No secrets, `node_modules/`, or uploaded photos are committed.

### PB-02 — Kanban board and labelled Issues (Must, 2 pts, Done — Week 3)
- Board "KOMOD — Product Backlog & Sprint Board" exists in GitHub Projects with the 5 columns Backlog / To Do / In Progress / In Review / Done and the WIP limits of Week 3, §4.2.
- Every backlog item is one Issue, labelled by epic, type and priority (Week 3, §4.4); PB-01 and PB-02 are in Done.
- **Note:** the 27 Issues (after the §7 decision) are created when this document is approved — the board is still empty at the time of writing, as noted in Week 3, §4.6.

### PB-03 — Database schema (Must, 5 pts, Impl-1)
- Schema implements §5.1 exactly: User, Garment, Outfit, PlannerEntry, with the relations user → garments, outfit → garments, planner day → outfit.
- Migrations run cleanly on a fresh PostgreSQL 17 database; seed data loads 20+ garments.
- Deleting a garment deletes its Cloudinary image and marks dependent outfits incomplete (§5.2), never orphans them.

### PB-04 — Register and create a profile (Must, 3 pts, Impl-1)
- Sign-up, email verification, sign-in, sign-out and password reset all work through the managed auth provider (FR-01).
- A new user lands in an empty closet with a clear "upload your first item" state, not a blank page.
- Profile fields are editable; deleting the account deletes all user data (FR-03).

### PB-10 — View and edit one garment (Should, 2 pts, Impl-2)
- The garment detail view shows image, all detected/confirmed fields, and confidence where the value is AI-suggested.
- Every field is editable; saving updates the closet immediately and keeps the garment's usage history.
- Editing cannot change the garment's owner or its image URL directly — a new photo is a new upload (FR-04).

### PB-11 — Delete a garment (Should, 2 pts, Impl-2)
- Deletion asks for confirmation, then removes the garment, its Cloudinary image, and its planner entries (FR-02, §5.2).
- Saved outfits that contained it are kept and marked incomplete, with the missing item named.
- After deletion the closet count and filters update immediately.

### PB-14 — Swap one item in an outfit (Should, 3 pts, Impl-3)
- From an outfit card, the user can replace one item ("I don't like these shoes"); the other items stay exactly as they were.
- The replacement comes from the user's closet, fits the same slot (e.g. shoes for shoes), and is validated before display (NFR-09).
- The user can swap again, or undo the swap back to the original item.

### PB-15 — Context-aware suggestions (Should, 5 pts, Impl-3)
- Suggestions take occasion, season and recently-worn items into account; an outfit repeating a combination from the last 3 days is not suggested without asking (FR-13).
- Weather is used when available; when it is not available, the suggestion says so instead of inventing a forecast.
- A request with no usable context still returns 3 outfits (FR-10) rather than failing.

### PB-18 — Repetition warning (Should, 3 pts, Impl-3)
- Planning the same garment twice within 3 days shows a warning before the plan is saved (FR-16).
- The warning names the garment and the days; the user can still save the plan if they choose to.
- The warning is computed from `lastWornAt` / planner entries (§5.2), not from a separate log.

### PB-19 — 40-day unworn reminder (Could, 3 pts, Impl-4) — kept, narrowed (§7.1)
- Garments with `lastWornAt` older than 40 days (or never worn) appear in the Planner as "forgotten clothes", each with 3 new outfit ideas (FR-17).
- The reminder is shown in-app and optionally by email; there is no push notification and no new notification service.
- The user can dismiss a reminder for that garment, or mark the garment as worn, and it leaves the list.

### PB-21 — Wardrobe Value score (Must, 5 pts, Impl-3)
- For a product the user is considering, the system shows a score 0–100 with the named gap it fills (FR-19).
- A product adding ≥3 new combinations scores higher than one adding none; a duplicate scores lower than a gap-filler (Week 3, §2.2, item 1.5.4).
- The score is computed from the real closet, not hard-coded, and the calculation is explainable in one line.

### PB-22 — Duplicate warning (Should, 3 pts, Impl-3)
- When the user considers a product similar to garments already owned (same category + close colour), the system says so — e.g. "you already have two similar blazers" (FR-20).
- The warning names the similar garments so the user can judge for themselves; it never blocks a purchase, only warns.
- "Similar" is defined and recorded (category + colour + form), not left to the LLM's judgement alone.

### PB-23 — Learn colours and styles the user saves (Should, 5 pts, Impl-4)
- The system records which colours and styles appear in saved outfits and uses that history to rank later suggestions (FR-21).
- Learning is visible: the Style Profile shows the colours/styles the system has learned, and the user can correct them.
- With no saved history yet, suggestions fall back to the general rules (FR-10, FR-13) — the Stylist never fails for a new user.

### PB-24 — Explanation of suggestions (Could, 3 pts) — REMOVED, merged into PB-13 (§7.2)
- No separate story, no separate system. Its requirement survives as FR-11: one validated reason line per outfit, on the outfit card.
- The backlog, sprint plan and epic totals in §2 already reflect the removal (27 items, 98 points).

### PB-25 — API tests (Must, 5 pts, Impl-4)
- Tests cover garments, outfits and planner endpoints: happy path, invalid input rejected, and an outfit referencing a garment that does not exist rejected (FR-23, §5.2).
- Tests run from the repository with one command and pass before the Impl-4 demo; a failing test blocks the release, not the other way round.

### PB-26 — Deployment from GitHub (Must, 3 pts, Impl-4)
- Frontend deploys on Vercel and backend on Render/Railway, automatically from GitHub, over HTTPS (FR-24).
- The demo is deployable from `main`; environment variables live in the platform, never in the repo.
- A failed deploy is visible (not silent) and the previous working deploy stays up until it is fixed.

### PB-27 — Works well on a phone (Must, 3 pts, Impl-2)
- Upload, closet grid, filters, outfit request and outfit cards are all usable on a phone screen (FR-25, NFR-05).
- No MVP flow requires a desktop, a mouse, or horizontal scrolling; text is readable without zooming.
- Tested on a real phone (the owner's iPhone), not only in a desktop browser's mobile view.

### PB-28 — Photos visible only to me (Must, 3 pts, Impl-1)
- No other signed-in user can open another user's photo URL or garment record; direct URL guessing returns nothing (FR-02, NFR-08).
- Photos are served over HTTPS, retention with vendors is ≤30 days, and deletion removes the Cloudinary asset.
- The privacy rule is stated in the app where photos are uploaded, in one sentence, not buried in a document.

---

## 7. Decisions Made in Week 6

### 7.1 PB-19 — KEPT, narrowed

**Decision: keep PB-19 as a Could item (3 pts, Impl-4), in the narrowed form in FR-17.**

Week 4 flagged it because it "adds a notification system the MVP does not otherwise need" and is "the only item that implies push notifications". On re-examination in Week 6, that objection is answered without removing the feature: the reminder does not need push at all. Week 2, §5.9 already includes email reminders ("this coat hasn't been worn in 40 days") in the email SaaS the project buys, and the Planner already shows a calendar the user opens. So PB-19 is kept as an in-Planner list plus an optional email, reusing systems that already exist — no new service, no push.

It is also kept because it serves the Knowledge goal directly: the Week 1 problem statement is that users *forget clothes they own* — a 40-day reminder is the feature that catches exactly that failure. Removing it would remove the only feature that re-surfaces forgotten garments. If Impl-4 runs short, PB-19 is still the first item cut (it is the only remaining Could item), exactly as Week 5, §3.5 said.

### 7.2 PB-24 — REMOVED as a standalone item, merged into PB-13

**Decision: remove PB-24 from the backlog; its requirement survives as FR-11 inside PB-13.**

Week 4 flagged it because it "explains a decision rather than improving Knowledge, Creativity or Decision-making" and is "a trust feature, not a goal feature". Week 6 agrees with the diagnosis but not with keeping it as a separate item: the explanation is *already* required elsewhere. Week 2, §5.7 requires the LLM Stylist to "explain each choice", and FR-10 already returns outfits the LLM must justify. A separate PB-24 would therefore build a second explanation feature on top of the first — a duplicate, not a feature.

So PB-24 is removed (27 items, 98 points, §2), and the explanation lives where it belongs: one validated reason line per outfit, on the outfit card, generated by the LLM and checked against the closet before display (FR-11, NFR-09). Nothing the user was promised is lost; what is lost is a duplicate backlog item and 3 points of Impl-4 work. If the course instructor disagrees, the reversal is cheap: restore PB-24 as a Could item (3 pts, Impl-4) and delete FR-11's note — the totals return to 28 items / 101 points.

### 7.3 Scope freeze after Week 6

Per Week 5, §7, condition 2: **no new feature enters the backlog as a Must after Week 6.** New ideas go in as Could, or wait for a later release. Any requirement that contradicts the Week 5 PSS (e.g. a payment flow, a social feed) is recorded as a change request with its cost in points, and is decided at the Week 7 review — it is not silently added to this document. This freeze is what makes the Week 5 feasibility verdict (GO) still true in Week 7.

---

## 8. Traceability Matrix

Every requirement traces back to a goal and forward to a test (Week 7). "Test" here is the Week 7 test plan's target, not a test already run.

| Goal | Functional requirements | Backlog | PSS deliverable | Tested in Week 7 by |
|---|---|---|---|---|
| Knowledge | FR-04–FR-08, FR-17 | PB-05–PB-11, PB-19 | D2, D4 | 50-garment digitisation test; filter/find test; 40-day reminder check |
| Creativity | FR-09–FR-16 | PB-12–PB-19 | D3, D4 | 3-outfit test (exactly 3, all owned, styles differ); swap test; planner test |
| Decision-making | FR-18–FR-21 | PB-20–PB-23 | D5, D6 | Gap report on a real closet; Wardrobe Value score check; duplicate warning check |
| (Enabler) | FR-01–FR-03, FR-22–FR-26 | PB-01–PB-04, PB-25–PB-28 | D7 | Auth/privacy test; API tests; deployment from `main`; phone test |

**Coverage check:** every Must requirement (FR-01, FR-02, FR-04–FR-07, FR-09–FR-11, FR-14, FR-15, FR-18, FR-19, FR-22–FR-26) maps to a Must backlog item, and every backlog item except the removed PB-24 has at least one FR. No FR is orphaned (without a PB) and no PB is unexpanded (without an FR or an acceptance-criteria section in §6 / Week 3, §3.3).

---

## 9. Open Questions (not decided here)

| # | Question | Why it is open | Decided by |
|---|---|---|---|
| Q1 | Which Vision API provider, and which LLM provider? | The RFP (Week 2) has not been answered; the requirements are written provider-neutrally on purpose (NFR-09, NFR-10). | RFP responses, before Impl-1 |
| Q2 | App UI language — English, Persian, or both? | Documentation is English; the user speaks Persian. No decision was recorded in Weeks 1–5. This document assumes English UI (matching the docs) and flags it for confirmation. | Mahtab, at Week 7 review |
| Q3 | Will 3–5 real pilot users actually test the MVP before Impl-2? | Assumed in Week 5, §3.7; no pilot users are named yet. If none are found, FR-06/FR-13 validation falls back to the owner's own wardrobe. | Mahtab, before Impl-2 |
| Q4 | What counts as "similar" for the duplicate warning (FR-20)? | Category + colour + form is proposed in PB-22; the exact similarity rule is an implementation decision, tested in Week 7. | Impl-3, with the Week 7 test |
| Q5 | Exact weather source for FR-13? | "Weather when available" is specified; no provider is chosen, and the requirement explicitly forbids inventing a forecast. | Impl-2/Impl-3 provider choice |

---

## 10. Risks to the Requirements

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| RQ1 | Requirements are assumed, not observed (no real users yet) | High | Medium | Validate with 3–5 pilot users before Impl-2; change by recorded change request (§7.3) |
| RQ2 | The Vision provider fails the RFP accuracy test, and FR-05/NFR-07 cannot be met as written | Medium | High | User confirmation (FR-06) is the fallback; provider is swappable (NFR-09); test in Impl-1, not later |
| RQ3 | Scope creep after the Week 6 freeze — "just one more feature" | Medium | High | Freeze in §7.3; Week 7 reviews the backlog against this document and the PSS |
| RQ4 | A requirement is ambiguous in a way only coding reveals (e.g. "similar" in FR-20) | Medium | Medium | Ambiguities are recorded as Q4/Q5, not guessed at; the Week 7 test plan turns each into a pass/fail check |
| RQ5 | The PB-24 removal is contested (instructor expects the item kept) | Low | Low | Reversal is cheap and recorded in §7.2 (restore as Could, 3 pts); FR-11 already preserves the user-visible behaviour |

---

## 11. Definition of Done — Week 6

Week 6 is complete when **all** of the following are true:

- [x] Functional requirements are written, grouped by section, each with a priority and a trace to a backlog item and a PSS deliverable (§3)
- [x] Non-functional requirements are written with measurable targets where they exist (§4)
- [x] Data requirements are written: entities, fields and validation rules (§5)
- [x] Acceptance criteria are expanded for every backlog item not already detailed in Week 3, §3.3 (§6)
- [x] The PB-19 / PB-24 decision deferred from Week 4 is made and recorded, with its effect on totals and sprints (§2, §7)
- [x] The scope freeze after Week 6 is recorded (§7.3)
- [x] Traceability from goals to requirements to backlog to tests is shown (§8)
- [x] Open questions and risks to the requirements are recorded (§9–§10)
- [ ] This document is committed in `week-06/README.md` and the commit is on `main`

---

## 12. Retrospective (Week 6)

*To be filled in at the end of the week.*

- **What worked:**
- **What was hard:**
- **What changes next week:**

---

## 13. Next Step

**Week 7 — Phase review, testing & wrap-up:** review Weeks 1–6 against the strategy (Week 4) and the feasibility verdict (Week 5), correct the totals lines in Weeks 3–4 (§2.1), run the test plan against the traceability matrix (§8), and write the next-step plan for implementation (Impl-1 to Impl-4, 98 points). Week 7 is the last planning week; nothing new enters scope there without a recorded change request.

*See also: [Week 1](../week-01/README.md) — Environment & SDLC · [Week 2](../week-02/README.md) — Software Sourcing · [Week 2 RFP](../week-02/RFP.md) — KOMOD-RFP-2026-01 · [Week 3](../week-03/README.md) — WBS, Kanban Board & Product Backlog · [Week 4](../week-04/README.md) — Project Selection & Strategy · [Week 5](../week-05/README.md) — Feasibility & BPP (draft, awaiting approval)*
