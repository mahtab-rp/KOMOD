# KOMOD — Week 3: Project Management — WBS, Kanban Board & Product Backlog

**Project:** KOMOD — AI-powered digital wardrobe and personal styling platform
**Slogan:** "Wear more. Buy less. Style better."
**Repository:** [mahtab-rp/KOMOD](https://github.com/mahtab-rp/KOMOD)
**Week:** 3 — Project Management (Azure/Git)
**Deliverables:** This document — Work Breakdown Structure (WBS), Kanban Board design, and Product Backlog
**SDLC:** Agile Scrum, 1-week sprints (see [week-01](../week-01/README.md))
**Date:** 29 November 2026
**Status:** Complete

---

## 1. Purpose

Week 3 turns the Week 1 plan and the Week 2 sourcing decisions into work that can actually be done, tracked, and reviewed. It answers three questions:

1. **What work is there?** — the Work Breakdown Structure (WBS).
2. **In what order, and how important is each piece?** — the Product Backlog.
3. **How do we see the work moving?** — the Kanban Board.

The course topic names Azure/Git. This project uses **GitHub** as its project-management tool — GitHub Projects for the Kanban board and GitHub Issues for backlog items — because the code, the documentation, and the board live in one place. Azure Boards is discussed in §3.6 as the alternative; the concepts (board, columns, WIP limits, work items) are the same, and the work defined here maps directly onto Azure Boards if the project moves there.

> **Rule for the rest of the project:** no work is started unless it is a backlog item, and no backlog item is finished unless it meets its acceptance criteria and its Definition of Done (Week 1, §10).

---

## 2. Work Breakdown Structure (WBS)

The WBS breaks the KOMOD MVP into manageable work packages. It is product-oriented, not person-oriented: each package produces a deliverable, not just activity. Level 1 is the whole MVP; Level 2 is a major area; Level 3 is a work package; Level 4 (where shown) is a concrete task.

### 2.1 WBS — Hierarchical Breakdown

```text
1  KOMOD MVP
├── 1.1  Project Management & Setup
│   ├── 1.1.1  Repository, branching & Git workflow
│   ├── 1.1.2  Project board, Issues & labels
│   ├── 1.1.3  Documentation structure (week-01 … week-07)
│   └── 1.1.4  Sprint planning & reviews
├── 1.2  Design & UX (Figma)
│   ├── 1.2.1  Wireframes — Home, Closet, Stylist, Planner
│   ├── 1.2.2  Design system — colours, type, components
│   └── 1.2.3  Usability test with 3–5 users
├── 1.3  Frontend — React + Vite
│   ├── 1.3.1  App shell, routing & navigation
│   ├── 1.3.2  Auth pages (sign-up, sign-in, profile)
│   ├── 1.3.3  My Closet — grid, filters & garment detail
│   ├── 1.3.4  Upload flow — photo, AI preview, confirmation
│   ├── 1.3.5  AI Stylist — request form & outfit cards
│   ├── 1.3.6  Outfit Planner — weekly calendar
│   ├── 1.3.7  Smart Shopping — gap view & Wardrobe Value
│   └── 1.3.8  Style Profile — preferences & history
├── 1.4  Backend — Node.js + Express
│   ├── 1.4.1  API skeleton, routing & error handling
│   ├── 1.4.2  Auth integration (managed auth provider)
│   ├── 1.4.3  Garments API — CRUD, filters, usage counts
│   ├── 1.4.4  Outfits API — create, list, save favourite
│   ├── 1.4.5  Planner API — calendar entries
│   ├── 1.4.6  Shopping API — gap analysis & value score
│   └── 1.4.7  Input validation, rate limits & logging
├── 1.5  AI Services
│   ├── 1.5.1  Vision API integration — upload → detection
│   │   ├── 1.5.1.1  Provider adapter (swappable)
│   │   └── 1.5.1.2  Confidence handling & user confirmation
│   ├── 1.5.2  Outfit-combination algorithm
│   │   ├── 1.5.2.1  Colour-harmony & occasion rules
│   │   └── 1.5.2.2  Ranking & anti-repetition rules
│   ├── 1.5.3  LLM Stylist integration — prompts & validation
│   └── 1.5.4  Wardrobe-gap / Wardrobe Value calculation
├── 1.6  Data & Database — Managed PostgreSQL
│   ├── 1.6.1  Data model — User, Garment, Outfit, PlannerEntry
│   ├── 1.6.2  Migrations (Prisma) & seed data
│   └── 1.6.3  Image storage — Cloudinary upload / delete
├── 1.7  Testing, Quality & Release
│   ├── 1.7.1  Unit tests — outfit & gap algorithms
│   ├── 1.7.2  API tests — garments, outfits, planner
│   ├── 1.7.3  Manual test — full user journey (upload → outfit → save)
│   ├── 1.7.4  Deployment — Vercel (frontend) + Render/Railway (backend)
│   └── 1.7.5  Demo preparation & release notes
└── 1.8  Planning Artefacts (Weeks 1–7, this course phase)
    ├── 1.8.1  Week 1 — Environment & SDLC
    ├── 1.8.2  Week 2 — Sourcing & RFP
    ├── 1.8.3  Week 3 — WBS, Kanban & Product Backlog (this document)
    ├── 1.8.4  Week 4 — Strategic alignment & ISP matrices
    ├── 1.8.5  Week 5 — Project Charter, PSS & feasibility (NPV/ROI)
    ├── 1.8.6  Week 6 — Requirements & User Stories
    └── 1.8.7  Week 7 — Phase review, testing & wrap-up
```

**Scope check:** every MVP feature from Week 1 (§5.3) appears in the WBS — registration/profile (1.3.2, 1.4.2), photo upload (1.3.4, 1.5.1), AI detection (1.5.1), user confirmation (1.3.4, 1.5.1.2), closet display (1.3.3, 1.4.3), filtering (1.3.3, 1.4.3), outfit request (1.3.5, 1.4.4, 1.5.2, 1.5.3), 3 outfits (1.5.2, 1.5.3), save favourite (1.3.5, 1.4.4). Deferred features (online store, seller comparison, virtual try-on, social network) are **not** in the WBS.

### 2.2 WBS Dictionary — Main Work Packages

| WBS | Work package | Owner | Deliverable | Acceptance criteria |
|---|---|---|---|---|
| 1.1 | Project Management & Setup | mahtab-rp | Repo, board, docs structure, sprint cadence | Board exists; every backlog item is an Issue; `main` is protected (Week 1, §9.3) |
| 1.2 | Design & UX | mahtab-rp | Figma wireframes + design system | Wireframes cover Home, Closet, Stylist, Planner; tested with ≥3 users; no screen needs a 15-field form |
| 1.3 | Frontend | mahtab-rp | React app, all MVP pages | Every MVP page renders; closet grid filters by colour/season/category; works on mobile first |
| 1.4 | Backend | mahtab-rp | Express REST API | All MVP endpoints return correct data; validation rejects bad input; no secrets in the repo |
| 1.5.1 | Vision API integration | mahtab-rp | Upload → detection, with confirmation | Category ≥85% and colour ≥80% on the 100-image test (Week 2, RFP); low-confidence fields ask the user |
| 1.5.2 | Outfit-combination algorithm | mahtab-rp | Ranking algorithm (own code) | Every suggested outfit uses only garments in the closet; no outfit repeats the last 3 days' combination without asking |
| 1.5.3 | LLM Stylist integration | mahtab-rp | Prompt + validation layer | LLM never invents a garment; every item in its answer exists in the closet and is validated before display |
| 1.5.4 | Wardrobe-gap / Wardrobe Value | mahtab-rp | Gap report + score (0–100) | Score increases when a purchase adds ≥3 new combinations; a duplicate scores lower than a gap-filler |
| 1.6 | Data & Database | mahtab-rp | PostgreSQL schema + migrations | Migrations run cleanly on a fresh database; seed data loads 20+ garments; deleting a garment deletes its Cloudinary image |
| 1.7 | Testing, Quality & Release | mahtab-rp | Tests, deployment, demo | Algorithm unit tests pass; full journey (upload → outfit → save) works end-to-end; demo deploys from `main` |
| 1.8 | Planning Artefacts | mahtab-rp | week-01 … week-07 READMEs | Each week has its own README in its own folder; each meets its course milestone |

---

## 3. Product Backlog

### 3.1 How the backlog is ordered

- **Priority (MoSCoW):** Must = MVP cannot ship without it; Should = important, but the MVP can ship without it; Could = nice to have, only if time remains.
- **Story points:** Fibonacci (1, 2, 3, 5, 8). 1 = trivial, 3 = a day's work, 5 = several days, 8 = the largest item we allow — anything larger must be split. Points are relative effort, not hours.
- **Sprint:** planning weeks are Weeks 3–7 of this course phase. Implementation sprints follow after Week 7 (see §4): Impl-1 = vertical slice, Impl-2 = closet + stylist, Impl-3 = planner + shopping, Impl-4 = profile, polish & release.
- **One Issue per item:** every row below becomes one GitHub Issue, labelled by epic, type, and priority (see §3.6).

### 3.2 Backlog — Full Table (28 items)

| ID | Epic | User story | Priority | Points | Sprint |
|---|---|---|---|---|
| PB-01 | Platform | As a developer, I want the repo, branching, `.gitignore` and LICENSE set up, so that work starts on a clean, protected base. | Must | 2 | Week 1 (done) |
| PB-02 | Platform | As a developer, I want a Kanban board and labelled Issues, so that every piece of work is visible and trackable. | Must | 2 | Week 3 |
| PB-03 | Platform | As a developer, I want the database schema for User, Garment, Outfit and PlannerEntry, so that the API and UI share one data model. | Must | 5 | Impl-1 |
| PB-04 | My Closet | As a user, I want to register and create a profile, so that my wardrobe is private to me. | Must | 3 | Impl-1 |
| PB-05 | My Closet | As a user, I want to upload a clothing photo from my phone, so that the garment enters my digital closet. | Must | 5 | Impl-1 |
| PB-06 | My Closet | As a user, I want the AI to detect the category and colour of a garment, so that I do not have to type them in. | Must | 5 | Impl-1 |
| PB-07 | My Closet | As a user, I want to confirm uncertain details with 2–3 short questions, so that my closet stays accurate without a long form. | Must | 3 | Impl-1 |
| PB-08 | My Closet | As a user, I want to see my clothes as a grid, so that I can browse my whole wardrobe at a glance. | Must | 3 | Impl-2 |
| PB-09 | My Closet | As a user, I want to filter clothes by colour, season and category, so that I can find the right item quickly. | Must | 3 | Impl-2 |
| PB-10 | My Closet | As a user, I want to view and edit one garment's details, so that I can fix a wrong detection. | Should | 2 | Impl-2 |
| PB-11 | My Closet | As a user, I want to delete a garment, so that my closet stays up to date — and its photo is deleted too. | Should | 2 | Impl-2 |
| PB-12 | AI Stylist | As a user, I want to ask for an outfit in plain language (e.g. "stylish and comfortable for university tomorrow"), so that I do not need to know styling rules. | Must | 5 | Impl-2 |
| PB-13 | AI Stylist | As a user, I want 3 different outfits for one request, so that I can choose instead of accepting a single answer. | Must | 5 | Impl-2 |
| PB-14 | AI Stylist | As a user, I want to swap one item in an outfit (e.g. "I don't like these shoes"), so that the rest of the outfit stays as I liked it. | Should | 3 | Impl-3 |
| PB-15 | AI Stylist | As a user, I want the stylist to consider occasion, weather, season and what I wore recently, so that suggestions fit the day. | Should | 5 | Impl-3 |
| PB-16 | AI Stylist | As a user, I want to save a favourite outfit, so that I can find it again later. | Must | 2 | Impl-2 |
| PB-17 | Outfit Planner | As a user, I want a weekly outfit calendar, so that I can plan next week's outfits in advance. | Must | 5 | Impl-3 |
| PB-18 | Outfit Planner | As a user, I want to be warned if I wore the same trousers twice in 3 days, so that I avoid excessive repetition. | Should | 3 | Impl-3 |
| PB-19 | Outfit Planner | As a user, I want a reminder for clothes not worn in 40 days, with 3 new outfit ideas, so that forgotten clothes come back into use. | Could | 3 | Impl-4 |
| PB-20 | Smart Shopping | As a user, I want a wardrobe-gap report (which categories are limited), so that I know what I genuinely lack. | Must | 5 | Impl-3 |
| PB-21 | Smart Shopping | As a user, I want a Wardrobe Value score (0–100) for a product I consider buying, so that I know whether it is worth buying. | Must | 5 | Impl-3 |
| PB-22 | Smart Shopping | As a user, I want to be told "you already have two similar blazers", so that I do not buy a duplicate. | Should | 3 | Impl-3 |
| PB-23 | Style Profile | As a user, I want the system to learn which colours and styles I save most, so that suggestions get more personal over time. | Should | 5 | Impl-4 |
| PB-24 | Style Profile | As a user, I want an explanation ("I suggested this because you usually save warm colours"), so that I trust the suggestion. | Could | 3 | Impl-4 |
| PB-25 | Platform | As a developer, I want API tests for garments, outfits and planner, so that a change does not silently break the MVP. | Must | 5 | Impl-4 |
| PB-26 | Platform | As a developer, I want the app deployed from GitHub (Vercel + Render/Railway), so that the demo is online without server administration. | Must | 3 | Impl-4 |
| PB-27 | Platform | As a user, I want the app to work well on my phone, so that I can upload and check outfits anywhere. | Must | 3 | Impl-2 |
| PB-28 | Platform | As a user, I want my photos visible only to me, so that my wardrobe stays private. | Must | 3 | Impl-1 |

**Totals:** 28 items · Must: 19 · Should: 7 · Could: 2 · Story points: 101 (Must: 72, Should: 23, Could: 6). The MVP is the 19 Must items (72 points); Should/Could items are ordered after them and are the first to be cut if time runs short. (After Week 6: 27 items / 98 points — see week-07, §5.)

### 3.3 Acceptance Criteria — Top 10 Stories (detailed)

**PB-05 — Upload a clothing photo**
- Accepts JPEG/PNG up to 5 MB from a phone; rejects other types with a clear message.
- Photo is stored in Cloudinary and the garment record stores only its URL + public ID.
- Upload completes or fails with a visible state; no silent failure.

**PB-06 — AI detects category and colour**
- Returns category, primary colour, pattern, season and formality for a single-garment photo.
- Category accuracy ≥85% and primary-colour accuracy ≥80% on the 100-image test set.
- Every field carries a confidence score; fields below threshold are marked for confirmation.

**PB-07 — Confirm uncertain details**
- At most 3 short questions per garment (colour, fit, sleeve length).
- Each question offers choices, not free text; "other" is allowed.
- After confirmation, the garment appears in the closet with the confirmed values.

**PB-08 — Closet grid**
- Shows all garments as a grid with image, category and primary colour.
- Loads in ≤3 seconds for 50 garments on a normal connection.
- Empty closet shows a clear "upload your first item" state, not a blank page.

**PB-09 — Filter clothes**
- Filters by colour, season and category, alone or combined.
- Filtering is instant (no full page reload) and shows a count of matching items.
- Clearing all filters returns the full closet.

**PB-12 — Ask for an outfit in plain language**
- Accepts a free-text request (occasion + style + constraints).
- The request is understood without the user learning any special syntax.
- An empty or unclear request asks one clarifying question instead of guessing.

**PB-13 — 3 different outfits per request**
- Returns exactly 3 complete outfits, each with top, bottom, shoes and accessories where applicable.
- The 3 outfits differ in style (e.g. minimal, feminine, bold), not just by one item.
- Every item in every outfit exists in the user's closet.

**PB-16 — Save a favourite outfit**
- One tap saves the outfit; it appears in a "Favourites" list.
- A saved outfit can be opened again and re-applied to the planner.
- Unsaving removes it without deleting the garments.

**PB-17 — Weekly outfit calendar**
- Shows 7 days (Saturday–Friday in the Week 2 example, or the user's week) with one outfit slot per day.
- An outfit can be placed, moved to another day, or removed.
- A day with no outfit shows an empty slot, not an error.

**PB-20 — Wardrobe-gap report**
- Reports variety per category (high / medium / limited) — e.g. tops high, shoes limited.
- The report is computed from the real closet, not hard-coded.
- It names the single most valuable gap first.

*Acceptance criteria for PB-01–PB-04, PB-10–PB-11, PB-14–PB-15 and PB-18–PB-19, PB-21–PB-28 are the short criteria in their WBS packages (§2.2) and in the Week 6 requirements document; they are expanded there rather than repeated here.*

### 3.4 Backlog by Epic (summary)

| Epic | Items | Must | Points | First sprint |
|---|---|---|---|---|
| Platform & Setup | PB-01, PB-02, PB-03, PB-25, PB-26, PB-27, PB-28 (7) | 7 | 23 | Week 1 / Impl-1 |
| My Closet | PB-04 – PB-11 (8) | 6 | 26 | Impl-1 |
| AI Stylist | PB-12 – PB-16 (5) | 3 | 20 | Impl-2 |
| Outfit Planner | PB-17 – PB-19 (3) | 1 | 11 | Impl-3 |
| Smart Shopping | PB-20 – PB-22 (3) | 2 | 13 | Impl-3 |
| Style Profile | PB-23 – PB-24 (2) | 0 | 8 | Impl-4 |
| **Total** | **28** | **19** | **101** | — |
After Week 6: 27 items, Must 19, 98 points (Style Profile 8 → 5 pts, PB-24 removed).

---

## 4. Kanban Board Design

### 4.1 Board

- **Name:** KOMOD — Product Backlog & Sprint Board
- **Tool:** GitHub Projects (board view), in the same repository — [mahtab-rp/KOMOD](https://github.com/mahtab-rp/KOMOD)
- **One card = one Issue = one backlog item** (PB-01 … PB-28). A card never represents "work in general"; if work has no Issue, it does not exist on the board.
- **One PR per card:** work is done on a feature branch and merged by pull request linked to the Issue (`Closes #n` in the PR description). The card moves to In Review when the PR is opened, and to Done only when the PR is merged.

### 4.2 Columns and WIP Limits

| Column | WIP limit | Definition — a card is here when… | Exit rule |
|---|---|---|---|
| **Backlog** | — (unlimited) | The item is defined and prioritised, but not selected for the current sprint. | Moved to To Do only at Sprint Planning. |
| **To Do** | 5 | Selected for the current sprint, defined, and ready to start (acceptance criteria written, dependencies clear). | Work starts; the developer takes the top item only. |
| **In Progress** | 3 | Actively being worked on (branch exists, code or document is being written). Solo project: in practice 1 at a time; limit 3 allows a code item + a docs item + a blocked item. | Work is complete and a PR is opened, or the item is blocked (see below). |
| **In Review** | 2 | A PR is open and waiting for review against the acceptance criteria and Definition of Done. | PR is merged → Done. PR needs changes → back to In Progress. |
| **Done** | — (unlimited) | Merged to `main` (or, for planning artefacts, committed to `main`) and verified against its acceptance criteria. | Never moves back, except by a bug Issue that references it. |

**Blocked:** a card that cannot proceed gets the `blocked` label and a comment stating what is blocking it and what would unblock it. It stays in its column, counts toward that column's WIP limit, and is discussed first at the next review — it is never silently left in In Progress.

### 4.3 How Cards Move

```text
Backlog → (Sprint Planning) → To Do → (start work) → In Progress
  → (PR opened) → In Review → (PR merged) → Done
In Review → (changes requested) → In Progress
Any column → (blocked) → stays, labelled `blocked`
```

- Cards move **right only**, except In Review → In Progress for rework.
- Nothing jumps from Backlog straight to In Progress, and nothing is marked Done without a merged PR / committed file.
- At the end of each sprint, unfinished To Do / In Progress cards return to the Backlog for re-prioritisation — they are not carried silently into the next sprint.

### 4.4 Labels

| Label group | Labels | Use |
|---|---|---|
| Type | `type: feature`, `type: bug`, `type: docs`, `type: chore` | What kind of work it is. Every card has exactly one type label. |
| Priority | `priority: must`, `priority: should`, `priority: could` | MoSCoW priority from §3.2. |
| Section / Epic | `epic: closet`, `epic: stylist`, `epic: planner`, `epic: shopping`, `epic: profile`, `epic: platform` | Which of the 5 sections (or platform) the item belongs to. |
| State | `blocked`, `needs-review`, `good-first-issue` | `blocked` as in §4.2; `needs-review` for a PR waiting; `good-first-issue` is unused in a solo project and is kept only for completeness. |
| Sprint | `sprint: week-3`, `sprint: impl-1`, etc. | Which sprint the item is assigned to. |

### 4.5 GitHub Projects + Issues — How They Are Used

| Practice | Rule |
|---|---|
| One Issue per backlog item | Title: `[PB-12] Ask for an outfit in plain language`. Body: the user story, acceptance criteria, priority, points, sprint. |
| Issue templates | Use the `.github/ISSUE_TEMPLATE/` files from Week 1 (bug_report, feature_request) for new Issues; backlog items use the feature template. |
| Board views | Board view (the Kanban in §4.2) for daily work; Table view grouped by Epic for Sprint Planning; a "Blocked" filter view for reviews. |
| Fields on the board | Status (the 5 columns), Priority, Points, Epic, Sprint. Status is the board column; the other fields are shown on the card. |
| Pull requests | Every PR links its Issue, uses the PR template, and is titled with the Conventional Commit prefix (e.g. `feat: ask for outfit in plain language`). |
| Definition of Done | A card is Done only when: acceptance criteria pass, the PR is merged to `main`, and the change is visible in the repo (code or `week-*/README.md`). |

### 4.6 Setup Checklist — Creating the Board in GitHub Projects

- [ ] In the KOMOD repository, open **Projects → New project → Board**, name it `KOMOD — Product Backlog & Sprint Board`.
- [ ] Add the 5 columns: Backlog, To Do, In Progress, In Review, Done.
- [ ] Set WIP limits as a board note (GitHub Projects has no built-in WIP enforcement): To Do 5, In Progress 3, In Review 2.
- [ ] Add custom fields: Priority (Must / Should / Could), Points (number), Epic (Closet / Stylist / Planner / Shopping / Profile / Platform), Sprint (Week 3 / Impl-1 / Impl-2 / Impl-3 / Impl-4).
- [ ] Create the labels in §4.4 under **Issues → Labels** (type, priority, epic, state, sprint).
- [ ] Create one Issue per backlog item PB-01 … PB-28, with the labels, priority, points, epic and sprint from §3.2, and add each Issue to the board in the Backlog column.
- [ ] Move PB-02 (this board) and the Week 3 planning items to Done once this document is committed.
- [ ] Verify: the board shows 28 cards in Backlog (minus any already Done), grouped correctly, and the Table view sorts by Priority, then Points.

### 4.7 Azure Boards — The Alternative Discussed

The course names Azure/Git. Azure Boards provides the same concepts — work items, boards, columns, WIP limits, sprints, and backlogs — and the WBS and backlog in this document map onto it one-to-one (Epic → Epic, backlog item → User Story, Issue → Work Item, PR → linked pull request). KOMOD stays on **GitHub Projects** because the repository, Issues, pull requests, and board are in one place, which is simpler for a solo student project and for course submission. If the project later moves to Azure DevOps, the migration is: export the 28 Issues as work items, recreate the 5 columns, and keep the same labels as tags.

---

## 5. Sprint Plan — Remaining Planning Weeks & Implementation

### 5.1 Planning sprints (this course phase)

| Sprint / Week | Goal | Main deliverable | Backlog focus |
|---|---|---|---|
| Week 3 (this week) | Make the work visible and ordered | WBS, Kanban board, Product Backlog (this document) | PB-02; board setup (§4.6) |
| Week 4 | Choose the direction | Strategic alignment analysis + initial ISP matrices | Planning artefact 1.8.4; no code items |
| Week 5 | Prove it is worth doing | Project Charter, Project Scope Statement (PSS), financial & technical feasibility (NPV/ROI) | Planning artefact 1.8.5 |
| Week 6 | Define exactly what to build | Functional & non-functional requirements + User Stories | Expands PB-04 … PB-28 acceptance criteria; planning artefact 1.8.6 |
| Week 7 | Review the planning phase | Consolidated deliverables, test plan, next-step plan for implementation | Planning artefact 1.8.7; retrospective for Weeks 1–7 |

Weeks 4–7 do not start implementation items. That is deliberate: the planning phase ends with a complete, ordered backlog and a tested plan, not with half-built features.

### 5.2 Implementation sprints (after Week 7)

| Sprint | Goal | Backlog items | Exit criteria |
|---|---|---|---|
| Impl-1 — Vertical slice | One garment end-to-end | PB-03, PB-04, PB-05, PB-06, PB-07, PB-28 (24 pts) | Upload → detect → confirm → closet works for one real user |
| Impl-2 — Closet & Stylist | Browse, filter, ask, save | PB-08, PB-09, PB-10, PB-11, PB-12, PB-13, PB-16, PB-27 (25 pts) | 3 outfits from a real closet; favourites saved |
| Impl-3 — Planner & Shopping | Plan and buy wisely | PB-14, PB-15, PB-17, PB-18, PB-20, PB-21, PB-22 (29 pts) | Weekly calendar works; gap report and Wardrobe Value score shown |
| Impl-4 — Profile, polish & release | Learn, test, ship | PB-19, PB-23, PB-24, PB-25, PB-26 (19 pts) | Tests pass; demo deployed; profile learns from saved outfits |

Total implementation: 101 points across 4 sprints, roughly 19–29 points per sprint — a sustainable pace for a solo developer, with the Must items (72 points) finished by the end of Impl-3 and Could item (PB-19 only) only in Impl-4.

**Velocity note:** the point totals above are estimates. After Impl-1, compare planned vs. completed points and re-estimate Impl-2 … Impl-4. Do not add scope to catch up; cut Could items first, then Should items, in that order.

---

## 6. Risks & Dependencies

### 6.1 Dependencies between work packages

| Dependency | Depends on | Why it matters |
|---|---|---|
| 1.5.1 Vision API | 1.6.1 Data model | Detection output must map to Garment fields (category, colour, pattern, season) — define the model first |
| 1.5.2 Outfit algorithm | 1.6.1 Data model, 1.3.3 Closet | The algorithm can only rank garments that exist in a defined, stored form |
| 1.5.3 LLM Stylist | 1.5.2 Outfit algorithm | The LLM ranks combinations the algorithm produces; it must not invent garments |
| 1.5.4 Gap / Value score | 1.6.1 Data model, 1.4.3 Garments API | Gap analysis needs complete, counted wardrobe data |
| 1.3.5 Stylist UI | 1.4.4 Outfits API, 1.5.2 / 1.5.3 | The UI shows what the backend and AI return — build the API first |
| 1.3.6 Planner UI | 1.4.5 Planner API, 1.4.4 Outfits API | A calendar day points to a saved outfit |
| 1.3.7 Shopping UI | 1.4.6 Shopping API, 1.5.4 | The UI shows the gap report and score the backend computes |
| 1.7.4 Deployment | 1.3 + 1.4 + 1.6 | Nothing deploys until frontend, backend and database exist |
| 1.8.4–1.8.7 Planning artefacts | 1.8.1–1.8.3 (Weeks 1–3) | Strategy, feasibility and requirements build on the WBS and backlog defined here |

**Critical path for the MVP:** Data model (1.6.1) → Garments API (1.4.3) → Vision integration (1.5.1) → Outfit algorithm (1.5.2) → Stylist UI (1.3.5) → Deployment (1.7.4). Any delay on this path delays the demo; other work (planner, shopping, profile) can slip by one sprint without moving the demo date.

### 6.2 Risks

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|
| R1 | Backlog grows — new features are added faster than old ones are finished | High | High — MVP never ships | Freeze scope after Week 6; new ideas go to the Backlog as Could, never straight into a sprint |
| R2 | An 8-point story turns out to be two stories | Medium | Medium | Split any item that cannot be finished in one sprint before Sprint Planning; never start an 8 that is really a 13 |
| R3 | WIP limits are ignored and 5 things are "in progress" at once | Medium | Medium — nothing finishes | Solo rule: 1 code item at a time; the board is reviewed at each Sprint Review and over-limit columns are emptied first |
| R4 | Vision accuracy (Week 2, RFP) is lower than 85% | Medium | High | User confirmation (PB-07) is the fallback; keep the provider swappable (1.5.1.1); re-run the RFP test in Impl-1 |
| R5 | The data model changes after the API is built | Medium | Medium | Freeze the Garment model at the end of Impl-1; later changes need a migration and a backlog item, not a quiet edit |
| R6 | Planning artefacts (Weeks 4–7) drift from the backlog | Low | Medium | Each week's README links back to the backlog IDs it affects; Week 7 reviews the backlog against Weeks 4–6 |
| R7 | Solo project — illness, exams, or a lost week | Medium | Medium | Keep a 1-sprint buffer: Could item (PB-19 only) is the buffer; the demo needs only the Must items |

---

## 7. Definition of Done — Week 3

Week 3 is complete when **all** of the following are true:

- [x] WBS is written to at least 3 levels and covers all MVP scope (§2.1), with a dictionary for the main packages (§2.2)
- [x] Product Backlog has ≥20 items, each with a user story, MoSCoW priority, story points, and sprint assignment (§3.2)
- [x] Acceptance criteria are written in detail for the top 10 stories (§3.3)
- [x] Kanban board is designed: name, 5 columns, WIP limits, movement rules, labels (§4)
- [x] GitHub Projects + Issues usage is defined, with a setup checklist (§4.5–§4.6)
- [x] Sprint plan covers Weeks 3–7 and the implementation sprints after them (§5)
- [x] Risks and dependencies between work packages are recorded (§6)
- [ ] Board is created in GitHub Projects and the 28 Issues are created and placed in Backlog (setup checklist §4.6 — done after this document is accepted)
- [ ] This document is committed in `week-03/README.md` and the commit is on `main`

---

## 8. Retrospective (Week 3)

*To be filled in at the end of the week, after the board and Issues are created.*

- **What worked:**
- **What was hard:**
- **What changes next week:**

---

## 9. Next Step

**Week 4 — Project selection & strategy:** strategic alignment analysis and initial ISP (Information Systems Planning) matrices. That work uses the backlog defined here: the epics and their priorities are the input to the alignment analysis, and any item that does not align with KOMOD's three goals (Knowledge, Creativity, Decision-making — Week 1, §4) is a candidate for removal.

*See also: [Week 1](../week-01/README.md) — Environment & SDLC · [Week 2](../week-02/README.md) — Software Sourcing · [Week 2 RFP](../week-02/RFP.md) — KOMOD-RFP-2026-01*
