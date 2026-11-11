# 🧩 Feature Details & Specifications

[← Back to Wiki Home](Home) · [Use Case Documentation](Use-Case-Documentation) · [Requirement Traceability](Requirement-Traceability) · [API Documentation](API-Documentation)

This document provides in-depth technical and functional specifications for the core features powering the **TORBIDD** platform. Each feature breakdown covers its architecture, Mongoose schemas, API route contracts, business rules, and error-handling strategies.

---

## 📑 Feature Master Matrix

| Feature ID | Feature Name | Primary Module / Service | SRS Mapping | Related Use Case | Priority | Status |
|---|---|---|---|---|---|---|
| [FEAT-01](#feat-01-real-time-procurement-discovery--search-feed) | Real-Time Procurement Discovery & Search Feed | `procurement-search.ts`, `procurement-filter.ts` | 3.3, 3.4 | UC-2, UC-3 | `High` | `🟢 Stable` |
| [FEAT-02](#feat-02-ai-tor-document-extraction--classification) | AI TOR Document Extraction & Classification | `services/ai/`, `services/ingestion/` | 3.5, 3.6 | UC-4 | `High` | `🟢 Stable` |
| [FEAT-03](#feat-03-procurement-detail-viewer--bidno-bid-decision-sheet) | Detail Viewer & Bid/No-Bid Decision Sheet | `ProcurementProject.ts`, `/projects/[id]` | 3.7 | UC-5 | `High` | `🟢 Stable` |
| [FEAT-04](#feat-04-historical-price-benchmarking--outlier-engine) | Historical Price Benchmarking & Outlier Engine | `HistoricalProject.ts`, `/api/historical` | 3.9, 3.10 | UC-7 | `High` | `🟢 Stable` |
| [FEAT-05](#feat-05-proactive-notification--bookmark-engine) | Proactive Notification & Bookmark Engine | `services/notifications/`, `Bookmark.ts` | 3.8, 3.11, 3.12 | UC-6, UC-8 | `Medium` | `🟢 Stable` |
| [FEAT-06](#feat-06-administration-panel--ingestion-audit-monitoring) | Administration Panel & Ingestion Audit | `SyncLog.ts`, `SyncError.ts`, `/admin` | 3.13 | UC-9 | `Medium` | `🟢 Stable` |

---

## FEAT-01: Real-Time Procurement Discovery & Search Feed

### 1. Overview & Purpose
Serves as the platform's primary discovery feed. It provides technology vendors with a responsive, multifaceted search engine to discover active Thai public and municipal software tenders.

### 2. Architecture & Components
- **UI Component**: `src/components/projects/ProjectFeed.tsx`, `FilterSidebar.tsx`
- **Route Handler**: `GET /api/projects`
- **Backend Services**: `src/services/procurement-search.ts`, `src/services/procurement-filter.ts`
- **Primary Model**: `src/models/ProcurementProject.ts`

### 3. Business Rules & Logic
- **Bilingual Full-Text Search**: Matches search keywords across both Thai (`title.th`, `description.th`) and English (`title.en`, `description.en`) text indices.
- **Dynamic Multi-Faceted Filtering**:
  - `category`: `Website` | `Mobile App` | `AI` | `Database` | `Information Systems` | `Software Maintenance`.
  - `department`: Filter by specific BMA department or central ministry agency.
  - `budget`: Bracketed filtering (`under5m`, `5to10`, `10to20`, `above20m`).
  - `deadline`: Urgency brackets (`within7`, `within30`, `moreThan30`).
- **Urgency Highlighting**: Tenders with closing deadlines $\le 7$ days are visually badged as *Closing Soon* with distinct highlight styling.

### 4. API Contract & Parameters
```http
GET /api/projects?search=AI&category=AI&budget=5to10&deadline=within7&page=1&limit=10
```
```json
{
  "data": [
    {
      "_id": "6724a8f9...",
      "externalId": "100234",
      "title": { "th": "โครงการพัฒนาระบบ AI...", "en": "AI-Powered Citizen Portal..." },
      "department": { "th": "สำนักการจราจรและขนส่ง", "en": "Traffic and Transportation Department" },
      "category": "AI",
      "budget": 8500000,
      "submissionDeadline": "2026-11-20T17:00:00.000Z",
      "status": "active"
    }
  ],
  "total": 42,
  "page": 1,
  "totalPages": 5
}
```

---

## FEAT-02: AI TOR Document Extraction & Classification

### 1. Overview & Purpose
Ingests dense government Terms of Reference (TOR) PDF documents (~50 pages), extracts critical contractual clauses, determines whether the project is software-related, and populates the **Five Core Business Pillars**.

### 2. Architecture & Components
- **Orchestration**: `src/services/ai/ai-orchestration.ts`
- **AI Providers**:
  - `GoogleCloudVertexAIService` (Gemini 1.5 Pro for multimodal extraction, Gemini 1.5 Flash for classification)
  - `GoogleAIStudioService` (Gemini 2.5 Flash for rapid API key rotation)
  - `FallbackKeywordClassifier` (Deterministic offline rule engine)
- **Primary Models**: `ProcurementDocument.ts`, `SystemMetadata.ts`

```mermaid
flowchart LR
    PDF[TOR PDF Document] --> Ingest[Ingestion Poller]
    Ingest --> TextExtract[Multimodal Buffer Extraction]
    TextExtract --> GeminiPro[Gemini 1.5 Pro / Flash]
    GeminiPro --> SchemaValidation[Zod Schema Validator]
    SchemaValidation --> 5Pillars[(Five Business Pillars Saved to MongoDB)]
    SchemaValidation -.->|Parse Failure| AdminQueue[(SyncError Audit Queue)]
```

### 3. Extraction Capabilities (The Five Pillars)
1. **Commercial & Financial Profile**: Budget, Reference Price (*ราคากลาง*), Procuring Agency, Thai Fiscal Year (*ปีงบประมาณ*), Procurement Method (*e-Bidding*).
2. **Executive Scope & Objectives**: Executive briefing, Work Scope (*ขอบเขตงาน*), Contract Period, Maintenance Terms.
3. **Technical Fit & Delivery Feasibility**: Core Tech Stack (e.g., Oracle, Kubernetes, DICOM 3.0), Technical Compliance Checklist, SLA, Support Hours, PDPA/ISO compliance.
4. **Bidder Qualification & Compliance Gates**:
   - **Legal Gate**: Thai registration, no government blacklist.
   - **Experience Gate**: Qualifying past government/enterprise contracts within domain and period.
   - **Financial Gate**: Minimum paid-up capital, audited financial statements.
   - **Technical Gate**: Required certifications (ISO/IEC 29110, CMMI Level 3+).
5. **Bid Submission Roadmap**: Exact closing date and time, document purchase window, award and delivery milestones.

---

## FEAT-03: Procurement Detail Viewer & Bid/No-Bid Decision Sheet

### 1. Overview & Purpose
Presents the full intelligence dossier for a selected procurement opportunity. Rather than skimming 50-page legal documents, users review an executive **Bid / No-Bid Decision Sheet** summarizing financial attractiveness, technical feasibility, and mandatory qualification gates.

### 2. Architecture & Components
- **UI View**: `src/app/projects/[id]/page.tsx`
- **Sub-Components**:
  - `CommercialProfileCard.tsx`
  - `TechnicalFitTable.tsx`
  - `ComplianceGatesChecklist.tsx`
  - `SubmissionRoadmapTimeline.tsx`
  - `TorDocumentViewer.tsx`
- **Route Handler**: `GET /api/projects/[id]`

### 3. Key Capabilities
- **Gate Evaluation Indicators**: Clear pass/fail/warning indicators against mandatory criteria (e.g., *"Requires CMMI Level 3 certification"*).
- **Direct Source Verification**: Embedded viewer and direct download link to the original government TOR PDF, allowing teams to audit extracted text against the original document.
- **Bilingual Localization**: Instant switching between Thai and English while maintaining Buddhist Era (B.E.) date context.

---

## FEAT-04: Historical Price Benchmarking & Outlier Engine

### 1. Overview & Purpose
Empowers technology bidders to formulate competitive pricing strategies by comparing current procurement budgets against historical awarded contracts across BMA and central government agencies.

### 2. Architecture & Components
- **UI Component**: `src/components/analytics/HistoricalAnalyticsView.tsx`, `BoxPlotChart.tsx`
- **Route Handler**: `GET /api/historical`
- **Primary Model**: `src/models/HistoricalProject.ts`
- **Visualization**: `Chart.js` + `react-chartjs-2`

```mermaid
flowchart TD
    CurrentProj[Selected Project Budget] --> QueryHist[Query Historical Projects by Category]
    QueryHist --> CalcStats[Calculate Quartiles:\nQ1, Median, Q3, IQR]
    CalcStats --> OutlierCheck{Budget > Q3 + 1.5*IQR\nOR\nBudget < Q1 - 1.5*IQR?}
    OutlierCheck -->|Yes| Warning[Display Outlier Warning Banner:\n'Budget is statistically unusually High/Low']
    OutlierCheck -->|No| Normal[Display 'Within Expected Historical Range' Indicator]
    CalcStats --> RenderCharts[Plot Historical Percentiles & Agency Spend Distribution]
```

### 3. Statistical Algorithms
- **Five-Number Summary**: Minimum, First Quartile ($Q_1$), Median, Third Quartile ($Q_3$), Maximum.
- **Interquartile Range (IQR)**:
  $$\text{IQR} = Q_3 - Q_1$$
- **Outlier Boundary Gates**:
  - High Outlier Threshold: $\text{Upper Bound} = Q_3 + 1.5 \times \text{IQR}$
  - Low Outlier Threshold: $\text{Lower Bound} = Q_1 - 1.5 \times \text{IQR}$
- **Agency Analytics Aggregation**: Total budget spend, project counts, and average contract sizes across agencies.

---

## FEAT-05: Proactive Notification & Bookmark Engine

### 1. Overview & Purpose
Monitors incoming tenders and status updates, immediately alerting vendors when an opportunity matches their technical capabilities, budget thresholds, or bookmarked watchlists.

### 2. Architecture & Components
- **Services**:
  - `src/services/notifications/matching-engine.ts`
  - `src/services/notifications/email-digest-service.ts`
  - `src/services/procurement-diff.ts`
- **Primary Models**: `Notification.ts`, `Bookmark.ts`, `UserSettings.ts`
- **Route Handlers**: `GET/POST/DELETE /api/bookmarks`, `GET/PUT /api/settings`

### 3. Event Types & Evaluation Triggers

| Event Trigger | Trigger Condition | Target Audience | Delivery Mode |
|---|---|---|---|
| `PROCUREMENT_MATCHED` | Ingestion of a new active software tender | Users whose `interestTags` and `budgetRange` match | In-App & Email |
| `PROCUREMENT_UPDATED` | Existing project record modified with critical diff | Users with saved bookmark | In-App & Email |
| `DEADLINE_APPROACHING` | 3 days and 24 hours prior to submission closing | Users with saved bookmark | In-App (Urgent) & Email |
| `STATUS_CHANGED` | Opportunity transitions (e.g., Open $\to$ Closed) | Users with saved bookmark | In-App |
| `TOR_UPDATED` | Re-uploaded or amended TOR document detected | Users with saved bookmark | In-App & Email |

### 4. User Preference Settings Contract
```json
{
  "emailNotif": true,
  "dailyDigest": true,
  "closingAlert": true,
  "newProjectAlert": true,
  "interestTags": ["AI", "Website", "Cloud"],
  "budgetMin": 2000000,
  "budgetMax": 15000000,
  "language": "th"
}
```

---

## FEAT-06: Administration Panel & Ingestion Audit Monitoring

### 1. Overview & Purpose
Provides system administrators with tools to monitor automated scraping pipelines, audit AI extraction confidence, override project classifications, and manage system users.

### 2. Architecture & Components
- **UI View**: `src/app/admin/page.tsx`, `src/app/admin/users/page.tsx`
- **Primary Models**: `SyncLog.ts`, `SyncError.ts`, `User.ts`
- **Security Middleware**: `src/middleware.ts` (enforces `role === 'admin'`)

### 3. Administrative Functions
- **Ingestion Sync Monitor**: Displays real-time telemetry for BMA, National e-GP, and Open Data Thailand pollers (last sync time, records processed, error counts).
- **Classification Override**: Enables admins to inspect borderline or false-positive tenders (e.g., non-software tenders erroneously classified as software) and manually re-categorize or suppress them.
- **Extraction Audit & Error Logs**: Detailed error tracking (`SyncError`) displaying raw PDF extraction failures, missing mandatory fields, and third-party API rate limits.
- **User Role Management**: Administrative interface to activate, suspend, or update roles for registered accounts.