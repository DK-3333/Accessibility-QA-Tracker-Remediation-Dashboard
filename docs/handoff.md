# Example of a QA handoff

This is a suggested handoff based on synthetic entries. It illustrates what a reviewer could write once they have inspected a file. The workbook supplies no page references, verified test results or file versions.

## What the tracker says

**BOT-SYN-193** is a PDF form assigned to Remediation Specialist 05. QA Reviewer 02 is listed as reviewer. The document was submitted on December 31, 2025, returned for correction and last updated January 2, 2026. The tracker records one correction cycle.

| Record | Logged observation | Recorded method | Status |
| --- | --- | --- | --- |
| ISS-0112 | Reading sequence does not match visual order | Adobe Acrobat Pro | Open |
| ISS-0113 | Link or note read out of context | Manual Review | Correction In Progress |

## Example message to the remediator

> Please check the order in which the instructions, link and related form fields are read. Confirm that a reader hears the relevant instructions before reaching the field. For the link, check whether its purpose is clear from its wording and surrounding text. Please send back the revised file version with the page, affected element and change made for each issue. Flag anything that needs a content-owner decision.

## What I would verify on return

1. Record the file version and affected location. Reproduce the original concern before changing the source.
2. Inspect the tag sequence and link structure in Acrobat. A visual difference alone is insufficient evidence of a problem. Check whether meaning or operation is affected.
3. With the chosen PDF reader and screen reader, move through the instructions and link. Separately check focus order with Tab and Shift+Tab. Document the actual sequence and announcements.
4. Record the reviewer, test environment, expected behavior, observed behavior and result for each issue. Use a PDF checker for relevant structural checks and record any warnings that need manual interpretation.
5. Update the finding statuses independently. Keep the document open until all required checks and handoffs have been addressed.

No retest is claimed in this example.
