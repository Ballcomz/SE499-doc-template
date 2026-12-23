# [Project Name] - Software Requirements Specification (SRS)

**Version:** v0.1.0
**Date:** DD-MM-YYYY
**Prepared by:** [Author name]
**Project Advisor:** [Advisor name]
**Language:** English (Thai edition: [03-srs-th.md](03-srs-th.md))

<!--
How to use this template
- Store image files in the images/ folder and refer to them with relative paths.
- Replace the text in [square brackets] with real information, and delete these guidance comments when finished.
- Copy the sample table rows (starting with [ ]) as many times as needed.
- For a two-language document, the English edition uses the main file name and the Thai edition ends with -th. Both editions must have the same IDs and version. For a single language, delete the Language line.
-->

---

## Document History

| Document | History | Status | Date | Prepared by | Reviewer |
|---|---|:--:|:--:|:--:|:--:|
| SRS_v0.1.0 | [Details of creation/changes] | C | DD-MM-YYYY | S1 | - |
| SRS_v0.1.1 | [Details of creation/changes] | C | DD-MM-YYYY | S1 | - |
| SRS_v1.0.0 | [Details of review/approval] | R | DD-MM-YYYY | - | AD |
| SRS_v1.1.0 | Baseline SRS: approve the content of [SRS_vX.Y.Z] as the requirements baseline. Later changes must go through change control and be recorded in the Document History | R | DD-MM-YYYY | - | AD |
| SRS_v1.1.1 | [What changed after the baseline, with the affected IDs, e.g. add UC-xx, revise SRS-F-xxx] | U | DD-MM-YYYY | S1 | - |

<!-- After the baseline, change the Version line above to vX.Y.Z (Update from Baseline vX.Y.0) -->

**Responsible persons:** S1 = [Student 1 name], S2 = [Student 2 name or -], AD = [Advisor name]

**Status:** C = Create, R = Reviewed by advisor, U = Update, D = Delete

**Version:** DocumentName_vX.Y.Z, where X = external release, Y = tested/approved, Z = internal review

---

## 1. Introduction

### 1.1 Purpose

This document specifies the software requirements of the [System Name] system. It serves as the shared requirements basis for design, development, testing, and quality verification. The requirements cover the users, functional groups, constraints, external interfaces, and required quality attributes.

### 1.2 Scope

<!-- Describe what the system is, which platforms it runs on, which user roles it supports, and what each role can do. Keep it consistent with the project scope in the proposal. -->

[System Name] is a [type of system, e.g. responsive web application] for [target group/scope of use]. It supports [number] user roles: [Role 1], [Role 2], and [Role 3].

**Key Features**

- [Key feature 1]
- [Key feature 2]
- [Key feature 3]

Out of scope: [list of things the system will not do]

### 1.3 Acronyms and Definitions

| Term | Definition |
|---|---|
| API | Application Programming Interface: a set of rules that lets software components communicate |
| SRS | Software Requirements Specification |
| URS | User Requirements Specification |
| UC | Use Case |
| [Acronym] | [Full name: description] |

### 1.4 References

- Project Proposal (Proposal_vX.Y.Z): [link to the proposal file]
- Project Plan: [link to the project plan file]
- [Author/organization], "[Document title]." [URL] (accessed [access date]).

---

## 2. Overall Description

### 2.1 Product Perspective

<!-- Is the system a new product or an extension of an existing one? Which process does it replace, and how do users access it? -->

[System Name] is a [new product / extension of an existing system] that [problem or process the system replaces].

The system connects to the following external services:

1. [External service 1], to [purpose]
2. [External service 2], to [purpose]

### 2.2 System Architecture

![System architecture of [System Name]](images/[architecture diagram file name].png)

*Figure 2.1 System architecture of [System Name]*

[System Name] uses a [architecture style, e.g. three-tier layered architecture].

- **Presentation tier:** [Technology, hosting platform, and responsibilities]
- **Application tier:** [Technology, hosting platform, main modules, and responsibilities]
- **Data tier:** [Database/storage and the data stored]

**Data flow example:** [Describe one main process from start to finish as steps (1) (2) (3) ...]

Context diagram of the system with its users and external services:

```mermaid
flowchart LR
  Role1[Role 1]
  Role2[Role 2]
  Web[Frontend]
  API[Backend API]
  DB[(Database)]
  Ext[External Service]

  Role1 --> Web
  Role2 --> Web
  Web -->|HTTPS REST| API
  API --> DB
  API --> Ext
```

### 2.3 User Characteristics

| Role | Characteristics | Main Responsibilities |
|---|---|---|
| [Role] | [User characteristics, skills, frequency of use] | [Main responsibilities in the system] |
| [Role] | [User characteristics, skills, frequency of use] | [Main responsibilities in the system] |

### 2.4 Assumptions and Dependencies

- [Assumption about users, environment, or data]
- [What the system depends on, e.g. external services]

### 2.5 Constraints

1. [Scope constraint]
2. [Platform/technology constraint]
3. [Performance or hosting constraint]
4. [Personal data/legal constraint]
5. [Schedule and resource constraint]

---

## 3. User Requirement Specification (URS)

<!-- Write from the user's point of view: "[Role] can ...". One row per requirement. Use the same roles as the use case actors, and make sure every feature in the proposal is supported by a URS. -->

| URS ID | Requirement |
|---|---|
| URS-01 | [Role] can [what they want to do]. |
| URS-02 | [Role] can [what they want to do]. |
| URS-03 | The system must [general user requirement]. |

---

## 4. Software Requirement Specification (SRS)

### 4.1 Functional Requirements

<!-- Group by module or function. Leave gaps of ten between groups (001, 010, 020, ...) so items can be added later without renumbering. Write testable statements as "The system shall ...". If data has statuses, state the condition for entering every status. -->

#### [Function group 1]

| ID | Requirement |
|---|---|
| SRS-F-001 | The system shall [functional requirement]. |
| SRS-F-002 | The system shall [functional requirement]. |

#### [Function group 2]

| ID | Requirement |
|---|---|
| SRS-F-010 | The system shall [functional requirement]. |
| SRS-F-011 | The system shall [functional requirement]. |

#### [Function group 3]

| ID | Requirement |
|---|---|
| SRS-F-020 | The system shall [functional requirement]. |

### 4.2 Non-Functional Requirements

<!-- Acceptance criteria should be measurable (numbers, time, users, scores). Delete categories that do not apply. -->

| ID | Requirement | Acceptance Criteria |
|---|---|---|
| SRS-NFR-001 | Performance | [Measurable criterion, e.g. response time under a given number of users] |
| SRS-NFR-002 | Usability | [Measurable criterion, e.g. number of steps, SUS score] |
| SRS-NFR-003 | Availability | [Criterion] |
| SRS-NFR-004 | Security | [Criterion] |
| SRS-NFR-005 | Privacy | [Criterion] |
| SRS-NFR-006 | Compatibility | [Supported browsers/devices/operating systems] |
| SRS-NFR-007 | Maintainability | [Criterion] |

### 4.3 System and Interface Requirements

| ID | Requirement |
|---|---|
| SRS-I-001 | The system shall [interface requirement between components or with an external system]. |
| SRS-I-002 | The system shall [interface requirement]. |

---

## 5. Specific Requirements

### 5.1 Use Case Diagram

![Use Case Diagram of [System Name]](images/srs-usecase-en.png)

*Figure 5.1 Use Case Diagram of the [System Name] system (UML)*

The diagram uses UML notation. Actors are shown as stick figures outside the system frame, and use cases are shown as ellipses inside the system boundary. Solid lines show associations between actors and use cases. A dashed line with an open arrowhead labelled «include» shows that one use case always calls another, and «extend» shows that one use case conditionally extends another. Logging in is treated as a precondition of the use cases that require authentication, so it is not shown as a separate use case.

<!-- Example relationships in this diagram: [UC-xx] «extend» [UC-yy] / [UC-xx] «include» [UC-yy] -->

### 5.2 Use Case Descriptions

<!-- Copy the table below once per use case in the diagram. Headings should match the names in the diagram. Delete the Relationship row if there is no include/extend.
If there are several actors, name the row Actors, and if their permissions differ, state it in parentheses, e.g. [Role 1] (all entries), [Role 2] (... only) -->

#### UC-01 [Use case name]

| Field | Detail |
|---|---|
| ID / Name | UC-01 / [Use case name] |
| Actor | [actor] |
| Relationship | [«include» / «extend» UC-xx, or delete this row] |
| Preconditions | [Conditions before starting] |
| Normal Flow | 1. [Step]<br>2. [Step]<br>3. [Step] |
| Alternate Flow | A1. If [condition], the system [response] |
| Postconditions | [System state after completion] |

#### UC-02 [Use case name]

| Field | Detail |
|---|---|
| ID / Name | UC-02 / [Use case name] |
| Actor | [actor] |
| Preconditions | [Conditions before starting] |
| Normal Flow | 1. [Step]<br>2. [Step]<br>3. [Step] |
| Alternate Flow | A1. If [condition], the system [response] |
| Postconditions | [System state after completion] |

### 5.3 Activity Diagram

The activity diagrams use UML swimlane notation, with partitions divided by who is responsible for each activity. A solid circle is the initial node, a double circle is the activity final node, and a rounded rectangle is an action. A diamond is a decision, with guards in square brackets, or a merge when several flows enter and one leaves.

There is one diagram for each use case in Section 5.2. Each diagram starts after the preconditions of its use case are met, so login steps are not shown.

<!-- Copy the block below once per use case. Figure numbers continue from Figure 5.1.
- The steps in the diagram must match the Normal Flow and every Alternate Flow of the use case.
- Name files srs-activity-ucXX (keep both .svg and .png). Images for the English edition end with -en.
- If the use case continues or extends another use case, add an explanatory sentence before the image. -->

#### Activity Diagram: UC-01 [Use case name]

![Activity Diagram UC-01 [Use case name]](images/srs-activity-uc01-en.png)

*Figure 5.2 Activity Diagram UC-01 [Use case name] (swimlanes: [actor] / System)*

#### Activity Diagram: UC-02 [Use case name]

[How this relates to other use cases, e.g. starts from the result of UC-01, or delete this line]

![Activity Diagram UC-02 [Use case name]](images/srs-activity-uc02-en.png)

*Figure 5.3 Activity Diagram UC-02 [Use case name] (swimlanes: [actor 1] / System / [actor 2])*

### 5.4 Data Requirements

The main data the system must store consists of:

- [Data/entity name]: [main fields]
- [Data/entity name]: [main fields]

---

## 6. Acceptance Criteria

<!-- Criteria used to decide whether the system passes. Refer to the objectives in the proposal and the measurable NFRs. -->

- [Acceptance criterion 1]
- [Acceptance criterion 2]
- [Acceptance criterion 3]

---

## 7. Out of Scope

- [Out-of-scope item 1]
- [Out-of-scope item 2]
