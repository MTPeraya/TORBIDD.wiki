# TORBIDD — Architecture Decision Records (ADRs)

## Index of Architectural Decisions

- [ADR-003: LLM Integration via Google Cloud Vertex AI (Gemini 1.5)](#adr-003-llm-integration-via-google-cloud-vertex-ai-gemini-15)
- [ADR-004: Ingestion Pipeline Scope Rationalization](#adr-004-ingestion-pipeline-scope-rationalization)
- [ADR-005: Client Resilience & Offline Mock Fallback Strategy](#adr-005-client-resilience--offline-mock-fallback-strategy)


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