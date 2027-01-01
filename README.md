# Accessibility QA Tracker & Remediation Dashboard

## Project introduction

I built this two-page Power BI report to help a higher-education accessibility team plan assignments, spot possible delays and decide where training could make the biggest difference.

The **Operations** page gives department heads, supervisors and coordinators a view of incoming requests, active assignments, completed work and documents waiting for review. The **QA Findings** page helps reviewers identify recurring barriers and choose examples for workshops with remediators and content creators.

[Power BI report (.pbix)](powerbi/Accessibility_QA_and_Remediation_Dashboard.pbix) · [Excel workbook (.xlsx)](data/accessibility_qa_tracker_synthetic_demo.xlsx) · [Dashboard screenshots](#visual-insights)

Download the PBIX and open it in Power BI Desktop to explore the report. The screenshots and tables below cover both pages for readers without Power BI.

## Table of contents

1. [Project introduction](#project-introduction)
2. [Table of contents](#table-of-contents)
3. [Why this project matters](#why-this-project-matters)
4. [Project snapshot](#project-snapshot)
5. [Dataset and scope](#dataset-and-scope)
6. [Project pipeline and semantic model](#project-pipeline-and-semantic-model)
7. [Visual insights](#visual-insights)
8. [Operations dashboard](#operations-dashboard)
9. [QA findings dashboard](#qa-findings-dashboard)
10. [Practical document-level example](#practical-document-level-example)
11. [Data validation and limitations](#data-validation-and-limitations)
12. [Future improvements](#future-improvements)
13. [Tools and technologies](#tools-and-technologies)
14. [Repository contents](#repository-contents)
15. [How I explain this project](#how-i-explain-this-project)

## Why this project matters

A shared tracker helps a team keep individual assignments up to date. During a planning meeting, the same records need to answer broader questions.

| Who is using the report? | What decision can it support? |
| --- | --- |
| Department head | How does demand vary across months and years? Which figures should we review against our annual service targets? |
| Supervisor | Where is work accumulating? Should we investigate a delay in remediation or review? |
| Coordinator | Who has active assignments, and which high-priority files need attention before we assign more work? |
| QA team | Which barriers keep appearing? Would a workshop, a checklist or a change to a template help prevent them? |

My experience with document remediation and QA shaped these questions. I used synthetic records so I could demonstrate the workflow without sharing university files or staff information.

## Project snapshot

The full sample covers documents created in 2025 and 2026.

| Measure | Result |
| --- | ---: |
| Documents tracked | 240 |
| Completed | 118 (49.2%) |
| In progress | 54 |
| Pending review | 42 |
| Returned for correction | 26 |
| Documents that needed rework at least once | 58 (24.2%) |
| QA findings | 138 across 104 documents |
| Resolved findings | 44 (31.9%) |

Of the 58 documents that needed a correction, 32 have since closed. The remaining 26 are currently back with a remediator. A supervisor planning today's assignments needs the smaller number. A training lead looking at how often work comes back would consider all 58.

## Dataset and scope

The [Excel workbook](data/accessibility_qa_tracker_synthetic_demo.xlsx) contains two worksheets used for reporting.

| Excel worksheet | Power BI table | What a row represents |
| --- | --- | --- |
| `PowerBI_Data` | `Documents` | One document with its owner, key dates, current stage, priority and rework history |
| `QA_Issue_Log` | `Issues` | One QA entry with its category, barrier description, review method, priority, finding status and retest status |

The annual worksheets contain copies of records already in `PowerBI_Data`. I used the consolidated worksheet once to avoid double-counting. The [data guide](docs/data-guide.md) explains the fields and calculations.

## Project pipeline and semantic model

I prepared the two worksheets in Power Query, checked the headers and data types, and connected the tables through `Document ID`. I used DAX measures to calculate counts, rates and average turnaround times.

![Power BI model showing a one-to-many relationship from Documents to Issues.](assets/model.webp)

Each document has a unique ID. Several findings can share that ID. Filters flow from **Documents** to **Issues**, so selecting a service area or document type narrows the related findings. A document with several issues still counts once in the Operations totals.

The Year slicer uses the document's **Created Date**. Selecting 2025 shows the current status of documents created that year, including any later updates to those records.

## Visual insights

The Operations screenshot shows **both years**. The QA screenshot shows **2025** to illustrate how the team can narrow its review. The tables below explain what each selection includes.

### Operations dashboard

[View the full-size Operations screenshot](assets/operations.webp)

![Operations dashboard showing 240 documents, 80 active remediation assignments and 42 documents pending QA review.](assets/operations.webp)

The Year, Document Type, Service Area and Review Priority filters let a supervisor narrow the queue before discussing assignments.

- **Workload distribution.** The 54 documents in progress and 26 returned for correction make up 80 active assignments. Individual workloads range from 7 to 21 files. I would check page counts, deadlines and document complexity before moving work between specialists.
- **Potential bottlenecks.** The 42 documents waiting for review give the coordinator a starting point. The next question is how long those files have been waiting and whether any high-priority documents are overdue.
- **Demand by format.** PDF reports account for 101 documents and PDF forms for another 47. Together, they make up 148 of 240 requests, which makes PDF skills a useful area to consider in staffing and training discussions.
- **Turnaround.** Assignment to QA submission averages 5 days across 186 submitted documents. Creation to completion averages 11 days across 118 closed documents. The first measure ends when work reaches QA. It does not measure the wait for a reviewer.

#### Comparing years

| Document creation year | Documents received | Currently completed | Completion rate |
| --- | ---: | ---: | ---: |
| 2025 | 132 | 62 | 47.0% |
| 2026 | 108 | 56 | 51.9% |

These figures help a department head compare intake and review progress. To assess an annual target such as “close 100 documents this year,” I would count closures by completion date and compare them with the agreed target. The current workbook has no target values.

### QA findings dashboard

[View the full-size QA screenshot](assets/qa-2025.webp)

![QA dashboard filtered to 2025, showing 73 entries across 55 documents. Reading Order is the largest group with 19 entries.](assets/qa-2025.webp)

| KPI | 2025 screenshot | All years |
| --- | ---: | ---: |
| Total QA findings | 73 | 138 |
| Documents with findings | 55 | 104 |
| Open QA findings, including all unresolved statuses | 54 | 94 |
| Resolved QA findings | 19 | 44 |
| Pending retest | 30 | 48 |
| Finding resolution rate | 26.0% | 31.9% |

The **Open QA Findings** card counts every unresolved entry. In 2025, the status chart breaks those 54 entries into 20 Open, 18 Correction In Progress and 16 Needs Review. Pending Retest can overlap these groups, so adding it to the unresolved total would count some entries twice.

#### How I use the five QA categories

| Category | What it means in this workflow |
| --- | --- |
| Tagging Completeness | A heading, list, table or other element has missing or incorrect structural tags. |
| Reading Order | The sequence of content makes instructions, links or related information difficult to follow. |
| Layout Barriers | The layout makes content difficult to interpret or navigate, for example when magnified. |
| Review Status | QA is still evaluating the item and has yet to determine the appropriate barrier category. A checker warning awaiting manual judgment is one example. |
| Corrective Actions | The barrier falls outside the first three categories, and QA specifies a fix for the reviewer or remediator to carry out. One example is revising an image description that leaves out essential information. |

A reading-order problem stays under **Reading Order** even when QA returns the file. **Corrective Actions** is reserved for other barriers with a prescribed fix. The separate **Finding Status** field tells the team whether an entry is open, under review, being corrected or resolved.

#### Turning a recurring issue into a workshop

The 2025 view shows 19 Reading Order entries. Seven mention decorative elements appearing in the reading order. I would review a few examples with the QA team and ask content creators where they find the distinction between decorative and meaningful images unclear.

A short workshop could have participants classify two images, fix how each is represented in a PDF and check what a screen reader announces. The team could then track the same issue per 100 comparable documents reviewed to see whether it becomes less frequent.

## Practical document-level example

The **QA Finding Details** table gives reviewers context for the patterns in the charts. One visible row in the 2025 screenshot shows the fictional *Library Services Reference Manual* (`BOT-SYN-021`).

| Field | Recorded value |
| --- | --- |
| QA category | Layout Barriers |
| Barrier pattern | Visual grouping is not reflected structurally |
| Review method | Manual Review |
| Operational priority | Medium |
| Finding status | Needs Review |
| Retest status | Not Retested |

The reviewer knows what to investigate. If a heading and its instructions look grouped on the page, can someone navigating by headings also tell that they belong together? I would inspect the structure and reading sequence before recommending a fix. The row records the concern and its current status. The underlying document would be needed to confirm it.

## Data validation and limitations

I compared the workbook totals with both screenshot selections. Document IDs and issue IDs are unique in their respective tables, and every QA entry links to a document. The four workflow stages add up to 240 documents. The 44 resolved and 94 unresolved entries account for all 138 findings. [See the validation notes](docs/validation.md).

- **Review evidence.** The sample notes illustrate where a team would document its work. A reviewer would need the file version, page or element, observed behavior and retest result to verify a specific fix.
- **Tool and comment fields.** Some records pair an Office document with a PDF review tool without identifying a PDF export. In 28 records, a comment mentions a correction even though the rework flag says No. I used the structured fields for the calculations. A team adopting this workflow would reconcile those entries first.
- **Interpreting results.** A large queue warrants investigation. Establishing a delay or a change in productivity requires comparable records over time. Completion and resolution rates describe workflow progress and cannot establish WCAG or PDF/UA conformance.

## Future improvements

I based this version on the remediation workflow I know. I would adapt it with the department's supervisors, coordinators and QA staff as their priorities and reporting needs evolve.

1. **Agree on service targets.** Define what counts as completed work, set annual or monthly goals and compare actual closures against those targets.
2. **Refine the categories and notes.** If a barrier such as missing form labels keeps appearing under Corrective Actions, give it a category of its own. Add space for the exact location, requested fix, responsible person and verification result.
3. **Record when work changes hands.** Capture when a specialist submits a file, when QA starts reviewing it, when it comes back for corrections and when QA checks the revised version. This would separate time waiting in a queue from time spent on the work.
4. **Try the workflow on a few original documents.** Create a fictional syllabus and a PDF form, record what happens during review, fix the issues and repeat the same checks. Document the before-and-after observations so the team has examples it can use in training.

## Tools and technologies

| Tool | Role in the project |
| --- | --- |
| Microsoft Excel | Stores the synthetic document tracker and QA issue log |
| Power Query | Prepares the worksheets and sets field types |
| Power BI | Connects documents to findings and displays the two report pages |
| DAX | Calculates workload, turnaround, rework, completion and resolution measures |
| Adobe Acrobat Pro, NVDA, PAC and manual review | Appear as simulated review methods in the issue log. The report reads those entries from Excel. |

## Repository contents

| Resource | Contents |
| --- | --- |
| [Power BI report](powerbi/Accessibility_QA_and_Remediation_Dashboard.pbix) | Operations and QA pages in the native report file |
| [Source workbook](data/accessibility_qa_tracker_synthetic_demo.xlsx) | Synthetic document and QA records |
| [Screenshots](assets/) | Both dashboards and the semantic model |
| [Data guide](docs/data-guide.md) | Field definitions and counting rules |
| [Validation notes](docs/validation.md) | Reconciled totals and checks for the report |
| [QA handoff example](docs/handoff.md) | Sample reviewer instructions and retest plan |
| [Git ignore rules](.gitignore) | Controls which local Power BI files Git tracks by default |

## How I explain this project

I built this report for the people who plan and review accessibility work. A department head can compare demand across years, a supervisor can see where work is building up, and a coordinator can check assignments before sending out the next file. The QA team can then look at which barriers recur, compare those patterns with staff and user feedback, and choose a workshop topic backed by the records. That gives the team a specific issue to teach and a way to check whether the training helped.
