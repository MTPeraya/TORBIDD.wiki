# System Architecture

## 1. Overview

TORBIDD is a web-based Software Procurement Intelligence Platform designed to collect, process, organize, and present public procurement opportunities published by Thai government agencies.

The system acts as an aggregation and intelligence layer between public government procurement sources and users. It collects procurement announcements and Terms of Reference (TOR) documents, uses AI-assisted processing to extract and classify information, stores structured procurement records, and provides a searchable web interface.

TORBIDD does not replace or modify existing government procurement systems. It only consumes publicly available procurement information.

## 2. High-Level Architecture

The system consists of the following main components:

1. **Government Data Sources** – Provide public procurement announcements and TOR documents.
2. **Data Collection** – Collects procurement information from supported government sources.
3. **AI Processing** – Uses Google Cloud Vertex AI for TOR document processing, information extraction, and classification.
4. **Data Validation and Administration** – Validates extracted information and supports administrator review when necessary.
5. **Database** – Stores structured procurement information and related system data using MongoDB Atlas.
6. **Web Application** – Provides the user interface for searching, viewing, comparing, and monitoring procurement opportunities.

### Architecture Flow



## 3. Architecture Components
### 3.1 Government Data Sources
TORBIDD collects publicly available procurement announcements and documents from government sources.</span></p><p><span>The SRS identifies the following initial sources:</span></p><ul><li><div><div><p><span>Bangkok Metropolitan Administration (BMA) e-Procurement</span></p></div></div></li><li><div><div><p><span>Electronic Government Procurement (e-GP)</span></p></div></div></li><li><div><div><p><span>Open Government Data of Thailand (data.go.th)</span></p></div></div></li></ul><p><span>The system depends on the availability and accessibility of these external sources.</span></p><h3><span>3.2 Data Collection</span></h3><p><span>The data collection component retrieves procurement announcements and their associated TOR documents.</span></p><p><span>Its responsibilities include:</span></p><ul><li><div><div><p><span>Collecting procurement information from supported sources.</span></p></div></div></li><li><div><div><p><span>Retrieving available TOR documents.</span></p></div></div></li><li><div><div><p><span>Passing collected documents to the processing pipeline.</span></p></div></div></li><li><div><div><p><span>Supporting synchronization with external government sources.</span></p></div></div></li></ul><h3><span>3.3 AI Document Processing</span></h3><p><span>Google Cloud Vertex AI is specified for AI-assisted document processing.</span></p><p><span>The processing component is responsible for extracting important information from TOR documents, including:</span></p><ul><li><div><div><p><span>Project title</span></p></div></div></li><li><div><div><p><span>Department</span></p></div></div></li><li><div><div><p><span>Budget</span></p></div></div></li><li><div><div><p><span>Project scope</span></p></div></div></li><li><div><div><p><span>Submission deadline</span></p></div></div></li><li><div><div><p><span>Deliverables</span></p></div></div></li><li><div><div><p><span>Bidder qualifications</span></p></div></div></li><li><div><div><p><span>Contact information</span></p></div></div></li></ul><p><span>It also classifies procurement opportunities to identify software-related projects.</span></p><p><span>The SRS requires the system to record extraction and classification confidence indicators. Records with insufficient confidence or incomplete information should be routed for administrator review rather than automatically treated as verified.</span></p><h3><span>3.4 Data Validation and Administrator Review</span></h3><p><span>AI-generated information may be incomplete or inaccurate. Therefore, TORBIDD includes validation and administrator review capabilities.</span></p><p><span>This component supports:</span></p><ul><li><div><div><p><span>Validating extracted fields.</span></p></div></div></li><li><div><div><p><span>Identifying incomplete information.</span></p></div></div></li><li><div><div><p><span>Reviewing low-confidence records.</span></p></div></div></li><li><div><div><p><span>Correcting procurement information and classifications.</span></p></div></div></li><li><div><div><p><span>Managing data quality.</span></p></div></div></li></ul><p><span>Administrator review is important because AI-generated results should not automatically be considered completely accurate.</span></p><h3><span>3.5 Database</span></h3><p><span>MongoDB Atlas is specified as the database service.</span></p><p><span>It stores structured procurement opportunity information, including data extracted from TOR documents.</span></p><p><span>The database supports the web application's procurement discovery and analysis functions.</span></p><h3><span>3.6 Web Application</span></h3><p><span>The web application provides the main interface for registered users, guests, and system administrators.</span></p><p><span>The SRS describes user-facing functions such as:</span></p><ul><li><div><div><p><span>Browsing procurement opportunities.</span></p></div></div></li><li><div><div><p><span>Searching and filtering opportunities.</span></p></div></div></li><li><div><div><p><span>Viewing procurement details.</span></p></div></div></li><li><div><div><p><span>Bookmarking opportunities.</span></p></div></div></li><li><div><div><p><span>Comparing opportunities.</span></p></div></div></li><li><div><div><p><span>Configuring notifications.</span></p></div></div></li><li><div><div><p><span>Accessing historical budget information.</span></p></div></div></li></ul><p><span>The interface must use a responsive layout to support desktop and mobile web browsers.</span></p><h3><span>3.7 Notification Services</span></h3><p><span>TORBIDD includes notification functionality for procurement opportunities and reminders.</span></p><p><span>The SRS identifies email delivery as an external dependency and assumes support for both web/in-app and email notifications.</span></p><p><span>The exact notification implementation and delivery provider should be documented separately once verified.</span></p><h2><span>4. Technology Stack</span></h2><p><span>The SRS identifies the following technologies and infrastructure:</span></p><div><div>
Component | Technology
-- | --
Database | MongoDB Atlas
AI and Document Processing | Google Cloud Vertex AI
Deployment | Docker
Application Interface | Responsive Web Application
Hosting Environment | Cloud-based production environment

</div></div><h2><span>9. References</span></h2><ul><li><div><div><p><span><a href="https://github.com/MTPeraya/TORBIDD?utm_source=chatgpt.com"><span><span>TORBIDD Repository</span></span><span></span></a></span></p></div></div></li><li><div><div><p><span><a href="https://github.com/MTPeraya/TORBIDD/blob/main/docs/TORBIDD%20SRS.pdf?utm_source=chatgpt.com"><span><span>TORBIDD Software Requirements Specification</span></span><span></span></a></span></p></div></div></li><li><div><div><p><span><a href="https://github.com/users/MTPeraya/projects/2/views/1?utm_source=chatgpt.com"><span><span>TORBIDD GitHub Project Board</span></span><span></span></a></span></p></div></div></li></ul><div></div><p><span><span>Documentation Note:</span></span><span><span class="Apple-converted-space"> </span>This page should be updated whenever the approved architecture or actual implementation changes. The SRS defines the required system behavior, while the repository and deployment configuration provide evidence of what has actually been built.</span></p><div><div><pre dir="ltr"><code></code></pre></div></div></div></div></div>Copy this directly into your GitHub Wiki page named `System Architecture`.

````
# System Architecture

## 1. Overview

TORBIDD is a web-based Software Procurement Intelligence Platform designed to collect, process, organize, and present public procurement opportunities published by Thai government agencies.

The system acts as an aggregation and intelligence layer between public government procurement sources and users. It collects procurement announcements and Terms of Reference (TOR) documents, uses AI-assisted processing to extract and classify information, stores structured procurement records, and provides a searchable web interface.

TORBIDD does not replace or modify existing government procurement systems. It only consumes publicly available procurement information.

## 2. High-Level Architecture

The system consists of the following main components:

1. **Government Data Sources** – Provide public procurement announcements and TOR documents.
2. **Data Collection** – Collects procurement information from supported government sources.
3. **AI Processing** – Uses Google Cloud Vertex AI for TOR document processing, information extraction, and classification.
4. **Data Validation and Administration** – Validates extracted information and supports administrator review when necessary.
5. **Database** – Stores structured procurement information and related system data using MongoDB Atlas.
6. **Web Application** – Provides the user interface for searching, viewing, comparing, and monitoring procurement opportunities.

### Architecture Flow

```text
┌──────────────────────────────────────┐
│       Government Data Sources        │
│                                      │
│  BMA e-Procurement                   │
│  Electronic Government Procurement   │
│  Open Government Data Thailand       │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│           Data Collection            │
│                                      │
│  Collect announcements and TOR PDFs  │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│        AI Document Processing        │
│                                      │
│  Google Cloud Vertex AI              │
│  - TOR information extraction        │
│  - Software project classification   │
│  - Extraction confidence indicators  │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│       Validation and Review          │
│                                      │
│  Validate extracted information      │
│  Queue low-confidence records        │
│  Administrator review and correction │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│             Database                 │
│                                      │
│            MongoDB Atlas             │
│                                      │
│  Structured procurement records     │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│           Web Application            │
│                                      │
│  Search and filter opportunities     │
│  View procurement details            │
│  Bookmark and compare opportunities  │
│  Configure notifications             │
│  Review historical budget data       │
└──────────────────────────────────────┘
````

Note: This is a conceptual representation of the architecture described in the SRS, not a verified deployment diagram.

## 3. Architecture Components

### 3.1 Government Data Sources

TORBIDD collects publicly available procurement announcements and documents from government sources.

The SRS identifies the following initial sources:

- Bangkok Metropolitan Administration (BMA) e-Procurement
- Electronic Government Procurement (e-GP)
- Open Government Data of Thailand (data.go.th)

The system depends on the availability and accessibility of these external sources.

### 3.2 Data Collection

The data collection component retrieves procurement announcements and their associated TOR documents.

Its responsibilities include:

- Collecting procurement information from supported sources.
- Retrieving available TOR documents.
- Passing collected documents to the processing pipeline.
- Supporting synchronization with external government sources.

### 3.3 AI Document Processing

Google Cloud Vertex AI is specified for AI-assisted document processing.

The processing component is responsible for extracting important information from TOR documents, including:

- Project title
- Department
- Budget
- Project scope
- Submission deadline
- Deliverables
- Bidder qualifications
- Contact information

It also classifies procurement opportunities to identify software-related projects.

The SRS requires the system to record extraction and classification confidence indicators. Records with insufficient confidence or incomplete information should be routed for administrator review rather than automatically treated as verified.

### 3.4 Data Validation and Administrator Review

AI-generated information may be incomplete or inaccurate. Therefore, TORBIDD includes validation and administrator review capabilities.

This component supports:

- Validating extracted fields.
- Identifying incomplete information.
- Reviewing low-confidence records.
- Correcting procurement information and classifications.
- Managing data quality.

Administrator review is important because AI-generated results should not automatically be considered completely accurate.

### 3.5 Database

MongoDB Atlas is specified as the database service.

It stores structured procurement opportunity information, including data extracted from TOR documents.

The database supports the web application's procurement discovery and analysis functions.

### 3.6 Web Application

The web application provides the main interface for registered users, guests, and system administrators.

The SRS describes user-facing functions such as:

- Browsing procurement opportunities.
- Searching and filtering opportunities.
- Viewing procurement details.
- Bookmarking opportunities.
- Comparing opportunities.
- Configuring notifications.
- Accessing historical budget information.

The interface must use a responsive layout to support desktop and mobile web browsers.

### 3.7 Notification Services

TORBIDD includes notification functionality for procurement opportunities and reminders.

The SRS identifies email delivery as an external dependency and assumes support for both web/in-app and email notifications.

The exact notification implementation and delivery provider should be documented separately once verified.

## 4. Technology Stack

The SRS identifies the following technologies and infrastructure:

| Component                  | Technology                         |
| -------------------------- | ---------------------------------- |
| Database                   | MongoDB Atlas                      |
| AI and Document Processing | Google Cloud Vertex AI             |
| Deployment                 | Docker                             |
| Application Interface      | Responsive Web Application         |
| Hosting Environment        | Cloud-based production environment |

### Technology Stack Clarification

Important: There is currently a discrepancy between the project's stated technology stack and the SRS:

- Project development instructions specify Next.js and Node.js.
- SRS Section 2.5, Constraint CON-3, specifies a Django backend.
- Both specify MongoDB Atlas, Vertex AI, and Docker-based deployment.

The backend technology must be confirmed and the approved SRS updated if necessary. Until then, the final backend architecture should be considered Pending Confirmation.

## 5. External Dependencies

TORBIDD depends on several external services:

| Dependency              | Purpose                     | Impact if Unavailable                                            |
| ----------------------- | --------------------------- | ---------------------------------------------------------------- |
| Government Data Sources | Procurement data collection | New data from the affected source may become unavailable.        |
| Google Cloud Vertex AI  | AI-assisted TOR processing  | Extraction and classification may become unavailable.            |
| MongoDB Atlas           | Data storage                | Users may be unable to access or update procurement information. |
| Cloud Hosting           | Application deployment      | The application may become inaccessible.                         |
| Email Delivery Service  | Email notifications         | Email alerts and reminders may not be delivered.                 |

## 6. Security and Reliability Considerations

The architecture should account for the following requirements:

- Database and AI service credentials must be protected using server-side environment variables.
- Sensitive credentials must not be exposed in client-side code or committed to the repository.
- AI-generated information must be validated before being published.
- Low-confidence or incomplete records must support administrator review.
- The application must handle external service failures appropriately.
- The application must support secure communication and applicable data-protection requirements.
- Docker-based deployment must provide a consistent production environment.

## 7. Architecture and Requirements Traceability

The architecture supports the following SRS feature areas:

| Architecture Component            | Related SRS Feature |
| --------------------------------- | ------------------- |
| User Authentication               | AUTH                |
| Procurement Data Collection       | POD                 |
| TOR Information Extraction        | TIE                 |
| Software Project Classification   | SPC                 |
| Procurement Detail Viewer         | PDV                 |
| Opportunity Notifications         | ON                  |
| Historical Price Data             | HPD                 |
| Bookmarking and Comparison        | BOA                 |
| User and Administrator Management | BM / UP / AP        |
| Search and Filtering              | SSF                 |

Refer to the Software Requirements Specification for the complete functional requirements and use case descriptions.

## 8. Implementation Status

This page describes the intended architecture from the SRS. It does not, by itself, confirm that every component has been implemented.

Implementation status should be updated after reviewing the actual source code and deployment configuration.

| Component                   | Status               |
| --------------------------- | -------------------- |
| Government Data Collection  | Needs Verification   |
| AI Document Processing      | Needs Verification   |
| Data Validation and Review  | Needs Verification   |
| MongoDB Atlas Integration   | Needs Verification   |
| Web Application             | Needs Verification   |
| Notification Services       | Needs Verification   |
| Docker Deployment           | Needs Verification   |
| Backend Technology Decision | Pending Confirmation |

## 9. References

- [[TORBIDD Repository](https://github.com/MTPeraya/TORBIDD?utm_source=chatgpt.com)](https://github.com/MTPeraya/TORBIDD?utm_source=chatgpt.com)
- [[TORBIDD Software Requirements Specification](https://github.com/MTPeraya/TORBIDD/blob/main/docs/TORBIDD%20SRS.pdf?utm_source=chatgpt.com)](https://github.com/MTPeraya/TORBIDD/blob/main/docs/TORBIDD%20SRS.pdf?utm_source=chatgpt.com)
- [[TORBIDD GitHub Project Board](https://github.com/users/MTPeraya/projects/2/views/1?utm_source=chatgpt.com)](https://github.com/users/MTPeraya/projects/2/views/1?utm_source=chatgpt.com)

Documentation Note: This page should be updated whenever the approved architecture or actual implementation changes. The SRS defines the required system behavior, while the repository and deployment configuration provide evidence of what has actually been built.

```
```