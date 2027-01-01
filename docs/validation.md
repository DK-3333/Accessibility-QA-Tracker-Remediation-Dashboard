# Validation notes

## Checking the report against Excel

1. In `PowerBI_Data`, count the unique Document IDs and group them by Workflow Stage. Divide the completed count by the total count. Count Rework Required = Yes separately to include documents that have since closed.
2. In `QA_Issue_Log`, count Issue IDs for total findings and distinct Document IDs for documents with findings. Check that all parent IDs exist in `PowerBI_Data`.
3. Count Resolved entries and divide by all findings for the resolution rate. Count Pending Retest separately because it overlaps other statuses.
4. For the 2025 screenshot, use the year of Created Date in `PowerBI_Data` to select the matching Document IDs in the issue log. Repeat with 2026.
5. Compare the results with the table below. The four QA status counts should add up to the total findings in the selected period.

## What was checked

The two input tables have unique document and issue IDs, matching parent IDs and matching titles. Dates follow the tracked sequence. Completed rows have closure dates and the rework flag agrees with the correction count. The two visible screenshot selections reconcile to the following Excel counts.

| Metric | All years | 2025 | 2026 |
| --- | ---: | ---: | ---: |
| Documents | 240 | 132 | 108 |
| Completed | 118 | 62 | 56 |
| In progress | 54 | 28 | 26 |
| Pending review | 42 | 25 | 17 |
| Returned | 26 | 17 | 9 |
| Ever needed rework | 58 | 31 | 27 |
| QA records | 138 | 73 | 65 |
| Documents with findings | 104 | 55 | 49 |
| Unresolved | 94 | 54 | 40 |
| Resolved | 44 | 19 | 25 |
| Pending retest | 48 | 30 | 18 |
| Resolution rate | 31.9% | 26.0% | 38.5% |

The report uses creation year. These are cohorts of documents as currently recorded. They do not reconstruct a queue at the end of a past year.

## Data-quality observations

The original file is preserved so later corrections can be compared with the screenshots. The following observations need interpretation.

| Observation | How to handle it |
| --- | --- |
| All 138 entries share one Review Note placeholder | For a real test, capture location, expected behavior, observed behavior and retest evidence. |
| 27 entries link PAC or Acrobat to an Office document type | The sample does not identify a PDF derivative. Record both source and tested format before interpreting method counts. |
| 28 comments mention a correction despite a No rework flag | The report uses structured fields. Reconcile comments with return events before any operational use. |
| Four additional rows repeat a document and pattern | They have distinct issue IDs. Confirm locations or review rounds before deciding whether to merge them. |
| All 48 pending retests are still Open or Correction In Progress | Treat the flag as future verification work. It does not say the fix is ready for QA. |

## Manual checks for a Power BI copy

These are suggested checks for the Power BI report. The table below lists expected results.

| Action | Expected result |
| --- | --- |
| Reset Operations | 240 documents, 49.2% completion and 24.2% rework |
| Select 2025 in QA | 73 entries, 55 documents and 26.0% resolved |
| Select the Reading Order bar for 2025 | The category chart shows 19 findings. Use the detail table for context |
| Clear that selection and the year | 138 entries, 104 documents and 31.9% resolved |
| Select 2026 in QA | 65 entries, 49 documents and 38.5% resolved |
| Tab through slicers, cards, charts and details | Predictable order, visible focus and no keyboard trap |
| Check names and table access with a screen reader | Meaningful visual names, distinguishable headers and accessible values |
| Test zoom and high contrast | Record clipping, lost information and any color-only cues |
| Refresh a disposable copy after adding one unique document without issues | 241 documents and 138 findings. Revert the test row and refresh |

Record the date, software version, result and observed differences when testing. No accessibility certification is implied.
