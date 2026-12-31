# Accessibility QA Tracker & Remediation Dashboard

**When a document comes back from QA, what needs to happen next?**

A coordinator needs to know who has the file. A reviewer needs to know what went wrong and which checks are still open. I built a two-page Power BI report to answer both questions using a synthetic document queue.

[Explore the offline demo](Tracker_Demo.html) · [View the Excel source](data/accessibility_qa_tracker_synthetic_demo.xlsx) · [See the measures](powerbi/measures.dax)

To try it without Power BI, download the HTML file using **Download raw file** on GitHub and open it in a browser. It runs locally and includes the sample data. The screenshots below show the original Power BI report. The browser demo is a separate implementation with a reviewer queue and record search.

## Table of contents

- [Why this project matters](#why-this-project-matters)
- [Project snapshot](#project-snapshot)
- [Dataset and scope](#dataset-and-scope)
- [Project pipeline and model](#project-pipeline-and-model)
- [Visual insights](#visual-insights)
- [One document, two findings](#one-document-two-findings)
- [Validation and limitations](#validation-and-limitations)
- [Future improvements](#future-improvements)
- [Tools and repository contents](#tools-and-repository-contents)
- [How I explain this project](#how-i-explain-this-project)

## Why this project matters

In a shared spreadsheet, it’s easy to look up a file. It takes more work to answer questions across the whole queue. How many documents are waiting for review? How often does the same problem come back? Is there a pattern worth covering in the next training session?

My experience with document remediation and review handoffs shaped those questions. I rebuilt the workflow with fictional records and added an issue log so that one document can have several findings. The figures below describe the sample only.

## Project snapshot

| Question | All records, 2025–2026 |
| --- | ---: |
| How many documents are tracked? | 240 |
| How many have completed the workflow? | 118 (49.2%) |
| How many are with a remediator? | 80 |
| How many are waiting for review? | 42 |
| How many have ever needed rework? | 58 (24.2%) |
| How many QA entries are recorded? | 138 across 104 documents |
| How many QA entries are resolved? | 44 (31.9%) |

**The distinction that matters most** is between current status and history. Of the 58 documents that needed rework, 26 are currently back with a remediator and 32 have since closed. Counting all 58 as outstanding would overstate the queue.

## Dataset and scope

All document titles, dates, staff labels and QA observations are synthetic. The workbook contains two reporting tables.

| Excel table | Power BI table | What one row represents |
| --- | --- | --- |
| PowerBITracker | Documents | One document, its owner and its latest workflow stage |
| QAIssueLog | Issues | One QA entry linked to a document by Document ID |

The annual tabs repeat the consolidated records. Loading them alongside the two source tables would duplicate data. [Field definitions and counting rules](docs/data-guide.md) cover the additional columns.

## Project pipeline and model

I used Power Query to prepare the Excel tables, linked them on Document ID and created DAX measures for the two pages.

![Power BI model with Documents on the one side and Issues on the many side of a single-direction relationship.](assets/model.webp)

Document filters flow from Documents to Issues. A document with three findings still counts once on Operations. The QA page counts three entries and one affected document. Year refers to when the document was created. There is no separate finding date in this sample.

## Visual insights

### 1. Operations

[Open the full-size Operations screenshot](assets/operations.webp)

![Operations page for both years. The 240 documents include 118 completed, 54 in progress, 42 pending review and 26 returned for correction.](assets/operations.webp)

I count the 54 in progress and 26 returned as active remediation assignments. The six specialists have between 7 and 21 each. Before assigning a new file, I would check the complexity of those assignments. A short memo and a long form each count as one document.

The report rounds assignment-to-review handoff to **5 days** and creation-to-completion to **11 days**. The first figure measures time to submission. It cannot tell us how long someone waited for a reviewer.

The [browser demo](Tracker_Demo.html) adds a way to inspect the 42 pending reviews. Select **QA Reviewer 01** to see the 14 documents in that queue.

### 2. QA findings and barrier analysis

[Open the full-size QA screenshot](assets/qa-2025.webp)

![QA page filtered to documents created in 2025. It shows 73 records across 55 documents, with 19 resolved, 54 unresolved and 30 marked pending retest.](assets/qa-2025.webp)

**This screenshot has 2025 selected.** Clear the year filter to compare it with the full sample.

| QA measure | 2025 screenshot | All years |
| --- | ---: | ---: |
| QA records | 73 | 138 |
| Distinct documents with findings | 55 | 104 |
| Unresolved | 54 | 94 |
| Resolved | 19 | 44 |
| Pending retest | 30 | 48 |
| Resolution rate | 26.0% | 31.9% |

The **Open QA Findings** card groups three statuses. In 2025, 20 Open + 18 Correction In Progress + 16 Needs Review = 54 unresolved. Pending retest is a separate flag that overlaps those statuses.

Reading Order appears 19 times in the 2025 view. Seven entries mention decorative elements being read aloud. I would review a few examples before proposing a short exercise on distinguishing decorative content from meaningful figures. To evaluate that training, I would track how often the same issue recurs per 100 comparable documents reviewed.

## One document, two findings

Try this in the offline demo. Select **QA findings**, choose **2025** and search for **BOT-SYN-193**. The synthetic Financial Aid PDF form was returned once. It has two associated records.

| Issue ID | Observation | Current status |
| --- | --- | --- |
| ISS-0112 | Reading sequence does not match visual order | Open |
| ISS-0113 | Link or note read out of context | Correction In Progress |

I would first check whether the sequence changes the meaning of the instructions. Then I would check that the link is announced with enough context to act on it. These are suggested next checks. The workbook contains no underlying PDF or test recording.

[See the example handoff and retest plan](docs/handoff.md)

## Validation and limitations

I checked the two source tables against the report totals. Document and issue IDs are unique, every issue has a matching document, and the 2025 filter reproduces the QA cards. [Run the checks and see the data-quality observations](docs/validation.md).

- The five original groups mix technical issues with Review Status and Corrective Actions. The latter two describe follow-up work. Treat the totals as QA records, which can include checks awaiting judgment.
- The review notes are placeholders. Some tool labels and comments need clarification. They cannot establish which file was actually tested.
- The report shows a snapshot. It cannot establish a change in productivity, a reduction in errors or accessibility conformance.

## Future improvements

1. Keep the barrier type, requested fix and review status in separate fields.
2. Record each handoff and retest date so the team can measure time spent waiting for review.
3. Test a small, original set of sample documents and record the observed behavior before and after each fix.

## Tools and repository contents

I used Excel, Power Query, Power BI and DAX for the report. Python checks the sample and builds the offline HTML and JavaScript demo. Acrobat Pro, NVDA, PAC and manual review appear as simulated review methods. There is no automated connection to those tools.

| File or folder | What to look for |
| --- | --- |
| [Tracker_Demo.html](Tracker_Demo.html) | Portable interactive demonstration |
| [assets](assets/) | Original Operations, QA and model screenshots |
| [data](data/) | Original synthetic Excel workbook |
| [powerbi](powerbi/) | Reference DAX and Power Query scripts for reconstruction |
| [docs](docs/) | [Rebuild instructions](docs/rebuild.md), metric definitions, validation and handoff |
| [scripts](scripts/) | Workbook checks and offline demo source |

The public package includes reconstruction instructions. The original Power BI binary and workspace connections are outside this repository.

## How I explain this project

I built a report that lets a coordinator look at the document queue and a reviewer look at the individual issues behind it. The useful part is keeping those counts separate. A file can come back once with two problems, and closing one problem does not close the file.
