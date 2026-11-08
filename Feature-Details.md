# TORBIDD — Feature Details & Technical Specifications

## 1. Multi-Source Ingestion & Resilience Subsystem

### 1.1 Ingestion Flow & Deduplication
The ingestion pipeline processes announcements using the following pipeline: Raw Source Notice → Transformation Adapter → Content Hash Calculation → Upsert Ingestion

1. **Source Clients**:
   - `bma-client.ts`: Scrapes municipal announcements and TOR attachments from BMA e-Procurement.
   - `egp-client.ts`: Connects to national procurement open datasets.
   - `govspending-client.ts`: Connects to Data.go.th API for awarded contracts.
2. **Hash Deduplication**:
   - Generates SHA-256 hash across `projectName + agencyName + budget + deadline`.
   - If `contentHash` matches an existing record, the update is skipped or recorded as a minor revision without triggering duplicate notifications.

### 1.2 Retry & Fault Tolerance
- **Exponential Backoff**: Upstream HTTP calls use a resilient wrapper (`services/resilience/retry-policy.ts`) with initial backoff of 1000ms, doubling up to 3 retries.
- **Dead-Letter Queue (DLQ)**: Records that repeatedly fail schema validation or PDF extraction are written to `SyncError` with error stack and payload for administrative replay.

---

## 2. Vertex AI Integration

### 2.1 Prompt Engineering & Models
TORBIDD uses Google Cloud Vertex AI SDK directly on the server tier:

| Task | Model | Prompt Strategy | Structured Output |
|---|---|---|---|
| **Software Classification** | `gemini-1.5-flash` | Few-shot classification distinguishing custom software development, SaaS procurement, and IT hardware from general civil works. | JSON: `{ is_software: boolean, category: string, confidence: "High"\|"Medium"\|"Low", reasoning: string }` |
| **TOR Qualification Extraction** | `gemini-1.5-pro` | Multimodal PDF ingestion searching specifically for section 3 (Vendor Qualifications) in standard Thai government TOR templates. | JSON Array of objects with `{ category, threshold, mandatory: boolean }` |

### 2.2 Offline Fallback Mechanism
When developing locally without a Google Cloud service account, `services/ai/vertex-ai.ts` detects the absence of `GOOGLE_APPLICATION_CREDENTIALS` and routes requests through a mock heuristics engine, allowing frontend and API development to proceed uninterrupted.

---

## 3. Historical Price Benchmarks & Reasonableness Algorithm

The historical analytics service (`src/lib/historicalAnalytics.ts`) computes non-parametric statistics over awarded software tenders:

1. **Five-Number Summary**:
   - $\text{Minimum}$
   - $\text{First Quartile } (Q_1)$
   - $\text{Median } (Q_2)$
   - $\text{Third Quartile } (Q_3)$
   - $\text{Maximum}$
2. **Interquartile Range & Outliers**:
   $$\text{IQR} = Q_3 - Q_1$$
   $$\text{Mild Outlier Threshold} = [Q_1 - 1.5 \times \text{IQR},\, Q_3 + 1.5 \times \text{IQR}]$$
3. **Reasonableness Assessment**:
   - If a proposed project's budget falls within $[Q_1, Q_3]$, it is marked **Typical / Reasonable**.
   - If it falls between $[Q_3, Q_3 + 1.5 \times \text{IQR}]$, it is marked **Above Average**.
   - If $> Q_3 + 1.5 \times \text{IQR}$, it is flagged **High Outlier** (requiring extensive justification).

---

## 4. Intelligent Notification Engine

### 4.1 Matching Evaluation Formula
A new procurement matches a user profile if:
$$\text{Match} = (\text{Category} \in \text{User.Tags} \lor \text{Tech} \in \text{User.Tags}) \land (\text{Budget} \ge \text{Min}) \land (\text{Budget} \le \text{Max})$$

### 4.2 Idempotency & Deduplication
To eliminate duplicate notifications during automated polling, every generated alert uses an idempotency key: