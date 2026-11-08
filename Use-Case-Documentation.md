# Use Case Documentation

## Use Case Index

- **UC-01**: Ingest Multi-Source Procurement Data
- **UC-02**: Classify Software Opportunities with AI
- **UC-03**: Extract Structured TOR Requirements
- **UC-04**: Search & Filter Procurement Opportunities
- **UC-05**: Evaluate Go/No-Go Bidder Eligibility
- **UC-06**: Bookmark & Save Opportunities
- **UC-07**: Analyze Historical Price Benchmarks
- **UC-08**: Manage Notification Preferences & Receive Alerts
- **UC-09**: Admin Review & Manual Classification Override

---

### UC-01: Ingest Multi-Source Procurement Data
- **Primary Actor**: Automated Crawler / System Scheduler
- **Preconditions**: Target portals (BMA, e-GP, Data.go.th) are reachable.
- **Main Flow**:
  1. Scheduler triggers ingestion pipeline for active sources.
  2. Crawler retrieves recent procurement notices and downloads attached TOR documents.
  3. Transformation adapter normalizes non-standard Thai Buddhist Era dates and currencies.
  4. System computes content hash to deduplicate against existing database records.
  5. New or modified records are saved to `ProcurementProject` with status `PENDING`.
- **Alternative Flow (A1 - Source Unavailable)**:
  - If a source fails, retry up to 3 times with exponential backoff.
  - If retries fail, log the incident into `SyncError` (DLQ) and continue processing remaining sources.

---

### UC-02: Classify Software Opportunities with AI
- **Primary Actor**: System / Vertex AI Service
- **Preconditions**: Notice ingested with title and description.
- **Main Flow**:
  1. System passes project title and description to `services/ai/classifier.ts`.
  2. Gemini 1.5 Flash classifies project into: `Website`, `Mobile App`, `AI`, `Database`, `Infrastructure`, or `Non-Software`.
  3. Output includes confidence score (`High`, `Medium`, `Low`) and justification.
  4. Non-software items are flagged with `is_software: false`.
  5. Low confidence items are routed to the Admin Review queue.

---

### UC-03: Extract Structured TOR Requirements
- **Primary Actor**: System / Technology Vendor
- **Preconditions**: Procurement has an accessible PDF Terms of Reference.
- **Main Flow**:
  1. Extractor downloads and parses the TOR PDF document.
  2. Gemini 1.5 Pro performs multimodal document analysis.
  3. AI extracts mandatory clauses: registered capital minimums, past government performance records, required tech certifications, and ISO requirements.
  4. Structured clauses are saved to `extractedQualifications` on the project.

---

### UC-04: Search & Filter Opportunities
- **Primary Actor**: Technology Vendor / User
- **Main Flow**:
  1. User navigates to `/opportunities`.
  2. User enters search keywords or toggles filters (e.g. Agency, Category, Budget Range, Deadline).
  3. Client debounces search inputs and issues `GET /api/projects` query.
  4. Server constructs MongoDB query with indexed filters and returns matching records.
  5. UI renders project cards with deadline badges and budget information.

---

### UC-05: Evaluate Go/No-Go Bidder Eligibility
- **Primary Actor**: Bidding Manager / Vendor
- **Preconditions**: User is on Project Detail page `/opportunities/[id]`.
- **Main Flow**:
  1. User views the "Go/No-Go Bidder Qualification Checklist".
  2. User toggles checkboxes for each requirement (e.g., "Registered capital $\ge$ 5M THB", "ISO 29110 / CMMI Level 3").
  3. System dynamically calculates an Eligibility Score (% compliant).
  4. System provides a clear recommendation: **GO**, **CAUTION**, or **NO-GO**.

---

### UC-06: Bookmark & Save Opportunities
- **Primary Actor**: Authenticated / Session User
- **Main Flow**:
  1. User clicks the bookmark icon on any project card or detail page.
  2. Client issues `POST /api/bookmarks` with `projectId`.
  3. Server creates record in `Bookmark` collection and updates session state.
  4. Saved counter in Sidebar updates in real-time.
  5. Project is now tracked by the Deadline Monitoring scanner for approaching deadlines.

---

### UC-07: Analyze Historical Price Benchmarks
- **Primary Actor**: Procurement Analyst / Bidder
- **Main Flow**:
  1. User visits `/historical`.
  2. User selects category (e.g. "Mobile App") or agency (e.g. "สำนักการจราจรและขนส่ง").
  3. Server calculates 5-number summary: Min, Q1, Median, Q3, Max, and Standard Deviation.
  4. UI renders Chart.js visualizers comparing historical awarded amounts.
  5. User inputs proposed project scope into the Estimator to receive a recommended price range.

---

### UC-08: Manage Notification Preferences & Receive Alerts
- **Primary Actor**: Registered User
- **Main Flow**:
  1. User configures tags, budget bounds, and toggles in `/settings`.
  2. When a new tender matches the criteria, `PROCUREMENT_MATCHED` alert is generated.
  3. When a bookmarked tender's deadline is within 72 hours, `DEADLINE_APPROACHING` alert is created.
  4. User views alerts in the Notification Center and clicks an alert to navigate directly to the project.

---

### UC-09: Admin Review & Manual Classification Override
- **Primary Actor**: System Administrator
- **Preconditions**: Logged in with admin privileges at `/admin`.
- **Main Flow**:
  1. Admin opens the Classification Review Panel.
  2. System lists projects flagged with `Low` confidence or disputed `is_software` status.
  3. Admin inspects source document and selects correct category or approves software flag.
  4. System updates project with `classified_by: 'admin'` and `admin_reviewed: true`.