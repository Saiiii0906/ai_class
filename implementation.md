# MarketPulse — Implementation Plan

> **Architecture Reference:** [architecture.md](file:///Users/srisaikiranktambalkar/Desktop/Mine/projects/ai_class/architecture.md)  
> **Requirements Source:** [MarketPulse_SRS.pdf](file:///Users/srisaikiranktambalkar/Desktop/Mine/projects/ai_class/MarketPulse_SRS.pdf)

---

## 1. Guiding Principles & Sequencing Strategy

Per SRS Section 18 ("Do not start development without planning the database", "Build the application module by module", "Test APIs independently before integrating them with React"), execution is structured into **7 sequential phases** mapped to SRS Milestones 1–7.

Key sequencing rules:
1. **Resolve Open Decisions First:** Lock `OD-01` through `OD-14` in [architecture.md](file:///Users/srisaikiranktambalkar/Desktop/Mine/projects/ai_class/architecture.md#L279-L296) before writing application code.
2. **Backend + DB Contract Before Frontend Wiring:** Build and Postman/Supertest-verify Mongoose schemas and Express APIs before connecting React views (no hardcoded mock dashboard data).
3. **Backend Business Logic Purity:** Keep Buying Intent Scoring, deduplication, campaign matching, RBAC filtering, and MongoDB analytics aggregations strictly in `backend/services/`.

---

## 2. Sequenced Project Phases

### Phase 0 — Architecture Sign-off & Repository Scaffolding
- **Maps to:** SRS Milestone 1 (Requirement Analysis & Planning) & Section 15 (Environment Config / Repo hygiene)
- **Dependencies:** None (current stage completed: `architecture.md` & `implementation.md` created).
- **Tasks:**
  1. Review and finalize Open Decisions (`OD-01`–`OD-14`) in [architecture.md](file:///Users/srisaikiranktambalkar/Desktop/Mine/projects/ai_class/architecture.md).
  2. Create root `.gitignore` (covering `node_modules/`, `.env`, `dist/`, `.DS_Store`), root `package.json` helper scripts, `backend/.env.example`, and `frontend/.env.example`.
  3. Initialize `backend/` (`package.json`, `config/`, `models/`, `controllers/`, `routes/`, `middleware/`, `services/`, `utils/`, `app.js`, `server.js`) and `frontend/` (Vite + React + Tailwind + React Router + Axios + Recharts + Socket.IO client).
  4. Document complete setup instructions and ER diagram in `README.md`.
- **Acceptance Criteria:**
  - `backend` and `frontend` dev servers boot cleanly with zero errors.
  - `.env.example` files exist with zero real secrets committed.
  - Health endpoint `GET /api/health` returns `200 OK` with DB status.

---

### Phase 1 — Database Design & Core Express Foundation
- **Maps to:** SRS Milestone 3 (Backend Development) & Section 8 (Database Design Requirements)
- **Dependencies:** Phase 0 complete; MongoDB instance (local or Atlas) reachable.
- **Tasks:**
  1. Implement all 9 Mongoose schemas in `backend/models/` with validation, enums, timestamps, and indexes: `User`, `Company`, `Contact`, `Lead`, `Activity`, `Campaign`, `CampaignAccount`, `Task`, `Notification`.
  2. Implement `backend/utils/AppError.js`, centralized error-handling middleware (handling Mongoose validation errors, duplicate key `11000`, invalid `ObjectId` cast errors), and `validateObjectId` middleware.
  3. Implement pagination, search, filter, and sort query builder utilities.
  4. Create an idempotent seed script (`backend/utils/seed.js`) with sample jewellery ERP accounts (e.g., *ABC Jewellery*), contacts, users for all 4 roles, and baseline leads.
- **Acceptance Criteria:**
  - All 9 Mongoose models compile and enforce schema validation & required indexes.
  - Invalid ObjectIds and malformed payloads return clean `400` JSON error envelopes rather than unhandled stack traces.
  - Seed script populates realistic jewellery-domain data without duplicating records on re-run.

---

### Phase 2 — Authentication, User Management & RBAC
- **Maps to:** SRS Milestone 4 & Module 1 (Authentication and User Management)
- **Dependencies:** Phase 1 (`User` model and error middleware).
- **Tasks:**
  1. Backend: `bcrypt` password hashing pre-save hook / service, JWT signing & verification middleware (`authenticate`), role guard middleware (`authorize`), `tokenVersion` logout/password-change invalidation (`OD-07`).
  2. Backend endpoints: `POST /api/auth/register` (hardened per `OD-06`), `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`, `PUT /api/auth/profile`, `PUT /api/auth/change-password`, and Admin `GET/POST/PUT/DELETE /api/users`.
  3. Frontend: `AuthContext` / state store, Axios request/response interceptors, `ProtectedRoute` and `RoleRoute` wrappers.
  4. Frontend pages: `/login`, `/register`, `/profile`, and `/users` (Admin User Management).
  5. API tests covering valid/invalid registration, invalid login, expired/missing JWT (`401`), and forbidden role access (`403`).
- **Acceptance Criteria:**
  - Passwords are never stored in plaintext or returned in API responses.
  - Unauthenticated requests to private APIs return `401`; unauthorized role calls return `403`.
  - Users can register/log in, edit profile, change password, and log out; Admins can create/update/delete users and assign roles.

---

### Phase 3 — Frontend App Shell & Account/Contact/Lead Core (Modules 2 & 3)
- **Maps to:** SRS Milestone 2 (Frontend Setup & Layouts), Milestone 5 (partial: Contacts, Leads), Modules 2 & 3
- **Dependencies:** Phase 2 (Auth & RBAC).
- **Tasks:**
  1. Frontend shell: Demandbase-inspired responsive layout (persistent sidebar navigation filtered by user role, top bar with global search & notification bell placeholder, reusable `DataTable`, `Pagination`, `SearchInput` with 300ms debounce, `Badge`, `Modal`, `Toast`, loading/error states).
  2. Companies module (Backend + Frontend `/companies`, `/companies/:id`):
     - Backend: `GET/POST /api/companies`, `GET/PUT/DELETE /api/companies/:id`, `PATCH /api/companies/:id/archive`, `PATCH /api/companies/:id/assign`, with backend search, industry/location/size/status filters, revenue/intentScore sort, pagination, and Sales Rep `assignedTo` scoping.
     - Frontend: Companies listing table + filters/pagination + Create/Edit/Archive modal + Account 360 Company Details skeleton (firmographics, contacts tab, leads tab, activity timeline & intent breakdown placeholders).
  3. Contacts module (Backend + Frontend `/contacts` + Company Details tab):
     - Backend & UI for `GET/POST /api/contacts`, `PUT/DELETE /api/contacts/:id` linked to `companyId`, searchable by name/email/designation.
  4. Leads module (Backend + Frontend `/leads`):
     - Backend & UI for `GET/POST /api/leads`, `GET/PUT/DELETE /api/leads/:id`, `POST /api/leads/:id/notes` supporting all 7 stages (`New`, `Contacted`, `Qualified`, `Proposal`, `Negotiation`, `Converted`, `Lost`), Sales Rep assignment, lead notes, follow-up date, and conversion tracking.
- **Acceptance Criteria:**
  - Creating a company persists to MongoDB and appears immediately with server-side search, filter, sort, and pagination.
  - Companies support multiple contacts and leads; Sales Reps only view/edit assigned companies & leads (per finalized `OD-08`).
  - Lead stage updates and notes persist with author & timestamp.

---

### Phase 4 — Demo Website, Activity Tracking & Buying Intent Engine (Modules 4 & 5)
- **Maps to:** SRS Milestone 5 (Activity Tracking & Intent Scoring)
- **Dependencies:** Phase 3 (`Companies`, `Contacts`, `Leads`).
- **Tasks:**
  1. Backend Activity & Intent Engine (`services/intentScoringService.js`, `services/activityService.js`):
     - `POST /api/activities` (public rate-limited + schema-validated endpoint) and `GET /api/activities` (JWT-protected, filterable by `companyId` and `eventType`).
     - Deduplication (`OD-10`), automatic `Repeated Visit` (`+10`) detection on new session for returning actor, point mapping (`+5`, `+10`, `+20`, `+15`, `+30`, `+10`), `Math.min(100, sum)` cap, tier classification (`Low 0–39`, `Medium 40–69`, `High 70–100`), atomic update of `Company.intentScore`, `Company.intentLevel`, and `Company.intentBreakdown`.
     - Optional auto-creation/matching of Contact & `New` Lead on `Contact Form Submission` (`Website Enquiry`).
  2. Frontend Demonstration ERP Website (`/demo`, `/demo/products`, `/demo/pricing`, `/demo/about`, `/demo/contact`):
     - Dedicated public layout for a fictional Jewellery ERP software company, with brochure PDF download action and a "Simulate Visitor / Company Identity" demo toolbar (per SRS Module 4 Implementation Note).
     - Client tracker sending `visitorId`, `sessionId`, `companyId` (if identified), `eventType`, `visitedPage`, `idempotencyKey`, and `metadata`.
  3. Wire Company Details (`/companies/:id`) Activity Timeline & Intent Score Breakdown widget.
- **Acceptance Criteria:**
  - Visiting demo pages, downloading the brochure, and submitting the contact form record `Activity` documents in MongoDB.
  - Refreshing a page within the dedup window does **not** inflate the company's score; distinct activities accumulate and cap at `100`.
  - Score breakdown and chronological activity timeline display accurately on `/companies/:id`, and `/companies` sorts accurately by `intentScore`.

---

### Phase 5 — Marketing Campaigns & Audience Targeting (Module 6)
- **Maps to:** SRS Milestone 5 (Campaign Management)
- **Dependencies:** Phase 4 (Intent Score populated on `Companies`), Phase 3 (`Leads`).
- **Tasks:**
  1. Backend: `GET/POST /api/campaigns`, `GET/PUT/DELETE /api/campaigns/:id`, `POST /api/campaigns/:id/accounts/match` (query matching `Companies` by `targetIndustry`, `targetLocation`, `minIntentScore`, `targetCompanySizes`), `POST /api/campaigns/:id/accounts` (manual enrollment/removal in `CampaignAccounts`).
  2. Campaign Analytics aggregation: Total targeted companies, Total contacts targeted, Number of enquiries, Number of converted leads, Campaign conversion rate (`convertedLeads / targetedCompanies` or per `OD-12`).
  3. Frontend: `/campaigns` (list, filter by status, create/edit/archive campaign with live preview of matching companies) and `/campaigns/:id` (Campaign Details with KPI cards, enrolled `CampaignAccounts` table, and manual company add/remove).
- **Acceptance Criteria:**
  - Creating a campaign with criteria (e.g., Jewellery, India, `intentScore >= 60`, Medium/Large) accurately identifies and links matching accounts in `CampaignAccounts`.
  - Campaign status transitions (`Draft` -> `Active` -> `Completed`) and campaign analytics compute dynamically from MongoDB records.

---

### Phase 6 — Analytics Dashboard, Task Management & Real-Time Notifications (Modules 7 & 8)
- **Maps to:** SRS Milestone 6 (Advanced Functionality)
- **Dependencies:** Phases 2–5 (all core entities producing real data).
- **Tasks:**
  1. **Analytics Dashboard (`GET /api/analytics/dashboard` + `/dashboard`):**
     - Implement MongoDB aggregation pipelines (`$match`, `$group`, `$lookup`, `$facet`) scoped by authenticated user's role.
     - Return all 8 KPIs (`Total Companies`, `Total Contacts`, `Total Leads`, `High Intent Accounts`, `Active Campaigns`, `Converted Leads`, `Conversion Rate`, `Revenue Pipeline`) and all 6 required charts (`Leads by status`, `Companies by industry`, `Monthly lead generation`, `Campaign performance`, `High-intent companies`, `Sales representative performance`).
     - Render interactive Recharts visualizations + KPI cards on `/dashboard`.
  2. **Task Management (`GET/POST /api/tasks`, `PUT/PATCH/DELETE /api/tasks/:id` + `/tasks`):**
     - Implement CRUD, `companyId`/`leadId` linking, due-date tracking, status updates (`Pending`, `In Progress`, `Completed`, `Overdue`), and pending/overdue filters (`OD-13`).
  3. **Real-Time & Persistent Notifications (`Notifications` + Socket.IO + `/notifications`):**
     - Configure JWT-authenticated Socket.IO server (`user:${id}` rooms) and `notificationService.js`.
     - Wire all 5 SRS triggers:
       1. High-intent company identified (`intentScore` crosses `>= 70`)
       2. New lead assigned
       3. Follow-up task approaching due date (background sweep)
       4. Lead changes status
       5. Campaign reaches target (`OD-12`)
     - Build header notification bell dropdown + `/notifications` history page with mark-read / mark-all-read actions.
- **Acceptance Criteria:**
  - All 8 dashboard KPIs and 6 charts reflect live MongoDB data and update when records change; role scoping is enforced server-side.
  - Triggering any of the 5 events persists a `Notification` in MongoDB AND delivers a `notification:new` Socket.IO event in real time to the intended user without page refresh.

---

### Phase 7 — Verification, Documentation, Postman Suite & Deployment
- **Maps to:** SRS Milestone 7 & Sections 14–15 (Testing & Final Deliverables)
- **Dependencies:** Phases 1–6 complete.
- **Tasks:**
  1. Write automated backend integration tests (Supertest + Vitest/Jest) covering all 12 SRS Section 14 test scenarios (valid/invalid registration, login, `401` API access, `403` RBAC checks, Company/Contact/Lead CRUD, activity recording, intent calculation & dedup, campaign matching, dashboard analytics, task lifecycle, notification generation).
  2. Write frontend component/flow tests verifying form validation, auth guards, and graceful handling of failed API responses (`4xx`/`5xx`).
  3. Export and verify a complete Postman Collection (`docs/postman/MarketPulse.postman_collection.json`) and API reference documentation (`docs/API.md`).
  4. Finalize `README.md` with installation steps, environment setup, architecture links, and application screenshots.
  5. Deploy backend + MongoDB Atlas + frontend and run end-to-end walkthrough verification (SRS Section 17 workflow 1–9).
- **Acceptance Criteria:**
  - All 12 SRS Section 14 test scenarios pass reproducibly.
  - End-to-end SRS Section 17 workflow (Admin setup -> Sales Rep leads -> Demo visitor activity -> Intent score -> High-intent alert -> Campaign targeting -> Task follow-up -> Dashboard metrics) executes cleanly in the deployed environment.

---

## 3. SRS Traceability Checklist

| SRS Requirement | Module / Section | Planned Phase | Target Artifacts |
| --- | --- | --- | --- |
| MERN stack & `backend/` folder structure | Sec. 4, 9 | Phase 0–1 | `backend/`, `frontend/` |
| 4 User Roles & RBAC enforcement | Sec. 5, Mod. 1 | Phase 2 | `middleware/auth.js`, `middleware/rbac.js` |
| Auth: register, login, logout, profile, password change | Mod. 1 | Phase 2 | `routes/auth.js`, `/login`, `/register`, `/profile` |
| Admin User Management page & API | Sec. 5.1, 7 | Phase 2 | `routes/users.js`, `/users` |
| Companies CRUD, archive, search, filter, sort, pagination | Mod. 2 | Phase 3 | `routes/companies.js`, `/companies`, `/companies/:id` |
| Contacts CRUD & company association | Mod. 3 | Phase 3 | `routes/contacts.js`, `/contacts` |
| Leads CRUD, 7 stages, notes, assignment, follow-ups | Mod. 3 | Phase 3 | `routes/leads.js`, `/leads` |
| Demo ERP Website (6 features/pages) & Activity tracking | Mod. 4 | Phase 4 | `/demo/*`, `routes/activities.js` |
| Backend Intent Scoring Engine, dedup, `0–100`, 3 tiers | Mod. 5 | Phase 4 | `services/intentScoringService.js` |
| Campaigns, audience matching, `CampaignAccounts`, analytics | Mod. 6 | Phase 5 | `routes/campaigns.js`, `/campaigns`, `/campaigns/:id` |
| Dashboard: 8 metrics, 6 charts, MongoDB aggregations | Mod. 7 | Phase 6 | `services/analyticsService.js`, `/dashboard` |
| Tasks: CRUD, 4 statuses, due dates, overdue/pending views | Mod. 8 | Phase 6 | `routes/tasks.js`, `/tasks` |
| Notifications: 5 triggers, MongoDB persistence, Socket.IO | Mod. 8 | Phase 6 | `services/notificationService.js`, `/notifications` |
| Testing (12 scenarios) + Postman + `.env.example` + README | Sec. 14–15 | Phase 0 & 7 | `tests/`, `docs/postman/`, `.env.example`, `README.md` |

---

## 4. Deferred & Optional Scope (Post-Core)

Per SRS Section 12, the following features are **not mandatory** for initial core delivery and are deferred until Phases 0–7 are verified complete:

1. **AI-Powered Account Summary (SRS 12.1):** LLM endpoint summarizing a company's recent `Activities` and `Leads` on `/companies/:id`.
2. **AI Sales Assistant (SRS 12.2):** Conversational Q&A widget helping Sales Reps prioritize daily outreach based on live intent and task queues.
3. **Natural Language Search (SRS 12.3):** Translating queries like *"jewellery companies in Mumbai with high buying intent"* into structured `/api/companies` filter parameters.
4. **Advanced Intent Scoring (SRS 12.4):** Extending the additive point engine with time-decay (recency), frequency multipliers, company size weighting, and historical conversion signals.
5. **AI Campaign Generator (SRS 12.5):** LLM-assisted generation of campaign descriptions and outreach copy inside `/campaigns`.
6. **Multer File Uploads (SRS 4.4 "where applicable"):** Dynamic admin upload of custom ERP brochures or user profile avatars (initial release serves a static brochure PDF).

---

## 5. Immediate Next Step Instructions

To begin execution without rework:
1. **Confirm Open Decisions (`OD-01`–`OD-14`):** Review the defaults in [architecture.md](file:///Users/srisaikiranktambalkar/Desktop/Mine/projects/ai_class/architecture.md#L279-L296) (specifically workspace layout `backend/` + `frontend/`, Vite + Tailwind + Axios + Recharts, ESM, self-registration role restriction, and public activity tracking key/rate-limit).
2. **Verify Local MongoDB / Atlas URI:** Ensure either a local `mongod` service or a MongoDB Atlas connection string is available for Phase 1.
3. **Start Phase 0 (Scaffolding):** Initialize `.gitignore`, root `package.json`, `backend/` and `frontend/` skeletons, `.env.example` files, and `README.md`, then proceed sequentially to Phase 1 (Database Models & Seed Data).
