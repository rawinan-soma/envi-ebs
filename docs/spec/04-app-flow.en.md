# Envi-EBS app flow document

This document describes the screens and the steps that each role takes from login to the end of a matter. The Thai version is [04-app-flow.th.md](04-app-flow.th.md).

The main screens follow the [single inbox prototype with color](https://github.com/rawinan-soma/envi-ebs/blob/main/prototype/screens-b-color/index.html) and the [long news text prototype](https://github.com/rawinan-soma/envi-ebs/blob/main/prototype/long-text/index.html), which the system owner chose. FR codes refer to the [software requirement specification](03-software-requirements-specification.en.md). A and Q codes refer to the [project requirements document](01-project-requirements.en.md).

## 1. All screens

| ID | Screen | Users | Source of the screen design |
|---|---|---|---|
| S-01 | Login page | All roles | No prototype yet |
| S-02 | Set password page | People who receive a link | No prototype yet |
| S-03 | Report form | Reporters and assessors | Chosen prototype |
| S-04 | My reports | Reporters | Chosen prototype |
| S-05 | Inbox | Assessors | Chosen prototype |
| S-06 | Report page | Assessors | Chosen prototype |
| S-07 | Open and assess event form | Assessors | Chosen prototype |
| S-08 | Event page | Assessors, and Operation Managers with view-only access | Chosen prototype for assessors |
| S-09 | Search page | Assessors and Operation Managers | No prototype yet, but the rules are complete |
| S-10 | Summary page | Assessors | No prototype yet, but the rules are complete |
| S-11 | Hazard type and hazard agent lists | Admins | Chosen prototype |
| S-12 | Accounts page | Admins | No prototype yet |

The first page after login for each role follows proposal A-04. The menu shows only the pages that the user may open, and a user with several roles sees the menus of all of them together.

## 2. Entering the system

### F-01 Setting a password for the first time

1. An admin creates an account on the accounts page, and the system shows a password link.
2. The admin copies the link and sends it to the user through a channel outside the system.
3. The user opens the link within 72 hours and sets a password.
4. The system disables the link, and the user logs in with the email address and the new password.

If the link has expired or was already used, the system tells the user to ask an admin for a new one. A user who forgets a password follows the same flow, starting from step 2.

### F-02 Logging in

1. The user enters an email address and a password.
2. The system opens the first page for the role.

If the details are wrong or the account is deactivated, the system shows the same message without saying which part is wrong. This is a proposal for security. If the user makes too many wrong attempts, the system makes the user wait according to the values that are undecided under Q-06.

## 3. Reporter flows

### F-03 Submitting a report

1. The reporter opens the report form, and the system fills in the current time as the reported time.
2. The reporter enters the headline, province, and source type.
3. The reporter sets the urgent mark if the matter looks like a serious hazard, and can open the guidance beside the box.
4. The reporter opens the folded section to add details and attachments if there are any.
5. The reporter submits the form, and the report enters the assessors' inbox as awaiting triage.

If a required field is empty or a file does not meet the conditions, the system explains the problem at that field and keeps the data already entered.

### F-04 Viewing results and editing a report

1. The reporter opens My reports and sees all of their own reports, including closed ones.
2. The reporter opens a report that is not closed to edit it, and the system keeps the previous values.
3. When the report is linked to an event, the reporter sees the event status, and sees the closing summary once monitoring is closed.

The text shown when an assessor closes an event directly during an assessment is undecided under Q-05.

## 4. Assessor flows

### F-05 Choosing work from the inbox

1. The assessor opens the inbox, which shows the list on the left and the details on the right.
2. The assessor sees 6 groups in this order: Urgent, Awaiting risk assessment, New information, Awaiting verification, Awaiting triage, and Being monitored.
3. The assessor selects an item, and the system shows its details with the buttons for the next step.

### F-06 Triage and verification

1. The assessor opens a report that awaits triage and reads the headline and the first 3 lines of the news text.
2. The assessor marks the report as relevant or irrelevant. If it is irrelevant, the system closes the report.
3. The assessor verifies a relevant matter outside the system by asking the original source, asking another source, or visiting the site.
4. The assessor chooses one of three results: open a new event, link to an existing event, or cannot confirm.

When the assessor links to an existing event, the system shows events whose monitoring is not closed, with the same province first. If the event already has an assessment, the system shows the new information mark.

### F-07 Opening an event and making the first assessment

1. The assessor opens the form from a report that awaits verification, or chooses to open an event directly from the inbox.
2. The system fills in the area, occurrence date, number of patients, and number of deaths from the report, and the assessor can edit them.
3. The assessor enters the name, summary, hazard type, and province. The optional fields are folded.
4. The assessor chooses a risk level and an action, writes a reason, and saves.
5. The system closes the report as confirmed, creates the event, and sets the status that matches the action.

In step 4, the assessor can save without an assessment. The event then enters the Awaiting risk assessment group, and any assessor can assess it. When an assessor opens an event directly, the system creates the source report.

### F-08 Adding a hazard type or hazard agent

1. The assessor types in the field, and the system shows similar values with the number of times each is used.
2. The assessor selects an existing value or chooses to add a new one.
3. If similar values exist, the system asks whether the assessor means one of them. The assessor selects an existing value or confirms the new one.

### F-09 Monitoring and re-assessment

1. The assessor opens the event page, which has tabs for monitoring notes, re-assessment, referral, and closing monitoring.
2. The assessor adds a monitoring note when there is progress and can attach files.
3. When the new information mark appears, the assessor reads the latest report and then acknowledges it or re-assesses the event.
4. When the risk changes, the assessor re-assesses the event with a new level, action, and reason.

### F-10 Referral and recording the investigation outcome

1. The assessor refers the event by choosing that action during an assessment, or escalates it with a reason during monitoring.
2. The assessor contacts the disease investigation team outside the system.
3. While waiting for the outcome, the assessor can add monitoring notes or acknowledge new information, and cannot re-assess the event.
4. The assessor chooses one of 4 investigation outcomes, writes a short summary, attaches files if there are any, and closes monitoring.

If the team did not investigate, the assessor closes the event with the outcome not investigated.

### F-11 Closing monitoring without a referral

1. The assessor opens the closing tab of an event in monitoring.
2. The assessor writes a reason and saves.
3. The system removes the event from the inbox, and assessors can open it from the search page.

A closed event cannot be reopened. Its page allows only the deletion of files and the addition of files to the investigation outcome.

### F-12 Detaching a report from the wrong event

1. The assessor opens the page of an event whose monitoring is not closed and looks at the linked reports.
2. The assessor chooses to detach the wrongly linked report and confirms.
3. The system returns the report to awaiting verification and records this in the history.
4. The assessor links the report to the correct event, opens a new event, or closes the report as F-06 describes.

If the event has only one report, the system does not allow the detachment and explains why. The effect on the event data follows proposal A-02. The position of the button is a proposal, because the prototype does not include this flow.

### F-13 Reopening a report that was closed by mistake

1. The assessor finds a report closed as irrelevant or unconfirmed on the search page.
2. The assessor opens the report and chooses to reopen it.
3. The system moves the report to the status in proposal A-01 and records who reopened it and when.
4. The report appears in the inbox again, and an assessor continues with F-06.

The position of the button is a proposal, because the prototype does not include this flow.

### F-14 Deleting an attachment

1. The assessor chooses to delete a file and confirms.
2. The system deletes the actual file and shows who deleted it and when, without the file name.

Assessors can use this flow even after the report closes or monitoring is closed.

### F-15 Searching past items

1. The assessor opens the search page, which shows the newest events first.
2. The assessor types a search term or chooses filters, and can switch between the Events and Reports tabs.
3. The assessor selects a row to open the page of that item.

### F-16 Viewing and printing the summary page

1. The assessor opens the summary page, which shows the current month.
2. The assessor chooses a month, a fiscal year, or a custom date range.
3. The assessor prints or saves the page as a PDF and sends it to executives outside the system.

## 5. Operation Manager flow

### F-17 Viewing referred events

1. The Operation Manager logs in and lands on the search page, which shows only referred events.
2. The Operation Manager opens an event and sees its reports, every assessment, monitoring notes, files, and investigation outcome.
3. The Operation Manager tells an assessor about progress outside the system, because this page has no button to change data.

## 6. Admin flows

### F-18 Managing accounts

1. The admin opens the accounts page and creates a new account or selects an existing one.
2. The admin sets roles, issues a password link, deactivates the account, or reactivates it.
3. The system records the change.

If a change would leave no active admin, the system rejects it and explains why.

### F-19 Maintaining hazard types and hazard agents

1. The admin opens the list page, which shows how many events use each value and which values may be duplicates.
2. The admin renames a value or merges one value into another, and the system updates every event that uses it.
3. The admin can delete a value only when no event uses it.

## 7. Special screen states

The messages in this table are proposals awaiting confirmation.

| Situation | What the user sees |
|---|---|
| The inbox has no waiting items. | The screen says that nothing is waiting and shows the button to open an event directly. |
| A search finds nothing. | The screen says that no items were found and shows a button to clear the filters. |
| Another user has already changed the item. | The screen shows the latest status and keeps the text that the user typed. |
| The session expires while the user fills in a form. | The system takes the user to the login page and then back to the same page. |
| A user opens a page without permission. | The system says that the page was not found and does not reveal that the item exists. |
