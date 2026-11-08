# TORBIDD — Architecture Decision Records (ADRs)

## Index of Architectural Decisions

- [ADR-001: Migration to Full-Stack Next.js 16 (App Router) & Node.js](#adr-001-migration-to-full-stack-nextjs-16-app-router--nodejs)
- [ADR-002: Document Database Selection — MongoDB Atlas](#adr-002-document-database-selection--mongodb-atlas)
- [ADR-003: LLM Integration via Google Cloud Vertex AI (Gemini 1.5)](#adr-003-llm-integration-via-google-cloud-vertex-ai-gemini-15)
- [ADR-004: Ingestion Pipeline Scope Rationalization](#adr-004-ingestion-pipeline-scope-rationalization)
- [ADR-005: Client Resilience & Offline Mock Fallback Strategy](#adr-005-client-resilience--offline-mock-fallback-strategy)

---

### ADR-001: Migration to Full-Stack Next.js 16 (App Router) & Node.js

- **Status**: **Approved & Implemented**
- **Date**: 2026-09-15
- **Context**:
  The initial course proposal and preliminary SRS Section 2.5 (CON-3) referenced a separate Django (Python) backend with a decoupled React frontend. During implementation, maintaining two distinct codebases (Python and TypeScript) introduced schema duplication, serialization overhead, and deployment complexity.
- **Decision**:
  Consolidate into a unified, full-stack **Next.js 16 (App Router)** and **Node.js** application written in strict TypeScript.
- **Consequences**:
  - **Positive**: Single language (TypeScript) across frontend components, route handlers, database schemas, and testing; eliminates cross-repository sync; reduces deployment footprint.
  - **Negative**: Requires updating legacy SRS documentation to reflect the active Node.js / Next.js architecture.

---

### ADR-002: Document Database Selection — MongoDB Atlas

- **Status**: **Approved & Implemented**
- **Date**: 2026-09-18
- **Context**:
  Thai government procurement notices vary widely in structure between municipal (BMA) and national (e-GP) systems. TOR documents have unpredictable sections, heterogeneous qualification clauses, and multilingual descriptions.
- **Decision**:
  Use **MongoDB Atlas** with **Mongoose ODM**.
- **Consequences**:
  - **Positive**: Flexible schema supports nested bilingual objects (`{ th, en }`), dynamic arrays of extracted clauses, and polymorphic metadata without painful schema migrations.
  - **Negative**: Relational foreign-key constraints must be managed at the application/Mongoose layer.

---

### ADR-003: LLM Integration via Google Cloud Vertex AI (Gemini 1.5)

- **Status**: **Approved & Implemented**
- **Date**: 2026-09-22
- **Context**:
  Extracting qualification rules from 40-page Thai PDF TOR documents requires large context windows, native Thai language comprehension, and multimodal document understanding.
- **Decision**:
  Standardize on **Google Cloud Vertex AI** utilizing:
  - `gemini-1.5-flash` for high-throughput procurement classification.
  - `gemini-1.5-pro` for deep multimodal TOR document clause extraction.
- **Consequences**:
  - **Positive**: Native multimodal PDF parsing eliminates complex external OCR pipelines; strong Thai language benchmark performance; regional hosting in `asia-southeast1`.
  - **Negative**: Requires GCP credentials; mitigated by building an offline heuristic mock fallback.

---

### ADR-004: Ingestion Pipeline Scope Rationalization

- **Status**: **Approved & Implemented**
- **Date**: 2026-09-25
- **Context**:
  The initial project proposal tentatively listed 5 external procurement data sources. Technical accessibility audits revealed that several sources lacked public APIs, had broken CAPTCHAs, or suffered from frequent downtime.
- **Decision**:
  Focus ingestion on the **3 authoritative and stable public sources**:
  1. Bangkok Metropolitan Administration e-Procurement (`egp2.bangkok.go.th`)
  2. Comptroller General's Department e-GP (`gprocurement.go.th`)
  3. Open Government Data of Thailand (`data.go.th`)
- **Consequences**:
  - **Positive**: Highly reliable data ingestion pipeline with clear ownership and consistent data availability.
  - **Negative**: Narrows municipal data intake primarily to Bangkok and national agency datasets.

---

### ADR-005: Client Resilience & Offline Mock Fallback Strategy

- **Status**: **Approved & Implemented**
- **Date**: 2026-09-28
- **Context**:
  Team members, evaluators, and CI test runners may not have active Google Cloud credentials or external MongoDB Atlas cluster access configured during local development.
- **Decision**:
  Implement automated fallback adapters in `services/database` and `services/ai`. If environment variables are missing, the application automatically loads embedded seed data and uses rule-based AI mocks.
- **Consequences**:
  - **Positive**: Zero-configuration setup for immediate testing, UI evaluation, and automated CI pipelines.
  - **Negative**: Mock responses do not represent live LLM generation for newly uploaded PDFs until connected to Vertex AI.