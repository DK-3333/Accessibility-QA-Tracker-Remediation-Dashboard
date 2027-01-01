# Source fields and metric rules

[Excel workbook](../data/accessibility_qa_tracker_synthetic_data.xlsx)

## Documents

The document worksheet is `PowerBI_Data`. The unique key is Document ID. All fields are text except the dates and the two integers noted below.

| Field | Meaning in this sample |
| --- | --- |
| Document ID | Stable key for a document and its findings |
| Sr.no | Integer row reference. Annual copies can renumber it |
| Name of the document | Fictional display title |
| Created By | Synthetic content owner |
| Created Date | Date used for intake and year filters |
| Assigned to | Specialist responsible for remediation |
| Assignment Date | Date work was assigned |
| TBR by | Reviewer recorded at submission |
| TBR date | Date submitted for review. Reviewer start time is unknown |
| RAD (Yes/No) | Yes when the tracked workflow is closed |
| RAD date | Date of tracked closure |
| Comments | Simulated handoff context. Structured fields drive measures |
| Document Type | Reported format or document class |
| Service Area | Fictional service grouping |
| Workflow Stage | Completed, In Progress, Pending Review or Returned for Correction |
| Primary QA Category | One tracking label on the document. Issues may carry several other labels |
| QA Result | Current outcome including Pass after Correction |
| Rework Required | Yes if returned at least once, including closed documents |
| Correction Count | Integer count of return cycles, independent of finding volume |
| Review Priority | Operational urgency at document level |
| Last Updated | Date of last recorded change, separate from data refresh |

TBR and RAD are interpreted only for this sample. The two annual tabs are static copies. Use the consolidated table for rebuilding.

## Issues

The QA worksheet is `QA_Issue_Log`. All fields are text.

| Field | Meaning in this sample |
| --- | --- |
| Issue ID | Unique entry identifier |
| Document ID | Parent document key |
| Document Name | Repeated title for display |
| QA Category | Original operational grouping |
| Barrier Pattern | Specific issue description inside particular category |
| Testing / Review Method | Illustrative tool or method label |
| Operational Priority | Urgency for this entry, independent of document priority |
| Finding Status | Open, Needs Review, Correction In Progress or Resolved |
| Retest Status | Not Retested, Pending Retest or Passed Retest |
| Review Note | Corrective recommendations or demonstration placeholder |

## Counting rules

- **Completion** divides closed documents by all selected documents.
- **Active remediation** combines work in progress and current returns. **Pending review** counts documents submitted and waiting for QA.
- **Rework** divides documents ever returned by all selected documents, including ones still awaiting first review. It is a snapshot share. A first-pass failure rate would require a defined reviewed population.
- **Handoff days** average calendar days from assignment to TBR for 186 dated submissions. **Cycle days** average creation to RAD for 118 closed documents. Neither includes imputed dates.
- **QA records** count Issues rows. **Documents with findings** counts distinct parent IDs in those rows. Absence of a record does not establish a pass.
- **Unresolved** combines Open, Needs Review and Correction In Progress. **Resolution** divides Resolved by all selected QA records. The retest flag can overlap the status. Some fixes are still underway.
- Use Tagging Completeness, Reading Order and Layout Barriers for the three main technical groups. Review Status covers items still being evaluated before a barrier category is decided. Corrective Actions covers other barriers for which QA has specified a fix. The separate Finding Status field tracks progress on any entry.
