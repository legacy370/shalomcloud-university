---
layout: page
title: High Holiday Honors
---

[See the full video:](https://share.shalomcloud.com/d5u5n0LA?sa=technical_documentation)

#### Overview
The Honors/Aliyot capability supports an end-to-end workflow to:
- Upload a spreadsheet of scheduled honors (e.g., Shacharit, Kohen/Levi, Aliyot, Musaf)
- Assign congregants to each honor (immediately or far in advance)
- Query and review assigned/unassigned honors
- Export results to Excel
- Send templated emails (initial notifications or reminders)

#### Input Spreadsheet Format
Create a spreadsheet containing one row per honor entry.

Supported columns/fields described in the workflow:
- **Parsha / Service Context** (example: “Ki Tavo”)
- **Honor name** (examples: Shacharit, Kohen, Levi, Shlishi, Ravi, Musaf)
- **Date**
- **Time**
- **Description** (optional)
- **Beginning page number**
- **Ending page number**

Notes:
- The sheet can be “tiny” (a few honors) or expanded.
- Page number fields enable email templates and listings to include where the honor occurs in the siddur/machzor.

#### Uploading the Spreadsheet
1. Navigate to **Maintenance → Create and Assign Honors**.
2. Use the **Upload** option to select and upload the prepared spreadsheet.
3. After upload, the honors appear in the honors list for review and assignment.

#### Assigning an Honor
Assignments are made by editing an honor entry.

1. In the uploaded honors list, locate the honor to assign (example: **Musaf**).
2. Open the honor and choose **Edit**.
3. Identify the assignee using one of these methods:
   - **Direct entry**: Type the person’s **last name** if you already know who will perform the honor.
   - **Search + filter**: If you prefer selecting from a list, apply **role-based search filters** (select one or more roles) to narrow results.
4. Select the correct person from results.
5. If the person has confirmed, set the status accordingly (e.g., accepted/confirmed as described in the workflow).
6. Save/update the honor.

Notes:
- Assignments can be scheduled **as far into the future as desired**.

#### Reviewing Honors via Queries (Filtering and Lists)
Honors can be listed using the standard query/filter pattern.

Common query approaches:
- **By date range**: View honors within a start/end range.
- **By specific Shabbos/Parsha**: Example query for “Ki Tavo” to see all honors associated with that Shabbos.

Query results typically show:
- Which honors are already assigned
- Which honors remain unassigned (useful for tracking gaps)

Filtering criteria can be combined (any/all) to target specific subsets, such as:
- Unassigned honors
- Tentative assignees
- Assignees who have not responded (for reminders)

#### Exporting an Excel List
From the query results screen, generate an **Excel export** of the filtered honors list.

Use cases:
- Offline review and coordination
- Printing
- Sharing with internal staff

#### Sending Emails Using Templates
Emailing is available from the honors query/list workflow.

1. From the results/list view, choose the option to **Send emails**.
2. Provide a **freeform subject**.
3. Select an **email template**.
4. Send to the selected recipients.

Template behavior:
- The body text is configurable (“verbiage is entirely up to you”).
- The system populates the template with honor-specific variables such as:
  - Recipient first/last name
  - Assigned honor
  - Page number(s)
  - Time

Common scenarios:
- Initial assignment notification
- Reminder emails for tentative/unconfirmed participants
- Follow-ups requesting a response

#### Typical End-to-End Workflow Example
1. Build a spreadsheet for a specific Shabbos (e.g., Ki Tavo) with a handful of honors, dates/times, and optional page ranges.
2. Upload it via **Maintenance → Create and Assign Honors**.
3. Assign known honors quickly by typing last names; use role-filtered search when selecting from a list.
4. Run a query for the Shabbos to confirm which honors are assigned and which remain open.
5. Export to Excel if needed.
6. Send templated emails to confirm assignments or remind those who have not responded.

See the full video: https://share.shalomcloud.com/d5u5n0LA?sa=technical_documentation