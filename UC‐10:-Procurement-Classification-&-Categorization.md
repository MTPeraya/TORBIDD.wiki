## Use Case

**UC-10: Procurement Classification & Categorization**

### Description

The system shall automatically classify procurement projects to determine whether they are software-related or non-software-related. For software-related procurements, the system shall assign an appropriate software category so that users can identify and filter procurement opportunities more easily.

The system administrator shall also be able to review procurement classifications and identify incorrectly classified projects for further improvement or correction.

### Actors

* **System Administrator**
* **User**
* **System / AI Classification Service**

### Preconditions

* Procurement data is available in the system.
* The procurement project contains sufficient information for classification.
* The classification functionality is available to the system.

### Main Flow

1. The system receives or processes a procurement project.
2. The system determines whether the procurement is **software-related** or **non-software-related**.
3. If the procurement is classified as software-related, the system assigns a software category.
4. The system stores the classification result with the procurement project.
5. The classification is displayed to users when viewing the procurement project.
6. Users can use the classification information to understand and identify relevant software procurement opportunities.
7. The system administrator can review procurement classifications.
8. If a classification is incorrect, the administrator can identify the incorrect classification for correction or further improvement.

### Software Categories

The system should support the software categories defined for the project, including:

* AI
* ERP
* Web Application
* Mobile Application
* Cloud
* Data Analytics
* Information Systems

Additional categories may be added if required by the project requirements.

### Alternative / Exception Flows

**A1. Insufficient information for classification**

1. The system cannot confidently determine the procurement classification.
2. The system marks the classification as requiring review.
3. The procurement can be reviewed by the system administrator.

**A2. Incorrect classification identified**

1. The system administrator reviews the procurement.
2. The administrator identifies that the assigned classification is incorrect.
3. The classification is corrected or marked for further improvement.
4. The updated classification is stored with the procurement project.

### Postconditions

* The procurement project has a classification result.
* Software-related procurements have an assigned software category where applicable.
* Classification information is available to users.
* Administrators can review classification results.

### Related User Stories

* **US-1:** As a system administrator, I want the system to automatically classify procurement projects as software-related or non-software-related so that irrelevant projects can be filtered out.
* **US-2:** As a system administrator, I want the system to classify software procurements into categories such as AI, ERP, Web Application, Mobile Application, Cloud, Data Analytics, and Information Systems so that users can find relevant projects more easily.
* **US-3:** As a user, I want to see the software category assigned to a procurement so that I can quickly understand the type of project.
* **US-4:** As a system administrator, I want to review incorrectly classified procurement projects so that classification accuracy can be improved.

### Acceptance Criteria

* [ ] The system can classify a procurement as software-related or non-software-related.
* [ ] Software-related procurements can be assigned a software category.
* [ ] The assigned category is stored with the procurement data.
* [ ] Users can see the assigned category when viewing a procurement.
* [ ] Classification information can support filtering/searching of procurement projects.
* [ ] Administrators can review classification results.
* [ ] Administrators can identify incorrectly classified procurements.
* [ ] The system handles procurements where classification cannot be determined and allows them to be reviewed.

### 📋 Issue: [#246](https://github.com/users/MTPeraya/projects/2/views/1?filterQuery=Procurement+Classification+%26+Categorization&pane=issue&itemId=257676713&issue=MTPeraya%7CTORBIDD%7C246)
