# Request for Proposal (RFP) — Initial Draft

## AI Image-Analysis / Vision API Service for Clothing Detection

**Project:** KOMOD — AI-powered digital wardrobe and personal styling platform
**Issued by:** KOMOD Project Team (university project, mahtab-rp/KOMOD)
**RFP reference:** KOMOD-RFP-2026-01
**Date issued:** 29 November 2026
**Proposal deadline:** 13 December 2026, 23:59 (Asia/Tehran)
**Contact:** via the GitHub repository — https://github.com/mahtab-rp/KOMOD
**Status:** Initial RFP — for evaluation only. No award is guaranteed. The project may award no contract if no proposal meets the requirements.

---

## 1. Introduction

KOMOD is a student university project that will later be developed as a real product. We are seeking proposals from vendors who can provide an AI image-analysis (computer-vision) service that detects clothing attributes from a user-uploaded photograph.

This RFP is the initial procurement document for Week 2 of the project (Software Sourcing). It is intentionally narrow: **one service, one well-defined job** — clothing detection. We are not asking for a full application, a website, hosting, or a language model.

Vendors may propose an existing SaaS API, a hosted model, or a custom-tuned service. In every case, the service must be usable from our backend (Node.js + Express) over HTTPS, and must meet the accuracy and privacy requirements in §4–§5.

---

## 2. Project Background

### 2.1 What KOMOD does

KOMOD ("Wear more. Buy less. Style better.") helps people use the clothes they already own.

The core user flow is:

```
User photographs a garment
  → AI analyses the photo
  → User confirms the key details (2–3 short questions)
  → Garment enters the digital closet
  → AI Stylist creates 3 outfits from existing clothes
  → Outfit Planner schedules them for the week
  → Smart Shopping scores a future purchase by how many new outfits it creates
```

### 2.2 Why this service matters

Clothing detection is the foundation of the whole product. If the category or colour is wrong, the closet is wrong, and every outfit suggestion built on it is wrong. The service does not need to be perfect — the user confirms uncertain fields — but it must be accurate enough that confirmation is quick, not a correction of every item.

### 2.3 Current state

- The project is at MVP stage. There is no production user base yet.
- Expected volume in the MVP / pilot: **200–500 images in testing, then up to 5,000 images/month** in the first pilot (up to ~200 users).
- The rest of the system is being built by the project team: React frontend, Node.js + Express backend, managed PostgreSQL, Cloudinary for image storage, and a separate LLM API for styling.
- The vendor's service will be called **once per garment upload** (not at outfit-generation time).

---

## 3. Scope of Work

### 3.1 In scope

The vendor shall provide:

1. **A hosted API endpoint** (HTTPS, REST, JSON) that accepts an image (URL or file upload) and returns structured clothing attributes (see §4.1).
2. **Documentation** — API reference, authentication method, error codes, rate limits, and at least one working example in JavaScript / cURL.
3. **A test / sandbox environment** — a free or trial key sufficient to test at least 500 images before any payment.
4. **A service-level description** — uptime, support channel, and response time for support queries.
5. **A pricing proposal** — per-image and/or monthly pricing for the volumes in §2.3, including any free tier.
6. **A data-handling statement** — what happens to uploaded images (retention, use for training, deletion), in writing.

### 3.2 Out of scope

- Building the KOMOD website or app, or any user interface.
- Hosting, database, authentication, or email services.
- The outfit-combination algorithm, wardrobe-gap analysis, or the language-model stylist.
- Labelling our full dataset, or building a custom mobile app.
- Any marketing, branding, or content work.

### 3.3 Assumptions

- Images are user-taken photos of a single garment, usually on a plain background or laid flat, taken on a phone. Some photos may be worn (on a person) or hung.
- Image size is up to 5 MB (JPEG/PNG). The vendor may downscale internally.
- The project team will send the image URL (from Cloudinary) or the file itself — the vendor should support both if possible, and must state which it supports.

---

## 4. Functional Requirements

The API **must** return, for each image, the following fields. Fields marked *required* must always be present; fields marked *best effort* may be returned as `"unknown"` with a confidence score.

### 4.1 Required output fields

| Field | Values / format | Notes |
|---|---|---|
| `category` | One of: top, t-shirt, blouse, shirt, sweater/knitwear, blazer, jacket, coat, dress, skirt, trousers, jeans, shorts, shoes, boots, bag, accessory, other | Required. The single most important field. |
| `primary_color` | Colour name (e.g. navy blue, black, cream, brown) + hex code if available | Required. |
| `secondary_colors` | Array of 0–2 colour names | Required (may be empty). |
| `pattern` | solid, striped, checked, floral, graphic/print, other | Required. |
| `season` | spring, summer, autumn, winter, all-season | Required (may be an array). |
| `formality` | casual, smart-casual, formal | Required. |
| `confidence` | 0.0–1.0 per field, or one overall score | Required. Low-confidence fields are the ones the user will be asked to confirm. |

### 4.2 Best-effort output fields

| Field | Values / format | Notes |
|---|---|---|
| `material` | cotton, denim, leather, wool, knit, synthetic, other, unknown | Best effort — vendors must state that material from a photo is an estimate. |
| `fit` | slim, regular, oversized, unknown | Best effort. |
| `sleeve_length` | sleeveless, short, three-quarter, long, n/a | Best effort, only for tops/outerwear. |
| `style_tags` | e.g. classic, minimal, romantic, bold, sporty | Best effort, 0–3 tags. |

### 4.3 Functional behaviour

- **FR-1:** The API must accept a single garment image and return the fields in §4.1–§4.2 in one response.
- **FR-2:** The API must return a structured error (not an HTTP 500 with no body) for: unsupported file type, image too large, no garment detected, and invalid API key.
- **FR-3:** If no garment is detected, the API must return `category: "none"` (or an equivalent explicit value) with a confidence score, not a guessed category.
- **FR-4:** The API must be callable from a Node.js backend with a standard API key / bearer token. No browser-only SDK is acceptable.
- **FR-5:** The vendor must provide a test set result or allow us to run our own test: we will send **100 sample images** (mixed categories, colours, and lighting) and score the results. Vendors should state any limits on this test.
- **FR-6:** The API must support batch or parallel calls for at least 5 concurrent requests, so several uploads do not queue behind each other.

---

## 5. Non-Functional Requirements

| Area | Requirement |
|---|---|
| **Accuracy** | Category accuracy **≥ 85%** on our 100-image test set; primary-colour accuracy **≥ 80%**. The vendor must state its own measured accuracy and how it was measured. A proposal that does not state accuracy will be scored lower. |
| **Latency** | Median response time **≤ 3 seconds** per image; 95th percentile **≤ 8 seconds**. Slower than this harms the upload flow. |
| **Availability** | Uptime **≥ 99%** per month, or a stated SLA. Planned maintenance must be announced at least 48 hours in advance. |
| **Scalability** | Must handle the volumes in §2.3 without a contract change, and state the price at 10× that volume. |
| **API limits** | State the rate limit (requests/minute), the monthly quota on each pricing tier, and what happens when the limit is reached (throttle vs. error vs. overage charge). |
| **Privacy — retention** | Uploaded images must **not** be kept longer than 30 days unless the vendor states otherwise, and must **not** be used to train models without our written consent. State retention in days. |
| **Privacy — deletion** | The vendor must support deletion of a stored image on request, and state how long deletion takes. |
| **Privacy — data location** | State where images are processed/stored (country/region) if known. |
| **Security** | All traffic over HTTPS; API keys must be revocable; no credentials in URLs. |
| **Documentation** | API documentation in English, with working examples. A proposal with no documentation link will be scored lower. |
| **Support** | At least email support with a stated response time (e.g. within 2 business days). State the support channel and hours. |
| **Interoperability** | JSON over HTTPS REST. No proprietary binary protocol, and no requirement to use the vendor's frontend, SDK, or cloud account beyond the API key. |

---

## 6. Deliverables

If awarded, the vendor shall deliver:

| # | Deliverable | Due |
|---|---|---|
| D1 | Production API endpoint + API key, with the test/sandbox key continuing to work | Within 5 business days of award |
| D2 | API documentation (reference, auth, errors, limits, examples) | With D1 |
| D3 | Results on our 100-image test set, or a report of the vendor's own benchmark with method stated | With the proposal (see §8) |
| D4 | Pricing schedule for the volumes in §2.3 and at 10× volume | With the proposal |
| D5 | Data-handling / privacy statement (retention, training use, deletion) | With the proposal |
| D6 | A named support contact and support response-time commitment | With D1 |

No source code, model weights, or training data are required from the vendor.

---

## 7. Timeline

| Milestone | Date |
|---|---|
| RFP issued | 29 November 2026 |
| Deadline for clarification questions | 6 December 2026 |
| **Proposal deadline** | **13 December 2026, 23:59 (Asia/Tehran)** |
| Evaluation (including 100-image test) | 14–20 December 2026 |
| Shortlist / clarification calls (if needed) | 21–27 December 2026 |
| Award decision (or "no award") | 28 December 2026 |
| Service live (if awarded) | Within 5 business days of award |

Dates are indicative for a university project and may shift by up to one week; vendors will be told if they do. Late proposals will not be evaluated.

---

## 8. Vendor Qualifications

The vendor must:

1. Be able to provide the service described in §3–§5, either as an existing product or as a hosted service.
2. Have at least one publicly documented API, or provide documentation with the proposal.
3. State whether the service is its own model, a third-party model it resells, or a wrapper around another provider — and, if resold, name the underlying provider.
4. Have no conflict of interest (e.g. the vendor must not also be a competing wardrobe app that would receive our users' photos for its own product).
5. Be able to invoice / be paid by card or bank transfer, or state that the free tier alone covers the MVP volumes in §2.3.

Experience with fashion / clothing images is an advantage but not a requirement. A strong general vision API with honest accuracy figures is preferred to a specialist claim with no evidence.

---

## 9. Evaluation Criteria

Proposals will be scored out of 100. The weights below will be used; the lowest price alone does not win.

| Criterion | Weight | What we look for |
|---|---|---|
| **Accuracy on our 100-image test** (category + primary colour) | **30%** | Measured accuracy, not marketing claims. We run the test ourselves where possible. |
| **Fit to functional requirements (§4)** | **20%** | All required fields present; clear handling of "no garment detected"; batch/parallel support. |
| **Non-functional: latency, availability, limits** | **15%** | Meets §5; honest, stated limits rather than unstated ones. |
| **Privacy and data handling** | **15%** | Short retention, no training use without consent, deletion supported, HTTPS, revocable keys. |
| **Price and value for MVP volumes** | **10%** | Total cost at 5,000 images/month and at 10× volume; free tier / trial sufficient for testing. |
| **Documentation and support quality** | **10%** | Clear English docs, working examples, a named support contact and response time. |
| **Total** | **100%** | |

**Additional rules:**

- A proposal that does not include a test result (or does not allow us to run the 100-image test) can score at most 50% on the accuracy criterion.
- A proposal that states images are used for training by default, with no opt-out, will be disqualified on privacy grounds.
- The project reserves the right to award no contract if no proposal meets the minimum accuracy (85% category / 80% colour) or privacy requirements.

---

## 10. Submission Instructions

1. **Format:** One PDF (max 10 pages, excluding appendices) + a link to the API documentation. Appendices may include a price list and a benchmark report.
2. **Where to send:** Reply via the contact given on the GitHub repository — https://github.com/mahtab-rp/KOMOD — or as instructed in the repository's issue / discussion for this RFP. Do not send passwords or API keys in the proposal itself; provide a test key only if you wish, and state that it is a test key.
3. **Deadline:** 13 December 2026, 23:59 (Asia/Tehran). Late proposals will not be evaluated.
4. **What to include (checklist):**
   - [ ] Company / vendor name and contact person
   - [ ] Short description of the service and the underlying model (own / resold — see §8.3)
   - [ ] Confirmation that each required field in §4.1 is returned, or a list of exceptions
   - [ ] Accuracy figures and how they were measured, and/or agreement to our 100-image test
   - [ ] Latency, uptime, and rate-limit figures (§5)
   - [ ] Pricing for the volumes in §2.3 and at 10× volume
   - [ ] Data-handling / privacy statement (§5, §6 D5)
   - [ ] API documentation link and a working example
   - [ ] Support channel and response time
   - [ ] Any assumptions, limitations, or exclusions
5. **Questions:** Clarification questions must be sent by 6 December 2026. Answers will be shared with all vendors who have expressed interest, so no vendor gains an advantage from a private question.
6. **Language:** Proposals in English. Documentation in English.

---

## 11. Terms

1. This RFP is an invitation to propose, not a contract or a promise to award. The project may award no contract.
2. The project will not pay for the preparation of a proposal.
3. The vendor's test/sandbox key, if provided, must not incur charges without our written agreement.
4. If awarded, the service will be used initially for the MVP / pilot volumes in §2.3. There is no commitment to a minimum spend beyond the agreed pricing tier, and either party may end the service with 30 days' written notice during the pilot.
5. The vendor must not use KOMOD users' images for training, marketing, or any other purpose without our written consent, and must delete stored images on request (see §5).
6. The vendor must not disclose that it is working with KOMOD without our written consent until the service is live.
7. This RFP and any resulting agreement are governed by the project team's university project rules; no other terms apply unless agreed in writing.
8. The project team may keep the evaluation notes and test results for university assessment purposes.

---

*End of RFP — KOMOD-RFP-2026-01. See also [`README.md`](README.md) for the full Week 2 sourcing strategy analysis.*
