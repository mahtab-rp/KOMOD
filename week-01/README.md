# KOMOD — Week 1: Development Environment & SDLC

> **Course milestone:** Week 1 — Development Environment and SDLC
> **Deliverable:** Personal repository created, `README.md` created, chosen system topic registered
> **Repository:** [mahtab-rp/KOMOD](https://github.com/mahtab-rp/KOMOD)
> **Branch:** `main`
> **Date:** 29 November 2026
> **Status:** Complete

---

## 1. Project Title

# KOMOD

**One-line description:** KOMOD is an AI-powered digital wardrobe and personal styling platform that helps users wear more of what they already own, buy less, and style better.

**Slogan:** *Wear more. Buy less. Style better.*

> **Spelling note:** The correct project name is **KOMOD**. An early ChatGPT draft spelled it “KODOM”; that spelling is not used anywhere in this repository.

---

## 2. Problem Statement

Most people own many clothes but still struggle every day to decide what to wear. They:

- forget clothes they own and repeatedly wear only a few items;
- own clothes that do not combine well with each other;
- buy new clothes to create a “new” style, instead of using what they have;
- do not know, when shopping, whether a garment really matches their wardrobe;
- do not know which item they genuinely lack;
- wear some clothes only once or twice;
- see styles on social media but cannot recreate a similar look with their own clothes.

The real problem is **not a shortage of clothes. It is a lack of knowledge and management of the clothes already owned.**

KOMOD solves this by first digitising the real wardrobe, then using that knowledge to suggest outfits, plan the week, and — only when a genuine gap exists — recommend a purposeful purchase.

---

## 3. Target Users

| User group | Example need |
|---|---|
| University students | A stylish, comfortable outfit for tomorrow at university, from clothes they already own |
| Working professionals | A formal or smart-casual outfit for a meeting, without buying something new |
| Everyday users | Planning the week’s outfits and avoiding wearing the same combinations repeatedly |
| Conscious shoppers | Knowing, before buying, whether a garment adds new outfits or only duplicates what they have |

The primary persona for the MVP is a university student who owns a medium-sized wardrobe, uses a smartphone daily, and wants quick outfit ideas without a long setup process.

---

## 4. Goals

KOMOD has three goals, in priority order:

| # | Goal | What it means in practice |
|---|---|---|
| 1 | **Knowledge** | The user knows what they really have in their closet — every item, its colour, category, season and style, searchable and filterable. |
| 2 | **Creativity** | The user can create new outfits from those same clothes, instead of buying a new outfit for every occasion. |
| 3 | **Decision-making** | When the user does buy, they know why: the purchase adds measurable new combinations and fills a real gap. |

Success for the MVP is judged against these goals, not against the number of features shipped. A feature that does not help the user know, create, or decide better is out of scope for the first version.

---

## 5. Chosen System — Topic Registration

| Field | Value |
|---|---|
| Project name | KOMOD |
| System type | AI-powered digital wardrobe & personal styling platform (web application) |
| Domain | Fashion technology / personal productivity |
| Problem area | Wardrobe management, outfit selection, conscious shopping |
| Owner / author | mahtab-rp |
| Repository | [mahtab-rp/KOMOD](https://github.com/mahtab-rp/KOMOD) |
| Visibility | Public |
| Default branch | `main` |
| Licence | MIT (to be added — see §9) |
| Language of documentation | English (code, commits and docs); Persian used only in course notes where required |

### 5.1 System overview — the five connected sections

These five sections were defined in the project idea and are connected: information from each part is used in the others.

1. **My Closet** — registering and managing the user’s clothes.
2. **AI Stylist** — creating outfits from existing clothes.
3. **Outfit Planner** — planning outfits for days and occasions.
4. **Smart Shopping** — analysing real needs and suggesting purchases.
5. **Style Profile** — learning the user’s taste, style and personal characteristics.

### 5.2 Core flow (MVP)

```text
User → Upload clothes photo → AI recognition → User confirmation
     → Digital Closet → Request outfit → AI creates 3 outfits
     → User saves a favourite outfit
```

Adding a garment must not require a 15-field form. The flow is: **take a photo → AI analyses it → user confirms the essential information → the garment enters the closet.**

AI detection from a photo covers: clothing category, primary colour, secondary colours, probable material, pattern, garment form, style, suitable season, formal/casual use, and combinability with other items. Uncertain information is confirmed with a few short questions (e.g. colour: grey-blue / blue / navy blue; fit: Oversized / Regular / Slim; sleeve length: short / three-quarter / long). Exact fabric and real fit may be misjudged from a photo, and the AI must not pretend to know them with certainty.

### 5.3 MVP scope

**In scope for the first version:**

1. User registration and profile
2. Uploading a clothing photo
3. AI detection of category and colour
4. User confirmation of information
5. Displaying the digital closet
6. Filtering clothes
7. Requesting an outfit from the AI
8. Creating 3 outfits from existing clothes
9. Saving a favourite outfit

**Explicitly deferred to later versions:** online store, seller comparison, complex purchase analysis, advanced calendar, wearing statistics, virtual try-on, social network.

---

## 6. SDLC Model Chosen: Agile Scrum (Iterative)

### 6.1 Decision

**KOMOD will be developed with Agile Scrum, in short iterative sprints, delivering a working increment at the end of each week.**

### 6.2 Why Agile Scrum, not Waterfall

| Criterion | Waterfall | Agile Scrum (chosen) |
|---|---|---|
| Requirements | Assumes all requirements are known up front | Requirements are discovered as the wardrobe, AI and UX are tested — e.g. which photo attributes the AI can reliably detect |
| Feedback | Feedback only at the end | Each week produces something reviewable: a document, a design, or working code |
| Risk | A wrong AI or UX assumption is found late | A wrong assumption is found in the next sprint, when it is cheap to change |
| Fit to the course | One long design phase, then one build phase | Maps directly onto the 7 weekly milestones: each week is a sprint with a defined deliverable |
| Fit to an MVP | Tends to build everything before testing | Builds the smallest useful version first, then adds features in priority order |

Waterfall would require fixing the outfit-generation rules, the wardrobe data model and the shopping-score formula before any of them had been tested with real clothes. For an AI product whose core value depends on how well image detection and outfit suggestions work in practice, that is the riskiest option.

### 6.3 Scrum roles and ceremonies (adapted for a one-person project)

| Element | How it is applied here |
|---|---|
| Product Owner | mahtab-rp — decides priorities and accepts each week’s increment |
| Scrum Master / Developer | mahtab-rp — removes blockers, keeps the board and backlog up to date |
| Sprint length | 1 week, aligned with the course milestones |
| Sprint Planning | At the start of each week: pick the milestone’s deliverable from the Product Backlog |
| Daily work | Short progress notes in the week’s README; blockers recorded as GitHub Issues |
| Sprint Review | End of each week: the deliverable is shown, reviewed against its Definition of Done, and committed only when accepted |
| Sprint Retrospective | One paragraph in each week’s README: what worked, what was hard, what changes next week |
| Product Backlog | GitHub Issues + Projects board (see §9); ordered by MVP value |

### 6.4 Phases mapped to the 7-week course

| Week | Course topic | Sprint goal / deliverable |
|---|---|---|
| 1 | Development environment & SDLC | Repository, README, topic registration, environment, Git workflow (this document) |
| 2 | Software sourcing | Make vs Buy / SaaS / COTS / Outsourcing analysis + initial RFP draft |
| 3 | Project management (Azure/Git) | Work Breakdown Structure (WBS), Kanban board, Product Backlog |
| 4 | Project selection & strategy | Strategic alignment analysis + initial ISP matrices |
| 5 | Feasibility & BPP | Project Charter, Project Scope Statement (PSS), financial & technical feasibility (NPV/ROI) |
| 6 | Requirements elicitation | Functional & non-functional requirements + User Stories |
| 7 | Phase review / testing & wrap-up | Review of the planning phase, consolidated deliverables, next-step plan for implementation |

Weeks 2–6 produce planning and analysis artefacts; implementation of the MVP (frontend, backend, AI integration) follows from them and is not claimed as complete in this planning phase.

---

## 7. Development Environment

### 7.1 Tools and versions

Versions are the recommended LTS / stable versions at the time of writing (November 2026). Patch updates are acceptable; major-version changes must be recorded in the week’s README.

| Tool | Version | Purpose |
|---|---|---|
| Node.js | 22 LTS | JavaScript runtime for backend and build tools |
| npm | 10.x (bundled with Node.js) | Package manager |
| React | 19 | Frontend UI library |
| Vite | 6 | Frontend build tool and dev server |
| HTML / CSS / JavaScript | — | Frontend fundamentals; Tailwind CSS to be evaluated in Week 2 |
| Express | 5 | Backend web framework (Node.js) |
| PostgreSQL | 17 | Primary relational database (wardrobe, users, outfits) — MongoDB remains the evaluated alternative in Week 2 |
| Git | 2.4x | Version control |
| GitHub | — | Remote repository, Issues, Projects, pull requests |
| Visual Studio Code | Latest stable | Code editor, with ESLint and Prettier extensions |
| Figma | — | UI/UX design and wireframes |
| Cloudinary | — | Image storage and transformation for clothing photos |
| AI services | Vision model + LLM API (provider to be decided in Week 2) | Clothing image analysis; styling and natural-language interaction |

### 7.2 Setup steps

Run on a clean machine in this order:

```bash
# 1. Check the toolchain
node --version   # expected: v22.x
npm --version    # expected: 10.x
git --version    # expected: 2.4x

# 2. Clone the repository
git clone https://github.com/mahtab-rp/KOMOD.git
cd KOMOD

# 3. Switch to the development branch
git checkout develop
git pull origin develop

# 4. Install frontend dependencies (once frontend/ exists)
cd frontend
npm install
npm run dev      # starts Vite dev server, by default http://localhost:5173

# 5. Install backend dependencies (once backend/ exists)
cd ../backend
npm install
cp .env.example .env   # then fill in DATABASE_URL and API keys — never commit .env
npm run dev      # starts Express with nodemon, by default http://localhost:5000

# 6. Database (once the schema exists)
# PostgreSQL 17 running locally, database named komod_dev
# Run migrations: npm run migrate   (from backend/)
```

### 7.3 Environment variables (backend)

| Variable | Example | Notes |
|---|---|---|
| `DATABASE_URL` | `postgres://user:password@localhost:5432/komod_dev` | Never commit the real value |
| `CLOUDINARY_CLOUD_NAME` | `your-cloud-name` | From the Cloudinary dashboard |
| `CLOUDINARY_API_KEY` | `123456789012345` | Never commit the real value |
| `CLOUDINARY_API_SECRET` | `••••••••` | Never commit the real value |
| `LLM_API_KEY` | `••••••••` | Provider key, decided in Week 2 |
| `PORT` | `5000` | Backend port |
| `NODE_ENV` | `development` | `development` / `production` |

A `.env.example` file with the variable names and placeholder values (no secrets) must be committed; the real `.env` file must be in `.gitignore`.

---

## 8. Proposed Repository Structure

Each weekly milestone is documented in its own folder with its own `README.md`, so the course deliverables stay separate from the application code:

```text
KOMOD/
├── README.md                     # Project overview (this week: "# KOMOD")
├── LICENSE                       # MIT Licence
├── .gitignore                    # Node, .env, uploads, OS files
├── frontend/                     # React + Vite app (from implementation phase)
│   ├── src/
│   │   ├── components/           # ClosetGrid, OutfitCard, UploadForm, ...
│   │   ├── pages/                # Home, Closet, Stylist, Planner, Shopping, Profile
│   │   ├── services/             # API client
│   │   └── App.jsx
│   ├── public/
│   ├── package.json
│   └── vite.config.js
├── backend/                      # Node.js + Express API (from implementation phase)
│   ├── src/
│   │   ├── routes/               # auth, garments, outfits, planner, shopping
│   │   ├── controllers/
│   │   ├── models/               # User, Garment, Outfit
│   │   ├── services/             # vision, stylist, wardrobe-value
│   │   ├── middleware/
│   │   └── app.js
│   ├── .env.example
│   ├── package.json
│   └── README.md
├── docs/                         # Design artefacts (Figma links, diagrams, decisions)
│   ├── architecture.md
│   └── decisions/                # Architecture Decision Records (ADRs)
├── week-01/
│   └── README.md                 # This document — environment & SDLC
├── week-02/
│   └── README.md                 # Software sourcing + RFP draft
├── week-03/
│   └── README.md                 # WBS, Kanban board, Product Backlog
├── week-04/
│   └── README.md                 # Strategic alignment + ISP matrices
├── week-05/
│   └── README.md                 # Project Charter, PSS, feasibility (NPV/ROI)
├── week-06/
│   └── README.md                 # Requirements + User Stories
├── week-07/
│   └── README.md                 # Phase review / testing & wrap-up
└── .github/
    ├── PULL_REQUEST_TEMPLATE.md
    └── ISSUE_TEMPLATE/
        ├── bug_report.md
        └── feature_request.md
```

**Rule:** application code lives in `frontend/` and `backend/`; course documentation lives in `week-01/` … `week-07/`; nothing else is committed to the repository root.

---

## 9. GitHub Setup Checklist (for a first-time GitHub user)

This checklist is written for someone who has never used GitHub before. Each item is a concrete action in the GitHub web interface, unless stated otherwise.

### 9.1 Repository basics

- [x] Personal repository created: `mahtab-rp/KOMOD`
- [x] Visibility set to **Public** (required for course submission)
- [x] Default branch is `main`
- [x] `README.md` created at the repository root (currently `# KOMOD`)
- [ ] **LICENSE** added — MIT Licence, via *Add file → Create new file → LICENSE* or GitHub’s licence picker
- [ ] **`.gitignore`** added — Node template, plus `.env`, `uploads/`, `*.log`, `.DS_Store`

### 9.2 Collaboration features

| Feature | Setting | Reason |
|---|---|---|
| Issues | **On** | Every task, bug and question is a trackable Issue |
| Projects | **On** | Kanban board for the Product Backlog and sprint work (Week 3) |
| Discussions | **Off** (for now) | Not needed for a one-person university project; can be enabled later if a community forms |
| Wiki | **Off** | Documentation lives in `week-*/README.md` and `docs/`, not in a separate wiki |
| Sponsorships | **Off** | Not applicable |

### 9.3 Branch protection for `main`

Set in *Settings → Branches → Add branch protection rule* for `main`:

- [ ] Require a pull request before merging
- [ ] Require at least 1 approving review (self-review is acceptable for a solo project, recorded in the PR)
- [ ] Require status checks to pass before merging (once CI is added)
- [ ] Do **not** allow direct pushes to `main` — all work goes through a feature branch and a pull request
- [ ] Do **not** allow force pushes or branch deletion on `main`

Until branch protection is enabled, the rule is followed by discipline: **never commit directly to `main` except for the initial README and licence files.**

### 9.4 Git workflow

**Branches:**

| Branch | Purpose |
|---|---|
| `main` | Always deployable / submittable. Only merged code, never worked on directly. |
| `develop` | Integration branch. Feature branches merge here first. |
| `feature/<short-name>` | One branch per task, e.g. `feature/week-02-rfp`, `feature/closet-upload` |
| `docs/<short-name>` | Documentation-only changes, e.g. `docs/week-01-readme` |
| `fix/<short-name>` | Bug fixes, e.g. `fix/upload-validation` |

**Typical cycle:**

```bash
git checkout develop
git pull origin develop
git checkout -b feature/week-02-rfp
# ... work, commit in small steps ...
git push -u origin feature/week-02-rfp
# Open a pull request on GitHub: feature/week-02-rfp → develop
# Review, merge, delete the feature branch
# At the end of the week: pull request develop → main, with the week’s review
```

**Commit conventions** (Conventional Commits, short imperative subject, max ~72 characters):

| Prefix | Use for | Example |
|---|---|---|
| `feat:` | A new feature | `feat: add garment photo upload` |
| `fix:` | A bug fix | `fix: reject non-image uploads` |
| `docs:` | Documentation only | `docs: add week 1 SDLC document` |
| `chore:` | Tooling, config, dependencies | `chore: add .gitignore for Node` |
| `refactor:` | Code change with no behaviour change | `refactor: extract colour detection helper` |
| `test:` | Adding or fixing tests | `test: add outfit ranking tests` |

**Pull requests:**

- One pull request per feature or per weekly deliverable — never one giant PR for everything.
- Every PR has a title, a short description of what changed and why, and a link to the related Issue.
- A PR is merged only when its Definition of Done (see §10) is met and the change is reviewed.
- After merging, the feature branch is deleted.

**What never goes into Git:**

- `.env` and any API keys, passwords or tokens
- `node_modules/`
- Uploaded clothing photos (they live in Cloudinary, not in Git)
- Build output (`dist/`, `build/`)
- Operating-system files (`.DS_Store`, `Thumbs.db`)

---

## 10. Definition of Done — Week 1

Week 1 is complete when **all** of the following are true:

- [x] Repository `mahtab-rp/KOMOD` exists and is public
- [x] Main `README.md` exists and is titled `# KOMOD`
- [x] Project topic is registered in this document (§5): name, domain, type, owner, problem and goals
- [x] SDLC model is chosen and justified (Agile Scrum, §6), with the 7 weeks mapped to sprints
- [x] Development environment is specified: tools, versions and setup steps (§7)
- [x] Proposed repository structure is documented (§8)
- [x] Git workflow is defined: branches, commit conventions, pull requests (§9.4)
- [ ] MIT `LICENSE` file added to the repository
- [ ] `.gitignore` (Node template + `.env`) added to the repository
- [ ] Branch protection for `main` enabled as specified in §9.3
- [ ] Issues and Projects enabled; Discussions and Wiki left off
- [ ] This document is committed in `week-01/README.md` and the commit is on `main`

The three unchecked items are the remaining Week 1 setup actions; they are small, mechanical GitHub settings and are completed immediately after this document is accepted.

---

## 11. Retrospective (Week 1)

*To be filled in at the end of the week, after the remaining checklist items are done.*

- **What worked:**
- **What was hard:**
- **What changes next week:**

---

## 12. Next Step

**Week 2 — Software sourcing:** analyse Make vs Buy / SaaS / COTS / Outsourcing for each part of the stack (frontend hosting, database, image storage, vision model, LLM), and draft the initial RFP. That analysis will confirm or revise the tool choices in §7.1 — in particular PostgreSQL vs MongoDB, the Cloudinary decision, and the AI provider.
