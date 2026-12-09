# MarketPulse — System Architecture

> **Status:** Greenfield Baseline (Pre-Implementation)  
> **Requirements Source:** [MarketPulse_SRS.pdf](file:///Users/srisaikiranktambalkar/Desktop/Mine/projects/ai_class/MarketPulse_SRS.pdf)  
> **Product & Visual Reference:** [Demandbase](https://www.demandbase.com/) (Account-Based Marketing & Go-to-Market Intelligence)

---

## 1. Repository Audit & SRS Comparison

### 1.1 Current Repository State
Inspection of `/Users/srisaikiranktambalkar/Desktop/Mine/projects/ai_class` confirms this is a greenfield repository with no application code yet:

| Item | Observed State | Notes |
| --- | --- | --- |
| `README.md` | Contains only `# ai_class` (1 line) | No setup, architecture, or project documentation yet |
| `MarketPulse_SRS.pdf` | 27-page SRS document (untracked in git) | Defines all functional, non-functional, DB, API, and milestone requirements |
| `.git/` | Single commit `94fc0cc` (`Initial commit`) on `main` | Clean working tree except untracked `MarketPulse_SRS.pdf` and `.DS_Store` |
| Application Code | None | No `package.json`, `frontend/`, `backend/`, `.env.example`, or tests exist |
| Local Toolchain | `node v26.13.1`, `npm 11.20.0` | MongoDB local daemon/Atlas connectivity has not been provisioned or verified |

### 1.2 Comparison Against SRS Expectations
- **Aligned:** Repository exists on GitHub (`origin/main`) as required by SRS Section 4.4 and Section 15.
- **Missing (Expected for Phase 0):** Database schema & ER design (Milestone 1 / SRS Section 8), frontend app, backend Express server, `.env.example`, Postman collection, and `README.md` setup instructions.
- **Gaps / Ambiguities in the SRS:** The SRS specifies core collections, baseline endpoints, and module objectives, but leaves several schema fields, CRUD endpoints, RBAC boundaries, and tooling choices unspecified. Every unresolved choice below is marked **`OPEN DECISION`** with a recommended default.

---

## 2. System Overview & Product Positioning

### 2.1 Domain & Product Positioning
MarketPulse is an educational B2B Sales and Marketing Intelligence Platform built for a **jewellery ERP software vendor** targeting jewellery manufacturers, wholesalers, and retailers (SRS Section 2).

Drawing positioning and UX inspiration from **Demandbase**, MarketPulse treats the **Account (Company)** as the central organizing unit across sales and marketing rather than isolated leads:
- **Account Intelligence:** Unifies firmographics, buying-group contacts, and first-party website engagement into a single Account 360 profile.
- **Intent-Driven Prioritization:** Translates raw visitor signals from a demonstration ERP website into normalized **Buying Intent Scores (`0–100`)** and tiers (`Low`, `Medium`, `High`).
- **Action-Oriented Workflows:** Bridges insights to execution through assigned leads, follow-up tasks, real-time Socket.IO alerts, and targeted ABM campaigns.
- **Role-Tailored Workspace:** Serves four distinct personas (`Admin`, `Sales Manager`, `Sales Representative`, `Marketing Manager`) with role-scoped dashboards and pipeline metrics.

### 2.2 High-Level Logical Architecture

```text
+-----------------------------------+      +----------------------------------------+
|  MarketPulse Web App (React SPA)  |      |  Demo ERP Business Website (React)     |
|  - Auth, Role Guards, Dashboards  |      |  - Home, Product, Pricing, About,      |
|  - Accounts, Contacts, Leads,     |      |    Contact Enquiry, Brochure Download  |
|    Campaigns, Tasks, Notifications|      |  - Activity Tracker SDK/Client         |
+-----------------+-----------------+      +-------------------+--------------------+
                  | REST (JSON + JWT)                          | POST /api/activities
                  | & Socket.IO (JWT)                          | (Public Track Endpoint)
                  v                                            v
+-----------------------------------------------------------------------------------+
|                        Express.js Backend (Node.js)                               |
|  Routes -> Auth/RBAC & Validation Middleware -> Controllers -> Services Layer     |
|  - Auth & User Service       - Activity Ingestion & Deduplication Service         |
|  - Account / Contact / Lead  - Intent Scoring Engine (0-100, Tier Classification) |
|  - Campaign & Audience Match - Notification Dispatcher (DB + Socket.IO Rooms)     |
|  - Analytics Aggregations    - Task & Overdue Evaluation Service                  |
+-----------------------------------------+-----------------------------------------+
                                          | Mongoose ODM
                                          v
+-----------------------------------------------------------------------------------+
|                               MongoDB Database                                    |
|  Users | Companies | Contacts | Leads | Activities | Campaigns | CampaignAccounts |
|  Tasks | Notifications                                                            |
+-----------------------------------------------------------------------------------+
```

---

## 3. Technology Stack & Component Responsibilities

Because no `package.json` exists yet, the stack is derived from SRS Section 4 (MERN mandate) with unpinned libraries called out as open decisions.

### 3.1 Workspace & Language Choices
- **Runtime:** Node.js (observed `v26.13.1` locally), Express.js, React.js, MongoDB + Mongoose.
- **`OPEN DECISION` — Repository Directory Layout:**
  - *Options:* (A) Two-package split (`backend/` + `frontend/` with optional root `package.json` scripts) vs. (B) npm workspaces monorepo vs. (C) three-package split separating `demo-site/`.
  - *Recommended Default:* **Option A (`backend/` + `frontend/` + root `package.json` convenience scripts)**, with the Demo ERP Website mounted under `/demo/*` routes in `frontend/` using a separate public layout. This directly matches SRS Section 9 (`backend/`) and Section 15 ("Frontend source code", "Backend source code") while avoiding CORS/deployment friction for a third server.
- **`OPEN DECISION` — Module System (`CommonJS` vs. `ESM`) & Language (`JavaScript` vs. `TypeScript`):**
  - *Options:* JavaScript (`ESM` with `"type": "module"` across both packages, or `CommonJS` on backend + `ESM` on frontend) vs. TypeScript.
  - *Recommended Default:* **JavaScript (ES Modules)** on both `frontend/` and `backend/`, matching SRS Section 4.1's explicit `JavaScript` requirement without adding a TypeScript build step.

### 3.2 Frontend Responsibilities (`frontend/`)
- **`OPEN DECISION` — Frontend Build Tooling:**
  - *Options:* Vite (`vite` + `@vitejs/plugin-react`) vs. Create React App (deprecated).
  - *Recommended Default:* **Vite** for fast HMR, proxy support (`/api` -> backend), and modern Node `v26` compatibility.
- **`OPEN DECISION` — Styling System:**
  - *Options:* Tailwind CSS vs. Bootstrap (SRS Section 4.1 allows either).
  - *Recommended Default:* **Tailwind CSS** with a clean enterprise design-token palette (inspired by Demandbase's high-contrast slate/indigo/emerald intelligence UI) for rapid table, badge, drawer, and responsive dashboard composition.
- **`OPEN DECISION` — HTTP Client & Charting Library:**
  - *Options:* `axios` vs. native `fetch`; `recharts` vs. `chart.js` / `react-chartjs-2` (SRS Section 4.1 allows either).
  - *Recommended Default:* **Axios** (centralized instance with JWT interceptor and 401/error normalization) and **Recharts** (declarative React components that compose cleanly with responsive Tailwind cards).
- **Frontend Responsibilities:**
  - Client-side routing (`react-router-dom`) with authentication and role-based route guards.
  - Reusable UI primitives (paginated/sortable data tables, debounced search inputs, status/intent badges, confirmation modals, toast banners, loading skeletons, empty/error states).
  - Real-time Socket.IO client subscription for live notification updates and unread badge counts.
  - Public Demonstration ERP Website (`/demo/*`) emitting visitor activity events to the backend.

### 3.3 Backend Responsibilities (`backend/`)
Follows the folder structure mandated in SRS Section 9:
- `config/` — Environment loader/validation, MongoDB connection, Socket.IO initialization, CORS config.
- `models/` — Mongoose schemas, indexes, schema-level validation, and virtuals/enums.
- `middleware/` — JWT verification (`authenticate`), role enforcement (`authorize(...roles)`), request validation, ObjectId param validation, rate limiting (for public tracking/auth), Multer upload handler (if brochure/avatar uploads are enabled), and centralized error handler.
- `routes/` — Thin Express router definitions mapping HTTP verbs/paths to middleware + controllers.
- `controllers/` — HTTP request parsing, calling services, formatting consistent JSON responses and HTTP status codes.
- `services/` — All core business logic isolated from HTTP transport:
  - Intent Scoring Engine (`+5/+10/+20/+15/+30/+10`, deduplication, `0–100` cap, tier classification).
  - Activity ingestion & visitor-to-company/lead linking.
  - Campaign audience matching & conversion analytics.
  - Dashboard MongoDB aggregation pipelines (role-scoped).
  - Notification persistence + Socket.IO real-time emission.
  - Task due-date/overdue checks.
- `utils/` — Custom `AppError` classes, pagination helpers, JWT token helpers, logger.
- `app.js` — Express app assembly (middleware, routes, error handler) exported separately from `server.js` to enable clean API integration testing without binding a port.
- `server.js` — HTTP server + Socket.IO attachment + DB connection bootstrap.

### 3.4 Database Responsibilities (MongoDB + Mongoose)
- Persistent storage for all 9 SRS collections (`Users`, `Companies`, `Contacts`, `Leads`, `Activities`, `Campaigns`, `CampaignAccounts`, `Tasks`, `Notifications`).
- Schema validation, referential `ObjectId` links, `timestamps: true` (`createdAt`, `updatedAt`), and compound indexes on frequently filtered/sorted fields (`intentScore`, `industry`, `location`, `status`, `assignedTo`, `companyId`, `sessionId`).
- Backend MongoDB aggregation pipelines for all dashboard metrics and charts (SRS Section 6.7 & 18.7).
- **`OPEN DECISION` — MongoDB Hosting & Local Setup:**
  - *Options:* Local MongoDB Community Edition (`mongodb://127.0.0.1:27017/marketpulse`) vs. MongoDB Atlas cloud cluster (`mongodb+srv://...`).
  - *Recommended Default:* Support any standard `MONGODB_URI` via `.env`, defaulting `.env.example` to local MongoDB for offline dev and MongoDB Atlas for cloud deployment.

---

## 4. Page and Route Map

Covers all 13 pages defined in SRS Section 7 plus the Demonstration Website required by SRS Section 6.4.

### 4.1 Core Platform Routes (Authenticated Shell)

| Page (SRS Sec. 7) | Frontend Route | Allowed Roles | Purpose & Key Modules |
| --- | --- | --- | --- |
| **Login** | `/login` | Public (unauthenticated) | Email/password login, validation, error feedback, redirect by role |
| **Register** | `/register` | Public (or restricted — see Sec. 7) | New user registration form (role handling subject to `OPEN DECISION`) |
| **Dashboard** | `/dashboard` (index `/` redirects here when authed) | All authenticated roles (scoped data) | 8 KPI cards + 6+ Recharts visualizations from MongoDB aggregations |
| **Companies** | `/companies` | All authenticated roles (Sales Rep scoped to assigned) | Searchable, filterable, sortable, paginated Account list with Intent Score & Tier |
| **Company Details** | `/companies/:id` | All authenticated roles (Sales Rep scoped to assigned) | Account 360: firmographics, Intent Score breakdown, Activity timeline, Contacts, Leads, Tasks |
| **Contacts** | `/contacts` | All authenticated roles (Sales Rep scoped to assigned companies) | Searchable contact directory, create/edit/delete contacts linked to companies |
| **Leads** | `/leads` | Admin, Sales Manager, Sales Rep (Marketing: read-only `OPEN DECISION`) | Pipeline table/board across 7 stages, notes, follow-up scheduling, assignment |
| **Campaigns** | `/campaigns` | Admin, Marketing Manager (Sales: read-only `OPEN DECISION`) | Campaign CRUD, audience criteria builder, status (`Draft`/`Active`/`Completed`) |
| **Campaign Details** | `/campaigns/:id` | Admin, Marketing Manager (Sales: read-only `OPEN DECISION`) | Targeted companies (`CampaignAccounts`), contact reach, enquiries, conversions |
| **Tasks** | `/tasks` | Admin, Sales Manager, Sales Rep | Follow-up task list, Pending/In Progress/Completed/Overdue filters, quick status updates |
| **Notifications** | `/notifications` | All authenticated roles | Persistent notification history, read/unread toggle, deep links to company/lead/task/campaign |
| **User Management** | `/users` | Admin only | Create/update/deactivate/delete users, assign roles |
| **Profile** | `/profile` | All authenticated roles | View/edit own profile details and change password |

### 4.2 Demonstration ERP Website Routes (SRS Module 4)

| Demo Page | Frontend Route | Access | Tracked Activity Event |
| --- | --- | --- | --- |
| **Demo Home** | `/demo` | Public | `Homepage Visit` (`+5`) |
| **ERP Products** | `/demo/products` | Public | `Product Page Visit` (`+10`) |
| **Pricing** | `/demo/pricing` | Public | `Pricing Page Visit` (`+20`) |
| **About** | `/demo/about` | Public | Generic page view or `Homepage Visit` context (metadata) |
| **Contact / Enquiry** | `/demo/contact` | Public | `Contact Form Submission` (`+30`) + optional auto-Lead/Contact creation |
| **Brochure Download** | Trigger on `/demo/products` or `/demo/pricing` | Public | `Brochure Download` (`+15`) |

> **`OPEN DECISION` — Demo Website Hosting:** Keeping `/demo/*` inside the main React app with a distinct public navbar/theme (and a "Simulate Visitor Identity / Select Company" switcher banner for demo walkthroughs as suggested by SRS Module 4's Implementation Note) vs. deploying a standalone second SPA. **Recommended Default:** `/demo/*` route group inside `frontend/` with a dedicated `DemoLayout` so students can test end-to-end activity-to-intent-to-notification flows seamlessly in one deployment.

---

## 5. Data Entities and Relationships

SRS Section 8 mandates 9 MongoDB collections. Where SRS field tables omit necessary relational or operational attributes, additions are explicitly flagged.

### 5.1 Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ COMPANIES : "assignedTo (owner)"
    USERS ||--o{ LEADS : "assignedTo"
    USERS ||--o{ CAMPAIGNS : "createdBy"
    USERS ||--o{ TASKS : "assignedTo / createdBy"
    USERS ||--o{ NOTIFICATIONS : "recipientId"

    COMPANIES ||--o{ CONTACTS : "companyId"
    COMPANIES ||--o{ LEADS : "companyId"
    COMPANIES ||--o{ ACTIVITIES : "companyId"
    COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : "companyId"
    COMPANIES ||--o{ TASKS : "companyId"

    CONTACTS ||--o{ LEADS : "contactId"
    CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : "campaignId"
    CAMPAIGNS ||--o{ LEADS : "campaignId (optional attribution)"
    LEADS ||--o{ TASKS : "leadId"
```

### 5.2 Collection Specifications

#### 1. `Users`
- **SRS Fields:** Name, Email, Password (hashed), Role (`Admin`, `Sales Manager`, `Sales Representative`, `Marketing Manager`), Created At.
- **Recommended Additions:** `isActive` (`Boolean`, default `true` for soft deactivation), `lastLoginAt` (`Date`), `updatedAt` (`Date`).
- **Indexes:** `{ email: 1 }` (unique), `{ role: 1 }`.

#### 2. `Companies`
- **SRS Fields:**
  - `name` (`String`, required, trimmed)
  - `website` (`String`)
  - `industry` (`String`, required — e.g., Jewellery Manufacturing, Jewellery Retail, Wholesale)
  - `location` (`String`, required)
  - `employeeCount` (`Number`, min 0)
  - `annualRevenue` (`Number`, min 0)
  - `companySize` (`Enum`: `Small`, `Medium`, `Large`)
  - `status` (`Enum`: `Prospect`, `Customer`, `Inactive`, default `Prospect`)
  - `intentScore` (`Number`, `0–100`, default `0`)
  - `createdAt` / `updatedAt` (`timestamps: true`)
- **SRS Gap Additions:**
  - `assignedTo` (`ObjectId -> Users`, optional): **Required** to satisfy SRS Sections 5.2 ("Assign companies and leads to representatives") and 5.3 ("View assigned companies"), which was omitted from the Module 2 field table.
  - `intentLevel` (`Enum`: `Low Intent`, `Medium Intent`, `High Intent`, default `Low Intent`): Derived and persisted alongside `intentScore` for fast filtering.
  - `intentBreakdown` (`Object` / subdocument): Cached per-event-type counts & points (e.g., `homepageVisits`, `productVisits`, `pricingVisits`, `brochureDownloads`, `contactSubmissions`, `repeatedVisits`) to render Company Details breakdown (SRS 6.5.5) without scanning all historical activities on every view.
  - `isArchived` (`Boolean`, default `false`) & `archivedAt` (`Date`): Supports "Delete or archive companies" (SRS 6.2.5) without breaking historical Lead/Activity references.
- **Indexes:** `{ name: "text" }` or `{ name: 1 }`, `{ industry: 1, location: 1, companySize: 1, status: 1 }`, `{ intentScore: -1 }`, `{ annualRevenue: -1 }`, `{ assignedTo: 1 }`.

#### 3. `Contacts`
- **SRS Fields:** `firstName` (`String`, required), `lastName` (`String`, required), `email` (`String`, required), `phone` (`String`), `designation` (`String`), `companyId` (`ObjectId -> Companies`, required), `createdAt` / `updatedAt`.
- **Indexes:** `{ companyId: 1 }`, `{ email: 1, companyId: 1 }` (unique compound or indexed), `{ firstName: 1, lastName: 1 }`.

#### 4. `Leads`
- **SRS Gap Note:** SRS Section 6.3 defines Lead features and 7 stages (`New`, `Contacted`, `Qualified`, `Proposal`, `Negotiation`, `Converted`, `Lost`), but provides **no Lead field table**.
- **Recommended Schema (`OPEN DECISION`):**
  - `title` (`String`, required — e.g., "Jewellery ERP Suite - Enterprise Deal")
  - `companyId` (`ObjectId -> Companies`, required)
  - `contactId` (`ObjectId -> Contacts`, optional)
  - `assignedTo` (`ObjectId -> Users`, optional — Sales Rep)
  - `status` (`Enum`: `New`, `Contacted`, `Qualified`, `Proposal`, `Negotiation`, `Converted`, `Lost`, default `New`)
  - `estimatedValue` (`Number`, min 0, default `0` — **required** for SRS Module 7 "Revenue Pipeline: Estimated value of open opportunities")
  - `source` (`Enum`: `Website Enquiry`, `Campaign`, `Outbound`, `Referral`, `Manual`, default `Manual`)
  - `campaignId` (`ObjectId -> Campaigns`, optional — supports Module 6 campaign conversion analytics)
  - `notes` (`Array` of `{ body: String, authorId: ObjectId -> Users, createdAt: Date }`)
  - `nextFollowUpDate` (`Date`, optional)
  - `convertedAt` (`Date`, optional), `lostReason` (`String`, optional)
  - `createdAt` / `updatedAt` (`timestamps: true`)
- **Indexes:** `{ status: 1 }`, `{ assignedTo: 1, status: 1 }`, `{ companyId: 1 }`, `{ createdAt: -1 }`.

#### 5. `Activities`
- **SRS Fields:**
  - `companyId` (`ObjectId -> Companies`, optional if initially anonymous, linked via demo selector or form submission)
  - `visitorId` (`String`, required — browser-generated UUID persisted in demo site storage)
  - `eventType` (`Enum`: `Homepage Visit`, `Product Page Visit`, `Pricing Page Visit`, `Brochure Download`, `Contact Form Submission`, `Repeated Visit`)
  - `visitedPage` (`String`, required)
  - `timestamp` (`Date`, default `Date.now`)
  - `sessionId` (`String`, required)
  - `metadata` (`Mixed` / `Object` — e.g., brochure name, form email/name/message, referrer, userAgent)
- **Additional Scoring/Audit Fields:**
  - `pointsAwarded` (`Number`, default `0`) — records exact score applied at ingestion time.
  - `dedupKey` (`String`, indexed) — prevents accidental duplicate scoring within the deduplication window.
- **Indexes:** `{ companyId: 1, timestamp: -1 }`, `{ visitorId: 1, timestamp: -1 }`, `{ sessionId: 1, eventType: 1, visitedPage: 1 }`, `{ dedupKey: 1 }`.

#### 6. `Campaigns`
- **SRS Fields:**
  - `name` (`String`, required)
  - `description` (`String`)
  - `targetIndustry` (`String` or `[String]`)
  - `targetLocation` (`String` or `[String]`)
  - `minIntentScore` (`Number`, `0–100`, default `0`)
  - `startDate` (`Date`, required)
  - `endDate` (`Date`, required)
  - `status` (`Enum`: `Draft`, `Active`, `Completed`, default `Draft`)
  - `createdBy` (`ObjectId -> Users`, required)
  - `createdAt` / `updatedAt`
- **SRS Gap Additions (`OPEN DECISION`):**
  - `targetCompanySizes` (`[Enum: Small, Medium, Large]`): Present in SRS Section 6.6's Example Scenario (`Company Size: Medium or Large`) even though omitted from the Campaign Information table on page 13.
  - `targetLeadGoal` (`Number`, optional): Needed to evaluate Notification Trigger #5 ("A campaign reaches its target", SRS page 16).
- **Indexes:** `{ status: 1 }`, `{ createdBy: 1 }`, `{ startDate: 1, endDate: 1 }`.

#### 7. `CampaignAccounts` (Junction Collection)
- **SRS Responsibility:** "Companies associated with campaigns" (SRS Section 8).
- **Recommended Fields:**
  - `campaignId` (`ObjectId -> Campaigns`, required)
  - `companyId` (`ObjectId -> Companies`, required)
  - `selectionMode` (`Enum`: `AutoMatched`, `Manual`, default `AutoMatched`)
  - `engagementStatus` (`Enum`: `Targeted`, `Engaged`, `Enquired`, `Converted`, default `Targeted`)
  - `addedAt` (`Date`, default `Date.now`)
- **Indexes:** `{ campaignId: 1, companyId: 1 }` (unique compound), `{ companyId: 1 }`.

#### 8. `Tasks`
- **SRS Fields/Requirements:**
  - `title` (`String`, required)
  - `description` (`String`)
  - `assignedTo` (`ObjectId -> Users`, required)
  - `createdBy` (`ObjectId -> Users`, required)
  - `companyId` (`ObjectId -> Companies`, optional)
  - `leadId` (`ObjectId -> Leads`, optional)
  - `dueDate` (`Date`, required)
  - `status` (`Enum`: `Pending`, `In Progress`, `Completed`, `Overdue`, default `Pending`)
  - `completedAt` (`Date`, optional)
  - `dueSoonNotified` (`Boolean`, default `false` — prevents repeated approaching-due notifications)
  - `createdAt` / `updatedAt`
- **Validation Rule:** At least one of `companyId` or `leadId` should normally be linked (or optional general follow-up; `OPEN DECISION`).
- **Indexes:** `{ assignedTo: 1, status: 1, dueDate: 1 }`, `{ companyId: 1 }`, `{ leadId: 1 }`.

#### 9. `Notifications`
- **SRS Requirements:** Persistent notification records in MongoDB + real-time delivery via Socket.IO for 5 trigger types.
- **Recommended Fields:**
  - `recipientId` (`ObjectId -> Users`, required)
  - `type` (`Enum`: `HIGH_INTENT_COMPANY`, `LEAD_ASSIGNED`, `TASK_DUE_SOON`, `LEAD_STATUS_CHANGED`, `CAMPAIGN_TARGET_REACHED`)
  - `title` (`String`, required)
  - `message` (`String`, required)
  - `entityType` (`Enum`: `Company`, `Lead`, `Task`, `Campaign`)
  - `entityId` (`ObjectId`, required)
  - `isRead` (`Boolean`, default `false`)
  - `readAt` (`Date`, optional)
  - `createdAt` (`Date`, default `Date.now`)
- **Indexes:** `{ recipientId: 1, isRead: 1, createdAt: -1 }`.

---

## 6. Business Logic & Engine Design

### 6.1 Buying Intent Scoring Engine (SRS Module 5)
Must execute exclusively on the backend inside an activity-ingestion service:
1. **Point Table:**
   - `Homepage Visit`: `+5`
   - `Product Page Visit`: `+10`
   - `Pricing Page Visit`: `+20`
   - `Brochure Download`: `+15`
   - `Contact Form Submission`: `+30`
   - `Repeated Website Visits`: `+10`
2. **Normalization & Classification:**
   - `intentScore = Math.min(100, rawPointsSum)`
   - `0–39` -> `Low Intent`
   - `40–69` -> `Medium Intent`
   - `70–100` -> `High Intent`
   - When a company's classification crosses into `High Intent` (previously `< 70`, now `>= 70`), emit a `HIGH_INTENT_COMPANY` notification to the assigned Sales Rep (or Sales Managers if unassigned).
3. **Deduplication (`OPEN DECISION` — Exact Window):**
   - SRS requires preventing "accidental duplicate event processing" while allowing legitimate repeat visits across sessions.
   - *Recommended Default:* Accept an optional client `idempotencyKey` (unique per user action) AND enforce a server-side cooldown window (e.g., **5 minutes** for identical `(companyId || visitorId, sessionId, eventType, visitedPage)`). Page views within the cooldown are either ignored or logged with `pointsAwarded: 0`, preventing double-refresh inflation while still counting distinct sessions or multi-page journeys.
4. **Repeated Visit Detection (`OPEN DECISION`):**
   - *Recommended Default:* When an incoming `sessionId` has not been seen before for a known `companyId` or `visitorId` that already has prior activities, automatically record (or award) the `Repeated Visit` (`+10`) signal once per new session.

### 6.2 Task Overdue & Due-Soon Evaluation (`OPEN DECISION`)
- SRS defines `Overdue` as a task status and requires notifications when a task is approaching its due date.
- *Recommended Default:* Evaluate `Overdue` transitions (`dueDate < now && status in ['Pending', 'In Progress']`) lazily on `GET /api/tasks` + via a lightweight periodic Node interval (e.g., every 15 minutes) that also checks for tasks due within the next 24 hours where `dueSoonNotified === false` and dispatches `TASK_DUE_SOON` notifications.

---

## 7. API Boundaries, Conventions & Real-Time Architecture

### 7.1 REST API Conventions
- **Base Prefix:** `/api`
- **Content Type:** `application/json` (except optional `multipart/form-data` if Multer is used for brochure/file uploads).
- **Standard Response Envelopes (`OPEN DECISION`):**
  - Success (single/mutation): `{ success: true, data: { ... }, message?: string }`
  - Success (paginated list): `{ success: true, data: [...], pagination: { page, limit, total, totalPages } }`
  - Error: `{ success: false, error: { code: string, message: string, details?: [...] } }`
- **HTTP Status Codes:** `200`, `201`, `400` (validation/invalid ObjectId), `401` (unauthenticated), `403` (forbidden role/ownership), `404` (not found), `409` (conflict/duplicate email), `429` (rate limit), `500` (unhandled server error).
- **Query Conventions (SRS Modules 2 & 10):**
  - Pagination: `?page=1&limit=10` (clamped max e.g. `100`)
  - Search: `?search=...` (debounced 300ms on frontend)
  - Filters: `?industry=...&location=...&companySize=...&status=...`
  - Sort: `?sortBy=intentScore&sortOrder=desc`

### 7.2 Endpoint Inventory (SRS Section 9 + Required Additions)

**SRS-Listed Baseline Endpoints (19):**
- `POST /api/auth/register` — Register user
- `POST /api/auth/login` — Login user
- `GET /api/users` — Get users
- `GET /api/companies` — List companies (search, filter, sort, paginate)
- `POST /api/companies` — Create company
- `GET /api/companies/:id` — Get company details (+ intent breakdown & timeline)
- `PUT /api/companies/:id` — Update company
- `DELETE /api/companies/:id` — Delete or archive company
- `GET /api/contacts` — List contacts (filter by `companyId`, search)
- `POST /api/contacts` — Create contact
- `GET /api/leads` — List leads (filter by `status`, `assignedTo`, `companyId`)
- `POST /api/leads` — Create lead
- `PUT /api/leads/:id` — Update lead (status, assignment, details)
- `GET /api/activities` — List activities (filter by `companyId`, `eventType`)
- `POST /api/activities` — Record visitor activity & trigger Intent Scoring Engine
- `GET /api/campaigns` — List campaigns
- `POST /api/campaigns` — Create campaign
- `GET /api/tasks` — List tasks (filter by `status`, `assignedTo`, overdue/pending)
- `POST /api/tasks` — Create task
- `GET /api/notifications` — Get notifications for authenticated user
- `GET /api/analytics/dashboard` — Get role-scoped KPIs & aggregation chart datasets

**Necessary Additional Endpoints (`OPEN DECISION` — Required to fulfill SRS Modules 1–8):**
- **Auth & Profile (Module 1):** `POST /api/auth/logout`, `GET /api/auth/me`, `PUT /api/auth/profile`, `PUT /api/auth/change-password`
- **User Management (Section 5.1 & 7):** `POST /api/users`, `PUT /api/users/:id`, `DELETE /api/users/:id`
- **Companies (Module 2):** `PATCH /api/companies/:id/archive`, `PATCH /api/companies/:id/assign`
- **Contacts (Module 3):** `PUT /api/contacts/:id`, `DELETE /api/contacts/:id`
- **Leads (Module 3):** `GET /api/leads/:id`, `DELETE /api/leads/:id`, `POST /api/leads/:id/notes`
- **Campaigns (Module 6):** `GET /api/campaigns/:id` (with `CampaignAccounts` & campaign analytics), `PUT /api/campaigns/:id`, `DELETE /api/campaigns/:id`, `POST /api/campaigns/:id/accounts/match`, `POST /api/campaigns/:id/accounts`
- **Tasks (Module 8):** `PUT /api/tasks/:id`, `PATCH /api/tasks/:id/status`, `DELETE /api/tasks/:id`
- **Notifications (Module 8):** `PATCH /api/notifications/:id/read`, `PATCH /api/notifications/read-all`
- **Demo Tracking Security (`OPEN DECISION`):** Public `POST /api/activities` requires a separate route boundary (rate-limited + optional demo site key `x-demo-key` + strict Joi/Zod validation), while `GET /api/activities` requires a valid JWT. Also `POST /api/activities/identify` (or automatic retro-linking when a `visitorId` submits the demo contact form or selects a demo company).

### 7.3 Socket.IO Real-Time Contract
- **Authentication:** Socket handshake verifies the user's JWT (`socket.handshake.auth.token`), attaches `socket.user`, and joins room `user:${userId}` (plus `role:${role}`).
- **Server-to-Client Events:**
  - `notification:new` — Emitted immediately after persisting a `Notification` document in MongoDB.
  - `intent:updated` — Optional broadcast to authorized watchers when a company's `intentScore` changes so open dashboards/account views stay fresh.

---

## 8. Authentication & Role-Based Access Control (RBAC)

### 8.1 Authentication Design
- Passwords hashed with `bcrypt` (cost factor `10–12`; never returned in any API response via Mongoose `select: false` / response DTOs).
- JWT issued on login (`{ sub: userId, role }`).
- Backend middleware verifies JWT on every protected API route; frontend `ProtectedRoute` + `RoleRoute` guard UI navigation (defense-in-depth, never frontend-only).
- **`OPEN DECISION` — Token Storage & Logout Mechanism:**
  - *Options:* (A) `Authorization: Bearer <token>` stored in browser memory/`localStorage` with client-side logout vs. (B) `httpOnly; SameSite=Lax` cookie + CSRF protection / token blocklist.
  - *Recommended Default:* **`Authorization: Bearer` header (short-lived JWT, e.g. 24h) + explicit `POST /api/auth/logout` endpoint** (optional in-memory/DB `tokenVersion` on `User` to support server-side invalidation on logout and password change).
- **`OPEN DECISION` — Public Self-Registration vs. Admin Provisioning:**
  - *Conflict in SRS:* Module 1 includes a public `/register` page and `POST /api/auth/register`, whereas Section 17 states "An administrator creates user accounts" and Section 5.1 assigns user creation/role assignment to `Admin`. Allowing unauthenticated users to pass `role: "Admin"` on `/api/auth/register` is a privilege-escalation vulnerability.
  - *Recommended Default:* Keep `/register` and `POST /api/auth/register` functional for SRS compliance, **ignore/reject any client-supplied `Admin` role** (defaulting public registrations to `Sales Representative` unless it is the very first bootstrap user or invoked by an authenticated `Admin` via `POST /api/users`).

### 8.2 Role Permission Matrix

> **Note:** SRS Section 5 defines high-level responsibilities per role, leaving several CRUD boundaries ambiguous. Cells marked `(OPEN)` represent recommended defaults pending stakeholder confirmation.

| Resource / Action | Admin | Sales Manager | Sales Representative | Marketing Manager |
| --- | --- | --- | --- | --- |
| **Users & Roles** (`GET/POST/PUT/DELETE /api/users`) | Full CRUD | Read sales reps (`OPEN`) | None | None |
| **System Settings** | Full (`OPEN`: scope TBD) | None | None | None |
| **Companies** (View) | All | All | Assigned only (`OPEN`: or all read, edit assigned) | All |
| **Companies** (Create/Edit/Archive/Delete) | Full CRUD | Create/Edit/Assign (`OPEN`) | Edit assigned (`OPEN`) | None (`OPEN`) |
| **Contacts** (CRUD) | Full CRUD | Full CRUD | CRUD on assigned companies | Read (`OPEN`) |
| **Leads** (View) | All | Team / All | Assigned only | Read-only aggregate (`OPEN`) |
| **Leads** (Create / Edit / Status / Notes) | Full CRUD | Full CRUD + Assign | Create + Update assigned | None (`OPEN`) |
| **Activities** (View `GET /api/activities`) | All | All | Assigned companies | All |
| **Campaigns & CampaignAccounts** | Full CRUD | Read (`OPEN`) | Read (`OPEN`) | Full CRUD |
| **Tasks** | All | Team / All + Assign | Own / Assigned CRUD | None (`OPEN`) |
| **Notifications** | Own | Own | Own | Own |
| **Analytics Dashboard** | Global | Sales & Team scoped | Personal/Assigned scoped | Marketing & Intent scoped |

---

## 9. Environment & Configuration Assumptions

Per SRS Sections 11 & 15, secrets must reside in environment variables and a `.env.example` must be committed without real credentials.

### 9.1 Proposed Backend Environment Variables (`backend/.env.example`)
- `NODE_ENV=development`
- `PORT=5000`
- `MONGODB_URI=mongodb://127.0.0.1:27017/marketpulse`
- `JWT_SECRET=replace-with-strong-random-secret`
- `JWT_EXPIRES_IN=24h`
- `CLIENT_ORIGIN=http://localhost:5173`
- `DEMO_TRACKING_KEY=optional-demo-site-key`
- `INTENT_DEDUP_WINDOW_SECONDS=300`
- `TASK_DUE_SOON_HOURS=24`

### 9.2 Proposed Frontend Environment Variables (`frontend/.env.example`)
- `VITE_API_BASE_URL=http://localhost:5000/api`
- `VITE_SOCKET_URL=http://localhost:5000`
- `VITE_DEMO_TRACKING_KEY=optional-demo-site-key`

### 9.3 Assumptions & Constraints
- Local Node (`v26.13.1`) and npm (`11.20.0`) are already available; MongoDB (`mongod` or Atlas URI) must be configured before backend integration begins.
- Email delivery and paid ad-platform integrations are explicitly **out of scope** (SRS Section 6.6, page 14).
- IP-based reverse-DNS / commercial visitor deanonymization is explicitly **out of scope** (SRS Section 6.4, page 11).

---

## 10. Open Decisions Register

| ID | Topic | Options | Recommended Default | Impact |
| --- | --- | --- | --- | --- |
| **OD-01** | Workspace folder layout | `backend/` + `frontend/` vs. npm workspaces vs. 3rd `demo-site/` app | `backend/` + `frontend/` (with `/demo/*` inside `frontend/`) | Repo setup, CORS, deployment |
| **OD-02** | Frontend build tool & styling | Vite vs. CRA; Tailwind CSS vs. Bootstrap | **Vite + Tailwind CSS** | All UI components & build scripts |
| **OD-03** | HTTP client & charting library | Axios vs. Fetch; Recharts vs. Chart.js | **Axios + Recharts** | API layer & Dashboard charts |
| **OD-04** | Backend JS module format | ESM (`import/export`) vs. CommonJS (`require`) | **ESM** (consistent with modern React/Vite & Node 26) | Boilerplate, Jest/Vitest config |
| **OD-05** | Validation & test frameworks | Zod/Joi/express-validator; Vitest/Jest/Supertest | **Zod** (validation) + **Vitest & Supertest** (tests) | Middleware & CI verification |
| **OD-06** | Self-registration vs. Admin user creation | Open registration with role select vs. fixed default role vs. Admin-only | Public `/register` defaults to `Sales Representative` (blocks `Admin` self-assign); Admin manages all roles via `/users` | Security & Module 1 compliance |
| **OD-07** | Token transport & logout invalidation | `Bearer` header + `tokenVersion` vs. `httpOnly` cookies | `Bearer` header + `tokenVersion` check on `User` | Auth middleware & Socket.IO auth |
| **OD-08** | Missing RBAC CRUD edges | Strict isolation vs. cross-team read visibility | Sales Reps scoped to `assignedTo` companies/leads/tasks; Marketing read-only on companies/leads | All controller query scopes |
| **OD-09** | `Company.assignedTo` & `Lead` schema fields | Minimal SRS table vs. added operational fields | Add `assignedTo`, `intentLevel`, `intentBreakdown`, `isArchived` on `Company`; add `estimatedValue`, `notes[]`, `source`, `campaignId` on `Lead` | Modules 2, 3, 6, 7 |
| **OD-10** | Intent deduplication & `Repeated Visit` rule | Client-only vs. `(actor, sessionId, eventType, page)` cooldown | **5-minute server-side dedup cooldown** + auto `Repeated Visit (+10)` once per new session for known actor | Module 5 accuracy |
| **OD-11** | Public `POST /api/activities` abuse prevention | Open unauthenticated endpoint vs. site key + rate limit | Rate-limited + schema-validated public route with optional `x-demo-key` | Security & Demo site integration |
| **OD-12** | Campaign target & attribution model | Date-window inference vs. `CampaignAccounts` + `campaignId` + `targetLeadGoal` | Explicit `CampaignAccounts` enrollment + optional `Lead.campaignId` + `Campaign.targetLeadGoal` | Module 6 analytics & Notification #5 |
| **OD-13** | Task `Overdue` & approaching-due scheduler | Lazy query-time check vs. background `setInterval`/cron | Hybrid: query-time filter + 15-min backend sweep for status update & `TASK_DUE_SOON` notification | Module 8 reliability |
| **OD-14** | Multer file uploads scope (SRS 4.4) | Omit vs. brochure PDF upload / user avatar | Defer to Phase 6/optional unless Admin brochure upload is desired; serve static brochure PDF initially | Scope control |
