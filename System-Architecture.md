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
![TORBIDD System Architecture and Data Flow](./docs/TORBIDD%20System%20Architecture%20and%20Data%20Flow.png)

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

## 8. References

- [[TORBIDD Repository](https://github.com/MTPeraya/TORBIDD?utm_source=chatgpt.com)](https://github.com/MTPeraya/TORBIDD?utm_source=chatgpt.com)
- [[TORBIDD Software Requirements Specification](https://github.com/MTPeraya/TORBIDD/blob/main/docs/TORBIDD%20SRS.pdf?utm_source=chatgpt.com)](https://github.com/MTPeraya/TORBIDD/blob/main/docs/TORBIDD%20SRS.pdf?utm_source=chatgpt.com)
- [[TORBIDD GitHub Project Board](https://github.com/users/MTPeraya/projects/2/views/1?utm_source=chatgpt.com)](https://github.com/users/MTPeraya/projects/2/views/1?utm_source=chatgpt.com)
