# 🏛️ TORBIDD Wiki: Project Source of Truth

Welcome to the official documentation and engineering source of truth for the **TORBIDD Software Procurement Intelligence Platform** (*แพลตฟอร์มข่าวกรองการจัดซื้อจัดจ้างซอฟต์แวร์ภาครัฐ*).

TORBIDD is an AI-powered intelligence and analytics platform designed to help technology vendors discover Thai government and municipal software procurement opportunities, parse complex Terms of Reference (TOR) specifications using Google Cloud Vertex AI (Gemini 1.5), perform Go/No-Go qualification evaluations, and benchmark historical pricing.

---

## 📖 How to Read & Use This Wiki

This wiki is designed as a structured **living repository and source of truth** for developers, project managers, and evaluators. To navigate efficiently, please review the conventions below.

### 1. Hub-and-Spoke Navigation Pattern
Major documentation categories use a **Parent Hub (Index Page)** structure:
- Clicking a primary section (e.g., [Use Case Documentation](Use-Case-Documentation) or [Feature Details](Feature-Details)) leads you to a **Master Index page**.
- The index page provides a high-level summary, status badges, and deep links to specific, dedicated child pages (e.g., `UC-01-Tender-Discovery`, `FEAT-02-AI-TOR-Extraction`).
- Each child page maintains a breadcrumb link at the top to return to its parent hub and to the wiki home page.

```
[Wiki Home]
   ├── [Use Case Documentation (Index)] ───► [UC-01: Discover Tenders]
   │                                   └───► [UC-02: AI TOR Analysis]
   │
   ├── [Feature Details (Index)] ──────────► [FEAT-01: Procurement Feed]
   │                                   └───► [FEAT-02: Vertex AI Parser]
   │
   └── [API Documentation (Index)] ────────► [API: Projects Endpoints]
                                       └───► [API: Historical & Benchmarks]
```

### 2. Suggested Reading Paths by Role

| If You Are... | Recommended Reading Path |
|---|---|
| 👨‍💻 **Software Developer / DevOps** | 1. [Development Setup](Development-Setup)<br>2. [System Architecture](System-Architecture)<br>3. [Database Design](Database-Design)<br>4. [API Documentation](API-Documentation) |
| 📋 **Product Owner / Evaluator** | 1. [Software Requirements Specification (SRS)](https://github.com/MTPeraya/TORBIDD/blob/main/docs/TORBIDD%20SRS.pdf)<br>2. [Feature Overview](Feature-Overview)<br>3. [Use Case Documentation](Use-Case-Documentation)<br>4. [Requirement Traceability](Requirement-Traceability) |
| 🧪 **QA Engineer / Tester** | 1. [Requirement Traceability](Requirement-Traceability)<br>2. [Testing Documentation](Testing-Documentation)<br>3. [Verification Checklist](Verification-Checklist) |
| 🛡️ **Security & Infra Reviewer** | 1. [Security Considerations](Security-Considerations)<br>2. [Deployment Architecture](Deployment-Architecture)<br>3. [Technical Decisions (ADR)](Technical-Decisions) |

### 3. Documentation Status Badges
Pages in this wiki indicate their current review state using standardized badges:
- `🟢 Stable` — Approved and aligned with the active codebase.
- `🟡 In Progress` — Actively being drafted or updated.
- `🔵 RFC / Proposed` — Under architectural review before implementation.

---

## 🧭 System Context Overview

```mermaid
flowchart TD
    subgraph ExternalSources["External Public Data Sources"]
        BMA["BMA e-Procurement\n(egp2.bangkok.go.th)"]
        EGP["National e-GP\n(gprocurement.go.th)"]
        DGA["Open Data Thailand\n(data.go.th)"]
    end

    subgraph TORBIDD["TORBIDD Application Platform (Next.js 16 / Node.js)"]
        Ingest["Ingestion & Scraping Pipeline\n(PDF/Notice Poller)"]
        APILayer["REST Route Handlers\n(Next.js App Router + Zod)"]
        AIService["AI Orchestration Service\n(Multimodal TOR Extraction & Classification)"]
        Analytics["Analytics & Benchmarking Engine\n(IQR, Median, Agency Distribution)"]
        UI["Web Portal UI\n(React 19, Chart.js, Dark/Light Theme)"]
    end

    subgraph AICloud["Google Cloud Platform"]
        VertexAI["Vertex AI\n(Gemini 1.5 Pro / Flash)"]
    end

    subgraph Database["Cloud Database Layer"]
        Atlas[("MongoDB Atlas\n(Projects, Historical, Bookmarks, Settings)")]
    end

    subgraph Users["End Users"]
        Vendor["Tech Vendors / Bidders\n(SMEs & Enterprise Software Firms)"]
    end

    ExternalSources -->|Tenders, TOR PDFs, Award Data| Ingest
    Ingest -->|Raw Notices & Documents| AIService
    AIService <-->|Document Extraction & Classification| VertexAI
    AIService -->|Structured Project Data| Atlas
    Atlas <-->|Mongoose Queries| APILayer
    APILayer <-->|Aggregated Metrics| Analytics
    APILayer <-->|JSON Data| UI
    Vendor <-->|Browse, Search, Benchmark, Save Alerts| UI
```

---

## 📚 Documentation Catalog

### 1. Project Governance & Specifications
- [Project Source of Truth & Documentation Guidelines](Project-Source-of-Truth-&-Documentation-Guidelines)
- [Software Requirements Specification (SRS)](https://github.com/MTPeraya/TORBIDD/blob/main/docs/TORBIDD%20SRS.pdf)
- [Project Proposal & Feasibility](https://github.com/MTPeraya/TORBIDD/blob/main/docs/TORBIDD_Proposal.pdf)
- [Technical Decisions (ADR)](Technical-Decisions)

### 2. Software Design Documents (SDD)
- [System Architecture](System-Architecture)
  - Architectural layers, system context diagram, and data flow sequences.
- [Component Breakdown](Component-Design)
  - Detailed design of Route Handlers, Ingestion, and Vertex AI wrappers.
- [Database Design](Database-Design)
  - Entity-Relationship (ER) diagram, Mongoose schemas, and indexing strategies.
- [External Interfaces & API Documentation](API-Documentation) *(Index Page)*
  - RESTful endpoints, query parameters, payload contracts, and error responses.
- [Security Considerations](Security-Considerations)
  - Credential containment, Zod input validation, sanitization, and data protection.
- [Performance & Scalability](Performance-and-Scalability)
  - Database connection pooling, response aggregation, and pagination.
- [Deployment Architecture](Deployment-Architecture)
  - Docker multi-stage builds, GitHub Actions pipelines, and environment configs.

### 3. 📋 Requirements & Features
- [Feature Overview](Feature-Overview)
  - High-level overview of functional capabilities and platform modules.
- [Feature Details](Feature-Details) *(Index Page)*
  - Links to specific feature specifications:
    - [FEAT-01: Real-Time Procurement Discovery](Feature-Details#feat-01-real-time-procurement-discovery)
    - [FEAT-02: Vertex AI TOR Document Extraction](Feature-Details#feat-02-vertex-ai-tor-document-extraction)
    - [FEAT-03: Historical Pricing & Market Benchmark](Feature-Details#feat-03-historical-pricing--market-benchmark)
    - [FEAT-04: Bookmarks & Alert Engine](Feature-Details#feat-04-bookmarks--alert-engine)
- [Use Case Documentation](Use-Case-Documentation) *(Index Page)*
  - Links to detailed use case specifications:
    - [UC-01: Search & Filter Procurement Opportunities](Use-Case-Documentation#uc-01)
    - [UC-02: Parse TOR Specifications & Analyze Go/No-Go](Use-Case-Documentation#uc-02)
    - [UC-03: Benchmark Historical Bid Pricing](Use-Case-Documentation#uc-03)
    - [UC-04: Manage Alert Notifications & Bookmarks](Use-Case-Documentation#uc-04)
- [Requirement Traceability](Requirement-Traceability)
  - Traceability mapping from SRS requirements to features, test cases, and code modules.
- [Notification Engine Requirements](Notification-Requirements)
  - User alert criteria, digest frequency, and email/webhook payloads.

### 4. Development & Engineering Guides
- [Development Setup](Development-Setup)
  - Local environment prerequisites, package installation, and execution.
- [Environment Variables Setup](Environment-Variables)
  - MongoDB Atlas strings, GCP service account credentials, and model flags.
- [Database Seeding & Verification](Database-Seeding)
  - Running seed scripts and verifying populated collections.
- [GitHub Project & Task Management](Project-Task-Management)
  - Branching conventions (`implement/feature-name`), PR review workflow, and project board.

### 5. Testing & Quality Assurance
- [Testing Documentation](Testing-Documentation) *(Index Page)*
  - Unit testing with Jest, React Testing Library, and mock API suites.
- [Verification Checklist](Verification-Checklist)
  - Pre-merge and pre-deployment automated checks and manual inspection steps.

---

## 🛠️ Project Technology Stack

| Layer | Technology | Details / Purpose |
|---|---|---|
| **Frontend Framework** | **Next.js 16 (App Router) + React 19** | Server & Client Components, Responsive UI |
| **Language** | **TypeScript (Strict Mode)** | Full-stack end-to-end type safety |
| **Styling** | **Custom CSS Variables Design System** | Accessible bilingual support (TH/EN) & Light/Dark themes |
| **Backend & APIs** | **Node.js (Next.js Route Handlers)** | Server-side execution, proxying, and analytics computation |
| **Database** | **MongoDB Atlas + Mongoose** | Managed document store with connection pooling and compound indexes |
| **AI / LLM Integration** | **Google Cloud Vertex AI** | `gemini-1.5-pro` for deep TOR parsing, `gemini-1.5-flash` for classification |
| **Data Visualization** | **Chart.js + react-chartjs-2** | Historical pricing distributions, benchmarks, and spend trends |
| **Validation** | **Zod** | Runtime request body and query parameter validation |
| **Containerization** | **Docker (Multi-stage Node:22-Alpine)** | Production standalone build (`docker-compose.yml`) |
| **CI/CD** | **GitHub Actions** | Automated linting, Jest testing, Docker building, and Trivy CVE scanning |

---

## 🔗 Project Resources

- 💻 **Source Code Repository**: [MTPeraya/TORBIDD](https://github.com/MTPeraya/TORBIDD)
- 📋 **GitHub Project Board**: [TORBIDD Sprint Board](https://github.com/users/MTPeraya/projects/2/views/1)
- 📄 **SRS Document**: [`docs/TORBIDD SRS.pdf`](https://github.com/MTPeraya/TORBIDD/blob/main/docs/TORBIDD%20SRS.pdf)
