# KOMOD — Week 8: Process Modeling — Data Flow Diagrams (Context + Level-0) and Use Case Diagram with Narratives

**Project:** KOMOD — AI-powered digital wardrobe and personal styling platform
**Slogan:** "Wear more. Buy less. Style better."
**Repository:** [mahtab-rp/KOMOD](https://github.com/mahtab-rp/KOMOD)
**Week:** 8 — Process modeling
**Deliverables:** This document — DFD Context diagram, DFD Level-0 diagram with data dictionary and balancing check, DFD validation rules check, Use Case diagram, six full Use Case narratives, and traceability (Use Case ↔ FR ↔ PB ↔ test)
**SDLC:** Agile Scrum, 1-week sprints (see [week-01](../week-01/README.md))
**Date:** 5 December 2026
**Status:** Approved by Mahtab — uploaded 5 December 2026

---

## 1. Purpose

Weeks 1–7 decided what KOMOD is, why it is worth building, what is in scope, what it must do (Week 6: 26 FRs, 12 NFRs, data model), and how it will be tested (Week 7: test plan T-01–T-20). Week 8 models **how the system behaves** — the flows of data through it and the ways its actors use it — before any of it is built. It does three things:

1. **Draw the data flows** — a DFD Context diagram (the whole system as one process) and a DFD Level-0 diagram (the system broken into its seven processes and four data stores), with a data dictionary and a balancing check (§2–§4).
2. **Draw the use cases** — a Use Case diagram of everything each actor can do with KOMOD, with full narratives for the six key use cases (§5–§6).
3. **Prove the models agree with Week 6** — every FR appears in at least one use case, every data store is a Week 6 entity, and nothing new has been added (scope frozen after Week 6) (§7–§8).

> **Honest note on sources (read this before the models).** Like Weeks 5–7, this draft was written from the course milestones photo and from Weeks 1–7 themselves, **not** from Week 8 details Mahtab sent — no Week 8 details have been sent yet. Mahtab should check it against her course notes, especially: **(a)** does the course want the DFD called "Level-0" or "Level-1" (some courses number the context diagram Level-0 and the first decomposition Level-1); **(b)** how many Use Case narratives the course expects — this document writes six full narratives and one-line summaries for the rest; **(c)** whether the instructor expects the diagrams as Mermaid in the README (as here) or as separate image files (e.g. drawn in Visio/draw.io). If the course wants different names or more narratives, the models themselves do not change — only their labels and count do.

### 1.1 How to read this document

- **DFD symbols.** A standard DFD uses a circle for a process, an open rectangle (two parallel lines) for a data store, and a square for an external entity. Mermaid cannot draw those exact shapes, so this document uses the closest Mermaid shapes and states the mapping in each diagram's legend: process = rounded (stadium) shape, data store = parallelogram, external entity = rectangle. The meaning is the standard one; only the drawing tool's shapes differ.
- **Numbering.** Processes are numbered 1.0–7.0, data stores D1–D5, data flows F01–F30, use cases UC-01–UC-19. Numbers are stable: later weeks refer to them, never to a paragraph number.
- **Nothing here is a new requirement.** Every process, flow, store and use case traces to a Week 6 FR or to an Impl-1 implementation note (§8.2). If a model shows something Week 6 does not contain, §8 says so explicitly instead of hiding it.

---

## 2. DFD Context Diagram — KOMOD as One Process

### 2.1 The diagram

```mermaid
flowchart LR
    RU["Registered User"]
    AD["Admin"]
    AP["Auth Provider"]
    CL["Cloudinary - image storage"]
    VA["Vision API"]
    LA["LLM API"]
    EM["Email Service"]
    SYS(["KOMOD - one process"])

    RU -->|"F01 Photo upload"| SYS
    RU -->|"F02 Sign in, register"| SYS
    RU -->|"F03 Outfit request - plain language"| SYS
    SYS -->|"F04 Detection results and confirmation"| RU
    SYS -->|"F05 Three outfits plus reason lines"| RU
    SYS -->|"F06 Closet, planner and shopping views"| RU
    AD -->|"F07 Manage users, extend trial"| SYS
    AD -->|"F08 Read and resolve support messages"| SYS
    SYS -->|"F09 User list and support inbox"| AD
    SYS -->|"F10 Verify credentials"| AP
    AP -->|"F11 Auth result"| SYS
    SYS -->|"F12 Store photo"| CL
    CL -->|"F13 Image URL and public ID"| SYS
    SYS -->|"F14 Photo for detection"| VA
    VA -->|"F15 Detected fields and confidence"| SYS
    SYS -->|"F16 Request and closet items"| LA
    LA -->|"F17 Three outfits and reason lines"| SYS
    SYS -->|"F18 Reminder email - 40-day, optional"| EM
    EM -->|"F19 Delivery status"| SYS
```

**Legend.** Rectangle = external entity (a person or a system outside KOMOD). Rounded shape = the whole KOMOD system as one process. Arrows = data flows, labelled F01–F19; the data dictionary (§3.3) defines each flow's content.

### 2.2 What the context diagram says

- **KOMOD has seven external entities.** Two are people (Registered User, Admin); five are systems (Auth Provider, Cloudinary, Vision API, LLM API, Email Service). The user never talks to any system directly — every flow goes through KOMOD. That is the privacy rule of FR-02 and NFR-08 drawn as a picture: no external entity touches a data store, because there are no data stores at this level at all.
- **The user is the centre of the diagram.** Ten of the nineteen flows belong to the Registered User: uploading photos, signing in, asking for outfits, receiving detection results, outfits, and views of closet, planner and shopping. The Admin's flows are separate (F07–F09) — the admin never sees a user's closet, only the user list and the support inbox.
- **The two AI services do different jobs.** The Vision API only ever receives a photo and returns detected fields (F14–F15); the LLM API only ever receives a request plus closet items and returns outfits (F16–F17). Neither service receives the other one's input, and neither stores anything — both are stateless from KOMOD's point of view (Week 2, §5.6–§5.7).

### 2.3 Assumptions and limits of the context diagram

- **A new visitor registers through the same entity.** The diagram names the person "Registered User", following the course's entity list. A guest who has not registered yet uses the same flows F01–F02 to register (Use Case UC-01, actor Guest, §5); no separate "Guest" entity is drawn at context level, because the person is the same and the flows are the same. If the instructor wants Guest drawn separately, it is one extra rectangle with flows F01–F02 — the model does not change.
- **Email is one-way at context level.** The only email flow is the optional 40-day reminder (F18, FR-17, PB-19). Registration verification and password reset (FR-01) are handled by the Auth Provider (F10–F11), not by KOMOD's own email — that is why no "verification email" flow appears here (Week 2, §5.4, managed auth).
- **No payment flows exist.** KOMOD is subscription-based in the implementation plan (Week 6 does not define payments; Week 5, §3.4 lists payments as out of scope), so no payment provider appears in the diagram.

---

## 3. DFD Level-0 — Seven Processes, Five Data Stores

### 3.1 The diagram

```mermaid
flowchart TB
    RU["Registered User"]
    AD["Admin"]
    AP["Auth Provider"]
    CL["Cloudinary - image storage"]
    VA["Vision API"]
    LA["LLM API"]
    EM["Email Service"]

    P1(["1.0 Authenticate and Profile"])
    P2(["2.0 Upload and Detect Garment"])
    P3(["3.0 Manage Closet"])
    P4(["4.0 Generate Outfits - Stylist"])
    P5(["5.0 Plan Week"])
    P6(["6.0 Smart Shopping"])
    P7(["7.0 Admin and Support"])

    D1[/"D1 User"/]
    D2[/"D2 Garment"/]
    D3[/"D3 Outfit"/]
    D4[/"D4 PlannerEntry"/]
    D5[/"D5 Support Message - Impl-1 addition"/]

    RU -->|"F01 Photo upload"| P2
    RU -->|"F02 Sign in, register"| P1
    RU -->|"F03 Outfit request"| P4
    RU -->|"F20 Browse, filter, edit, delete"| P3
    RU -->|"F21 Save favourite, swap item"| P4
    RU -->|"F22 Place, move, remove outfit"| P5
    RU -->|"F23 Gap report and score request"| P6
    RU -->|"F24 Support message"| P7

    P1 -->|"F10 Verify credentials"| AP
    AP -->|"F11 Auth result"| P1
    P1 <-->|"F25 User record"| D1
    P1 -->|"F26 Profile and session"| RU

    P2 -->|"F12 Store photo"| CL
    CL -->|"F13 Image URL and public ID"| P2
    P2 -->|"F14 Photo for detection"| VA
    VA -->|"F15 Detected fields and confidence"| P2
    P2 -->|"F04 Confirmation questions"| RU
    RU -->|"F27 Confirmed values"| P2
    P2 -->|"F28 New Garment record"| D2

    P3 <-->|"F29 Garment records"| D2
    P3 -->|"F06 Closet grid and count"| RU
    P3 -->|"F30 Delete image"| CL
    P3 -->|"F31 Mark outfit incomplete"| D3

    P4 <-->|"F32 Garments, profile, saved outfits"| D2
    P4 -->|"F33 Read profile and history"| D1
    P4 -->|"F34 Read saved outfits"| D3
    P4 -->|"F16 Request and closet items"| LA
    LA -->|"F17 Three outfits and reason lines"| P4
    P4 -->|"F05 Three outfits and reason lines"| RU
    P4 -->|"F35 Clarifying question"| RU
    P4 -->|"F36 Favourite Outfit record"| D3

    P5 <-->|"F37 Outfits"| D3
    P5 <-->|"F38 Garments and lastWornAt"| D2
    P5 <-->|"F39 Planner entries"| D4
    P5 -->|"F40 Repetition warning, 40-day reminder"| RU
    P5 -->|"F18 Reminder email"| EM

    P6 <-->|"F41 Garments"| D2
    P6 -->|"F42 Read saved outfits"| D3
    P6 -->|"F43 Gap report, value score, duplicate warning"| RU

    AD -->|"F07 Manage users, extend trial"| P7
    AD -->|"F08 Read and resolve support messages"| P7
    P7 <-->|"F44 User records"| D1
    P7 <-->|"F45 Support messages"| D5
    P7 -->|"F09 User list and support inbox"| AD
```

**Legend.** Rectangle = external entity. Rounded shape = process (standard DFD circle, drawn as a stadium shape because Mermaid has no DFD circle). Parallelogram = data store (standard DFD open rectangle). A double-headed arrow (`<-->`) is a read-and-write flow, drawn as one arrow for readability; the data dictionary (§3.3) lists the read and the write separately. D5 is marked as an Impl-1 addition — it is not a Week 6, §5 entity (§8.2).

### 3.2 Processes and their requirements

| Process | Name | What it does | FRs | Backlog items |
|---|---|---|---|---|
| 1.0 | Authenticate and Profile | Register, verify, sign in/out, reset password; view and edit profile; delete account | FR-01, FR-03 | PB-04 |
| 2.0 | Upload and Detect Garment | Accept a photo, store it in Cloudinary, call Vision once, ask at most 3 confirmation questions, store the confirmed garment | FR-04, FR-05, FR-06 | PB-05, PB-06, PB-07 |
| 3.0 | Manage Closet | Show the grid, filter by colour/season/category, view, edit and delete a garment; delete its Cloudinary image; mark dependent outfits incomplete | FR-02, FR-07, FR-08 | PB-08, PB-09, PB-10, PB-11, PB-28 |
| 4.0 | Generate Outfits (Stylist) | Accept a plain-language request, ask one clarifying question if unclear, call the LLM, validate every item against the closet, return exactly 3 outfits with one reason line each, swap one item, save a favourite | FR-09, FR-10, FR-11, FR-12, FR-13, FR-14 | PB-12, PB-13, PB-14, PB-15, PB-16 |
| 5.0 | Plan Week | 7-day calendar (one slot per day), place/move/remove outfits, warn on repetition within 3 days, surface 40-day unworn garments with 3 new ideas, optional reminder email | FR-15, FR-16, FR-17 | PB-17, PB-18, PB-19 |
| 6.0 | Smart Shopping | Gap report from the real closet, Wardrobe Value score 0–100, duplicate-purchase warning naming similar garments | FR-18, FR-19, FR-20 | PB-20, PB-21, PB-22 |
| 7.0 | Admin and Support | List users, extend a trial, read and resolve support messages | — (no Week 6 FR; Impl-1 addition, §8.2) | — (no PB; Impl-1 addition) |

**Coverage note.** Processes 1.0–6.0 cover FR-01–FR-20 exactly once each, with FR-02 appearing in 3.0 (owner-only access and image deletion). FR-21 (Style Profile learning) has no process of its own: learning happens inside 4.0, which reads the saved outfits in D3 and the profile in D1 and ranks later suggestions from that history (Week 6, PB-23, §6). FR-22–FR-26 are platform/enabler requirements (data model, API tests, deployment, mobile, repo/board) — they describe how the whole system is built and run, not a data flow, so no Level-0 process is named after them; they are satisfied by the stores (FR-22), the test plan (FR-23, Week 7, §6.3) and the deployment plan (FR-24, Week 7, §8).

### 3.3 Data dictionary

Every flow in the two diagrams, with its content. Flows F01–F19 appear in the Context diagram; F20–F45 appear only in Level-0.

| Flow | From → To | Content |
|---|---|---|
| F01 | Registered User → 2.0 | One clothing photo, JPEG/PNG, ≤5 MB (FR-04, NFR-03) |
| F02 | Registered User → 1.0 | Email + password, or registration details (FR-01) |
| F03 | Registered User → 4.0 | Plain-language outfit request: occasion + style + constraints (FR-09) |
| F04 | 2.0 → Registered User | At most 3 short confirmation questions, as choices, "other" allowed (FR-06) |
| F05 | 4.0 → Registered User | Exactly 3 different, complete outfits, each with one reason line (FR-10, FR-11) |
| F06 | 3.0 → Registered User | Closet grid (image, category, primary colour) + count of matching items (FR-07) |
| F07 | Admin → 7.0 | Admin action: list users, extend a trial by N days (Impl-1 addition) |
| F08 | Admin → 7.0 | Admin action: read a support message, mark it resolved (Impl-1 addition) |
| F09 | 7.0 → Admin | User list (name, email, trial status) and support inbox (Impl-1 addition) |
| F10 | 1.0 → Auth Provider | Email + password hash for verification (FR-01; KOMOD stores no passwords, NFR-08) |
| F11 | Auth Provider → 1.0 | Auth result: verified user ID or failure (FR-01) |
| F12 | 2.0 → Cloudinary | Photo binary for storage (FR-04) |
| F13 | Cloudinary → 2.0 | Image URL + public ID; only these are stored in D2 (FR-04) |
| F14 | 2.0 → Vision API | One single-garment photo (FR-05) |
| F15 | Vision API → 2.0 | Category, primary colour, secondary colours, pattern, season, formality, each with a confidence score (FR-05, NFR-07) |
| F16 | 4.0 → LLM API | Outfit request + the closet items it may use (FR-10, NFR-09) |
| F17 | LLM API → 4.0 | Three outfit proposals + one reason line each, to be validated (FR-10, FR-11) |
| F18 | 5.0 → Email Service | Optional 40-day reminder email (FR-17; no push notification) |
| F19 | Email Service → 5.0 | Delivery status (accepted / failed) |
| F20 | Registered User → 3.0 | Browse/filter request (colour, season, category, alone or combined); view, edit or delete one garment (FR-07, FR-08) |
| F21 | Registered User → 4.0 | "Save this outfit" (one tap) or "swap this item" (FR-12, FR-14) |
| F22 | Registered User → 5.0 | Place, move or remove an outfit on a day (FR-15) |
| F23 | Registered User → 6.0 | "What is missing?" or a product to score (FR-18, FR-19) |
| F24 | Registered User → 7.0 | Support message text (Impl-1 addition) |
| F25 | 1.0 ↔ D1 User | Read/write: User record (id, email, name, style preferences, createdAt; plus subscription/trial fields, Impl-1 addition, §8.2) |
| F26 | 1.0 → Registered User | Profile view, session confirmation, account-deletion confirmation (FR-01, FR-03) |
| F27 | Registered User → 2.0 | Confirmed values for the asked fields (FR-06; unconfirmed AI guesses are never stored) |
| F28 | 2.0 → D2 Garment | New Garment record: imageUrl, cloudinaryPublicId, confirmed fields, confidence scores, confirmed = true (FR-04–FR-06) |
| F29 | 3.0 ↔ D2 Garment | Read: garments for grid/filter/detail. Write: edited fields, deletion (FR-07, FR-08) |
| F30 | 3.0 → Cloudinary | Delete the garment's image by public ID (FR-02) |
| F31 | 3.0 → D3 Outfit | Mark saved outfits that contained a deleted garment as incomplete, naming the missing item (Week 6, §5.2) |
| F32 | 4.0 ↔ D2 Garment | Read: garments, usageCount, lastWornAt, season, formality (FR-09–FR-13) |
| F33 | 4.0 → D1 User | Read: style preferences and learned profile (FR-13, FR-21) |
| F34 | 4.0 → D3 Outfit | Read: saved outfits, to learn colours/styles and to avoid repeating combinations (FR-13, FR-21) |
| F35 | 4.0 → Registered User | One clarifying question when the request is empty or unclear (FR-09) |
| F36 | 4.0 → D3 Outfit | New/updated Outfit record: garmentIds (≥2, same user), occasion, season, reasonLine, isFavourite (FR-14, Week 6, §5.1) |
| F37 | 5.0 ↔ D3 Outfit | Read: outfits to place on days. (Outfits themselves are written by 4.0, F36) |
| F38 | 5.0 ↔ D2 Garment | Read: lastWornAt and usageCount for the repetition warning and the 40-day list (FR-16, FR-17) |
| F39 | 5.0 ↔ D4 PlannerEntry | Read/write: PlannerEntry (userId, outfitId, date; one slot per user per day, Week 6, §5.2) |
| F40 | 5.0 → Registered User | Repetition warning (garment + days, before saving) and the 40-day "forgotten clothes" list with 3 ideas each (FR-16, FR-17) |
| F41 | 6.0 ↔ D2 Garment | Read: the whole real closet, variety per category (FR-18, FR-19, FR-20) |
| F42 | 6.0 → D3 Outfit | Read: saved outfits, to count new combinations a product would add (FR-19) |
| F43 | 6.0 → Registered User | Gap report (most valuable gap first), Wardrobe Value score 0–100, duplicate warning naming similar garments (FR-18–FR-20) |
| F44 | 7.0 ↔ D1 User | Read: user list. Write: trial extension (trial_ends_at), Impl-1 addition |
| F45 | 7.0 ↔ D5 Support Message | Read/write: support messages and their resolved status (Impl-1 addition) |

### 3.4 Balancing check — Context vs. Level-0

Every flow that crosses the system boundary in the Context diagram must appear in Level-0 with the same source, destination and content, and no Level-0 boundary flow may be missing from the Context diagram.

| Context flow | Level-0 counterpart | Match? |
|---|---|---|
| F01 Photo upload | User → 2.0 | Yes — same source, content, destination process |
| F02 Sign in, register | User → 1.0 | Yes |
| F03 Outfit request | User → 4.0 | Yes |
| F04 Detection results and confirmation | 2.0 → User (confirmation questions; detection results are shown only after confirmation, FR-06) | Yes — narrowed honestly: the Context label says "results and confirmation"; Level-0 shows the confirmation step the user actually sees |
| F05 Three outfits plus reason lines | 4.0 → User | Yes |
| F06 Closet, planner and shopping views | 3.0 → User (F06 grid); 5.0 → User (F40); 6.0 → User (F43) | Yes — one Context flow decomposes into three Level-0 flows, one per process |
| F07 Manage users, extend trial | Admin → 7.0 | Yes |
| F08 Read and resolve support messages | Admin → 7.0 | Yes |
| F09 User list and support inbox | 7.0 → Admin | Yes |
| F10 Verify credentials | 1.0 → Auth Provider | Yes |
| F11 Auth result | Auth Provider → 1.0 | Yes |
| F12 Store photo | 2.0 → Cloudinary | Yes |
| F13 Image URL and public ID | Cloudinary → 2.0 | Yes |
| F14 Photo for detection | 2.0 → Vision API | Yes |
| F15 Detected fields and confidence | Vision API → 2.0 | Yes |
| F16 Request and closet items | 4.0 → LLM API | Yes |
| F17 Three outfits and reason lines | LLM API → 4.0 | Yes |
| F18 Reminder email | 5.0 → Email Service | Yes |
| F19 Delivery status | Email Service → 5.0 | Yes |
| — (no Context flow) | F20–F24, F27, F29–F45 | N/A — internal flows (user → a specific process, or process ↔ store); they do not cross the system boundary, so the Context diagram correctly omits them |

**Balancing verdict: balanced.** All 19 Context flows appear in Level-0. No Level-0 flow crosses the boundary without a Context counterpart, and no Context flow is orphaned. The only refinement is F04/F06, where Level-0 shows the decomposition the Context diagram summarises — which is exactly what decomposition is for.

---

## 4. DFD Validation Rules Check

Checked against the Level-0 diagram (§3.1) and the data dictionary (§3.3). Each rule is judged honestly; a fail would be recorded here, not hidden.

| # | Rule | Result | Evidence |
|---|---|---|---|
| V-01 | Every process has at least one input and at least one output | **Pass** | 1.0: in F02/F11, out F25/F26. 2.0: in F01/F13/F15/F27, out F04/F12/F14/F28. 3.0: in F20/F29, out F06/F30/F31. 4.0: in F03/F17/F21/F32–F34, out F05/F16/F35/F36. 5.0: in F22/F37–F39, out F18/F40. 6.0: in F23/F41/F42, out F43. 7.0: in F07/F08/F24/F44/F45, out F09 |
| V-02 | No data flows directly between two data stores | **Pass** | Every flow touching D1–D5 has a process at the other end. No store-to-store arrow exists in §3.1 |
| V-03 | No external entity reads from or writes to a data store directly | **Pass** | The User, Admin, Auth Provider, Cloudinary, Vision API, LLM API and Email Service all connect only to processes (1.0–7.0). The only apparent exception is Cloudinary, which *stores* photos — but in DFD terms Cloudinary is an external entity receiving F12 from process 2.0, not a KOMOD data store; the Garment record in D2 holds only its URL and public ID (FR-04) |
| V-04 | A process that writes to a store reads from it first, where the write is an update (not a creation) | **Pass, with two noted creations** | Updates all read first: 3.0 reads D2 (F29) before editing/deleting; 5.0 reads D4 (F39) before moving an entry; 7.0 reads D1/D5 before writing. The two write-only flows are creations, which legitimately need no prior read: 2.0 creates a Garment (F28) and 4.0 creates an Outfit (F36) |
| V-05 | Every data store is read by at least one process and written by at least one process | **Pass** | D1: written by 1.0/7.0, read by 1.0/4.0/7.0. D2: written by 2.0/3.0, read by 3.0/4.0/5.0/6.0. D3: written by 3.0 (F31)/4.0 (F36), read by 4.0/5.0/6.0. D4: written and read by 5.0. D5: written and read by 7.0 |
| V-06 | No process is a "black hole" (inputs, no outputs) or a "miracle" (outputs, no inputs) | **Pass** | Same evidence as V-01; no process has only inputs or only outputs |
| V-07 | Every flow is named, and its name says what data moves (not "data" or "info") | **Pass** | All 45 flows are named in §3.3 with their content; none is called "data" or "information" |
| V-08 | The decomposition is complete: every Context flow is accounted for in Level-0 | **Pass** | Balancing check, §3.4 — all 19 Context flows matched |

**Validation verdict: 8 of 8 rules pass.** No rule failed, so no diagram change was needed. The two points a reviewer might question — Cloudinary as an external entity rather than a store (V-03) and the two creation-only writes (V-04) — are answered in the table, not left as silent exceptions.

---

## 5. Use Case Diagram

### 5.1 The diagram

```mermaid
flowchart LR
    Guest(["Guest - unregistered visitor"])
    User(["Registered User"])
    Admin(["Admin"])
    VA["Vision API"]
    LA["LLM API"]
    EM["Email Service"]

    subgraph KOMOD ["KOMOD System"]
        UC01(["UC-01 Register and verify email"])
        UC02(["UC-02 Sign in and out"])
        UC03(["UC-03 Manage profile"])
        UC04(["UC-04 Upload garment photo"])
        UC05(["UC-05 Confirm detection"])
        UC06(["UC-06 Browse and filter closet"])
        UC07(["UC-07 View, edit and delete garment"])
        UC08(["UC-08 Request outfits - plain language"])
        UC09(["UC-09 Swap one item"])
        UC10(["UC-10 Save favourite outfit"])
        UC11(["UC-11 Plan week - 7-day calendar"])
        UC12(["UC-12 Repetition warning"])
        UC13(["UC-13 40-day reminder"])
        UC14(["UC-14 Gap report"])
        UC15(["UC-15 Wardrobe Value score"])
        UC16(["UC-16 Duplicate warning"])
        UC17(["UC-17 Admin - manage users and extend trial"])
        UC18(["UC-18 Admin - support inbox"])
        UC19(["UC-19 View Style Profile - learned tastes"])
    end

    Guest --> UC01
    Guest --> UC02
    User --> UC02
    User --> UC03
    User --> UC04
    User --> UC05
    User --> UC06
    User --> UC07
    User --> UC08
    User --> UC09
    User --> UC10
    User --> UC11
    User --> UC12
    User --> UC13
    User --> UC14
    User --> UC15
    User --> UC16
    User --> UC19
    Admin --> UC17
    Admin --> UC18
    VA --> UC04
    LA --> UC08
    EM --> UC13

    UC04 -.->|"include"| UC02
    UC06 -.->|"include"| UC02
    UC08 -.->|"include"| UC02
    UC11 -.->|"include"| UC02
    UC14 -.->|"include"| UC02
    UC05 -.->|"extend"| UC04
    UC09 -.->|"extend"| UC08
    UC12 -.->|"extend"| UC11
    UC13 -.->|"extend"| UC11
```

**Legend.** Stadium shapes are use cases; the rounded shapes on the left are actors (people and external systems). A solid arrow is an actor–use-case association. A dashed arrow labelled `<<include>>` means the use case always runs the included one (signing in is included by the use cases that need a signed-in user). A dashed arrow labelled `<<extend>>` means the use case runs only in some cases (confirmation only when a field is below the confidence threshold; swap only when the user dislikes an item; the warnings only when their condition is met). The system boundary is the KOMOD box — everything inside it is KOMOD's responsibility; everything outside it is an actor.

### 5.2 Use case catalogue

| UC | Use case | Actor(s) | FRs | Backlog | Test |
|---|---|---|---|---|---|
| UC-01 | Register and verify email | Guest | FR-01 | PB-04 | T-18 |
| UC-02 | Sign in and out | Guest, Registered User | FR-01 | PB-04 | T-18 |
| UC-03 | Manage profile | Registered User | FR-03 | PB-04 | T-18 |
| UC-04 | Upload garment photo | Registered User (+ Vision API) | FR-04, FR-05 | PB-05, PB-06 | T-01, T-02, T-04, T-19 |
| UC-05 | Confirm detection | Registered User | FR-06 | PB-07 | T-03 |
| UC-06 | Browse and filter closet | Registered User | FR-07 | PB-08, PB-09 | T-05, T-19 |
| UC-07 | View, edit and delete garment | Registered User | FR-08, FR-02 | PB-10, PB-11, PB-28 | T-06, T-18 |
| UC-08 | Request outfits (plain language) | Registered User (+ LLM API) | FR-09, FR-10, FR-11, FR-13 | PB-12, PB-13, PB-15 | T-07, T-08, T-10, T-19 |
| UC-09 | Swap one item | Registered User | FR-12 | PB-14 | T-09 |
| UC-10 | Save favourite outfit | Registered User | FR-14 | PB-16 | T-11 |
| UC-11 | Plan week (7-day calendar) | Registered User | FR-15 | PB-17 | T-12 |
| UC-12 | Repetition warning | Registered User | FR-16 | PB-18 | T-12 |
| UC-13 | 40-day reminder | Registered User (+ Email Service) | FR-17 | PB-19 | T-13 |
| UC-14 | Gap report | Registered User | FR-18 | PB-20 | T-14 |
| UC-15 | Wardrobe Value score | Registered User | FR-19 | PB-21 | T-15 |
| UC-16 | Duplicate warning | Registered User | FR-20 | PB-22 | T-16 |
| UC-17 | Admin: manage users and extend trial | Admin | — (no Week 6 FR) | — (no PB) | — (no T) |
| UC-18 | Admin: support inbox | Admin | — (no Week 6 FR) | — (no PB) | — (no T) |
| UC-19 | View Style Profile (learned tastes) | Registered User | FR-21 | PB-23 | T-17 |

**Notes on the catalogue.**

- **UC-02 is included, not repeated.** Five use cases include sign-in (UC-04, UC-06, UC-08, UC-11, UC-14) because each needs a signed-in user; the other user use cases assume the user is already signed in from an earlier step in the same session. UC-01 and UC-03 are not shown with the include arrow only to keep the diagram readable — registration and profile management obviously require the same authentication, and the narratives say so.
- **UC-17 and UC-18 have no FR, PB or test.** That is honest, not an omission: Week 6 defines no admin requirement and no admin backlog item. The admin section and the support inbox were added in Impl-1 (subscription/trial model and admin section), after Week 6 (§8.2). They are drawn here because the DFD (§3) shows them and the system has them — hiding them would make the diagram disagree with the built system. Their traceability is "Impl-1 addition", and their tests belong to Impl-1 verification, not to the Week 7 test plan.
- **UC-19 exists so FR-21 is covered.** The Style Profile is a Week 6 epic (PB-23, FR-21) with no use case of its own in the course's list; without UC-19, FR-21 would be the only user-facing FR with no use case (§7). It is not a new feature — it is the existing Style Profile epic, drawn as a use case.
- **The Vision API, LLM API and Email Service are secondary actors.** They appear on the right of the diagram because they participate in a use case without starting it: Vision in UC-04, the LLM in UC-08, email in UC-13. A use case is always started by a person (Guest, User, Admin); a system actor never starts one.

### 5.3 One-line summaries — the use cases without a full narrative

- **UC-01 Register and verify email:** a guest registers with email + password, verifies the email through the Auth Provider, and lands in an empty closet.
- **UC-02 Sign in and out:** a user signs in with email + password (or resets a forgotten password) and signs out; a signed-out user sees no closet.
- **UC-03 Manage profile:** a user views and edits name and style preferences, and can delete the account and all its data.
- **UC-05 Confirm detection:** after an upload, the user answers at most 3 short questions (choices, "other" allowed) for fields below the confidence threshold; unconfirmed guesses are never stored.
- **UC-06 Browse and filter closet:** the user sees garments as a grid and filters by colour, season and category, alone or combined, with a count of matches.
- **UC-07 View, edit and delete garment:** the user opens one garment, edits any field, or deletes it (with confirmation); deletion removes the Cloudinary image and marks dependent outfits incomplete.
- **UC-09 Swap one item:** from an outfit card, the user replaces one item ("I don't like these shoes"); the rest of the outfit is unchanged, and the swap can be undone.
- **UC-12 Repetition warning:** planning the same garment twice within 3 days shows a named warning before saving; the user may still save.
- **UC-13 40-day reminder:** garments not worn in 40 days appear in the Planner with 3 new outfit ideas each, plus an optional email; no push notification.
- **UC-15 Wardrobe Value score:** for a product the user is considering, the system shows a score 0–100 and the gap it fills; a product adding ≥3 combinations scores higher.
- **UC-16 Duplicate warning:** considering a product similar to owned garments warns the user and names the similar garments; it never blocks the purchase.
- **UC-18 Admin: support inbox:** the admin reads user support messages and marks them resolved.
- **UC-19 View Style Profile:** the user sees the colours and styles the system has learned from saved outfits, and can correct them; a new user with no history sees the general rules instead.

---

## 6. Use Case Narratives — Six Key Use Cases

### 6.1 UC-04 — Upload garment photo

| Field | Content |
|---|---|
| **Actors** | Registered User (primary), Vision API (secondary), Cloudinary (secondary) |
| **Preconditions** | The user is signed in (UC-02). The closet may be empty. The photo shows a single garment (Week 2, RFP §8: one garment per photo) |
| **Main flow** | 1. The user opens My Closet and taps the upload control. 2. The user picks a photo (JPEG/PNG, ≤5 MB) from the phone. 3. The system stores the photo in Cloudinary and receives its URL and public ID (FR-04). 4. The system calls the Vision API once with the photo (FR-05). 5. The Vision API returns category, primary colour, secondary colours, pattern, season and formality, each with a confidence score. 6. For every field at or above the confidence threshold, the system stores the value. 7. For every field below the threshold, the system asks the user (UC-05). 8. The system creates the Garment record with the confirmed values and shows it in the closet (FR-06) |
| **Alternate flows** | A1 — *All fields confident (step 6):* no confirmation is asked; the garment appears in the closet immediately. A2 — *Photo from the camera instead of the gallery (step 2):* the flow continues identically from step 3 |
| **Exceptions** | E1 — *Non-image file or file >5 MB (step 2):* the upload is rejected with a clear message; nothing is stored (NFR-03, test T-04). E2 — *No connection (steps 3–4):* the upload fails visibly; the photo is not silently stored. E3 — *Vision API fails or times out (step 5):* the system tells the user and offers to retry; no garment is created with guessed values. E4 — *Photo shows more than one garment (step 5):* the system asks the user to pick one garment and re-take or crop the photo |
| **Postconditions** | A Garment record exists in D2 with confirmed values only; its image lives in Cloudinary under the stored public ID; usageCount = 0; lastWornAt is empty |

### 6.2 UC-08 — Request outfits (plain language)

| Field | Content |
|---|---|
| **Actors** | Registered User (primary), LLM API (secondary) |
| **Preconditions** | The user is signed in (UC-02). The closet contains at least enough garments to build 3 different outfits (FR-10). The Style Profile (UC-19) may be empty — a new user still gets 3 outfits |
| **Main flow** | 1. The user opens the Stylist and writes a plain-language request (occasion + style + constraints, e.g. "for tomorrow at university, smart and comfortable"). 2. The system reads the closet (D2), the profile (D1) and the saved outfits (D3) for context: occasion, season, recently worn items. 3. The system sends the request and the closet items to the LLM API. 4. The LLM returns three outfit proposals, each with one reason line. 5. The system validates every item against the closet: every item must exist and belong to this user, and no combination from the last 3 days is repeated without asking (FR-10, FR-13, NFR-09). 6. The system shows exactly 3 different, complete outfits, each with its one validated reason line (FR-11) |
| **Alternate flows** | A1 — *Empty or unclear request (step 1):* the system asks one clarifying question instead of guessing (FR-09). A2 — *No usable context, e.g. no season or weather (step 2):* the system still returns 3 outfits and says what context is missing; it never invents a forecast (FR-13, Week 6, Q5). A3 — *User dislikes one item (step 6):* see UC-09 (swap). A4 — *User likes an outfit (step 6):* see UC-10 (save) |
| **Exceptions** | E1 — *Closet too small to build 3 different outfits (step 5):* the system says so honestly and suggests what is missing (link to UC-14, the gap report) instead of repeating one outfit three times. E2 — *LLM API fails or times out (step 4):* the system falls back to the rule-based top 3 (NFR-02) and says the suggestions are rule-based. E3 — *LLM proposes an item that is not in the closet (step 5):* the item is rejected and the outfit is rebuilt; an invalid outfit is never displayed |
| **Postconditions** | Three outfits were shown (or one honest failure message); no unvalidated item was displayed; nothing was saved unless the user saved it (UC-10) |

### 6.3 UC-10 — Save favourite outfit

| Field | Content |
|---|---|
| **Actors** | Registered User (primary) |
| **Preconditions** | The user is signed in. At least one outfit is on screen (from UC-08) or in the saved list |
| **Main flow** | 1. The user taps "save" on an outfit card (one tap, FR-14). 2. The system creates or updates the Outfit record in D3 with garmentIds (≥2, all belonging to this user), occasion, season, reasonLine and isFavourite = true. 3. The system confirms the save and the outfit appears in the saved list. 4. The user can re-open a saved outfit later from the list |
| **Alternate flows** | A1 — *Unsave (step 1):* tapping save again on a saved outfit sets isFavourite = false; the garments are not deleted (FR-14) |
| **Exceptions** | E1 — *A garment in the outfit was deleted since the outfit was shown (step 2):* the outfit is saved marked incomplete, naming the missing item (Week 6, §5.2); the save does not fail silently. E2 — *Outfit references another user's garment (step 2):* the save is rejected (NFR-09) |
| **Postconditions** | The Outfit record exists in D3 with isFavourite = true (or false after unsaving); the Style Profile can now learn from it (FR-21, UC-19) |

### 6.4 UC-11 — Plan week (7-day calendar)

| Field | Content |
|---|---|
| **Actors** | Registered User (primary) |
| **Preconditions** | The user is signed in. At least one saved outfit exists (UC-10) or outfits can be requested (UC-08) |
| **Main flow** | 1. The user opens the Planner and sees a 7-day calendar with one outfit slot per day; empty days show an empty slot, not an error (FR-15). 2. The user places an outfit on a day (from saved outfits or from a fresh request). 3. The system checks the repetition rule: the same garment planned twice within 3 days triggers UC-12. 4. The system creates or updates the PlannerEntry (userId, outfitId, date) in D4 — one slot per user per day. 5. The user can move an outfit to another day (an update, not a second entry) or remove it |
| **Alternate flows** | A1 — *Repetition warning (step 3):* see UC-12. A2 — *40-day garments (step 1):* see UC-13; the forgotten clothes appear in the Planner with 3 ideas each |
| **Exceptions** | E1 — *Two outfits on the same day (step 2):* the system refuses the second placement — one slot per day (Week 6, §5.2). E2 — *Outfit contains a deleted garment (step 2):* the outfit is shown marked incomplete; the user picks a replacement or another outfit |
| **Postconditions** | D4 holds at most one PlannerEntry per user per day; garment usageCount and lastWornAt are updated for the planned outfits (Week 6, §5.2) |

### 6.5 UC-14 — Gap report

| Field | Content |
|---|---|
| **Actors** | Registered User (primary) |
| **Preconditions** | The user is signed in. The closet contains at least one garment (an empty closet has no gaps to report — it has no wardrobe) |
| **Main flow** | 1. The user opens Smart Shopping and asks "what is missing?". 2. The system reads the whole real closet from D2 and the saved outfits from D3. 3. The system computes variety per category (high / medium / limited) and counts the new combinations each missing category would add. 4. The system shows the gap report with the single most valuable gap first (FR-18), then the remaining gaps in value order |
| **Alternate flows** | A1 — *User is considering a specific product (step 1):* see UC-15 (Wardrobe Value score). A2 — *User already owns something similar (step 4):* see UC-16 (duplicate warning) |
| **Exceptions** | E1 — *Closet is empty (step 2):* the system says the closet is empty and suggests uploading first (UC-04) instead of inventing gaps. E2 — *No gap is worth naming (step 4):* the system says the wardrobe is well covered, instead of inventing a gap to fill |
| **Postconditions** | The gap report shown is computed from the real closet at this moment; nothing was stored (the report is computed, not saved) |

### 6.6 UC-17 — Admin: manage users and extend trial

| Field | Content |
|---|---|
| **Actors** | Admin (primary) |
| **Preconditions** | The admin is signed in with the admin account. At least one user exists. (No Week 6 FR covers this use case — it is an Impl-1 addition, §5.2 and §8.2) |
| **Main flow** | 1. The admin opens the admin section (separate from the user sections). 2. The system shows the user list (name, email, subscription tier, trial end date) from D1. 3. The admin searches by name or email. 4. The admin picks a user and extends the trial by N days (1–365). 5. The system updates trial_ends_at in D1 and confirms the new end date |
| **Alternate flows** | A1 — *Search finds nobody (step 3):* the system shows "no user found" and the admin can try another name or email |
| **Exceptions** | E1 — *Admin tries to open a user's closet or photos (step 2):* not possible — the admin section shows no closet and no photos (FR-02, owner-only access). E2 — *Extension of 0 or negative days (step 4):* rejected with a clear message. E3 — *Non-admin user reaches the admin section (step 1):* access denied |
| **Postconditions** | The user's trial_ends_at is updated in D1; no garment, outfit or planner data was touched; the change is visible to the user as a longer trial countdown |

---

## 7. Traceability — Use Case ↔ FR ↔ PB ↔ Test

### 7.1 Traceability matrix

| UC | FRs | PB | Week 7 test |
|---|---|---|---|
| UC-01 | FR-01 | PB-04 | T-18 |
| UC-02 | FR-01 | PB-04 | T-18 |
| UC-03 | FR-03 | PB-04 | T-18 |
| UC-04 | FR-04, FR-05 | PB-05, PB-06 | T-01, T-02, T-04, T-19 |
| UC-05 | FR-06 | PB-07 | T-03 |
| UC-06 | FR-07 | PB-08, PB-09 | T-05, T-19 |
| UC-07 | FR-08, FR-02 | PB-10, PB-11, PB-28 | T-06, T-18 |
| UC-08 | FR-09, FR-10, FR-11, FR-13 | PB-12, PB-13, PB-15 | T-07, T-08, T-10, T-19 |
| UC-09 | FR-12 | PB-14 | T-09 |
| UC-10 | FR-14 | PB-16 | T-11 |
| UC-11 | FR-15 | PB-17 | T-12 |
| UC-12 | FR-16 | PB-18 | T-12 |
| UC-13 | FR-17 | PB-19 | T-13 |
| UC-14 | FR-18 | PB-20 | T-14 |
| UC-15 | FR-19 | PB-21 | T-15 |
| UC-16 | FR-20 | PB-22 | T-16 |
| UC-17 | — (Impl-1 addition) | — (Impl-1 addition) | — (Impl-1 verification) |
| UC-18 | — (Impl-1 addition) | — (Impl-1 addition) | — (Impl-1 verification) |
| UC-19 | FR-21 | PB-23 | T-17 |

### 7.2 Coverage check

| Check | Result |
|---|---|
| Every user-facing FR (FR-01–FR-21) appears in at least one use case | **Pass** — FR-01→UC-01/02, FR-02→UC-07, FR-03→UC-03, FR-04→UC-04, FR-05→UC-04, FR-06→UC-05, FR-07→UC-06, FR-08→UC-07, FR-09→UC-08, FR-10→UC-08, FR-11→UC-08, FR-12→UC-09, FR-13→UC-08, FR-14→UC-10, FR-15→UC-11, FR-16→UC-12, FR-17→UC-13, FR-18→UC-14, FR-19→UC-15, FR-20→UC-16, FR-21→UC-19 |
| Every use case traces to a PB | **Pass, with two noted exceptions** — UC-01–UC-16 and UC-19 trace to PB-04–PB-23. UC-17 and UC-18 have no PB because Week 6 defines no admin backlog item; they are Impl-1 additions (§8.2), recorded as such rather than given an invented PB number |
| Every use case traces to a Week 7 test | **Pass, with the same two exceptions** — UC-01–UC-16 and UC-19 trace to T-01–T-19. UC-17/UC-18 are verified in Impl-1, not in the Week 7 test plan, because the Week 7 plan was written against Week 6 requirements |
| Every FR-22–FR-26 appears in a use case | **Not applicable — by design.** FR-22–FR-26 are platform/enabler requirements, not user goals: FR-22 (data model) is the stores D1–D4 themselves; FR-23 (API tests) is tested by T-20; FR-24 (deployment) is the Impl-4 demo in T-20; FR-25 (mobile) is a quality attribute of every UC, tested by T-19; FR-26 (repo/board) was already Done in Weeks 1–3. A use case diagram shows what actors do with the system — deployment and API tests have no actor, so giving them a use case would be a modelling error, not better coverage |
| No use case without an FR (except the two noted) | **Pass** — every UC except UC-17/UC-18 serves at least one FR; no use case was invented for its own sake |

**Coverage verdict: complete for user-facing requirements.** The only gaps are the two admin use cases (no Week 6 FR/PB/test) and the five enabler FRs (no actor, no use case) — both are explained above, and neither is hidden.

---

## 8. How the Models Were Checked Against Week 6

### 8.1 Consistency checks

| Check | Result |
|---|---|
| DFD stores = Week 6, §5 entities | **Pass** — D1 User, D2 Garment, D3 Outfit, D4 PlannerEntry are exactly the four Week 6 entities, with the same key fields (§3.3). D5 Support Message is the one extra store, marked as an Impl-1 addition (§8.2) |
| DFD processes = Week 6 FRs | **Pass** — processes 1.0–6.0 map to FR-01–FR-20 (§3.2). FR-21 is realised inside 4.0; FR-22–FR-26 are enablers (§3.2, §7.2) |
| Use cases = Week 6 FRs | **Pass** — §7.2: FR-01–FR-21 all covered; UC-17/UC-18 are the only use cases without a Week 6 FR, and they are labelled as Impl-1 additions |
| Data dictionary fields = Week 6, §5.2 field rules | **Pass** — category from a fixed list, primaryColour required, material/fit "probable" with confidence, confidence per field, Outfit garmentIds ≥2 same-user, PlannerEntry one slot per user per day, delete-marks-outfit-incomplete — all appear in §3.3 (F28, F31, F36, F39) |
| No new requirement added | **Pass** — no process, flow, store or use case in this document introduces a feature Week 6 does not contain, except the two labelled Impl-1 additions (admin/support, §8.2). No payment flow, no social feed, no virtual try-on, no native app — all still deferred (Week 5, §3.4) |
| Scope freeze respected | **Pass** — nothing in this document is a new Must. The models describe the frozen scope (Week 6, §7.3); they do not extend it |

### 8.2 One paragraph on the Impl-1 additions (read before judging §8.1)

Week 6 was written before any code existed, and its data model (§5) has no subscription, trial or support fields — because Week 6's scope is the course MVP, and the subscription model was a product decision made during implementation. When Impl-1 was built, three things were added to the working system: subscription/trial fields on the User record (`subscription_tier`, `trial_ends_at`, 14-day trial with the closet locking at expiry), an admin section (user list, trial extension), and a support inbox (`support_messages`). In this document those additions appear **only as data-store fields and notes** — the trial fields on D1 (F25, F44), the D5 store, process 7.0, and use cases UC-17/UC-18 — and every one of them is labelled "Impl-1 addition" where it appears. They are **not** presented as Week 6 requirements, they do not change any FR, and they do not reopen the scope freeze: they are implementation detail of a system that was built after Week 6, shown here so the diagrams agree with the system that exists, not with a system that never had them. If the instructor wants the models to show only Week 6, deleting process 7.0, D5, UC-17 and UC-18 — and the trial fields from D1 — leaves a complete, balanced model of exactly the Week 6 scope.

---

## 9. Definition of Done — Week 8

Week 8 is complete when **all** of the following are true:

- [x] DFD Context diagram is drawn with all seven external entities and all boundary flows (§2)
- [x] DFD Level-0 diagram is drawn with seven processes and five data stores, each process mapped to its FRs (§3.1–§3.2)
- [x] Data dictionary defines every flow F01–F45 with source, destination and content (§3.3)
- [x] Balancing check is done: all 19 Context flows matched in Level-0 (§3.4)
- [x] DFD validation rules check is done with pass/fail per rule (§4)
- [x] Use Case diagram is drawn with all actors, 19 use cases, include/extend relationships (§5.1)
- [x] Use case catalogue traces every UC to FR + PB + test (§5.2, §7.1)
- [x] Six full Use Case narratives are written (UC-04, UC-08, UC-10, UC-11, UC-14, UC-17) with actors, preconditions, main/alternate/exception flows and postconditions (§6)
- [x] Traceability coverage check is done for FR-01–FR-26 (§7.2)
- [x] Consistency with Week 6 is checked and the Impl-1 additions are labelled, not hidden (§8)
- [ ] This document is committed in `week-08/README.md` and the commit is on `main`

---

## 10. Retrospective (Week 8)

*To be filled in at the end of the week.*

- **What worked:**
- **What was hard:**
- **What changes next week:**

---

## 11. Next Step

**Week 9 — Data modeling (ER-Diagram):** draw the entity-relationship diagram for the Week 6, §5 data model — User, Garment, Outfit, PlannerEntry (plus the Impl-1 additions: subscription/trial fields on User, Support Message) — with entities, attributes, primary/foreign keys, cardinalities and relationships; convert the ERD to logical tables normalised to 3NF (Week 10) and then to physical SQL `CREATE TABLE` scripts. Week 9 uses the DFD stores of this week (D1–D5) as its starting point, so a store that is wrong here is wrong there too — the balancing and validation checks in §3.4 and §4 are the input to Week 9, not just a Week 8 exercise.

*See also: [Week 1](../week-01/README.md) — Environment & SDLC · [Week 2](../week-02/README.md) — Software Sourcing · [Week 2 RFP](../week-02/RFP.md) — KOMOD-RFP-2026-01 · [Week 3](../week-03/README.md) — WBS, Kanban Board & Product Backlog · [Week 4](../week-04/README.md) — Project Selection & Strategy · [Week 5](../week-05/README.md) — Feasibility & BPP · [Week 6](../week-06/README.md) — Requirements Elicitation · [Week 7](../week-07/README.md) — Phase Review, Testing & Wrap-Up*

---

# نسخه فارسی

# KOMOD — هفته ۸: مدل‌سازی فرآیند — نمودارهای جریان داده (DFD سطح زمینه + سطح صفر) و نمودار مورد کاربرد (Use Case) با روایت‌ها

**پروژه:** KOMOD — پلتفرم کمد دیجیتال و استایل شخصی با هوش مصنوعی
**شعار:** "Wear more. Buy less. Style better."
**ریپازیتوری:** [mahtab-rp/KOMOD](https://github.com/mahtab-rp/KOMOD)
**هفته:** ۸ — مدل‌سازی فرآیند
**خروجی‌ها:** این سند — نمودار DFD زمینه، نمودار DFD سطح صفر با دیکشنری داده و بررسی توازن، بررسی قوانین اعتبارسنجی DFD، نمودار مورد کاربرد، شش روایت کامل مورد کاربرد، و ردیابی (مورد کاربرد ↔ نیازمندی ↔ بک‌لاگ ↔ تست)
**SDLC:** اسکرام چابک (Agile Scrum)، اسپرینت‌های یک‌هفته‌ای (به [هفته ۱](../week-01/README.md) مراجعه کنید)
**تاریخ:** ۵ دسامبر ۲۰۲۶
**وضعیت:** پیش‌نویس — در انتظار تایید مهتاب قبل از آپلود

---

## ۱. هدف

هفته‌های ۱ تا ۷ مشخص کردند KOMOD چیست، چرا ارزش ساختن دارد، اسکوپ آن چیست، چه کاری باید انجام دهد (هفته ۶: ۲۶ نیازمندی کارکردی، ۱۲ نیازمندی غیرکارکردی، مدل داده)، و چطور تست می‌شود (هفته ۷: پلن تست T-01 تا T-20). هفته ۸ مدل می‌کند که **سیستم چطور رفتار می‌کند** — داده‌ها چطور در آن جریان دارند و بازیگران چطور از آن استفاده می‌کنند — قبل از اینکه چیزی ساخته شود. این هفته سه کار انجام می‌دهد:

1. **ترسیم جریان‌های داده** — نمودار DFD زمینه (کل سیستم به‌عنوان یک فرآیند) و نمودار DFD سطح صفر (سیستم شکسته‌شده به هفت فرآیند و چهار مخزن داده)، با دیکشنری داده و بررسی توازن (§2 تا §4).
2. **ترسیم موردهای کاربرد** — نمودار Use Case از همه کارهایی که هر بازیگر می‌تواند با KOMOD انجام دهد، با روایت‌های کامل برای شش مورد کاربرد کلیدی (§5 تا §6).
3. **اثبات تطابق مدل‌ها با هفته ۶** — هر نیازمندی کارکردی دست‌کم در یک مورد کاربرد آمده، هر مخزن داده یک موجودیت هفته ۶ است، و چیز جدیدی اضافه نشده (اسکوپ بعد از هفته ۶ فریز شده) (§7 تا §8).

> **یادداشت صادقانه درباره منابع (قبل از مدل‌ها بخوانید).** مثل هفته‌های ۵ تا ۷، این پیش‌نویس از روی عکس مایل‌استون‌های درس و از روی خود هفته‌های ۱ تا ۷ نوشته شده، **نه** از روی جزئیات هفته ۸ که مهتاب فرستاده باشد — هنوز هیچ جزئیات هفته ۸ فرستاده نشده است. مهتاب باید آن را با جزوه‌های درسش چک کند، به‌خصوص: **(الف)** آیا درس می‌خواهد DFD را «سطح صفر» بنامیم یا «سطح یک» (بعضی درس‌ها نمودار زمینه را سطح صفر و اولین تجزیه را سطح یک می‌نامند)؛ **(ب)** درس چند روایت مورد کاربرد می‌خواهد — این سند شش روایت کامل نوشته و برای بقیه خلاصه یک‌خطی آورده؛ **(ج)** آیا استاد انتظار دارد نمودارها به‌صورت Mermaid در README باشند (مثل اینجا) یا به‌صورت فایل‌های تصویری جداگانه (مثلاً کشیده‌شده در Visio یا draw.io). اگر درس نام‌ها یا تعداد متفاوتی بخواهد، خود مدل‌ها عوض نمی‌شوند — فقط برچسب‌ها و تعدادشان عوض می‌شود.

### ۱.۱ چطور این سند را بخوانیم

- **نمادهای DFD.** در DFD استاندارد، فرآیند دایره است، مخزن داده مستطیل باز (دو خط موازی) است، و موجودیت خارجی مربع است. Mermaid نمی‌تواند دقیقاً همان شکل‌ها را بکشد، پس این سند نزدیک‌ترین شکل‌های Mermaid را استفاده می‌کند و تطابق را در افسانه هر نمودار می‌گوید: فرآیند = شکل گرد (استادیوم)، مخزن داده = متوازی‌الاضلاع، موجودیت خارجی = مستطیل. معنا همان معنای استاندارد است؛ فقط شکل‌های ابزار ترسیم فرق می‌کنند.
- **شماره‌گذاری.** فرآیندها ۱.۰ تا ۷.۰، مخزن‌های داده D1 تا D5، جریان‌های داده F01 تا F45، موردهای کاربرد UC-01 تا UC-19 شماره‌گذاری شده‌اند. شماره‌ها ثابت‌اند: هفته‌های بعد به آن‌ها ارجاع می‌دهند، نه به شماره پاراگراف.
- **اینجا هیچ نیازمندی جدیدی نیست.** هر فرآیند، جریان، مخزن و مورد کاربرد به یک نیازمندی هفته ۶ یا به یک یادداشت پیاده‌سازی Impl-1 برمی‌گردد (§8.2). اگر مدلی چیزی را نشان دهد که هفته ۶ ندارد، §8 صراحتاً می‌گوید، نه اینکه پنهانش کند.

---

## ۲. نمودار DFD زمینه — KOMOD به‌عنوان یک فرآیند

### ۲.۱ نمودار

```mermaid
flowchart LR
    RU["Registered User"]
    AD["Admin"]
    AP["Auth Provider"]
    CL["Cloudinary - image storage"]
    VA["Vision API"]
    LA["LLM API"]
    EM["Email Service"]
    SYS(["KOMOD - one process"])

    RU -->|"F01 Photo upload"| SYS
    RU -->|"F02 Sign in, register"| SYS
    RU -->|"F03 Outfit request - plain language"| SYS
    SYS -->|"F04 Detection results and confirmation"| RU
    SYS -->|"F05 Three outfits plus reason lines"| RU
    SYS -->|"F06 Closet, planner and shopping views"| RU
    AD -->|"F07 Manage users, extend trial"| SYS
    AD -->|"F08 Read and resolve support messages"| SYS
    SYS -->|"F09 User list and support inbox"| AD
    SYS -->|"F10 Verify credentials"| AP
    AP -->|"F11 Auth result"| SYS
    SYS -->|"F12 Store photo"| CL
    CL -->|"F13 Image URL and public ID"| SYS
    SYS -->|"F14 Photo for detection"| VA
    VA -->|"F15 Detected fields and confidence"| SYS
    SYS -->|"F16 Request and closet items"| LA
    LA -->|"F17 Three outfits and reason lines"| SYS
    SYS -->|"F18 Reminder email - 40-day, optional"| EM
    EM -->|"F19 Delivery status"| SYS
```

**افسانه.** مستطیل = موجودیت خارجی (یک شخص یا سیستمی بیرون از KOMOD). شکل گرد = کل سیستم KOMOD به‌عنوان یک فرآیند. پیکان‌ها = جریان‌های داده، با برچسب F01 تا F19؛ دیکشنری داده (§3.3) محتوای هر جریان را تعریف می‌کند.

### ۲.۲ نمودار زمینه چه می‌گوید

- **KOMOD هفت موجودیت خارجی دارد.** دو تا انسان‌اند (کاربر ثبت‌نام‌شده، ادمین)؛ پنج تا سیستم‌اند (ارائه‌دهنده احراز هویت، Cloudinary، Vision API، LLM API، سرویس ایمیل). کاربر هیچ‌وقت مستقیم با هیچ سیستمی حرف نمی‌زند — هر جریانی از داخل KOMOD می‌گذرد. این همان قانون حریم خصوصی FR-02 و NFR-08 است که به‌صورت تصویر کشیده شده: هیچ موجودیت خارجی به مخزن داده دست نمی‌زند، چون در این سطح اصلاً مخزن داده‌ای وجود ندارد.
- **کاربر مرکز نمودار است.** ده تا از نوزده جریان مال کاربر ثبت‌نام‌شده است: آپلود عکس، ورود، درخواست استایل، دریافت نتایج تشخیص، استایل‌ها، و مشاهده کمد، برنامه‌ریز و خرید. جریان‌های ادمین جداست (F07 تا F09) — ادمین هیچ‌وقت کمد کاربر را نمی‌بیند، فقط لیست کاربران و صندوق پشتیبانی را می‌بیند.
- **دو سرویس هوش مصنوعی کارهای متفاوتی می‌کنند.** Vision API فقط عکس می‌گیرد و فیلدهای تشخیص‌شده برمی‌گرداند (F14 تا F15)؛ LLM API فقط درخواست به‌همراه آیتم‌های کمد می‌گیرد و استایل برمی‌گرداند (F16 تا F17). هیچ‌کدام ورودی دیگری را نمی‌گیرد و هیچ‌کدام چیزی ذخیره نمی‌کند — هر دو از دید KOMOD بدون حالت (stateless) هستند (هفته ۲، §5.6 تا §5.7).

### ۲.۳ فرض‌ها و محدودیت‌های نمودار زمینه

- **یک بازدیدکننده جدید از همان موجودیت ثبت‌نام می‌کند.** نمودار شخص را «کاربر ثبت‌نام‌شده» می‌نامد، طبق لیست موجودیت‌های درس. مهمانی که هنوز ثبت‌نام نکرده با همان جریان‌های F01 تا F02 ثبت‌نام می‌کند (مورد کاربرد UC-01، بازیگر مهمان، §5)؛ در سطح زمینه موجودیت جداگانه «مهمان» کشیده نشده، چون شخص همان است و جریان‌ها همان‌اند. اگر استاد بخواهد مهمان جداگانه کشیده شود، یک مستطیل اضافه با جریان‌های F01 تا F02 کافی است — مدل عوض نمی‌شود.
- **ایمیل در سطح زمینه یک‌طرفه است.** تنها جریان ایمیل، یادآوری اختیاری ۴۰ روزه است (F18، FR-17، PB-19). تایید ایمیل ثبت‌نام و بازنشانی رمز (FR-01) را ارائه‌دهنده احراز هویت انجام می‌دهد (F10 تا F11)، نه ایمیل خود KOMOD — به همین دلیل هیچ جریان «ایمیل تایید» اینجا نیست (هفته ۲، §5.4، احراز هویت مدیریت‌شده).
- **هیچ جریان پرداختی وجود ندارد.** KOMOD در پلن پیاده‌سازی اشتراکی است (هفته ۶ پرداخت تعریف نمی‌کند؛ هفته ۵، §3.4 پرداخت را خارج از اسکوپ می‌داند)، پس هیچ ارائه‌دهنده پرداختی در نمودار نیست.

---

## ۳. نمودار DFD سطح صفر — هفت فرآیند، پنج مخزن داده

### ۳.۱ نمودار

```mermaid
flowchart TB
    RU["Registered User"]
    AD["Admin"]
    AP["Auth Provider"]
    CL["Cloudinary - image storage"]
    VA["Vision API"]
    LA["LLM API"]
    EM["Email Service"]

    P1(["1.0 Authenticate and Profile"])
    P2(["2.0 Upload and Detect Garment"])
    P3(["3.0 Manage Closet"])
    P4(["4.0 Generate Outfits - Stylist"])
    P5(["5.0 Plan Week"])
    P6(["6.0 Smart Shopping"])
    P7(["7.0 Admin and Support"])

    D1[/"D1 User"/]
    D2[/"D2 Garment"/]
    D3[/"D3 Outfit"/]
    D4[/"D4 PlannerEntry"/]
    D5[/"D5 Support Message - Impl-1 addition"/]

    RU -->|"F01 Photo upload"| P2
    RU -->|"F02 Sign in, register"| P1
    RU -->|"F03 Outfit request"| P4
    RU -->|"F20 Browse, filter, edit, delete"| P3
    RU -->|"F21 Save favourite, swap item"| P4
    RU -->|"F22 Place, move, remove outfit"| P5
    RU -->|"F23 Gap report and score request"| P6
    RU -->|"F24 Support message"| P7

    P1 -->|"F10 Verify credentials"| AP
    AP -->|"F11 Auth result"| P1
    P1 <-->|"F25 User record"| D1
    P1 -->|"F26 Profile and session"| RU

    P2 -->|"F12 Store photo"| CL
    CL -->|"F13 Image URL and public ID"| P2
    P2 -->|"F14 Photo for detection"| VA
    VA -->|"F15 Detected fields and confidence"| P2
    P2 -->|"F04 Confirmation questions"| RU
    RU -->|"F27 Confirmed values"| P2
    P2 -->|"F28 New Garment record"| D2

    P3 <-->|"F29 Garment records"| D2
    P3 -->|"F06 Closet grid and count"| RU
    P3 -->|"F30 Delete image"| CL
    P3 -->|"F31 Mark outfit incomplete"| D3

    P4 <-->|"F32 Garments, profile, saved outfits"| D2
    P4 -->|"F33 Read profile and history"| D1
    P4 -->|"F34 Read saved outfits"| D3
    P4 -->|"F16 Request and closet items"| LA
    LA -->|"F17 Three outfits and reason lines"| P4
    P4 -->|"F05 Three outfits and reason lines"| RU
    P4 -->|"F35 Clarifying question"| RU
    P4 -->|"F36 Favourite Outfit record"| D3

    P5 <-->|"F37 Outfits"| D3
    P5 <-->|"F38 Garments and lastWornAt"| D2
    P5 <-->|"F39 Planner entries"| D4
    P5 -->|"F40 Repetition warning, 40-day reminder"| RU
    P5 -->|"F18 Reminder email"| EM

    P6 <-->|"F41 Garments"| D2
    P6 -->|"F42 Read saved outfits"| D3
    P6 -->|"F43 Gap report, value score, duplicate warning"| RU

    AD -->|"F07 Manage users, extend trial"| P7
    AD -->|"F08 Read and resolve support messages"| P7
    P7 <-->|"F44 User records"| D1
    P7 <-->|"F45 Support messages"| D5
    P7 -->|"F09 User list and support inbox"| AD
```

**افسانه.** مستطیل = موجودیت خارجی. شکل گرد = فرآیند (دایره استاندارد DFD که چون Mermaid دایره DFD ندارد به‌صورت شکل استادیوم کشیده شده). متوازی‌الاضلاع = مخزن داده (مستطیل باز استاندارد DFD). پیکان دوسر (`<-->`) یک جریان خواندن-و-نوشتن است که برای خوانایی به‌صورت یک پیکان کشیده شده؛ دیکشنری داده (§3.3) خواندن و نوشتن را جداگانه لیست می‌کند. D5 به‌عنوان اضافه Impl-1 علامت‌گذاری شده — موجودیت هفته ۶، §5 نیست (§8.2).

### ۳.۲ فرآیندها و نیازمندی‌هایشان

| فرآیند | نام | چه می‌کند | نیازمندی‌ها | آیتم‌های بک‌لاگ |
|---|---|---|---|---|
| 1.0 | احراز هویت و پروفایل | ثبت‌نام، تایید، ورود/خروج، بازنشانی رمز؛ مشاهده و ویرایش پروفایل؛ حذف حساب | FR-01, FR-03 | PB-04 |
| 2.0 | آپلود و تشخیص لباس | گرفتن عکس، ذخیره در Cloudinary، یک بار صدا زدن Vision، حداکثر ۳ سوال تایید، ذخیره لباس تاییدشده | FR-04, FR-05, FR-06 | PB-05, PB-06, PB-07 |
| 3.0 | مدیریت کمد | نمایش گرید، فیلتر بر اساس رنگ/فصل/دسته، مشاهده، ویرایش و حذف لباس؛ حذف عکس از Cloudinary؛ علامت‌گذاری استایل‌های وابسته به‌عنوان ناقص | FR-02, FR-07, FR-08 | PB-08, PB-09, PB-10, PB-11, PB-28 |
| 4.0 | ساخت استایل (استایلیست) | گرفتن درخواست به زبان ساده، یک سوال شفاف‌ساز اگر نامشخص بود، صدا زدن LLM، اعتبارسنجی هر آیتم در برابر کمد، برگرداندن دقیقاً ۳ استایل با یک خط دلیل، تعویض یک آیتم، ذخیره استایل محبوب | FR-09, FR-10, FR-11, FR-12, FR-13, FR-14 | PB-12, PB-13, PB-14, PB-15, PB-16 |
| 5.0 | برنامه‌ریزی هفته | تقویم ۷ روزه (یک اسلات در روز)، گذاشتن/جابه‌جا کردن/برداشتن استایل، هشدار تکرار در ۳ روز، نمایش لباس‌های ۴۰ روز نپوشیده با ۳ ایده جدید، ایمیل یادآوری اختیاری | FR-15, FR-16, FR-17 | PB-17, PB-18, PB-19 |
| 6.0 | خرید هوشمند | گزارش شکاف کمد واقعی، امتیاز ارزش کمد ۰ تا ۱۰۰، هشدار خرید تکراری با نام بردن لباس‌های مشابه | FR-18, FR-19, FR-20 | PB-20, PB-21, PB-22 |
| 7.0 | ادمین و پشتیبانی | لیست کاربران، تمدید دوره آزمایشی، خواندن و حل پیام‌های پشتیبانی | — (نیازمندی هفته ۶ ندارد؛ اضافه Impl-1، §8.2) | — (آیتم بک‌لاگ ندارد؛ اضافه Impl-1) |

**یادداشت پوشش.** فرآیندهای ۱.۰ تا ۶.۰ دقیقاً هر کدام یک بار FR-01 تا FR-20 را پوشش می‌دهند، و FR-02 در ۳.۰ آمده (دسترسی فقط مالک و حذف عکس). FR-21 (یادگیری پروفایل استایل) فرآیند جداگانه‌ای ندارد: یادگیری داخل ۴.۰ انجام می‌شود، که استایل‌های ذخیره‌شده در D3 و پروفایل در D1 را می‌خواند و پیشنهادهای بعدی را از روی آن تاریخچه رتبه‌بندی می‌کند (هفته ۶، PB-23، §6). FR-22 تا FR-26 نیازمندی‌های پلتفرم/توانمندساز هستند (مدل داده، تست‌های API، دیپلوی، موبایل، ریپو/برد) — توصیف می‌کنند کل سیستم چطور ساخته و اجرا می‌شود، نه یک جریان داده، پس هیچ فرآیند سطح صفری به نام آن‌ها نیست؛ آن‌ها با مخزن‌ها (FR-22)، پلن تست (FR-23، هفته ۷، §6.3) و پلن دیپلوی (FR-24، هفته ۷، §8) برآورده می‌شوند.

### ۳.۳ دیکشنری داده

هر جریان در دو نمودار، با محتوایش. جریان‌های F01 تا F19 در نمودار زمینه آمده‌اند؛ F20 تا F45 فقط در سطح صفر.

| جریان | از → به | محتوا |
|---|---|---|
| F01 | کاربر ثبت‌نام‌شده → 2.0 | یک عکس لباس، JPEG/PNG، حداکثر ۵ مگابایت (FR-04, NFR-03) |
| F02 | کاربر ثبت‌نام‌شده → 1.0 | ایمیل + رمز، یا جزئیات ثبت‌نام (FR-01) |
| F03 | کاربر ثبت‌نام‌شده → 4.0 | درخواست استایل به زبان ساده: مناسبت + سبک + محدودیت‌ها (FR-09) |
| F04 | 2.0 → کاربر ثبت‌نام‌شده | حداکثر ۳ سوال تایید کوتاه، به‌صورت گزینه، «غیره» مجاز است (FR-06) |
| F05 | 4.0 → کاربر ثبت‌نام‌شده | دقیقاً ۳ استایل متفاوت و کامل، هر کدام با یک خط دلیل (FR-10, FR-11) |
| F06 | 3.0 → کاربر ثبت‌نام‌شده | گرید کمد (عکس، دسته، رنگ اصلی) + تعداد آیتم‌های مطابق (FR-07) |
| F07 | ادمین → 7.0 | اقدام ادمین: لیست کاربران، تمدید دوره آزمایشی به اندازه N روز (اضافه Impl-1) |
| F08 | ادمین → 7.0 | اقدام ادمین: خواندن پیام پشتیبانی، علامت‌گذاری به‌عنوان حل‌شده (اضافه Impl-1) |
| F09 | 7.0 → ادمین | لیست کاربران (نام، ایمیل، وضعیت آزمایشی) و صندوق پشتیبانی (اضافه Impl-1) |
| F10 | 1.0 → ارائه‌دهنده احراز هویت | ایمیل + هش رمز برای تایید (FR-01؛ KOMOD رمز ذخیره نمی‌کند، NFR-08) |
| F11 | ارائه‌دهنده احراز هویت → 1.0 | نتیجه احراز هویت: شناسه کاربر تاییدشده یا خطا (FR-01) |
| F12 | 2.0 → Cloudinary | فایل باینری عکس برای ذخیره (FR-04) |
| F13 | Cloudinary → 2.0 | آدرس عکس + شناسه عمومی؛ فقط همین‌ها در D2 ذخیره می‌شوند (FR-04) |
| F14 | 2.0 → Vision API | یک عکس تک‌لباس (FR-05) |
| F15 | Vision API → 2.0 | دسته، رنگ اصلی، رنگ‌های ثانویه، طرح، فصل، رسمیت، هر کدام با امتیاز اطمینان (FR-05, NFR-07) |
| F16 | 4.0 → LLM API | درخواست استایل + آیتم‌های کمدی که می‌تواند استفاده کند (FR-10, NFR-09) |
| F17 | LLM API → 4.0 | سه پیشنهاد استایل + یک خط دلیل برای هر کدام، برای اعتبارسنجی (FR-10, FR-11) |
| F18 | 5.0 → سرویس ایمیل | ایمیل یادآوری اختیاری ۴۰ روزه (FR-17؛ بدون پوش نوتیفیکیشن) |
| F19 | سرویس ایمیل → 5.0 | وضعیت تحویل (قبول / ناموفق) |
| F20 | کاربر ثبت‌نام‌شده → 3.0 | درخواست مرور/فیلتر (رنگ، فصل، دسته، تکی یا ترکیبی)؛ مشاهده، ویرایش یا حذف یک لباس (FR-07, FR-08) |
| F21 | کاربر ثبت‌نام‌شده → 4.0 | «ذخیره این استایل» (یک لمس) یا «تعویض این آیتم» (FR-12, FR-14) |
| F22 | کاربر ثبت‌نام‌شده → 5.0 | گذاشتن، جابه‌جا کردن یا برداشتن استایل در یک روز (FR-15) |
| F23 | کاربر ثبت‌نام‌شده → 6.0 | «چی کم دارم؟» یا محصولی برای امتیازدهی (FR-18, FR-19) |
| F24 | کاربر ثبت‌نام‌شده → 7.0 | متن پیام پشتیبانی (اضافه Impl-1) |
| F25 | 1.0 ↔ D1 User | خواندن/نوشتن: رکورد کاربر (id، ایمیل، نام، ترجیحات استایل، createdAt؛ به‌علاوه فیلدهای اشتراک/آزمایشی، اضافه Impl-1، §8.2) |
| F26 | 1.0 → کاربر ثبت‌نام‌شده | مشاهده پروفایل، تایید نشست، تایید حذف حساب (FR-01, FR-03) |
| F27 | کاربر ثبت‌نام‌شده → 2.0 | مقادیر تاییدشده برای فیلدهای پرسیده‌شده (FR-06؛ حدس تاییدنشده هوش مصنوعی هیچ‌وقت ذخیره نمی‌شود) |
| F28 | 2.0 → D2 Garment | رکورد لباس جدید: imageUrl، cloudinaryPublicId، فیلدهای تاییدشده، امتیازهای اطمینان، confirmed = true (FR-04 تا FR-06) |
| F29 | 3.0 ↔ D2 Garment | خواندن: لباس‌ها برای گرید/فیلتر/جزئیات. نوشتن: فیلدهای ویرایش‌شده، حذف (FR-07, FR-08) |
| F30 | 3.0 → Cloudinary | حذف عکس لباس با شناسه عمومی (FR-02) |
| F31 | 3.0 → D3 Outfit | علامت‌گذاری استایل‌های ذخیره‌شده‌ای که لباس حذف‌شده را داشتند به‌عنوان ناقص، با نام بردن آیتم گمشده (هفته ۶، §5.2) |
| F32 | 4.0 ↔ D2 Garment | خواندن: لباس‌ها، usageCount، lastWornAt، فصل، رسمیت (FR-09 تا FR-13) |
| F33 | 4.0 → D1 User | خواندن: ترجیحات استایل و پروفایل یادگرفته‌شده (FR-13, FR-21) |
| F34 | 4.0 → D3 Outfit | خواندن: استایل‌های ذخیره‌شده، برای یادگیری رنگ‌ها/سبک‌ها و پرهیز از تکرار ترکیب‌ها (FR-13, FR-21) |
| F35 | 4.0 → کاربر ثبت‌نام‌شده | یک سوال شفاف‌ساز وقتی درخواست خالی یا نامشخص است (FR-09) |
| F36 | 4.0 → D3 Outfit | رکورد استایل جدید/به‌روز: garmentIds (حداقل ۲، همه مال همان کاربر)، مناسبت، فصل، reasonLine، isFavourite (FR-14، هفته ۶، §5.1) |
| F37 | 5.0 ↔ D3 Outfit | خواندن: استایل‌ها برای گذاشتن روی روزها. (خود استایل‌ها را ۴.۰ می‌نویسد، F36) |
| F38 | 5.0 ↔ D2 Garment | خواندن: lastWornAt و usageCount برای هشدار تکرار و لیست ۴۰ روزه (FR-16, FR-17) |
| F39 | 5.0 ↔ D4 PlannerEntry | خواندن/نوشتن: PlannerEntry (userId، outfitId، date؛ یک اسلات برای هر کاربر در هر روز، هفته ۶، §5.2) |
| F40 | 5.0 → کاربر ثبت‌نام‌شده | هشدار تکرار (لباس + روزها، قبل از ذخیره) و لیست «لباس‌های فراموش‌شده» ۴۰ روزه با ۳ ایده برای هر کدام (FR-16, FR-17) |
| F41 | 6.0 ↔ D2 Garment | خواندن: کل کمد واقعی، تنوع هر دسته (FR-18, FR-19, FR-20) |
| F42 | 6.0 → D3 Outfit | خواندن: استایل‌های ذخیره‌شده، برای شمردن ترکیب‌های جدیدی که یک محصول اضافه می‌کند (FR-19) |
| F43 | 6.0 → کاربر ثبت‌نام‌شده | گزارش شکاف (ارزشمندترین شکاف اول)، امتیاز ارزش کمد ۰ تا ۱۰۰، هشدار تکراری با نام بردن لباس‌های مشابه (FR-18 تا FR-20) |
| F44 | 7.0 ↔ D1 User | خواندن: لیست کاربران. نوشتن: تمدید دوره آزمایشی (trial_ends_at)، اضافه Impl-1 |
| F45 | 7.0 ↔ D5 Support Message | خواندن/نوشتن: پیام‌های پشتیبانی و وضعیت حل‌شده‌شان (اضافه Impl-1) |

### ۳.۴ بررسی توازن — زمینه در برابر سطح صفر

هر جریانی که در نمودار زمینه از مرز سیستم می‌گذرد باید در سطح صفر با همان مبدا، مقصد و محتوا آمده باشد، و هیچ جریان مرزی سطح صفر نباید در نمودار زمینه جا مانده باشد.

| جریان زمینه | همتای سطح صفر | تطابق؟ |
|---|---|---|
| F01 آپلود عکس | کاربر → 2.0 | بله — همان مبدا، محتوا، فرآیند مقصد |
| F02 ورود، ثبت‌نام | کاربر → 1.0 | بله |
| F03 درخواست استایل | کاربر → 4.0 | بله |
| F04 نتایج تشخیص و تایید | 2.0 → کاربر (سوالات تایید؛ نتایج تشخیص فقط بعد از تایید نشان داده می‌شوند، FR-06) | بله — با باریک‌شدن صادقانه: برچسب زمینه می‌گوید «نتایج و تایید»؛ سطح صفر مرحله تایید را نشان می‌دهد که کاربر واقعاً می‌بیند |
| F05 سه استایل به‌علاوه خط دلیل | 4.0 → کاربر | بله |
| F06 مشاهده کمد، برنامه‌ریز و خرید | 3.0 → کاربر (F06 گرید)؛ 5.0 → کاربر (F40)؛ 6.0 → کاربر (F43) | بله — یک جریان زمینه به سه جریان سطح صفر تجزیه می‌شود، یکی برای هر فرآیند |
| F07 مدیریت کاربران، تمدید آزمایشی | ادمین → 7.0 | بله |
| F08 خواندن و حل پیام‌های پشتیبانی | ادمین → 7.0 | بله |
| F09 لیست کاربران و صندوق پشتیبانی | 7.0 → ادمین | بله |
| F10 تایید هویت | 1.0 → ارائه‌دهنده احراز هویت | بله |
| F11 نتیجه احراز هویت | ارائه‌دهنده احراز هویت → 1.0 | بله |
| F12 ذخیره عکس | 2.0 → Cloudinary | بله |
| F13 آدرس عکس و شناسه عمومی | Cloudinary → 2.0 | بله |
| F14 عکس برای تشخیص | 2.0 → Vision API | بله |
| F15 فیلدهای تشخیص‌شده و اطمینان | Vision API → 2.0 | بله |
| F16 درخواست و آیتم‌های کمد | 4.0 → LLM API | بله |
| F17 سه استایل و خط دلیل | LLM API → 4.0 | بله |
| F18 ایمیل یادآوری | 5.0 → سرویس ایمیل | بله |
| F19 وضعیت تحویل | سرویس ایمیل → 5.0 | بله |
| — (جریان زمینه ندارد) | F20 تا F24، F27، F29 تا F45 | — جریان‌های داخلی (کاربر → یک فرآیند مشخص، یا فرآیند ↔ مخزن)؛ از مرز سیستم نمی‌گذرند، پس نمودار زمینه درست آن‌ها را حذف کرده |

**رای توازن: متوازن است.** هر ۱۹ جریان زمینه در سطح صفر آمده‌اند. هیچ جریان سطح صفری بدون همتای زمینه از مرز نمی‌گذرد، و هیچ جریان زمینه‌ای یتیم نمانده. تنها اصلاح F04/F06 است که سطح صفر تجزیه‌ای را نشان می‌دهد که نمودار زمینه خلاصه‌اش می‌کند — که دقیقاً کار تجزیه همین است.

---

## ۴. بررسی قوانین اعتبارسنجی DFD

در برابر نمودار سطح صفر (§3.1) و دیکشنری داده (§3.3) بررسی شد. هر قانون صادقانه قضاوت شده؛ اگر قانونی رد می‌شد اینجا ثبت می‌شد، نه اینکه پنهان شود.

| # | قانون | نتیجه | مدرک |
|---|---|---|---|
| V-01 | هر فرآیند دست‌کم یک ورودی و دست‌کم یک خروجی دارد | **قبول** | 1.0: ورودی F02/F11، خروجی F25/F26. 2.0: ورودی F01/F13/F15/F27، خروجی F04/F12/F14/F28. 3.0: ورودی F20/F29، خروجی F06/F30/F31. 4.0: ورودی F03/F17/F21/F32 تا F34، خروجی F05/F16/F35/F36. 5.0: ورودی F22/F37 تا F39، خروجی F18/F40. 6.0: ورودی F23/F41/F42، خروجی F43. 7.0: ورودی F07/F08/F24/F44/F45، خروجی F09 |
| V-02 | هیچ جریان داده‌ای مستقیم بین دو مخزن داده نیست | **قبول** | هر جریانی که به D1 تا D5 می‌رسد در سر دیگرش یک فرآیند دارد. هیچ پیکان مخزن-به-مخزن در §3.1 نیست |
| V-03 | هیچ موجودیت خارجی مستقیم از مخزن داده نمی‌خواند یا در آن نمی‌نویسد | **قبول** | کاربر، ادمین، ارائه‌دهنده احراز هویت، Cloudinary، Vision API، LLM API و سرویس ایمیل همه فقط به فرآیندها (۱.۰ تا ۷.۰) وصل‌اند. تنها استثنای ظاهری Cloudinary است که عکس *ذخیره* می‌کند — اما از نظر DFD، Cloudinary یک موجودیت خارجی است که F12 را از فرآیند ۲.۰ می‌گیرد، نه یک مخزن داده KOMOD؛ رکورد لباس در D2 فقط آدرس و شناسه عمومی آن را نگه می‌دارد (FR-04) |
| V-04 | فرآیندی که در مخزنی می‌نویسد، اول از آن می‌خواند، جایی که نوشتن یک به‌روزرسانی است (نه ایجاد) | **قبول، با دو ایجادِ یادداشت‌شده** | همه به‌روزرسانی‌ها اول می‌خوانند: ۳.۰ قبل از ویرایش/حذف D2 را می‌خواند (F29)؛ ۵.۰ قبل از جابه‌جایی D4 را می‌خواند (F39)؛ ۷.۰ قبل از نوشتن D1/D5 را می‌خواند. دو جریان فقط-نوشتن، ایجاد هستند که به‌درستی به خواندن قبلی نیاز ندارند: ۲.۰ لباس می‌سازد (F28) و ۴.۰ استایل می‌سازد (F36) |
| V-05 | هر مخزن داده دست‌کم توسط یک فرآیند خوانده و توسط دست‌کم یک فرآیند نوشته می‌شود | **قبول** | D1: نوشته‌شده توسط ۱.۰/۷.۰، خوانده‌شده توسط ۱.۰/۴.۰/۷.۰. D2: نوشته‌شده توسط ۲.۰/۳.۰، خوانده‌شده توسط ۳.۰/۴.۰/۵.۰/۶.۰. D3: نوشته‌شده توسط ۳.۰ (F31)/۴.۰ (F36)، خوانده‌شده توسط ۴.۰/۵.۰/۶.۰. D4: نوشته و خوانده‌شده توسط ۵.۰. D5: نوشته و خوانده‌شده توسط ۷.۰ |
| V-06 | هیچ فرآیندی «سیاه‌چاله» (ورودی دارد، خروجی ندارد) یا «معجزه» (خروجی دارد، ورودی ندارد) نیست | **قبول** | همان مدرک V-01؛ هیچ فرآیندی فقط ورودی یا فقط خروجی ندارد |
| V-07 | هر جریان نام دارد و نامش می‌گوید چه داده‌ای جابه‌جا می‌شود (نه «داده» یا «اطلاعات») | **قبول** | هر ۴۵ جریان در §3.3 با محتوایشان نام‌گذاری شده‌اند؛ هیچ‌کدام «داده» یا «اطلاعات» نامیده نشده |
| V-08 | تجزیه کامل است: هر جریان زمینه در سطح صفر حساب شده | **قبول** | بررسی توازن، §3.4 — هر ۱۹ جریان زمینه تطابق داده شد |

**رای اعتبارسنجی: ۸ قانون از ۸ قانون قبول شد.** هیچ قانونی رد نشد، پس نیازی به تغییر نمودار نبود. دو نکته‌ای که ممکن است بازبین بپرسد — Cloudinary به‌عنوان موجودیت خارجی به‌جای مخزن (V-03) و دو نوشتنِ فقط-ایجاد (V-04) — در جدول پاسخ داده شده‌اند، نه اینکه به‌عنوان استثنای ساکت رها شوند.

---

## ۵. نمودار مورد کاربرد (Use Case)

### ۵.۱ نمودار

```mermaid
flowchart LR
    Guest(["Guest - unregistered visitor"])
    User(["Registered User"])
    Admin(["Admin"])
    VA["Vision API"]
    LA["LLM API"]
    EM["Email Service"]

    subgraph KOMOD ["KOMOD System"]
        UC01(["UC-01 Register and verify email"])
        UC02(["UC-02 Sign in and out"])
        UC03(["UC-03 Manage profile"])
        UC04(["UC-04 Upload garment photo"])
        UC05(["UC-05 Confirm detection"])
        UC06(["UC-06 Browse and filter closet"])
        UC07(["UC-07 View, edit and delete garment"])
        UC08(["UC-08 Request outfits - plain language"])
        UC09(["UC-09 Swap one item"])
        UC10(["UC-10 Save favourite outfit"])
        UC11(["UC-11 Plan week - 7-day calendar"])
        UC12(["UC-12 Repetition warning"])
        UC13(["UC-13 40-day reminder"])
        UC14(["UC-14 Gap report"])
        UC15(["UC-15 Wardrobe Value score"])
        UC16(["UC-16 Duplicate warning"])
        UC17(["UC-17 Admin - manage users and extend trial"])
        UC18(["UC-18 Admin - support inbox"])
        UC19(["UC-19 View Style Profile - learned tastes"])
    end

    Guest --> UC01
    Guest --> UC02
    User --> UC02
    User --> UC03
    User --> UC04
    User --> UC05
    User --> UC06
    User --> UC07
    User --> UC08
    User --> UC09
    User --> UC10
    User --> UC11
    User --> UC12
    User --> UC13
    User --> UC14
    User --> UC15
    User --> UC16
    User --> UC19
    Admin --> UC17
    Admin --> UC18
    VA --> UC04
    LA --> UC08
    EM --> UC13

    UC04 -.->|"include"| UC02
    UC06 -.->|"include"| UC02
    UC08 -.->|"include"| UC02
    UC11 -.->|"include"| UC02
    UC14 -.->|"include"| UC02
    UC05 -.->|"extend"| UC04
    UC09 -.->|"extend"| UC08
    UC12 -.->|"extend"| UC11
    UC13 -.->|"extend"| UC11
```

**افسانه.** شکل‌های استادیوم مورد کاربرد هستند؛ شکل‌های گرد سمت چپ بازیگرها هستند (انسان‌ها و سیستم‌های خارجی). پیکان توپر، ارتباط بازیگر با مورد کاربرد است. پیکان خط‌چین با برچسب `<<include>>` یعنی مورد کاربرد همیشه موردِ شامل‌شده را اجرا می‌کند (ورود در موردهای کاربردی که کاربر واردشده می‌خواهند گنجانده شده). پیکان خط‌چین با برچسب `<<extend>>` یعنی مورد کاربرد فقط در بعضی موارد اجرا می‌شود (تایید فقط وقتی فیلدی زیر آستانه اطمینان است؛ تعویض فقط وقتی کاربر از آیتمی خوشش نمی‌آید؛ هشدارها فقط وقتی شرطشان برقرار است). مرز سیستم جعبه KOMOD است — همه چیز داخل آن مسئولیت KOMOD است؛ همه چیز بیرون آن بازیگر است.

### ۵.۲ کاتالوگ مورد کاربرد

| مورد | مورد کاربرد | بازیگر(ها) | نیازمندی‌ها | بک‌لاگ | تست |
|---|---|---|---|---|---|
| UC-01 | ثبت‌نام و تایید ایمیل | مهمان | FR-01 | PB-04 | T-18 |
| UC-02 | ورود و خروج | مهمان، کاربر ثبت‌نام‌شده | FR-01 | PB-04 | T-18 |
| UC-03 | مدیریت پروفایل | کاربر ثبت‌نام‌شده | FR-03 | PB-04 | T-18 |
| UC-04 | آپلود عکس لباس | کاربر ثبت‌نام‌شده (+ Vision API) | FR-04, FR-05 | PB-05, PB-06 | T-01, T-02, T-04, T-19 |
| UC-05 | تایید تشخیص | کاربر ثبت‌نام‌شده | FR-06 | PB-07 | T-03 |
| UC-06 | مرور و فیلتر کمد | کاربر ثبت‌نام‌شده | FR-07 | PB-08, PB-09 | T-05, T-19 |
| UC-07 | مشاهده، ویرایش و حذف لباس | کاربر ثبت‌نام‌شده | FR-08, FR-02 | PB-10, PB-11, PB-28 | T-06, T-18 |
| UC-08 | درخواست استایل (زبان ساده) | کاربر ثبت‌نام‌شده (+ LLM API) | FR-09, FR-10, FR-11, FR-13 | PB-12, PB-13, PB-15 | T-07, T-08, T-10, T-19 |
| UC-09 | تعویض یک آیتم | کاربر ثبت‌نام‌شده | FR-12 | PB-14 | T-09 |
| UC-10 | ذخیره استایل محبوب | کاربر ثبت‌نام‌شده | FR-14 | PB-16 | T-11 |
| UC-11 | برنامه‌ریزی هفته (تقویم ۷ روزه) | کاربر ثبت‌نام‌شده | FR-15 | PB-17 | T-12 |
| UC-12 | هشدار تکرار | کاربر ثبت‌نام‌شده | FR-16 | PB-18 | T-12 |
| UC-13 | یادآوری ۴۰ روزه | کاربر ثبت‌نام‌شده (+ سرویس ایمیل) | FR-17 | PB-19 | T-13 |
| UC-14 | گزارش شکاف | کاربر ثبت‌نام‌شده | FR-18 | PB-20 | T-14 |
| UC-15 | امتیاز ارزش کمد | کاربر ثبت‌نام‌شده | FR-19 | PB-21 | T-15 |
| UC-16 | هشدار تکراری | کاربر ثبت‌نام‌شده | FR-20 | PB-22 | T-16 |
| UC-17 | ادمین: مدیریت کاربران و تمدید آزمایشی | ادمین | — (نیازمندی هفته ۶ ندارد) | — (آیتم بک‌لاگ ندارد) | — (تست ندارد) |
| UC-18 | ادمین: صندوق پشتیبانی | ادمین | — (نیازمندی هفته ۶ ندارد) | — (آیتم بک‌لاگ ندارد) | — (تست ندارد) |
| UC-19 | مشاهده پروفایل استایل (سلیقه‌های یادگرفته‌شده) | کاربر ثبت‌نام‌شده | FR-21 | PB-23 | T-17 |

**یادداشت‌های کاتالوگ.**

- **UC-02 گنجانده شده، نه تکرارشده.** پنج مورد کاربرد ورود را شامل می‌شوند (UC-04، UC-06، UC-08، UC-11، UC-14) چون هر کدام کاربر واردشده می‌خواهند؛ بقیه موردهای کاربرد کاربر فرض می‌کنند کاربر از مرحله قبلی همان نشست وارد شده. UC-01 و UC-03 فقط برای خوانایی نمودار پیکان include ندارند — ثبت‌نام و مدیریت پروفایل بدیهی است که همان احراز هویت را می‌خواهند، و روایت‌ها این را می‌گویند.
- **UC-17 و UC-18 هیچ FR، PB یا تستی ندارند.** این صادقانه است، نه جاافتادگی: هفته ۶ هیچ نیازمندی ادمین و هیچ آیتم بک‌لاگ ادمین تعریف نمی‌کند. بخش ادمین و صندوق پشتیبانی در Impl-1 اضافه شدند (مدل اشتراک/آزمایشی و بخش ادمین)، بعد از هفته ۶ (§8.2). آن‌ها اینجا کشیده شده‌اند چون DFD (§3) آن‌ها را نشان می‌دهد و سیستم آن‌ها را دارد — پنهان کردنشان باعث می‌شد نمودار با سیستم ساخته‌شده نخواند. ردیابی‌شان «اضافه Impl-1» است و تست‌هایشان مال تایید Impl-1 است، نه پلن تست هفته ۷.
- **UC-19 هست تا FR-21 پوشش داده شود.** پروفایل استایل یک اپیک هفته ۶ است (PB-23، FR-21) که در لیست درس مورد کاربرد جداگانه‌ای ندارد؛ بدون UC-19، FR-21 تنها نیازمندی کاربرمحور بدون مورد کاربرد می‌ماند (§7). این قابلیت جدیدی نیست — همان اپیک پروفایل استایل موجود است که به‌صورت مورد کاربرد کشیده شده.
- **Vision API، LLM API و سرویس ایمیل بازیگرهای ثانویه‌اند.** آن‌ها سمت راست نمودار آمده‌اند چون در یک مورد کاربرد شرکت می‌کنند بدون اینکه شروعش کنند: Vision در UC-04، LLM در UC-08، ایمیل در UC-13. یک مورد کاربرد همیشه توسط یک انسان شروع می‌شود (مهمان، کاربر، ادمین)؛ یک بازیگر سیستمی هیچ‌وقت شروع‌کننده نیست.

### ۵.۳ خلاصه‌های یک‌خطی — موردهای کاربرد بدون روایت کامل

- **UC-01 ثبت‌نام و تایید ایمیل:** مهمان با ایمیل + رمز ثبت‌نام می‌کند، ایمیل را از طریق ارائه‌دهنده احراز هویت تایید می‌کند و وارد یک کمد خالی می‌شود.
- **UC-02 ورود و خروج:** کاربر با ایمیل + رمز وارد می‌شود (یا رمز فراموش‌شده را بازنشانی می‌کند) و خارج می‌شود؛ کاربر خارج‌شده هیچ کمدی نمی‌بیند.
- **UC-03 مدیریت پروفایل:** کاربر نام و ترجیحات استایل را می‌بیند و ویرایش می‌کند و می‌تواند حساب و همه داده‌هایش را حذف کند.
- **UC-05 تایید تشخیص:** بعد از آپلود، کاربر حداکثر به ۳ سوال کوتاه (گزینه‌ای، «غیره» مجاز) برای فیلدهای زیر آستانه اطمینان جواب می‌دهد؛ حدس‌های تاییدنشده هیچ‌وقت ذخیره نمی‌شوند.
- **UC-06 مرور و فیلتر کمد:** کاربر لباس‌ها را به‌صورت گرید می‌بیند و بر اساس رنگ، فصل و دسته، تکی یا ترکیبی، فیلتر می‌کند، با تعداد موارد مطابق.
- **UC-07 مشاهده، ویرایش و حذف لباس:** کاربر یک لباس را باز می‌کند، هر فیلدی را ویرایش می‌کند، یا آن را حذف می‌کند (با تایید)؛ حذف، عکس Cloudinary را پاک می‌کند و استایل‌های وابسته را ناقص علامت می‌زند.
- **UC-09 تعویض یک آیتم:** از روی کارت استایل، کاربر یک آیتم را عوض می‌کند («این کفش‌ها را دوست ندارم»)؛ بقیه استایل دقیقاً همان می‌ماند و تعویض قابل برگشت است.
- **UC-12 هشدار تکرار:** برنامه‌ریزی همان لباس دو بار در ۳ روز، قبل از ذخیره هشدار نام‌دار نشان می‌دهد؛ کاربر باز هم می‌تواند ذخیره کند.
- **UC-13 یادآوری ۴۰ روزه:** لباس‌های ۴۰ روز نپوشیده در برنامه‌ریز با ۳ ایده استایل جدید برای هر کدام می‌آیند، به‌علاوه ایمیل اختیاری؛ بدون پوش نوتیفیکیشن.
- **UC-15 امتیاز ارزش کمد:** برای محصولی که کاربر در نظر دارد، سیستم امتیاز ۰ تا ۱۰۰ و شکافی که پر می‌کند را نشان می‌دهد؛ محصولی که حداقل ۳ ترکیب جدید اضافه کند امتیاز بالاتری می‌گیرد.
- **UC-16 هشدار تکراری:** در نظر گرفتن محصولی شبیه لباس‌های موجود، به کاربر هشدار می‌دهد و لباس‌های مشابه را نام می‌برد؛ هیچ‌وقت خرید را مسدود نمی‌کند.
- **UC-18 ادمین: صندوق پشتیبانی:** ادمین پیام‌های پشتیبانی کاربران را می‌خواند و آن‌ها را حل‌شده علامت می‌زند.
- **UC-19 مشاهده پروفایل استایل:** کاربر رنگ‌ها و سبک‌هایی را که سیستم از استایل‌های ذخیره‌شده یاد گرفته می‌بیند و می‌تواند اصلاحشان کند؛ کاربر جدید بدون تاریخچه به‌جای آن قوانین عمومی را می‌بیند.

---

## ۶. روایت‌های مورد کاربرد — شش مورد کاربرد کلیدی

### ۶.۱ UC-04 — آپلود عکس لباس

| فیلد | محتوا |
|---|---|
| **بازیگران** | کاربر ثبت‌نام‌شده (اصلی)، Vision API (ثانویه)، Cloudinary (ثانویه) |
| **پیش‌شرط‌ها** | کاربر وارد شده (UC-02). کمد ممکن است خالی باشد. عکس یک لباس را نشان می‌دهد (هفته ۲، RFP §8: یک لباس در هر عکس) |
| **جریان اصلی** | ۱. کاربر «کمد من» را باز می‌کند و دکمه آپلود را می‌زند. ۲. کاربر یک عکس (JPEG/PNG، حداکثر ۵ مگابایت) از گوشی انتخاب می‌کند. ۳. سیستم عکس را در Cloudinary ذخیره می‌کند و آدرس و شناسه عمومی آن را می‌گیرد (FR-04). ۴. سیستم یک بار Vision API را با عکس صدا می‌زند (FR-05). ۵. Vision API دسته، رنگ اصلی، رنگ‌های ثانویه، طرح، فصل و رسمیت را برمی‌گرداند، هر کدام با امتیاز اطمینان. ۶. برای هر فیلدی که در آستانه اطمینان یا بالاتر است، سیستم مقدار را ذخیره می‌کند. ۷. برای هر فیلدی که زیر آستانه است، سیستم از کاربر می‌پرسد (UC-05). ۸. سیستم رکورد لباس را با مقادیر تاییدشده می‌سازد و آن را در کمد نشان می‌دهد (FR-06) |
| **جریان‌های جایگزین** | الف۱ — *همه فیلدها مطمئن‌اند (مرحله ۶):* هیچ تاییدی پرسیده نمی‌شود؛ لباس فوراً در کمد می‌آید. الف۲ — *عکس از دوربین به‌جای گالری (مرحله ۲):* جریان از مرحله ۳ دقیقاً همان‌طور ادامه می‌یابد |
| **استثناها** | خ۱ — *فایل غیرعکس یا بزرگ‌تر از ۵ مگابایت (مرحله ۲):* آپلود با پیام واضح رد می‌شود؛ چیزی ذخیره نمی‌شود (NFR-03، تست T-04). خ۲ — *بدون اتصال (مراحل ۳ تا ۴):* آپلود به‌صورت آشکار ناموفق می‌شود؛ عکس بی‌صدا ذخیره نمی‌شود. خ۳ — *Vision API ناموفق یا تایم‌اوت (مرحله ۵):* سیستم به کاربر می‌گوید و پیشنهاد تلاش دوباره می‌دهد؛ هیچ لباسی با مقادیر حدسی ساخته نمی‌شود. خ۴ — *عکس بیش از یک لباس نشان می‌دهد (مرحله ۵):* سیستم از کاربر می‌خواهد یک لباس را انتخاب کند و عکس را دوباره بگیرد یا کراپ کند |
| **پس‌شرط‌ها** | یک رکورد لباس در D2 فقط با مقادیر تاییدشده وجود دارد؛ عکس آن در Cloudinary با شناسه عمومی ذخیره‌شده است؛ usageCount = ۰؛ lastWornAt خالی است |

### ۶.۲ UC-08 — درخواست استایل (زبان ساده)

| فیلد | محتوا |
|---|---|
| **بازیگران** | کاربر ثبت‌نام‌شده (اصلی)، LLM API (ثانویه) |
| **پیش‌شرط‌ها** | کاربر وارد شده (UC-02). کمد دست‌کم به اندازه کافی لباس دارد که ۳ استایل متفاوت ساخته شود (FR-10). پروفایل استایل (UC-19) ممکن است خالی باشد — کاربر جدید هم ۳ استایل می‌گیرد |
| **جریان اصلی** | ۱. کاربر استایلیست را باز می‌کند و یک درخواست به زبان ساده می‌نویسد (مناسبت + سبک + محدودیت‌ها، مثلاً «برای فردا دانشگاه، شیک و راحت»). ۲. سیستم کمد (D2)، پروفایل (D1) و استایل‌های ذخیره‌شده (D3) را برای زمینه می‌خواند: مناسبت، فصل، آیتم‌های اخیراً پوشیده‌شده. ۳. سیستم درخواست و آیتم‌های کمد را به LLM API می‌فرستد. ۴. LLM سه پیشنهاد استایل برمی‌گرداند، هر کدام با یک خط دلیل. ۵. سیستم هر آیتم را در برابر کمد اعتبارسنجی می‌کند: هر آیتم باید وجود داشته باشد و مال همین کاربر باشد، و هیچ ترکیبی از ۳ روز گذشته بدون پرسیدن تکرار نشود (FR-10، FR-13، NFR-09). ۶. سیستم دقیقاً ۳ استایل متفاوت و کامل نشان می‌دهد، هر کدام با یک خط دلیل تاییدشده‌اش (FR-11) |
| **جریان‌های جایگزین** | الف۱ — *درخواست خالی یا نامشخص (مرحله ۱):* سیستم به‌جای حدس زدن یک سوال شفاف‌ساز می‌پرسد (FR-09). الف۲ — *زمینه قابل‌استفاده‌ای نیست، مثلاً فصل یا آب‌وهوا (مرحله ۲):* سیستم باز هم ۳ استایل برمی‌گرداند و می‌گوید چه زمینه‌ای کم است؛ هیچ‌وقت پیش‌بینی آب‌وهوا از خودش درنمی‌آورد (FR-13، هفته ۶، Q5). الف۳ — *کاربر از یک آیتم خوشش نمی‌آید (مرحله ۶):* ببینید UC-09 (تعویض). الف۴ — *کاربر از یک استایل خوشش می‌آید (مرحله ۶):* ببینید UC-10 (ذخیره) |
| **استثناها** | خ۱ — *کمد خیلی کوچک است که ۳ استایل متفاوت ساخته شود (مرحله ۵):* سیستم صادقانه می‌گوید و پیشنهاد می‌کند چه چیزی کم است (پیوند به UC-14، گزارش شکاف) به‌جای اینکه یک استایل را سه بار تکرار کند. خ۲ — *LLM API ناموفق یا تایم‌اوت (مرحله ۴):* سیستم به ۳ استایل برتر قانون‌محور برمی‌گردد (NFR-02) و می‌گوید پیشنهادها قانون‌محور هستند. خ۳ — *LLM آیتمی پیشنهاد می‌دهد که در کمد نیست (مرحله ۵):* آیتم رد می‌شود و استایل دوباره ساخته می‌شود؛ استایل نامعتبر هیچ‌وقت نمایش داده نمی‌شود |
| **پس‌شرط‌ها** | سه استایل نشان داده شد (یا یک پیام خطای صادقانه)؛ هیچ آیتم اعتبارسنجی‌نشده‌ای نمایش داده نشد؛ چیزی ذخیره نشد مگر اینکه کاربر ذخیره‌اش کند (UC-10) |

### ۶.۳ UC-10 — ذخیره استایل محبوب

| فیلد | محتوا |
|---|---|
| **بازیگران** | کاربر ثبت‌نام‌شده (اصلی) |
| **پیش‌شرط‌ها** | کاربر وارد شده. دست‌کم یک استایل روی صفحه است (از UC-08) یا در لیست ذخیره‌شده‌ها |
| **جریان اصلی** | ۱. کاربر روی کارت استایل دکمه «ذخیره» را می‌زند (یک لمس، FR-14). ۲. سیستم رکورد استایل را در D3 می‌سازد یا به‌روز می‌کند با garmentIds (حداقل ۲، همه مال همین کاربر)، مناسبت، فصل، reasonLine و isFavourite = true. ۳. سیستم ذخیره را تایید می‌کند و استایل در لیست ذخیره‌شده‌ها می‌آید. ۴. کاربر می‌تواند بعداً یک استایل ذخیره‌شده را از لیست دوباره باز کند |
| **جریان‌های جایگزین** | الف۱ — *برداشتن از ذخیره (مرحله ۱):* زدن دوباره ذخیره روی استایل ذخیره‌شده، isFavourite را false می‌کند؛ لباس‌ها حذف نمی‌شوند (FR-14) |
| **استثناها** | خ۱ — *لباسی در استایل از وقتی که نشان داده شد حذف شده (مرحله ۲):* استایل با علامت ناقص ذخیره می‌شود، با نام بردن آیتم گمشده (هفته ۶، §5.2)؛ ذخیره بی‌صدا ناموفق نمی‌شود. خ۲ — *استایل به لباس کاربر دیگری ارجاع می‌دهد (مرحله ۲):* ذخیره رد می‌شود (NFR-09) |
| **پس‌شرط‌ها** | رکورد استایل در D3 با isFavourite = true وجود دارد (یا بعد از برداشتن false)؛ پروفایل استایل حالا می‌تواند از آن یاد بگیرد (FR-21، UC-19) |

### ۶.۴ UC-11 — برنامه‌ریزی هفته (تقویم ۷ روزه)

| فیلد | محتوا |
|---|---|
| **بازیگران** | کاربر ثبت‌نام‌شده (اصلی) |
| **پیش‌شرط‌ها** | کاربر وارد شده. دست‌کم یک استایل ذخیره‌شده وجود دارد (UC-10) یا می‌توان استایل درخواست کرد (UC-08) |
| **جریان اصلی** | ۱. کاربر برنامه‌ریز را باز می‌کند و یک تقویم ۷ روزه می‌بیند با یک اسلات استایل در هر روز؛ روزهای خالی یک اسلات خالی نشان می‌دهند، نه خطا (FR-15). ۲. کاربر یک استایل را روی یک روز می‌گذارد (از استایل‌های ذخیره‌شده یا از یک درخواست تازه). ۳. سیستم قانون تکرار را چک می‌کند: همان لباس که دو بار در ۳ روز برنامه‌ریزی شود UC-12 را فعال می‌کند. ۴. سیستم PlannerEntry را در D4 می‌سازد یا به‌روز می‌کند (userId، outfitId، date) — یک اسلات برای هر کاربر در هر روز. ۵. کاربر می‌تواند استایل را به روز دیگری ببرد (به‌روزرسانی، نه ورودی دوم) یا آن را بردارد |
| **جریان‌های جایگزین** | الف۱ — *هشدار تکرار (مرحله ۳):* ببینید UC-12. الف۲ — *لباس‌های ۴۰ روزه (مرحله ۱):* ببینید UC-13؛ لباس‌های فراموش‌شده در برنامه‌ریز با ۳ ایده برای هر کدام می‌آیند |
| **استثناها** | خ۱ — *دو استایل در یک روز (مرحله ۲):* سیستم گذاشتن دومی را رد می‌کند — یک اسلات در هر روز (هفته ۶، §5.2). خ۲ — *استایل لباس حذف‌شده دارد (مرحله ۲):* استایل با علامت ناقص نشان داده می‌شود؛ کاربر یک جایگزین یا استایل دیگری انتخاب می‌کند |
| **پس‌شرط‌ها** | D4 حداکثر یک PlannerEntry برای هر کاربر در هر روز دارد؛ usageCount و lastWornAt لباس‌ها برای استایل‌های برنامه‌ریزی‌شده به‌روز می‌شوند (هفته ۶، §5.2) |

### ۶.۵ UC-14 — گزارش شکاف

| فیلد | محتوا |
|---|---|
| **بازیگران** | کاربر ثبت‌نام‌شده (اصلی) |
| **پیش‌شرط‌ها** | کاربر وارد شده. کمد دست‌کم یک لباس دارد (کمد خالی شکافی برای گزارش ندارد — اصلاً کمدی ندارد) |
| **جریان اصلی** | ۱. کاربر «خرید هوشمند» را باز می‌کند و می‌پرسد «چی کم دارم؟». ۲. سیستم کل کمد واقعی را از D2 و استایل‌های ذخیره‌شده را از D3 می‌خواند. ۳. سیستم تنوع هر دسته را محاسبه می‌کند (زیاد / متوسط / محدود) و می‌شمرد هر دسته گمشده چند ترکیب جدید اضافه می‌کند. ۴. سیستم گزارش شکاف را نشان می‌دهد با ارزشمندترین شکاف اول (FR-18)، بعد بقیه شکاف‌ها به ترتیب ارزش |
| **جریان‌های جایگزین** | الف۱ — *کاربر یک محصول مشخص را در نظر دارد (مرحله ۱):* ببینید UC-15 (امتیاز ارزش کمد). الف۲ — *کاربر چیزی شبیه آن را دارد (مرحله ۴):* ببینید UC-16 (هشدار تکراری) |
| **استثناها** | خ۱ — *کمد خالی است (مرحله ۲):* سیستم می‌گوید کمد خالی است و پیشنهاد می‌کند اول آپلود کند (UC-04) به‌جای اینکه شکاف از خودش بسازد. خ۲ — *هیچ شکافی ارزش نام بردن ندارد (مرحله ۴):* سیستم می‌گوید کمد خوب پوشش داده شده، به‌جای اینکه شکافی برای پر کردن از خودش بسازد |
| **پس‌شرط‌ها** | گزارش شکاف نشان‌داده‌شده از کمد واقعی همین لحظه محاسبه شده؛ چیزی ذخیره نشد (گزارش محاسبه می‌شود، نه ذخیره) |

### ۶.۶ UC-17 — ادمین: مدیریت کاربران و تمدید دوره آزمایشی

| فیلد | محتوا |
|---|---|
| **بازیگران** | ادمین (اصلی) |
| **پیش‌شرط‌ها** | ادمین با حساب ادمین وارد شده. دست‌کم یک کاربر وجود دارد. (هیچ نیازمندی هفته ۶ این مورد کاربرد را پوشش نمی‌دهد — اضافه Impl-1 است، §5.2 و §8.2) |
| **جریان اصلی** | ۱. ادمین بخش ادمین را باز می‌کند (جدا از بخش‌های کاربر). ۲. سیستم لیست کاربران را نشان می‌دهد (نام، ایمیل، سطح اشتراک، تاریخ پایان آزمایشی) از D1. ۳. ادمین با نام یا ایمیل جستجو می‌کند. ۴. ادمین یک کاربر را انتخاب می‌کند و دوره آزمایشی را N روز تمدید می‌کند (۱ تا ۳۶۵). ۵. سیستم trial_ends_at را در D1 به‌روز می‌کند و تاریخ پایان جدید را تایید می‌کند |
| **جریان‌های جایگزین** | الف۱ — *جستجو کسی را پیدا نمی‌کند (مرحله ۳):* سیستم «کاربری پیدا نشد» نشان می‌دهد و ادمین می‌تواند نام یا ایمیل دیگری امتحان کند |
| **استثناها** | خ۱ — *ادمین می‌خواهد کمد یا عکس‌های کاربر را باز کند (مرحله ۲):* ممکن نیست — بخش ادمین هیچ کمد و عکسی نشان نمی‌دهد (FR-02، دسترسی فقط مالک). خ۲ — *تمدید ۰ یا منفی روز (مرحله ۴):* با پیام واضح رد می‌شود. خ۳ — *کاربر غیرادمین به بخش ادمین می‌رسد (مرحله ۱):* دسترسی رد می‌شود |
| **پس‌شرط‌ها** | trial_ends_at کاربر در D1 به‌روز شد؛ هیچ داده لباس، استایل یا برنامه‌ریزی دست نخورد؛ تغییر برای کاربر به‌صورت شمارش معکوس آزمایشی طولانی‌تر دیده می‌شود |

---

## ۷. ردیابی — مورد کاربرد ↔ نیازمندی ↔ بک‌لاگ ↔ تست

### ۷.۱ ماتریس ردیابی

| مورد | نیازمندی‌ها | بک‌لاگ | تست هفته ۷ |
|---|---|---|---|
| UC-01 | FR-01 | PB-04 | T-18 |
| UC-02 | FR-01 | PB-04 | T-18 |
| UC-03 | FR-03 | PB-04 | T-18 |
| UC-04 | FR-04, FR-05 | PB-05, PB-06 | T-01, T-02, T-04, T-19 |
| UC-05 | FR-06 | PB-07 | T-03 |
| UC-06 | FR-07 | PB-08, PB-09 | T-05, T-19 |
| UC-07 | FR-08, FR-02 | PB-10, PB-11, PB-28 | T-06, T-18 |
| UC-08 | FR-09, FR-10, FR-11, FR-13 | PB-12, PB-13, PB-15 | T-07, T-08, T-10, T-19 |
| UC-09 | FR-12 | PB-14 | T-09 |
| UC-10 | FR-14 | PB-16 | T-11 |
| UC-11 | FR-15 | PB-17 | T-12 |
| UC-12 | FR-16 | PB-18 | T-12 |
| UC-13 | FR-17 | PB-19 | T-13 |
| UC-14 | FR-18 | PB-20 | T-14 |
| UC-15 | FR-19 | PB-21 | T-15 |
| UC-16 | FR-20 | PB-22 | T-16 |
| UC-17 | — (اضافه Impl-1) | — (اضافه Impl-1) | — (تایید Impl-1) |
| UC-18 | — (اضافه Impl-1) | — (اضافه Impl-1) | — (تایید Impl-1) |
| UC-19 | FR-21 | PB-23 | T-17 |

### ۷.۲ بررسی پوشش

| بررسی | نتیجه |
|---|---|
| هر نیازمندی کاربرمحور (FR-01 تا FR-21) دست‌کم در یک مورد کاربرد آمده | **قبول** — FR-01→UC-01/02، FR-02→UC-07، FR-03→UC-03، FR-04→UC-04، FR-05→UC-04، FR-06→UC-05، FR-07→UC-06، FR-08→UC-07، FR-09→UC-08، FR-10→UC-08، FR-11→UC-08، FR-12→UC-09، FR-13→UC-08، FR-14→UC-10، FR-15→UC-11، FR-16→UC-12، FR-17→UC-13، FR-18→UC-14، FR-19→UC-15، FR-20→UC-16، FR-21→UC-19 |
| هر مورد کاربرد به یک آیتم بک‌لاگ برمی‌گردد | **قبول، با دو استثنای یادداشت‌شده** — UC-01 تا UC-16 و UC-19 به PB-04 تا PB-23 برمی‌گردند. UC-17 و UC-18 آیتم بک‌لاگ ندارند چون هفته ۶ هیچ آیتم بک‌لاگ ادمین تعریف نمی‌کند؛ آن‌ها اضافه Impl-1 هستند (§8.2) و به‌جای دادن شماره PB ساختگی، همین‌طور ثبت شده‌اند |
| هر مورد کاربرد به یک تست هفته ۷ برمی‌گردد | **قبول، با همان دو استثنا** — UC-01 تا UC-16 و UC-19 به T-01 تا T-19 برمی‌گردند. UC-17/UC-18 در Impl-1 تایید می‌شوند، نه در پلن تست هفته ۷، چون پلن هفته ۷ بر اساس نیازمندی‌های هفته ۶ نوشته شده |
| هر FR-22 تا FR-26 در یک مورد کاربرد آمده | **موضوعیت ندارد — به‌عمد.** FR-22 تا FR-26 نیازمندی‌های پلتفرم/توانمندساز هستند، نه هدف کاربر: FR-22 (مدل داده) خود مخزن‌های D1 تا D4 است؛ FR-23 (تست‌های API) با T-20 تست می‌شود؛ FR-24 (دیپلوی) دمای Impl-4 در T-20 است؛ FR-25 (موبایل) ویژگی کیفی همه موردهای کاربرد است که با T-19 تست می‌شود؛ FR-26 (ریپو/برد) در هفته‌های ۱ تا ۳ انجام شده. نمودار مورد کاربرد نشان می‌دهد بازیگران با سیستم چه می‌کنند — دیپلوی و تست‌های API بازیگری ندارند، پس دادن مورد کاربرد به آن‌ها خطای مدل‌سازی است، نه پوشش بهتر |
| هیچ مورد کاربردی بدون نیازمندی نیست (به‌جز دو مورد یادداشت‌شده) | **قبول** — هر مورد کاربرد به‌جز UC-17/UC-18 دست‌کم یک نیازمندی را پوشش می‌دهد؛ هیچ مورد کاربردی برای خودش ساخته نشده |

**رای پوشش: برای نیازمندی‌های کاربرمحور کامل است.** تنها شکاف‌ها دو مورد کاربرد ادمین (بدون FR/PB/تست هفته ۶) و پنج نیازمندی توانمندساز (بدون بازیگر، بدون مورد کاربرد) هستند — هر دو بالا توضیح داده شده‌اند و هیچ‌کدام پنهان نشده‌اند.

---

## ۸. مدل‌ها چطور با هفته ۶ چک شدند

### ۸.۱ بررسی‌های سازگاری

| بررسی | نتیجه |
|---|---|
| مخزن‌های DFD = موجودیت‌های هفته ۶، §5 | **قبول** — D1 User، D2 Garment، D3 Outfit، D4 PlannerEntry دقیقاً چهار موجودیت هفته ۶ هستند، با همان فیلدهای کلیدی (§3.3). D5 Support Message تنها مخزن اضافه است که به‌عنوان اضافه Impl-1 علامت‌گذاری شده (§8.2) |
| فرآیندهای DFD = نیازمندی‌های هفته ۶ | **قبول** — فرآیندهای ۱.۰ تا ۶.۰ به FR-01 تا FR-20 نگاشت می‌شوند (§3.2). FR-21 داخل ۴.۰ تحقق می‌یابد؛ FR-22 تا FR-26 توانمندساز هستند (§3.2، §7.2) |
| موردهای کاربرد = نیازمندی‌های هفته ۶ | **قبول** — §7.2: FR-01 تا FR-21 همه پوشش داده شده‌اند؛ UC-17/UC-18 تنها موردهای کاربرد بدون FR هفته ۶ هستند و به‌عنوان اضافه Impl-1 برچسب خورده‌اند |
| فیلدهای دیکشنری داده = قوانین فیلد هفته ۶، §5.2 | **قبول** — دسته از لیست ثابت، primaryColour الزامی، جنس/فیت «احتمالی» با اطمینان، اطمینان برای هر فیلد، garmentIds استایل حداقل ۲ و مال همان کاربر، PlannerEntry یک اسلات برای هر کاربر در هر روز، حذف-علامت‌گذاری-استایل-به‌عنوان-ناقص — همه در §3.3 آمده‌اند (F28، F31، F36، F39) |
| هیچ نیازمندی جدیدی اضافه نشده | **قبول** — هیچ فرآیند، جریان، مخزن یا مورد کاربردی در این سند قابلیتی که هفته ۶ ندارد معرفی نمی‌کند، به‌جز دو اضافه برچسب‌خورده Impl-1 (ادمین/پشتیبانی، §8.2). بدون جریان پرداخت، بدون فید اجتماعی، بدون امتحان مجازی، بدون اپ نیتیو — همه هنوز به تعویق افتاده‌اند (هفته ۵، §3.4) |
| فریز اسکوپ رعایت شده | **قبول** — هیچ چیز در این سند یک Must جدید نیست. مدل‌ها اسکوپ فریزشده را توصیف می‌کنند (هفته ۶، §7.3)؛ آن را گسترش نمی‌دهند |

### ۸.۲ یک پاراگراف درباره اضافه‌های Impl-1 (قبل از قضاوت درباره §8.1 بخوانید)

هفته ۶ قبل از اینکه کدی وجود داشته باشد نوشته شد و مدل داده‌اش (§5) هیچ فیلد اشتراک، آزمایشی یا پشتیبانی ندارد — چون اسکوپ هفته ۶ MVP درس است و مدل اشتراک یک تصمیم محصولی بود که هنگام پیاده‌سازی گرفته شد. وقتی Impl-1 ساخته شد، سه چیز به سیستمِ در حال کار اضافه شد: فیلدهای اشتراک/آزمایشی روی رکورد کاربر (`subscription_tier`، `trial_ends_at`، دوره آزمایشی ۱۴ روزه با قفل شدن کمد در پایان)، یک بخش ادمین (لیست کاربران، تمدید آزمایشی)، و یک صندوق پشتیبانی (`support_messages`). در این سند آن اضافه‌ها **فقط به‌صورت فیلدهای مخزن داده و یادداشت** آمده‌اند — فیلدهای آزمایشی روی D1 (F25، F44)، مخزن D5، فرآیند ۷.۰، و موردهای کاربرد UC-17/UC-18 — و هر کدامشان هر جا که آمده با برچسب «اضافه Impl-1» علامت‌گذاری شده. آن‌ها **به‌عنوان** نیازمندی‌های هفته ۶ ارائه نمی‌شوند، هیچ FRای را عوض نمی‌کنند، و فریز اسکوپ را باز نمی‌کنند: آن‌ها جزئیات پیاده‌سازی سیستمی هستند که بعد از هفته ۶ ساخته شد و اینجا نشان داده شده‌اند تا نمودارها با سیستمی که وجود دارد بخوانند، نه با سیستمی که هیچ‌وقت آن‌ها را نداشته. اگر استاد بخواهد مدل‌ها فقط هفته ۶ را نشان دهند، حذف فرآیند ۷.۰، D5، UC-17 و UC-18 — و فیلدهای آزمایشی از D1 — یک مدل کامل و متوازن از دقیقاً اسکوپ هفته ۶ باقی می‌گذارد.

---

## ۹. تعریف تکمیل — هفته ۸

هفته ۸ وقتی کامل است که **همه** موارد زیر درست باشند:

- [x] نمودار DFD زمینه با هر هفت موجودیت خارجی و همه جریان‌های مرزی کشیده شده (§2)
- [x] نمودار DFD سطح صفر با هفت فرآیند و پنج مخزن داده کشیده شده، هر فرآیند به نیازمندی‌هایش نگاشت شده (§3.1 تا §3.2)
- [x] دیکشنری داده هر جریان F01 تا F45 را با مبدا، مقصد و محتوا تعریف می‌کند (§3.3)
- [x] بررسی توازن انجام شده: هر ۱۹ جریان زمینه در سطح صفر تطابق داده شده (§3.4)
- [x] بررسی قوانین اعتبارسنجی DFD انجام شده با قبول/رد برای هر قانون (§4)
- [x] نمودار مورد کاربرد با همه بازیگران، ۱۹ مورد کاربرد، و رابطه‌های include/extend کشیده شده (§5.1)
- [x] کاتالوگ مورد کاربرد هر مورد را به نیازمندی + بک‌لاگ + تست ردیابی می‌کند (§5.2، §7.1)
- [x] شش روایت کامل مورد کاربرد نوشته شده (UC-04، UC-08، UC-10، UC-11، UC-14، UC-17) با بازیگران، پیش‌شرط‌ها، جریان‌های اصلی/جایگزین/استثنا و پس‌شرط‌ها (§6)
- [x] بررسی پوشش ردیابی برای FR-01 تا FR-26 انجام شده (§7.2)
- [x] سازگاری با هفته ۶ چک شده و اضافه‌های Impl-1 برچسب خورده‌اند، نه اینکه پنهان شوند (§8)
- [ ] این سند در `week-08/README.md` کامیت شده و کامیت روی `main` است

---

## ۱۰. رتروسپکتیو (هفته ۸)

*در پایان هفته پر می‌شود.*

- **چه چیزی خوب پیش رفت:**
- **چه چیزی سخت بود:**
- **هفته بعد چه چیزی عوض می‌شود:**

---

## ۱۱. قدم بعدی

**هفته ۹ — مدل‌سازی داده (ER-Diagram):** کشیدن نمودار موجودیت-رابطه برای مدل داده هفته ۶، §5 — User، Garment، Outfit، PlannerEntry (به‌علاوه اضافه‌های Impl-1: فیلدهای اشتراک/آزمایشی روی User، پیام پشتیبانی) — با موجودیت‌ها، ویژگی‌ها، کلیدهای اصلی/خارجی، کاردینالیتی‌ها و رابطه‌ها؛ تبدیل ERD به جدول‌های منطقی نرمال‌شده تا 3NF (هفته ۱۰) و بعد به اسکریپت‌های SQL فیزیکی `CREATE TABLE`. هفته ۹ از مخزن‌های DFD همین هفته (D1 تا D5) به‌عنوان نقطه شروع استفاده می‌کند، پس مخزنی که اینجا اشتباه باشد آنجا هم اشتباه است — بررسی‌های توازن و اعتبارسنجی §3.4 و §4 ورودی هفته ۹ هستند، نه فقط تمرین هفته ۸.

*همچنین ببینید: [هفته ۱](../week-01/README.md) — محیط و SDLC · [هفته ۲](../week-02/README.md) — سورسینگ نرم‌افزار · [RFP هفته ۲](../week-02/RFP.md) — KOMOD-RFP-2026-01 · [هفته ۳](../week-03/README.md) — WBS، برد کانبان و بک‌لاگ محصول · [هفته ۴](../week-04/README.md) — انتخاب پروژه و استراتژی · [هفته ۵](../week-05/README.md) — امکان‌سنجی و BPP · [هفته ۶](../week-06/README.md) — استخراج نیازمندی‌ها · [هفته ۷](../week-07/README.md) — مرور فاز، تست و جمع‌بندی*
