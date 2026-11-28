# KOMOD — Week 2: Software Sourcing Strategy

**Project:** KOMOD — AI-powered digital wardrobe and personal styling platform
**Slogan:** "Wear more. Buy less. Style better."
**Repository:** [mahtab-rp/KOMOD](https://github.com/mahtab-rp/KOMOD)
**Week:** 2 — Software Sourcing (منابع تامین نرم‌افزار)
**Deliverables:** This document (sourcing strategy analysis) + [`RFP.md`](RFP.md) (initial Request for Proposal)

---

## 1. Executive Summary

KOMOD is not built from scratch. For a student MVP, the right strategy is:

> **Build only what is the core value. Buy / subscribe to everything else that is a solved problem.**

The core value of KOMOD — and therefore the only parts we build ourselves — is:

1. The **outfit-combination algorithm** (which clothes go together, and why)
2. The **wardrobe-gap / purchase-value analysis** (Wardrobe Value score)
3. The **product logic and user experience** (closet, stylist, planner, shopping, profile)

Everything else — hosting, database, authentication, image storage, email, AI vision, and the language model — is a commodity. Building any of those from scratch would cost months, add risk, and add no competitive advantage. We therefore use managed services and SaaS APIs for them, and we outsource one well-defined piece (see §6 and `RFP.md`) only if a suitable off-the-shelf API cannot meet our accuracy needs.

This document records the decision for every major component, the rationale, the cost, and the risk — so the decision can be defended, revisited, and actually used when building the MVP.

---

## 2. KOMOD at a Glance

| Item | Description |
|---|---|
| **Problem** | People own many clothes but do not know what to wear, forget what they own, and buy unnecessarily. |
| **Solution** | Photograph clothes → AI detects category, colour, material, pattern, season, style → user confirms → digital closet → AI Stylist creates 3 outfits from existing clothes → Planner schedules them → Smart Shopping scores a purchase by how many new outfits it creates. |
| **Main sections** | 1. My Closet · 2. AI Stylist · 3. Outfit Planner · 4. Smart Shopping · 5. Style Profile |
| **MVP features** | Registration/profile; photo upload; AI detection of category + colour; user confirmation; digital closet display; filtering; outfit request; 3 outfits per request; save a favourite outfit. |
| **Deferred** | Online store, seller comparison, complex purchase analysis, advanced calendar, wearing statistics, virtual try-on, social network. |
| **Proposed stack** | Frontend: React · Backend: Node.js + Express · Database: PostgreSQL or MongoDB · Image storage: Cloudinary · AI: vision model + LLM API · UI/UX: Figma |

---

## 3. Sourcing Options — Definitions

| Option | Meaning | When it fits |
|---|---|---|
| **Make** | Build it in-house, custom code | It is the core value, or no good product exists |
| **Buy (COTS)** | Buy a ready-made, off-the-shelf product / licence | A standard product fits, with little customisation |
| **SaaS** | Subscribe to a cloud service, pay per use / per month | A commodity service, managed, scalable, no maintenance |
| **Outsource** | Contract a vendor to build / provide a defined piece | A specialised piece we cannot build well, with a clear scope |
| **Open source** | Use a free, community-maintained library / framework | A mature library for a standard problem (used inside Make) |

A decision is not "cheapest wins". It is scored on: **fit to requirements, time to MVP, total cost, maintenance burden, vendor lock-in, privacy, and risk.**

---

## 4. Decision Table — Summary

| # | Component | Decision | Main alternative rejected | Why |
|---|---|---|
| 1 | Frontend framework | **Make with open source (React)** | Buy a no-code builder; build in plain HTML only | React is the standard for this UI; no-code cannot do the closet grid + outfit builder |
| 2 | Backend framework | **Make with open source (Node.js + Express)** | Buy a backend-as-a-service (Firebase) for everything | We need custom outfit/gap logic; Express is light, fast to learn, and free |
| 3 | Database hosting | **SaaS (managed PostgreSQL)** | Self-hosted PostgreSQL on a VPS; MongoDB Atlas | Managed Postgres removes backups, patching, scaling; relational model fits closet/outfit data |
| 4 | Authentication | **SaaS (managed auth — e.g. Clerk / Auth0 free tier, or Supabase Auth)** | Build login/password/reset ourselves | Auth is security-critical and a solved problem; building it is high-risk for a student team |
| 5 | Image storage / CDN | **SaaS (Cloudinary, free tier)** | Self-hosted storage; Amazon S3 raw | Cloudinary gives upload, resize, crop, CDN and optimisation in one API; ideal for clothing photos |
| 6 | AI Vision API (clothing detection) | **SaaS first; Outsource evaluation via RFP** | Train our own vision model | Training a clothing classifier needs a labelled dataset and GPU time we do not have; see `RFP.md` |
| 7 | LLM / Styling API | **SaaS (LLM API — e.g. OpenAI / equivalent)** | Build / fine-tune our own LLM | Impossible at MVP scale; an API gives natural-language styling, explanations, and ranking |
| 8 | Hosting / Deployment | **SaaS (Vercel for frontend; Render / Railway for backend)** | Self-managed VPS; buy a dedicated server | Free/low-cost tiers, automatic HTTPS, deploys from GitHub, no server administration |
| 9 | Email / notifications | **SaaS (Resend / SendGrid free tier)** | Build our own SMTP server | Deliverability, spam, and templates are managed; we only need welcome, verification, and reminders |
| 10 | Payment / affiliate (later) | **Buy / SaaS later — NOT in MVP** | Build our own payment system | Out of MVP scope; when needed, use Stripe (SaaS) and affiliate links, never custom payment code |
| 11 | Design / prototyping | **COTS / SaaS (Figma, free tier)** | Buy a paid design tool; draw wireframes by hand | Figma is the standard, free for students, and supports collaboration |

**Resulting architecture (MVP):**

```
User (React) → Vercel
        ↓ HTTPS / REST
Node.js + Express API (Render/Railway)
        ↓
Managed PostgreSQL · Cloudinary (images)
        ↓
Auth (Clerk/Auth0) · Vision API (SaaS/RFP) · LLM API (SaaS)
        ↓
Email (Resend/SendGrid)
```

Custom code lives only in: the Express API, the React UI, the outfit-combination algorithm, and the wardrobe-gap / Wardrobe Value calculation.

---

## 5. Detailed Analysis per Component

### 5.1 Frontend Framework — Make (React, open source)

- **Requirement:** A responsive closet grid, filters (colour, season, category), outfit cards, a weekly planner, and a chat-style stylist. Must work on mobile first.
- **Options considered:** (a) React — Make; (b) plain HTML/CSS/JS only; (c) a no-code builder (e.g. Webflow, Bubble).
- **Decision:** **Make with React.**
- **Rationale:** React is the proposed stack, has the largest component ecosystem, and is a skill employers expect. Plain HTML would become unmaintainable once the closet has filters, state, and outfit views. A no-code builder cannot express the outfit-builder interaction and would lock us in.
- **Cost:** Free (open source). Time: 1–2 weeks to learn the basics if new.
- **Complexity / risk:** Medium. Mitigation: use Vite + TypeScript template, use a component library (e.g. Tailwind CSS) instead of writing all CSS by hand, keep components small.

### 5.2 Backend Framework — Make (Node.js + Express, open source)

- **Requirement:** REST API for users, garments, outfits, planner, and shopping analysis; file-upload handling; calls to Vision and LLM APIs; business rules for outfit matching.
- **Options considered:** (a) Node.js + Express — Make; (b) Firebase / Supabase as a full backend (Buy/SaaS); (c) Python/Django.
- **Decision:** **Make with Node.js + Express.**
- **Rationale:** One language (JavaScript/TypeScript) across frontend and backend, which halves the learning load. Express is minimal and well documented. A backend-as-a-service would be faster for simple CRUD, but the outfit and gap logic is custom and would be awkward to force into its rules. Django is strong, but adds a second language for a small team.
- **Cost:** Free. Time: 1 week for the basic API skeleton.
- **Complexity / risk:** Medium. Mitigation: keep the API thin — controllers call small, tested service functions for outfit matching and gap analysis; validate all input; use an ORM (Prisma) instead of raw SQL.

### 5.3 Database Hosting — SaaS (Managed PostgreSQL)

- **Requirement:** Store users, garments (category, colour, material, pattern, season, fit, usage count), outfits, planner entries, and favourites. Data is relational: a garment belongs to a user, an outfit contains several garments, a planner day points to one outfit.
- **Options considered:** (a) Managed PostgreSQL (Neon / Supabase / Railway) — SaaS; (b) MongoDB Atlas — SaaS; (c) self-hosted PostgreSQL on a VPS — Make.
- **Decision:** **SaaS — managed PostgreSQL.**
- **Rationale:** The data model is naturally relational, and PostgreSQL enforces integrity (e.g. an outfit cannot reference a deleted garment). Managed hosting removes backups, updates, and scaling from the team. MongoDB would work, but flexible documents make it easier to store inconsistent garment fields — a risk when the AI returns partial data.
- **Cost:** Free tier is enough for the MVP (a few hundred users, thousands of garments). Paid tier only when usage grows (~$5–20/month).
- **Complexity / risk:** Low. Mitigation: use Prisma migrations, back up before any schema change, keep a local PostgreSQL for development so the app also runs offline.

### 5.4 Authentication — SaaS (Managed auth)

- **Requirement:** Sign-up, sign-in, password reset, email verification, session handling. Must be secure from day one.
- **Options considered:** (a) Clerk / Auth0 / Supabase Auth — SaaS; (b) build login, hashing, sessions, and reset ourselves — Make.
- **Decision:** **SaaS — managed authentication (free tier).**
- **Rationale:** Authentication is the classic "do not build it yourself" component. A mistake leaks passwords. Managed auth gives secure hashing, sessions, social login, and reset flows out of the box, and the free tier covers a student MVP.
- **Cost:** Free tier (up to thousands of monthly active users on most providers).
- **Complexity / risk:** Low–Medium (integration, not cryptography). Mitigation: never store passwords ourselves; use the provider's SDK; keep the provider's user ID as the only identity key in our database; make switching providers possible by isolating auth behind one service module.

### 5.5 Image Storage / CDN — SaaS (Cloudinary)

- **Requirement:** Users upload clothing photos from phones; we need storage, automatic resizing/cropping for grid thumbnails, a CDN for fast loading, and deletion when a garment is removed.
- **Options considered:** (a) Cloudinary — SaaS; (b) Amazon S3 + CloudFront — SaaS, more setup; (c) store images on our own server — Make.
- **Decision:** **SaaS — Cloudinary (free tier).**
- **Rationale:** Cloudinary is the proposed stack for a reason: one API call uploads, transforms, and serves the image. S3 is cheaper at large scale but needs manual image processing and CDN wiring. Storing images on our own server would fill the disk, slow the API, and create a backup problem.
- **Cost:** Free tier (25 GB storage / 25 GB bandwidth on the usual free plan) is enough for the MVP.
- **Complexity / risk:** Low. Mitigation: store only the Cloudinary URL + public ID in the database, never the binary; set an upload size limit (e.g. 5 MB) and a transformation preset for thumbnails; delete the Cloudinary asset when the garment is deleted.

### 5.6 AI Vision API — SaaS first, Outsource evaluation via RFP

- **Requirement:** Given a clothing photo, return: category (e.g. blazer, trousers, coat), primary and secondary colour, probable material, pattern, form/fit, style, season, and formality. Accuracy matters — a wrong category breaks the outfit suggestions.
- **Options considered:** (a) Use an existing vision API (SaaS); (b) train our own classifier — Make; (c) outsource a vendor to provide / tune a clothing-detection service — Outsource (see `RFP.md`).
- **Decision:** **SaaS first; run the RFP in parallel to evaluate an outsourced specialist.**
- **Rationale:** Training a reliable clothing classifier needs a large labelled dataset, GPU training, and evaluation — months of work, and still likely worse than a commercial API. A general vision API (e.g. a cloud vision service or a vision-capable LLM) can be tested in days. The RFP exists because clothing is a specialised domain: if a general API misclassifies garments too often, a specialist vendor may be better value than accepting low accuracy.
- **Cost:** Pay-per-image (typically a fraction of a cent to a few cents per image on free/low tiers). Budget for the MVP: test with 200–500 images, then pay per use.
- **Complexity / risk:** Medium–High (accuracy is the risk, see §6). Mitigation: never trust the AI blindly — the user confirms category/colour/fit with 2–3 short questions (this is a product feature, not a workaround); log low-confidence results; keep the vision provider behind one interface so we can swap it without changing the app.

### 5.7 LLM / Styling API — SaaS

- **Requirement:** Understand a natural-language request ("a stylish, comfortable outfit for university tomorrow"), pick 3 outfits from the real closet, explain each choice, swap one item on request, and learn from saved/rejected outfits.
- **Options considered:** (a) LLM API — SaaS; (b) fine-tune / host our own LLM — Make; (c) rule-based styling only, no LLM.
- **Decision:** **SaaS — LLM API.**
- **Rationale:** Hosting or fine-tuning an LLM is out of reach for a student MVP in cost, hardware, and time. An API gives high-quality language understanding and explanations immediately. A purely rule-based stylist would be brittle ("if black top, then...") and could not explain its choices or handle free text.
- **Cost:** Pay-per-token; an outfit request is a few hundred tokens. Free credits / low-cost models are enough for the MVP and for a demo.
- **Complexity / risk:** Medium (cost, latency, occasional odd suggestions). Mitigation: the LLM never invents garments — it only ranks combinations from the real closet, and the outfit algorithm validates that every item exists; cache common requests; set a per-user daily limit in the MVP; keep prompts versioned so results are reproducible.

### 5.8 Hosting / Deployment — SaaS

- **Requirement:** Deploy the frontend and backend, serve over HTTPS, deploy automatically from GitHub, and keep the MVP online for the course demo with no server administration.
- **Options considered:** (a) Vercel (frontend) + Render/Railway (backend) — SaaS; (b) a VPS we manage ourselves — Make; (c) a dedicated server — Buy.
- **Decision:** **SaaS — Vercel + Render/Railway (free tiers).**
- **Rationale:** Both deploy directly from GitHub, give free HTTPS, and need no Linux administration. A VPS is cheaper at scale but costs hours in setup, updates, and debugging — time better spent on the product. A dedicated server is unnecessary for an MVP.
- **Cost:** $0 on free tiers for the MVP; ~$5–20/month per service if usage grows.
- **Complexity / risk:** Low. Mitigation: keep environment variables in the platform (never in the repo); use the same build commands locally and in CI so a deploy failure is caught early.

### 5.9 Email / Notifications — SaaS

- **Requirement:** Welcome email, email verification, password reset (via the auth provider), and simple reminders ("this coat hasn't been worn in 40 days").
- **Options considered:** (a) Resend / SendGrid — SaaS; (b) run our own SMTP server — Make.
- **Decision:** **SaaS — Resend or SendGrid (free tier).**
- **Rationale:** Deliverability is the hard part of email — spam filters, DKIM/SPF, and bounce handling. A SaaS provider handles it. Running our own mail server would likely land in spam and add maintenance.
- **Cost:** Free tier (typically 100 emails/day free) is enough for the MVP.
- **Complexity / risk:** Low. Mitigation: send only transactional mail in the MVP; keep templates in one place; do not use email for anything time-critical.

### 5.10 Payment / Affiliate — Buy / SaaS later (NOT in MVP)

- **Requirement:** None in the MVP. Later: premium subscription and affiliate commission if a user buys through a suggestion.
- **Decision:** **Deferred. When needed: SaaS (Stripe) for payments; affiliate links for shopping.**
- **Rationale:** Building payment code ourselves is a security and legal risk (PCI compliance). Stripe handles cards, refunds, and subscriptions. Affiliate shopping is a link + tracking, not a store we build.
- **Cost / risk:** $0 in the MVP. Mitigation: do not collect card details at all in the MVP; keep the shopping section as "analysis only" until the payment decision is revisited in a later week.

### 5.11 Design / Prototyping — COTS / SaaS (Figma)

- **Requirement:** Wireframes and UI design for the home screen, closet grid, outfit view, and planner, before coding.
- **Decision:** **COTS/SaaS — Figma (free tier).**
- **Rationale:** The industry standard, free for students, collaborative, and the proposed stack already names it. No reason to buy a paid tool.
- **Cost:** $0. **Risk:** Low.

---

## 6. Risks of Each Sourcing Choice and Mitigation

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|
| 1 | Vision API misclassifies clothes (wrong category/colour) | High | High — bad outfits, loss of trust | User confirmation step (2–3 questions); log low-confidence results; keep provider swappable; evaluate a specialist via RFP |
| 2 | LLM gives an outfit using a garment the user does not own, or a poor combination | Medium | Medium | LLM only ranks real closet items; outfit algorithm validates every item exists before showing it |
| 3 | SaaS free tier limits are hit (images, API calls, DB rows) during the demo | Medium | Medium | Set per-user limits in the MVP; monitor usage weekly; keep the app working with cached / degraded results |
| 4 | Vendor lock-in — one provider's API shapes our data model | Medium | Medium | One interface/adapter per external service; store our own canonical garment data, never the vendor's raw response as the source of truth |
| 5 | A SaaS provider changes pricing or shuts down a free tier | Low | Medium | Prefer providers with a stable free tier; keep the database exportable (PostgreSQL dump); no single provider holds irreplaceable data |
| 6 | Privacy — clothing photos are personal data | Medium | High | Photos are only accessible to their owner; use HTTPS everywhere; do not send photos to a vendor that keeps them for training without consent; delete on garment deletion; state this in the privacy note |
| 7 | Auth provider outage or misconfiguration locks users out | Low | High | Follow the provider's quickstart exactly; test sign-up / sign-in / reset before the demo; keep a documented recovery path |
| 8 | Latency — vision + LLM calls make outfit generation slow | Medium | Medium | Run vision once at upload time (not at outfit time); cache outfit results; show a loading state; set a 10-second timeout with a fallback (rule-based top 3) |
| 9 | Cost creep — pay-per-use APIs grow with users | Medium | Low–Medium | Per-user daily caps in the MVP; log API spend weekly; use the cheapest model that passes our accuracy test |
| 10 | Custom outfit/gap algorithm is too simple and gives boring outfits | Medium | Medium | Start with colour-harmony + occasion + season rules; test with 10 real wardrobes; iterate from saved/rejected outfits (Style Profile) |
| 11 | Team knowledge — React / Node / Postgres are new to the team | Medium | Medium | Use official tutorials and a starter template; build the smallest vertical slice first (upload → detect → confirm → show closet) before adding the stylist |
| 12 | RFP vendor does not deliver, or delivers late | Low–Medium | Medium | RFP is an evaluation, not a commitment; the SaaS vision API remains the fallback; set a clear deadline and a "no award" option in the RFP |

**Overall risk posture:** The riskiest choice is the AI vision accuracy (§6, risk 1). That is why Week 2 includes both a SaaS fallback *and* an RFP for a specialist — so the decision is evidence-based, not a guess.

---

## 7. MVP Cost Estimate (per month, student scale)

| Service | Tier | Est. cost |
|---|---|---|
| Vercel (frontend) | Free / Hobby | $0 |
| Render / Railway (backend) | Free tier | $0 |
| Managed PostgreSQL (Neon / Supabase) | Free tier | $0 |
| Auth (Clerk / Auth0 / Supabase Auth) | Free tier | $0 |
| Cloudinary | Free tier | $0 |
| Vision API | Pay per image, ~500 images/month in testing | ~$0–5 |
| LLM API | Pay per token, demo-scale usage | ~$0–5 |
| Email (Resend / SendGrid) | Free tier | $0 |
| Figma | Free / student | $0 |
| Domain (optional) | — | ~$1/month if bought |
| **Total (MVP)** | | **~$0–10/month** |

The MVP is deliberately buildable for (almost) free. The only real cost is API usage, and that scales with real users — which is the correct time to pay for it.

---

## 8. What We Build vs. What We Buy — Final Rule

| Build (Make) | Buy / Subscribe (SaaS / COTS) | Outsource (RFP) |
|---|---|---|
| React UI | Managed PostgreSQL | Specialist vision service — *evaluate only* |
| Node.js + Express API | Auth, Cloudinary, Vercel, Render/Railway | |
| Outfit-combination algorithm | Vision API, LLM API | |
| Wardrobe-gap / Wardrobe Value analysis | Email, Figma | |
| Product logic, filtering, planner | | |

**Principle for later weeks:** if a new feature is not outfit logic, gap analysis, or user experience, the default answer is "buy/subscribe" — and the exception must be justified in writing.

---

## 9. Next Steps (into Week 3+)

1. Confirm the final provider shortlist after the RFP responses (Week 2 → Week 3).
2. Build the smallest vertical slice: upload → vision → confirm → closet (Week 3, WBS / Kanban).
3. Define the garment data model (Week 3 / Week 6) so the vision API response maps cleanly to it.
4. Revisit this document if a provider's free tier, pricing, or accuracy changes — the decision table in §4 is the place to record the change.

---

## 10. Sources and Notes

- Project idea and feature list: shared ChatGPT document, "پروژه KODOM — کمد هوشمند" (KOMOD — Smart Closet), supplied by the project owner. Spelling used here is **KOMOD**, as confirmed by the owner.
- Stack and MVP scope are taken from that document; sourcing decisions are the author's own analysis for a student MVP.
- Prices are indicative free-tier / pay-per-use prices at the time of writing and must be checked before committing to a provider.

*See also: [`RFP.md`](RFP.md) — Initial Request for Proposal: AI Image-Analysis / Vision API Service for Clothing Detection.*
