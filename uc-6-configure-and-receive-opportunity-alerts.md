## 3.5 TOR Information Extraction & 3.6 Classification

### Description & Priority
Automatically extracts critical procurement fields from dense government TOR PDF documents (~50 pages) and classifies opportunities as software-related across pre-defined categories.  
**Priority:** `High`

### Functional Requirements
- **TIE-1**: The system shall extract Project Title, Department, Budget, Project Scope, Submission Deadline, and Bidder Qualifications from TOR PDFs.
- **TIE-2**: The system shall persist extracted data linked to the procurement record.
- **SPC-1**: The system shall classify whether a project is software-related.
- **SPC-2**: The system shall classify projects matching: Website development, Mobile applications, Information systems, AI solutions, Database systems, or Software maintenance.

---

### UC-4: Extract and Classify TOR Information

| Item | Details |
|---|---|
| **Use Case ID** | **UC-4** |
| **Use Case Name** | Extract and Classify TOR Information |
| **Primary Actor** | Data Collection Service |
| **Supporting Actor** | Third-Party AI Service (Vertex AI / Gemini) |

#### Description
The system ingests a government TOR PDF, extracts structured metadata into the Five Core Business Pillars, determines software relevance with confidence scoring, and publishes qualified records to the public dashboard.

#### Preconditions
1. A new procurement announcement and TOR PDF have been downloaded by the scraper.
2. The AI Service is online and reachable.

#### User Flow Diagram
```mermaid
flowchart TD
    NewNotice[New Notice & TOR PDF Ingested] --> SubmitAI[Submit PDF to AI Service]
    SubmitAI --> CheckAI{AI Service Available?}
    CheckAI -->|No (A2)| QueueRetry[Log error in SyncError & schedule retry]
    CheckAI -->|Yes| ParsePDF[Extract Thai text, tables & 5-Pillar data]
    ParsePDF --> CheckPDF{PDF Readable?}
    CheckPDF -->|Corrupted/Unreadable (A1)| QueueAdminReview[Flag incomplete & queue for Admin Review]
    CheckPDF -->|Valid| Classify[Classify Software vs Non-Software + Confidence Score]
    Classify --> IsSoftware{Software-Related & Confidence OK?}
    IsSoftware -->|No (A4)| ExcludePublic[Exclude from public dashboard; retain for audit]
    IsSoftware -->|Yes| Validate[Validate extracted fields with Zod]
    Validate --> Publish[Publish structured record to Opportunity Dashboard]
    ExcludePublic --> AdminReview{Admin Reviews False Positive? (A5)}
    AdminReview -->|Confirm Non-Software| DeleteItem[Mark confirmed non-software & apply retention policy]
    AdminReview -->|Override to Software| Publish
```

#### Main Flow
1. Data Collection Service submits the TOR document to the AI Service.
2. AI Service processes Thai document text and tables.
3. AI Service extracts structured data: Budget, Deadline, Scope, Deliverables, Bidder Qualifications, Contact Info.
4. AI classifies whether the listing is software-related and assigns category + confidence score.
5. System evaluates confidence against configured thresholds.
6. If software-related with acceptable confidence, system assigns project category and records confidence indicators.
7. System validates extracted fields.
8. Structured record is persisted and published to the Opportunity Dashboard.
9. If classified as non-software, listing is excluded from public dashboard.
10. Administrators can inspect potential false positives and confirm exclusion or manually override.

#### Alternative Flows
- **A1: Unreadable PDF**: If corrupted, unreadable, or scanned image-only, queue for admin review.
- **A2: AI Service Unavailable**: Log failure in `SyncError` and queue backoff retry.
- **A3: Mandatory Fields Missing**: Mark fields as incomplete and flag for admin verification.
- **A4: Non-Software Listing**: Suppress from public feed; retain in audit storage.
- **A5: Admin Confirms Non-Software**: Mark as confirmed non-software and purge per retention rules.
- **A6: Duplicate Record**: Link to existing record or reject per deduplication rules.

#### Postconditions
- Validated software opportunity published to dashboard or excluded to audit store.

---

## 3.7 Procurement Detail Viewer

### Description & Priority
Displays the complete structured intelligence extracted from the TOR without requiring manual review of 50-page PDF files.  
**Priority:** `High`

### Functional Requirements
- **PDV-1**: The system shall display detailed information for every procurement opportunity.
- **PDV-2**: The system shall display structured data: Title, Budget, Department, Description, Scope, Qualifications, Deadline.
- **PDV-3**: The system shall provide a direct link or embedded viewer for the original government TOR PDF.

---

### UC-5: View Opportunity Details

| Item | Details |
|---|---|
| **Use Case ID** | **UC-5** |
| **Use Case Name** | View Opportunity Details |
| **Primary Actor** | Guest, Registered User |

#### Description
The actor reviews structured procurement intelligence and Bid/No-Bid Decision Gates extracted from the TOR document and accesses the original source PDF.

#### Preconditions
1. The opportunity is published on the dashboard.

#### Main Flow
1. Actor clicks an opportunity card from dashboard or search results.
2. System retrieves the opportunity record.
3. System renders: Title, Department, Budget, Submission Deadline, Scope, Deliverables, Bidder Qualifications, Contact Info, Category, and Extraction Confidence.
4. System displays a direct link to the original TOR PDF document.
5. Actor reviews details.
6. Authenticated users may proceed to bookmark, compare, or configure alerts.

#### Alternative Flows
- **A1: Low Extraction Confidence**: System displays a warning banner that certain fields require manual verification.
- **A2: Unextractable Field**: Field is displayed with an *Unavailable / Pending Document Verification* badge.
- **A3: Original TOR PDF Unavailable**: Source link is disabled with a notice explaining third-party availability status.
- **A4: Expired Opportunity**: System displays a prominent *Closed / Bidding Expired* status banner.

#### Postconditions
- The actor reviews the complete opportunity dossier.

---

## 3.8 Opportunity Notification

### Description & Priority
Notifies registered users when new procurement opportunities match their saved preferences and criteria.  
**Priority:** `Medium`

### Functional Requirements
- **ON-1**: The system shall notify users when a new procurement matches their interests.
- **ON-2**: The system shall allow users to define, update, or toggle notification criteria and channels.

---

### UC-6: Configure and Receive Opportunity Alerts

| Item | Details |
|---|---|
| **Use Case ID** | **UC-6** |
| **Use Case Name** | Configure and Receive Opportunity Alerts |
| **Primary Actor** | Registered User |
| **Supporting Actor** | Data Collection Service, Email Delivery Service |

#### Preconditions
1. User is authenticated with a verified email.

#### Main Flow
1. User opens notification preferences page (`/settings`).
2. System displays criteria configuration.
3. User selects: Keywords, Categories, Budget Range, Agencies.
4. User selects delivery channels: In-App, Email, or Both.
5. User saves preferences.
6. When Data Collection Service publishes a new opportunity, the notification engine checks matching criteria.
7. On match, system creates an in-app notification.
8. If email is enabled, Email Delivery Service sends an alert digest.
9. User opens notification to view the matching project.

#### Postconditions
- User alert criteria stored; automated notifications sent on new matching tenders.
