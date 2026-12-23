# [Project Name] - Traceability Record

**Version:** v0.1.0 (Draft)
**Date:** DD-MM-YYYY
**Prepared by:** [Author name]
**Project Advisor:** [Advisor name]
**Language:** English (Thai edition: [07-traceability-th.md](07-traceability-th.md))

<!--
How to use this template
- Use it to record traceability between Features, URS, SRS, Use Cases (UC), and Activity Diagrams (AD) according to ISO/IEC 29110.
- Prepare it once the SRS has all its IDs, and update it whenever the SRS version changes.
- Fill Section 2 with one row per feature. Every SRS-F must appear in at least one row.
- Enter - when there is no linked item.
- Replace the text in [square brackets] with real information, and delete these guidance comments when finished.
- Copy the sample table rows (starting with [ ]) as many times as needed.
- For a two-language document, the English edition uses the main file name and the Thai edition ends with -th. Both editions must have the same IDs and version. For a single language, delete the Language line.
-->

---

## Document History

| Document | History | Status | Date | Prepared by | Reviewer |
|---|---|:--:|:--:|:--:|:--:|
| TR_v0.1.0 | [Create the traceability record from Proposal_vX.Y.Z and SRS_vX.Y.Z] | C | DD-MM-YYYY | S1 | - |
| TR_v0.1.1 | [Update for SRS_vX.Y.Z: items added/revised] | U | DD-MM-YYYY | S1 | - |
| TR_v1.0.0 | [Review and approval] | R | DD-MM-YYYY | - | AD |

**Responsible persons:** S1 = [Student 1 name], S2 = [Student 2 name or -], AD = [Advisor name] (in the Document History table only; elsewhere AD means Activity Diagram)

**Status:** C = Create, R = Reviewed by advisor, U = Update, D = Delete

**Version:** DocumentName_vX.Y.Z, where X = external release, Y = tested/approved, Z = internal review

---

## 1. Introduction

This document records the links from product features to activity diagrams. It is used to check that every feature is supported by requirements and to find the affected parts when a requirement changes.

Traceability chain: Feature → URS → SRS → Use Case (UC) → Activity Diagram (AD)

| ID | Meaning | Source |
|---|---|---|
| FE-01 to FE-[xx] | Product features, numbered as in the Proposal (FE IDs are defined in this document) | [Proposal_vX.Y.Z] ([link]), Section [x.x] |
| URS-01 to URS-[xx] | User requirements | [SRS_vX.Y.Z] ([03-srs.md](03-srs.md)), Section 3 |
| SRS-F, SRS-NFR, SRS-I | Functional, non-functional, and interface requirements | [SRS_vX.Y.Z] ([03-srs.md](03-srs.md)), Section 4 |
| UC-01 to UC-[xx] | Use cases | [SRS_vX.Y.Z] ([03-srs.md](03-srs.md)), Section 5.2 |
| AD-01 to AD-[xx] | Activity diagrams, numbered to match the UCs (AD IDs are defined in this document) | [SRS_vX.Y.Z] ([03-srs.md](03-srs.md)), Section 5.3 |

A "-" means there is no linked item. Software Design elements and test cases will be added once the SDD and Test Plan have been prepared.

---

## 2. Forward Traceability: Feature → URS → SRS → UC → AD

<!-- One row per feature. Separate multiple IDs in a cell with commas, in numerical order. -->

| Feature | Feature Name | Users | URS | SRS | UC | AD |
|---|---|---|---|---|---|---|
| FE-01 | [Feature name] | [Role] | URS-[xx] | SRS-F-[xxx], SRS-F-[xxx] | UC-[xx] | AD-[xx] |
| FE-02 | [Feature name] | [Role] | URS-[xx] | SRS-F-[xxx] | UC-[xx], UC-[xx] | AD-[xx], AD-[xx] |

[Any URS that does not come from a feature, with its source and supporting SRS, or delete this line]
