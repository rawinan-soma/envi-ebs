# Envi-EBS software requirement specification

This document describes the system's behavior item by item for the development and test teams to share. The Thai version is [03-software-requirements-specification.th.md](03-software-requirements-specification.th.md).

All terms follow the [GLOSSARY](../../GLOSSARY.md). Items without a label are agreed. Items that cite an A code are proposals awaiting confirmation, and items that cite a Q code are undecided. Both lists are at the end of the [project requirements document](01-project-requirements.en.md).

Every diagram in this document is a `.drawio.png` file that draw.io can open and edit.

## 1. Report statuses

| Status | Meaning |
|---|---|
| Awaiting triage | A user has submitted the report, and no assessor has decided whether it is relevant. |
| Awaiting verification | An assessor decided that the report is relevant and is checking whether the matter really happened. |
| Closed: irrelevant | An assessor decided that the report is out of scope. |
| Closed: unconfirmed | An assessor checked the report and could not confirm that the matter really happened. The system counts it as an unconfirmed report. |
| Closed: confirmed | An assessor confirmed that the matter really happened, and the report is always linked to one event. |

| From status | Assessor action | To status |
|---|---|---|
| Awaiting triage | The assessor marks the report as relevant. | Awaiting verification |
| Awaiting triage | The assessor marks the report as irrelevant. | Closed: irrelevant |
| Awaiting verification | The assessor opens a new event from the report. | Closed: confirmed |
| Awaiting verification | The assessor links the report to an existing event whose monitoring is not closed. | Closed: confirmed |
| Awaiting verification | The assessor marks the report as impossible to confirm. | Closed: unconfirmed |
| Closed: irrelevant | The assessor reopens the report. | Awaiting triage, as proposed in A-01 |
| Closed: unconfirmed | The assessor reopens the report. | Awaiting verification, as proposed in A-01 |
| Closed: confirmed | The assessor detaches the report from its event. | Awaiting verification |

## 2. Event statuses

| Status | Meaning |
|---|---|
| Under risk assessment | An assessor has opened the event, and the first assessment has no result yet. |
| Monitoring | An assessor chose to monitor the event. |
| Referred | An assessor referred the event to the disease investigation team, and the investigation happens outside the system. |
| Monitoring closed | The event has ended and cannot be reopened. |

| From status | Assessor action | To status |
|---|---|---|
| Under risk assessment | The assessor saves an assessment and chooses to monitor. | Monitoring |
| Under risk assessment | The assessor saves an assessment and chooses to refer. | Referred |
| Under risk assessment | The assessor saves an assessment and chooses to close monitoring. | Monitoring closed |
| Monitoring | The assessor re-assesses the event and chooses any of the 3 actions. | The status that matches the chosen action |
| Monitoring | The assessor escalates the event with a reason. | Referred |
| Monitoring | The assessor closes monitoring with a reason. | Monitoring closed |
| Referred | The assessor records the investigation outcome and closes the event. | Monitoring closed |

The system rejects every other status change.

## 3. Functional requirements

Each item has one main statement and four details, as follows.

- The acceptance criteria state the result that the test team uses to decide whether the system does the item correctly.
- The expected condition states the situation before the step and the result when the user follows the normal path.
- The exception condition states what the system does when data is wrong, the user has no permission, or the step fails.
- The alternative condition states another way or another case that the system accepts.

The main statements are agreed. Behavior in the four details that the earlier agreements do not specify is a proposal under A-07.

### 3.1 Submitting and editing reports

#### FR-01 Submitting a report

Reporters and assessors can submit reports after login.

| Item | Description |
|---|---|
| Acceptance criteria | A reporter and an assessor can each submit a complete report, and it appears in the inbox as awaiting triage. |
| Expected condition | The user is logged in and holds the reporter or assessor role. The system records the submitter and the submission time. |
| Exception condition | If the user holds neither role or the session has expired, the system does not save the report. |
| Alternative condition | When an assessor opens an event directly, the system creates the source report as FR-25 describes. |

#### FR-02 Required report fields

The system requires the reported date and time, the province, the headline, and the source type. It fills in the current time as the reported time first.

| Item | Description |
|---|---|
| Acceptance criteria | The system accepts a report when all 4 required fields have values and rejects it when any of them is empty. |
| Expected condition | The user opens the form, sees the current time as the reported time, and fills in the other 3 fields. |
| Exception condition | If a required field is empty, the system explains the problem at that field and keeps the data already entered. |
| Alternative condition | The user can change the reported time to the time when the information was actually received. |

#### FR-03 Optional report fields

Users can optionally enter the news text or details, district, subdistrict, occurrence date and time, number affected, number of deaths, links, and attachments.

| Item | Description |
|---|---|
| Acceptance criteria | The system accepts a report both when every optional field is empty and when every optional field has a value. |
| Expected condition | The user opens the folded section and enters only what is known. The system saves the values as entered. |
| Exception condition | If a count of people is negative or a file does not meet the conditions, the system does not save and explains the problem at that field. |
| Alternative condition | The user can leave a field empty and add the information later until the report closes. |

#### FR-04 Occurrence date and links

Users can enter an occurrence date without a time and can enter several links, one per line.

| Item | Description |
|---|---|
| Acceptance criteria | The system saves an occurrence date without a time and shows every link that was entered. |
| Expected condition | The user enters the occurrence date and pastes one link per line. |
| Exception condition | If the user enters a time without a date, the system does not save and asks for the date. |
| Alternative condition | The user can enter both the date and the time when the time is known. |

#### FR-05 Unknown counts

The system shows an empty count as unknown and keeps it separate from 0.

| Item | Description |
|---|---|
| Acceptance criteria | A report with an empty count shows the word unknown, and a report with 0 shows the number 0. |
| Expected condition | The user leaves the count empty, and the system stores an empty value. |
| Exception condition | If the value cannot be read as a number, the system does not save and explains the problem at that field. |
| Alternative condition | The user enters 0 when it is certain that no one was affected or died. |

#### FR-06 Source type

Users choose one source type from a fixed list of 9 values and must add text when they choose Other.

| Item | Description |
|---|---|
| Acceptance criteria | Every report has one source type, and a report with the type Other always has explanatory text. |
| Expected condition | The user chooses one of the 9 values, and the system saves it. |
| Exception condition | If the user chooses Other without text, the system does not save and asks for the text. |
| Alternative condition | When the same matter comes from a new source, the user submits it as another report. |

#### FR-07 Permission to edit a report

Reporters can edit their own reports, and assessors can edit every report, until the report closes.

| Item | Description |
|---|---|
| Acceptance criteria | A reporter can edit their own open reports, an assessor can edit every open report, and no one can edit the data of a closed report. |
| Expected condition | The report awaits triage or verification. The user saves an edit, and the system shows the new value. |
| Exception condition | If the report closes before the user saves, or a reporter tries to edit another person's report, the system rejects the edit and keeps the old values. |
| Alternative condition | An assessor first reopens the report under FR-22 or detaches it from its event under FR-19, and the report can then be edited again. |

#### FR-08 Report edit history

The system keeps the previous values every time a report is edited.

| Item | Description |
|---|---|
| Acceptance criteria | After each edit, the history holds the old value, the new value, the editor, and the time. |
| Expected condition | The user saves an edit, and the system writes the history together with the new value. |
| Exception condition | If the system cannot write the history, it cancels the whole edit. |
| Alternative condition | If the user saves without changing any value, the system does not need to add history. |

The 9 source types are public health officer, other government agency, business establishment, member of the public or community leader, press, social media, hotline or complaint system, IHR or foreign source, and other.

### 3.2 Urgent reports

#### FR-09 Permission to set the urgent mark

Reporters can set the urgent mark when they submit, and assessors can set or remove it until verification is complete.

| Item | Description |
|---|---|
| Acceptance criteria | A mark that a reporter sets at submission appears in the inbox, and an assessor can set or remove it while the report awaits triage or verification. |
| Expected condition | Verification is not complete. The assessor changes the mark, and the system moves the report to the matching group and records the change. |
| Exception condition | If the report is closed, or a reporter tries to change the mark after submission, the system rejects the request. |
| Alternative condition | A reporter can submit without the mark, and an assessor can set it later. |

#### FR-10 Guidance on urgent reports

The system shows the list of 5 serious hazards as guidance beside the urgent box and states that it is an AI proposal that no expert has reviewed.

| Item | Description |
|---|---|
| Acceptance criteria | The form shows all 5 serious hazards and states that the list is an AI proposal that no expert has reviewed. |
| Expected condition | The user opens the guidance beside the urgent box and reads it before deciding. |
| Exception condition | The guidance never blocks a submission, so the system makes no rejection based on this list. |
| Alternative condition | The user can set the mark for a matter outside the 5 hazards, because the system does not check the criteria. |

#### FR-11 Effect of the urgent mark

The urgent mark affects only the order in the inbox, and an urgent report must still pass verification.

| Item | Description |
|---|---|
| Acceptance criteria | An urgent report is in the first inbox group and still has the same verification step as a normal report. |
| Expected condition | An assessor triages and verifies the urgent report in the usual order. |
| Exception condition | If a user tries to open an event from an urgent report that still awaits triage, the system rejects the request. |
| Alternative condition | When an assessor removes the mark, the report returns to the group for its status. |

The 5 serious hazards are radiation that leaks or a lost radiation source, an explosion, fire, or chemical leak at a business establishment, chemicals or oil entering a water source, toxic gas in a community with several people affected, and an event that meets IHR Annex 2.

### 3.3 Inbox

#### FR-12 Inbox contents

The inbox combines reports that are not closed and events whose monitoring is not closed in one list.

| Item | Description |
|---|---|
| Acceptance criteria | The inbox shows every report that is not closed and every event that has not ended, and shows no finished items. |
| Expected condition | The assessor opens the inbox and sees reports and events in one list. |
| Exception condition | If the user does not hold the assessor role, the system does not open the inbox. |
| Alternative condition | The assessor can open finished items from the search page. |

#### FR-13 Inbox groups

The inbox has the 6 groups in the table below, and each item appears only in the first group that matches.

| Item | Description |
|---|---|
| Acceptance criteria | Every item is in one group according to the order in the table, and the group totals add up to the number of items. |
| Expected condition | When a status or mark changes, the item moves to the group that matches the latest data. |
| Exception condition | If an item matches several groups, the system uses the first match and does not show the item twice. |
| Alternative condition | A group without items does not need to appear in the list. |

#### FR-14 Order and age of items

The item that has waited longest comes first in each group, and every item shows its age.

| Item | Description |
|---|---|
| Acceptance criteria | The item that has waited longest is at the top of each group, and every item shows its age. |
| Expected condition | The assessor sees items in order of age without any setup. |
| Exception condition | A high age causes no warning or status change, because this release has no deadlines. |
| Alternative condition | The system shows the age in minutes, hours, or days depending on its length. |

#### FR-15 How age is counted

The system counts a report's age from the reported time, the age of an event awaiting assessment from its opening date, and the age of other events from the latest activity.

| Item | Description |
|---|---|
| Acceptance criteria | The ages of a report, an event awaiting assessment, and any other event each match their own starting point. |
| Expected condition | When a monitoring note or another action is added, the age of a monitored event starts again. |
| Exception condition | If the reported time is in the future, the system does not accept the report, so an age is never negative. |
| Alternative condition | An event with no activity since its assessment uses the assessment time as its latest activity. |

#### FR-16 Inbox colors

Color shows only the group of an item, and the status name always appears with it.

| Item | Description |
|---|---|
| Acceptance criteria | Items in the same group have the color in the table, and every item shows its status name as text. |
| Expected condition | The assessor can tell the groups apart by both color and text. |
| Exception condition | If a user cannot see the colors, the status name still gives the same information. |
| Alternative condition | The risk level appears as separate text and does not use the group color. |

| Order | Group | Items in the group | Color |
|---|---|---|---|
| 1 | Urgent | Urgent reports that await triage or verification | Red |
| 2 | Awaiting risk assessment | Events without a first assessment result | Red orange |
| 3 | New information | Events with the new information mark | Orange |
| 4 | Awaiting verification | Normal reports that await verification | Yellow |
| 5 | Awaiting triage | Normal reports that await triage | Light green |
| 6 | Being monitored | Events that are in monitoring or referred | Gray |

### 3.4 Triage, verification, and correcting mistakes

#### FR-17 Triage and verification

Assessors can triage and verify every report without writing a reason.

| Item | Description |
|---|---|
| Acceptance criteria | Any assessor can change a report's status as the table in section 1 shows, and there is no reason field. |
| Expected condition | The report is in the status that matches the step. The system changes the status and records the actor and time. |
| Exception condition | If another assessor has already done the step, the system does not repeat it and shows the latest status. |
| Alternative condition | An assessor can close a report as irrelevant during triage or as unconfirmed after verification. |

#### FR-18 Linking to an existing event

When an assessor links a report to an existing event, the system shows events in the same province first and does not show events whose monitoring is closed.

| Item | Description |
|---|---|
| Acceptance criteria | The list offers only events that have not ended, with events in the same province first. |
| Expected condition | The report awaits verification. The assessor selects an event, and the system closes the report as confirmed and links it. |
| Exception condition | If the event ends before the assessor saves, the system rejects the link, and the report still awaits verification. |
| Alternative condition | If no event matches, the assessor opens a new event from the report. |

#### FR-19 Detaching a report

An assessor can detach a report from an event until monitoring is closed, and the report returns to awaiting verification.

| Item | Description |
|---|---|
| Acceptance criteria | When an event has 2 reports and has not ended, an assessor can detach 1 report. That report returns to awaiting verification, and the event keeps 1 report. |
| Expected condition | The event is under risk assessment, in monitoring, or referred, and has more than one report. |
| Exception condition | If the event has ended or the user does not hold the assessor role, the system rejects the request and keeps the data. |
| Alternative condition | After the detachment, the assessor can link the report to another event, open a new event, or close it as unconfirmed. |

#### FR-20 Last report of an event

The system does not allow the last report of an event to be detached and shows a message that explains why.

| Item | Description |
|---|---|
| Acceptance criteria | When an event has 1 report, the system rejects the detachment, explains why, and keeps all data the same. |
| Expected condition | Every event has at least one report at all times. |
| Exception condition | If two assessors each detach a different report from an event with 2 reports at the same time, the system accepts only the one saved first. |
| Alternative condition | An assessor can link the correct report to the event first and then detach the wrong one. |

#### FR-21 Effect of a detachment on the event

Detaching a report affects the event data as proposed in A-02.

| Item | Description |
|---|---|
| Acceptance criteria | After a detachment, the event's data, confirmation date, and new information mark are the same as before, as proposed in A-02. |
| Expected condition | The detachment succeeds, and the event continues in its current status. |
| Exception condition | The system does not reduce patient counts or remove provinces, even when that data came from the detached report. |
| Alternative condition | An assessor edits the event data under FR-31 when it no longer matches after the detachment. |

#### FR-22 Reopening a report

An assessor can reopen a report that was closed as irrelevant or unconfirmed, and the resulting status is as proposed in A-01.

| Item | Description |
|---|---|
| Acceptance criteria | A report closed as irrelevant or unconfirmed appears in the inbox again after it is reopened, with the status proposed in A-01. |
| Expected condition | An assessor opens a report that was closed with one of these 2 results and chooses to reopen it. |
| Exception condition | If a reporter calls the reopen action directly or the report is not closed, the system rejects the request. |
| Alternative condition | A report closed as confirmed uses detachment from its event under FR-19. |

#### FR-23 Record of detaching and reopening

The system records the actor and the time when a report is detached or reopened.

| Item | Description |
|---|---|
| Acceptance criteria | The history shows the actor, time, and action of every detachment and reopening. |
| Expected condition | The detachment or reopening succeeds, and the system writes the history with it. |
| Exception condition | If the system cannot write the history, it also cancels the detachment or reopening. |
| Alternative condition | An assessor can see a detachment in both the report's history and the timeline of the original event. |

### 3.5 Opening and editing events

#### FR-24 Opening an event

An assessor can open an event from a report that awaits verification or open one directly without a report.

| Item | Description |
|---|---|
| Acceptance criteria | An assessor can open an event from a report that awaits verification and can open one directly from the inbox. |
| Expected condition | The assessor fills in the required fields. The system creates the event and closes the source report as confirmed. |
| Exception condition | If the report still awaits triage, is closed, or was already linked to another event, the system does not create an event from it. |
| Alternative condition | The assessor can link the report to an existing event and leave out the new event. |

#### FR-25 Report created by the system

When an assessor opens an event directly, the system creates one source report from the same fields and marks it as opened by an assessor.

| Item | Description |
|---|---|
| Acceptance criteria | An event that an assessor opened directly has one source report, which is closed as confirmed and marked as opened by an assessor. |
| Expected condition | The assessor opens an event without a report and chooses the source type in the form. |
| Exception condition | If the system cannot create the report, it does not create the event either. |
| Alternative condition | When the event has several provinces, the report uses the first one, as proposed in A-03. |

#### FR-26 Required event fields

The system requires a name, a summary, one hazard type, and at least one province.

| Item | Description |
|---|---|
| Acceptance criteria | The system creates an event when it has a name, a summary, a hazard type, and at least one province. |
| Expected condition | The assessor fills in the 4 fields and can save. |
| Exception condition | If any field is empty, the system does not save, explains the problem at that field, and keeps the data already entered. |
| Alternative condition | The assessor can add a new hazard type from the form when the needed value does not exist. |

#### FR-27 Optional event fields

Assessors can optionally enter the district, subdistrict, start date or first onset date, number of patients, number of deaths, several hazard agents, several exposure media, the pollution source, and the measures taken.

| Item | Description |
|---|---|
| Acceptance criteria | The system can create an event when the optional fields are empty, and it stores several hazard agents and exposure media. |
| Expected condition | The assessor opens the folded section and enters what is known. |
| Exception condition | If the number of patients or deaths is negative, the system does not save and explains the problem at that field. |
| Alternative condition | The assessor can add this information later until monitoring is closed. |

#### FR-28 Values filled in from the report

The system fills in the area, occurrence date, number of patients, and number of deaths from the source report once before the event is created, and the assessor can edit them.

| Item | Description |
|---|---|
| Acceptance criteria | The area, occurrence date, and counts in the form match the source report, and the event's values do not change when the report changes later. |
| Expected condition | The assessor opens the form from a report, checks the filled-in values, and saves. |
| Exception condition | If the report has no value for a field, the system leaves that field empty and does not enter 0. |
| Alternative condition | The assessor can edit the filled-in values before creating the event. |

#### FR-29 Writing the event summary

The assessor writes the event summary, starting from an empty field.

| Item | Description |
|---|---|
| Acceptance criteria | The summary field is empty when the form opens, even when the report has news text. |
| Expected condition | The assessor reads the source report in the form and writes the summary. |
| Exception condition | If the summary is empty, the system does not save, as FR-26 describes. |
| Alternative condition | The assessor can edit the summary later under FR-31. |

#### FR-30 Opening and assessing in one form

An assessor can open an event and make the first assessment in a single form, or save the event without an assessment.

| Item | Description |
|---|---|
| Acceptance criteria | An assessor can create an event with an assessment in a single save and can also create one without an assessment. |
| Expected condition | The assessor completes the event data and the assessment, and the system sets the status that matches the action. |
| Exception condition | If the assessor chooses to save with an assessment but leaves it incomplete, the system does not create the event and names the missing fields. |
| Alternative condition | When the assessor saves without an assessment, the event enters the Awaiting risk assessment group, and any assessor can assess it. |

#### FR-31 Editing event data

Any assessor can edit the event data until monitoring is closed, and the system keeps the previous values.

| Item | Description |
|---|---|
| Acceptance criteria | Every assessor can edit the data in any status before the end, including after referral, and the history holds the old values. |
| Expected condition | Monitoring is not closed. The assessor saves, and the system shows the new values. |
| Exception condition | If monitoring is closed or the edit would leave a required field empty, the system rejects it and keeps the old values. |
| Alternative condition | After the end, an admin can still rename or merge hazard types and hazard agents under FR-58. |

#### FR-32 Confirmation date

The system records the confirmation date from the date when the source report was verified, or from the creation date when an assessor opened the event directly.

| Item | Description |
|---|---|
| Acceptance criteria | The confirmation date matches the date when the source report was verified, and users cannot edit it. |
| Expected condition | The assessor opens an event from a report, and the system records the date. |
| Exception condition | If a request includes a confirmation date, the system does not use that value. |
| Alternative condition | When an assessor opens an event directly, the system uses the date when the event is created. |

#### FR-33 Files and links on the event page

The event page shows the files and links from all linked reports together.

| Item | Description |
|---|---|
| Acceptance criteria | The event page shows all files and links from every linked report. |
| Expected condition | An assessor or a permitted Operation Manager opens the event page and can open the files. |
| Exception condition | A deleted file cannot be opened, and the screen shows who deleted it and when. |
| Alternative condition | When an assessor detaches a report, its files and links no longer appear in the event. |

### 3.6 Risk assessment and monitoring

#### FR-34 First assessment

Any assessor can make the first assessment and must choose one of 5 levels, choose one of 3 actions, and write a reason that includes the method used.

| Item | Description |
|---|---|
| Acceptance criteria | The system saves the result when the level, action, and reason are all present, and then changes the status to match the action. |
| Expected condition | The event is under risk assessment, and any assessor can make the assessment. |
| Exception condition | If any of these 3 parts is missing, the system does not save, and the status stays the same. |
| Alternative condition | The assessor can do this step together with opening the event in one form under FR-30. |

#### FR-35 Free choice of action

The system allows every action at every level and does not calculate or suggest a level.

| Item | Description |
|---|---|
| Acceptance criteria | The system accepts all 3 actions with all 5 levels, which makes 15 combinations. |
| Expected condition | The assessor chooses the level and action by judgment. |
| Exception condition | The system does not warn or reject when a level and an action seem inconsistent. |
| Alternative condition | The assessor can use QIRA or another method outside the system and describe it in the reason. |

#### FR-36 Simultaneous first assessments

If two people make the first assessment at the same time, the system accepts the one saved first and shows that result to the other person, who can re-assess if the event is still in monitoring.

| Item | Description |
|---|---|
| Acceptance criteria | An event always has one first assessment, and it matches the person who saved first. |
| Expected condition | Two assessors open the form for the same event, and the first one saves successfully. |
| Exception condition | When the second person saves, the system does not accept it as the first assessment, shows the earlier result, and keeps the typed text. |
| Alternative condition | The second person can re-assess under FR-37 if the event is in monitoring. |

#### FR-37 Re-assessment

Assessors can re-assess only during monitoring, and the system keeps every result.

| Item | Description |
|---|---|
| Acceptance criteria | The new result becomes the latest level, and every earlier result still appears in the event. |
| Expected condition | The event is in monitoring. The assessor chooses a new level, action, and reason. |
| Exception condition | If the event is referred or has ended, the system rejects the re-assessment. |
| Alternative condition | The assessor can choose to refer the event or close monitoring as the action of the re-assessment. |

#### FR-38 Monitoring notes

Assessors can add monitoring notes during monitoring and after referral, and cannot change or delete the text of earlier notes.

| Item | Description |
|---|---|
| Acceptance criteria | A new note is added in time order with its author, and the system has no command to edit or delete the text. |
| Expected condition | The event is in monitoring or referred. The assessor writes a text and saves. |
| Exception condition | If the text is empty, or the event still awaits assessment or has ended, the system does not save. |
| Alternative condition | When an earlier note is wrong, the assessor adds a new note that corrects it. |

#### FR-39 Setting the new information mark

The system shows the new information mark when a report is linked after the latest assessment.

| Item | Description |
|---|---|
| Acceptance criteria | The mark appears as soon as a report is linked to an assessed event, and the item moves to the New information group. |
| Expected condition | The event is in monitoring or referred, and an assessor links a new report. |
| Exception condition | If the event has no assessment yet, the system does not set the mark, because the assessor will see the report during the first assessment. |
| Alternative condition | When several new reports arrive before an acknowledgment, the event has one mark. |

#### FR-40 Acknowledging new information

The new information mark disappears when an assessor acknowledges it or re-assesses the event. After referral, only acknowledgment is available.

| Item | Description |
|---|---|
| Acceptance criteria | The mark disappears after an acknowledgment or a re-assessment, and the history records the actor. |
| Expected condition | The event has the mark. The assessor reads the latest report and acknowledges it. |
| Exception condition | If another assessor has already acknowledged it, the system shows the latest state and does not record it again. |
| Alternative condition | The assessor can re-assess to clear the mark only while the event is in monitoring. |

#### FR-41 Escalation

An assessor can escalate an event to referred by entering a reason, and the system keeps the latest risk level.

| Item | Description |
|---|---|
| Acceptance criteria | The event changes to referred, the reason is recorded, and the latest level stays the same. |
| Expected condition | The event is in monitoring. The assessor enters a reason and confirms. |
| Exception condition | If the reason is empty or the event is not in monitoring, the system rejects the request, and the status stays the same. |
| Alternative condition | The assessor can refer the event through a re-assessment when the risk level has also changed. |

#### FR-42 Informing the investigation team

The system does not notify the disease investigation team of a referral. The assessor contacts the team outside the system.

| Item | Description |
|---|---|
| Acceptance criteria | A referral creates no notification on any channel, and the event appears on the Operation Manager's page. |
| Expected condition | The assessor refers the event successfully and contacts the team outside the system. |
| Exception condition | If the assessor does not contact the team, the system does not check or warn. |
| Alternative condition | An Operation Manager can open the search page to see referred events at any time. |

The 5 risk levels are very low, low, moderate, high, and very high. The 3 actions are monitor, refer to the disease investigation team, and close monitoring.

### 3.7 Closing monitoring

#### FR-43 Closing without a referral

An assessor can close an event in monitoring by entering a free-text reason.

| Item | Description |
|---|---|
| Acceptance criteria | The event changes to monitoring closed, leaves the inbox, and keeps its reason. |
| Expected condition | The event is in monitoring. The assessor enters a reason and confirms. |
| Exception condition | If the reason is empty, the system does not close the event. |
| Alternative condition | The assessor can choose to close monitoring during an assessment, and the text that the reporter sees is undecided under Q-05. |

#### FR-44 Closing after a referral

An assessor can close a referred event by choosing one of 4 investigation outcomes and writing a short summary.

| Item | Description |
|---|---|
| Acceptance criteria | A referred event can close when it has one investigation outcome and a summary. |
| Expected condition | The event is referred. The assessor learns the outcome from the team and records it. |
| Exception condition | If the outcome or summary is empty, the system does not close the event, and the status stays the same. |
| Alternative condition | If the team did not investigate, the assessor chooses the outcome not investigated. |

#### FR-45 Finished events

An event whose monitoring is closed cannot be reopened, and a confirmed new report on the same matter must open a new event.

| Item | Description |
|---|---|
| Acceptance criteria | The system has no command to reopen an event, and a new report cannot be linked to a finished event. |
| Expected condition | A new report on the same matter passes triage and verification, and the assessor opens a new event. |
| Exception condition | If a user calls a status change on a finished event directly, the system rejects it. |
| Alternative condition | The assessor can search for the earlier event to read it and mention it in a text field. |

#### FR-46 Changes after the end

After monitoring is closed, assessors can delete attachments and add files to the investigation outcome, and no other data can be edited.

| Item | Description |
|---|---|
| Acceptance criteria | After the end, an assessor can delete files and add files to the investigation outcome, and no other field has an edit button. |
| Expected condition | Monitoring is closed. The assessor manages the files, and the status does not change. |
| Exception condition | If a request edits other data, the system rejects it and keeps the old values. |
| Alternative condition | An event closed without a referral has no investigation outcome, so the assessor can only delete files. |

The 4 investigation outcomes are confirmed as an environmental disease, not an environmental disease, inconclusive, and not investigated. Renaming or merging hazard types and hazard agents also applies to closed events.

### 3.8 Attachments

#### FR-47 Where files can be attached

Users can optionally attach files to a report, a monitoring note, any risk assessment, and an investigation outcome.

| Item | Description |
|---|---|
| Acceptance criteria | Users can attach JPG, PNG, or PDF files of up to 10 MB at all 4 points and can save without a file. |
| Expected condition | The user has permission for the step and selects files before saving. |
| Exception condition | If the file type or size is not allowed, or more than 10 files are attached to an event at a time, the system does not accept the files and explains why. |
| Alternative condition | The user can add a link to a report when there is no file to attach. |

#### FR-48 Where files cannot be attached

The system has no attachment field for the escalation reason or for the closing reason of an event that was not referred.

| Item | Description |
|---|---|
| Acceptance criteria | The escalation form and the form for closing without a referral have no attachment field. |
| Expected condition | The assessor enters only a reason in these two forms. |
| Exception condition | If a request sends a file with either step, the system does not accept the file. |
| Alternative condition | The assessor first adds the document as a monitoring note and then escalates or closes the event. |

#### FR-49 Warning about patient data

Every attachment field shows a warning to mask data that identifies a patient before attaching, and the system does not check file content.

| Item | Description |
|---|---|
| Acceptance criteria | The attachment fields at all 4 points show the warning before the user selects a file. |
| Expected condition | The user reads the warning and masks the data before attaching the file. |
| Exception condition | If a file still contains patient data, the system does not detect it, and an assessor deletes the file under FR-50. |
| Alternative condition | The user can save without a file when the data cannot be masked. |

#### FR-50 Deleting an attachment

Any assessor can delete a file, even after the report closes or monitoring is closed. The system shows who deleted it and when, and does not show the file name.

| Item | Description |
|---|---|
| Acceptance criteria | After the deletion, no user can open the file, and the screen shows who deleted it and when, without the file name. |
| Expected condition | The assessor selects a file and confirms, and the system deletes the actual file. |
| Exception condition | If storage cannot delete the file, the system blocks access immediately and retries the deletion under TR-27. |
| Alternative condition | A reporter can delete a file in their own report until the report closes, because this is a report edit under FR-07. |

#### FR-51 Adding files later

Files can be added later only to the investigation outcome, and the system records this in the event timeline.

| Item | Description |
|---|---|
| Acceptance criteria | An assessor can add a file to a recorded investigation outcome, and the timeline shows who added it and when. |
| Expected condition | The event closed after a referral and has an outcome. The assessor selects a file and saves. |
| Exception condition | If an assessor tries to add a file to a saved note or assessment, the system rejects it. |
| Alternative condition | While the event has not ended, the assessor can add a file through a new monitoring note. |

#### FR-52 Permission to see event files

Operation Managers see the files of referred events, and reporters do not see event files.

| Item | Description |
|---|---|
| Acceptance criteria | An Operation Manager can open the files of a referred event, and a reporter cannot open event files. |
| Expected condition | The user chooses to open a file. The system checks the permission and sends the file. |
| Exception condition | If a user without permission opens the file address directly, the system does not send the file. |
| Alternative condition | The reporter reads the text of the event's closing summary. |

### 3.9 Hazard types and hazard agents

#### FR-53 Lists shared across the system

Both lists start empty, are shared across the system, and are independent of each other.

| Item | Description |
|---|---|
| Acceptance criteria | A newly installed system has two empty lists, and a value that one person adds is visible to every assessor. |
| Expected condition | The assessor selects a hazard type and still sees every hazard agent. |
| Exception condition | When a list is empty, the system says that it has no values and allows the first one to be added. |
| Alternative condition | The assessor can leave the hazard agent empty when it is unknown. |

#### FR-54 Suggesting similar values

When an assessor types, the system shows similar values first with the number of times each is used.

| Item | Description |
|---|---|
| Acceptance criteria | When the user types a word similar to an existing value, that value appears first with its usage count. |
| Expected condition | The assessor types and selects a value from the list. |
| Exception condition | If no value is similar, the system says so and shows the button to add a new value. |
| Alternative condition | The assessor can open the full list without typing. |

#### FR-55 Confirmation before adding a value

If an assessor adds a new value while similar values exist, the system asks for confirmation first and still allows the addition.

| Item | Description |
|---|---|
| Acceptance criteria | The system asks for confirmation every time a new value is similar to an existing one and adds it after the assessor confirms. |
| Expected condition | The assessor adds a new value while similar ones exist and sees them as choices. |
| Exception condition | If the assessor does not confirm, the system does not add the value. |
| Alternative condition | If no value is similar, the system adds the new one without asking. |

#### FR-56 Duplicate names in a list

The system rejects a name that matches an existing name in the same list character for character.

| Item | Description |
|---|---|
| Acceptance criteria | The system never has two values in the same list whose names match character for character. |
| Expected condition | An assessor or admin enters a name that is not yet in the list. |
| Exception condition | If the name is a duplicate, the system rejects it, including when two users add the same name at the same time. |
| Alternative condition | The same name can be in both the hazard type list and the hazard agent list, because the lists are separate. |

#### FR-57 Maintaining the lists

Admins can rename values, merge duplicates, and delete unused values. The page shows how many events use each value and which values may be duplicates.

| Item | Description |
|---|---|
| Acceptance criteria | An admin can rename, merge, and delete values and can see usage counts and possible duplicates. |
| Expected condition | The admin selects a value and an action, and the system updates the list. |
| Exception condition | If a value is in use, the system does not allow its deletion, and users with other roles cannot open this page. |
| Alternative condition | The admin can merge a value in use into another value when it is no longer wanted. |

#### FR-58 Effect of list changes

Renaming or merging a value applies to every event that uses it, and the system records the change.

| Item | Description |
|---|---|
| Acceptance criteria | After a rename or merge, every event that used the old value shows the new one, including finished events. |
| Expected condition | The admin confirms the change. The system updates every event and records the old and new names. |
| Exception condition | If the system cannot update any one event, it cancels the whole change. |
| Alternative condition | If an event has both of the merged hazard agents, it keeps only one. |

### 3.10 Search

#### FR-59 Search page for assessors

Assessors can search every item in every status, with an Events tab and a Reports tab, and the Events tab opens first.

| Item | Description |
|---|---|
| Acceptance criteria | An assessor can find items in every status, and the page opens on the Events tab. |
| Expected condition | The assessor opens the search page and can switch tabs. |
| Exception condition | If the user holds only the reporter or admin role, the system does not open this page. |
| Alternative condition | A reporter can see their own closed reports on the My reports page. |

#### FR-60 Search page for Operation Managers

Operation Managers see only referred events, including those closed after referral, and have no Reports tab.

| Item | Description |
|---|---|
| Acceptance criteria | The results contain only events that were referred, and there is no Reports tab. |
| Expected condition | The Operation Manager opens the page and sees events that are referred and events that closed after a referral. |
| Exception condition | If the user directly opens the address of an event that was never referred, the system says that the page was not found. |
| Alternative condition | A user who also holds the assessor role sees all items and both tabs. |

#### FR-61 How search terms match

One search term applies to both tabs. The system matches the literal text at any position and shows the number found on each tab.

| Item | Description |
|---|---|
| Acceptance criteria | A term in the middle of Thai text still finds the item, and the number on each tab matches the actual results. |
| Expected condition | The user types a term once and sees the counts for both tabs. |
| Exception condition | If nothing is found, the screen says so and lets the user clear the filters. Special characters in a term are treated as ordinary characters. |
| Alternative condition | The user can leave the term empty and use only the filters. |

#### FR-62 Fields that are searched

The system searches events by name, summary, hazard agent, and the headlines of linked reports, and searches reports by headline and news text.

| Item | Description |
|---|---|
| Acceptance criteria | The system finds items by every listed field and does not find items by words that are only in monitoring notes or reasons. |
| Expected condition | The user searches for a word in the name, summary, hazard agent, headline, or news text. |
| Exception condition | A word that is only in an unsearched field gives no result, and the system does not treat this as an error. |
| Alternative condition | The user can find an event through the headline of a linked report. |

#### FR-63 Event filters

The Events tab can filter by status, province, confirmation date, hazard type, latest level, and investigation outcome.

| Item | Description |
|---|---|
| Acceptance criteria | The results match every selected filter at the same time. |
| Expected condition | The user selects one or more filters, and the system shows only the items that match all of them. |
| Exception condition | If the start date is after the end date, the system asks the user to correct the date range. |
| Alternative condition | An event with several provinces appears when any one of them matches the filter. |

#### FR-64 Report filters

The Reports tab can filter by status, province, submission date, source type, and urgent mark. The source filter includes the value Opened by an assessor.

| Item | Description |
|---|---|
| Acceptance criteria | The results match every filter, and the value Opened by an assessor returns only reports that the system created. |
| Expected condition | The assessor opens the Reports tab and selects filters. |
| Exception condition | If the start date is after the end date, the system asks the user to correct the date range. |
| Alternative condition | The assessor can combine the filters with a search term. |

#### FR-65 Order and paging

The system shows the newest items first, 50 per page, and applies no date limit when the page first opens.

| Item | Description |
|---|---|
| Acceptance criteria | With 51 items, the first page shows the 50 newest and the second page shows 1. |
| Expected condition | The user opens the search page for the first time and sees every permitted item without a date range. |
| Exception condition | If the user opens a page number without results, the screen says that no items were found. |
| Alternative condition | The user can choose a date range to reduce the number of results. |

The system does not search monitoring notes, assessment reasons, or the text of investigation outcomes.

### 3.11 Summary page

#### FR-66 Access and printing of the summary page

Only assessors can open the summary page, and they can print it as a PDF.

| Item | Description |
|---|---|
| Acceptance criteria | An assessor can open the summary page, and the PDF has the same figures as the screen. |
| Expected condition | The assessor chooses a date range and prints or saves the page as a PDF. |
| Exception condition | If the user does not hold the assessor role, the system does not open this page. |
| Alternative condition | Executives without an account receive the PDF from an assessor outside the system. |

#### FR-67 Date range of the summary page

The page opens at the current month, and assessors can choose another month, a fiscal year, or a custom date range.

| Item | Description |
|---|---|
| Acceptance criteria | The page opens at the current month, and the figures change with the chosen range. |
| Expected condition | The assessor chooses a month or a fiscal year, which starts on 1 October and ends on 30 September. |
| Exception condition | If the start date is after the end date, the system asks the user to correct the date range. |
| Alternative condition | The assessor can set a custom start date and end date. |

#### FR-68 Dates used for counting

The system counts reports by submission date, counts events by confirmation date, and shows the current status of each item.

| Item | Description |
|---|---|
| Acceptance criteria | A report falls in a range by its submission date, and an event falls in a range by its confirmation date. |
| Expected condition | Items in the range appear with their status at the time when the page opens. |
| Exception condition | If a status changes after printing, the new figures may differ from the earlier PDF, and the system keeps no closed-period snapshot. |
| Alternative condition | A report and an event on the same matter can fall in different ranges when their dates differ. |

#### FR-69 Situation section

The situation section shows the number of events by status, latest risk level, hazard type, and province, with a note that one event can count in several provinces.

| Item | Description |
|---|---|
| Acceptance criteria | The counts by status add up to the number of events in the range, and the province table has its explanatory note. |
| Expected condition | The assessor opens the summary page and sees the counts in all 4 views. |
| Exception condition | If the range has no events, the system shows 0. |
| Alternative condition | Events without an assessment appear separately as having no risk level yet. |

#### FR-70 Open events today

The situation section shows the number of events whose monitoring is not closed as of today, regardless of the chosen date range.

| Item | Description |
|---|---|
| Acceptance criteria | The number of open events does not change when the assessor changes the date range. |
| Expected condition | The system counts events in every status before the end at the time when the page opens. |
| Exception condition | If nothing is open, the system shows 0. |
| Alternative condition | The assessor opens the inbox to see the items, because the figures on the summary page cannot be selected. |

#### FR-71 Results by source type

The work quality section shows report results by source type: received, pending, irrelevant, unconfirmed, and confirmed.

| Item | Description |
|---|---|
| Acceptance criteria | In each row, the number received equals the sum of the other 4 columns. |
| Expected condition | The assessor sees the rows for all 9 types and the row for reports opened by an assessor. |
| Exception condition | If a source type has no reports, its row shows 0 and no percentage. |
| Alternative condition | When a report is detached or reopened, the system counts it as pending according to its current status. |

#### FR-72 Reports opened by an assessor

Reports that the system created appear in a separate row named Opened by an assessor and are excluded from the proportions of the 9 types.

| Item | Description |
|---|---|
| Acceptance criteria | Reports that the system created are in a separate row and do not change the proportions of the 9 types. |
| Expected condition | An assessor opens an event directly, and the separate row increases by 1. |
| Exception condition | The system does not count this report again under the source type that was chosen. |
| Alternative condition | An event opened directly still counts in the situation section as usual. |

#### FR-73 Percentages and actual counts

Every percentage shows its actual counts, such as 4/8.

| Item | Description |
|---|---|
| Acceptance criteria | Every percentage shows its numerator and denominator and matches its formula. |
| Expected condition | The denominator is greater than 0, and the system shows the percentage with the counts, such as 4/8. |
| Exception condition | If the denominator is 0, the system shows the counts as 0/0 and shows no percentage. |
| Alternative condition | Readers can use the actual counts to interpret the figure when there is little data. |

The indicator formulas are as follows.

| Indicator | Numerator | Denominator |
|---|---|---|
| Proportion of urgent reports confirmed | The number of urgent reports closed as confirmed | The number of urgent reports with verification complete, meaning closed as confirmed or unconfirmed |
| Referral PPV | The number of events whose outcome confirms an environmental disease | The number of events whose outcome is confirmed, not an environmental disease, or inconclusive, excluding events that were not investigated |

The summary page shows the counts of all 4 investigation outcomes with the PPV. The system does not keep closed-period snapshots, so past figures can change as items progress.

### 3.12 Accounts and history

#### FR-74 Creating an account

An admin creates an account by entering the first name, last name, agency, email address, and roles, and then copies the password link and sends it personally.

| Item | Description |
|---|---|
| Acceptance criteria | A new account has complete data, and its password link works once within 72 hours. |
| Expected condition | The admin enters the data, copies the link, and sends it to the user personally. |
| Exception condition | If the email address is a duplicate or a required field is empty, the system does not create the account. An expired or used link does not open. |
| Alternative condition | When a user forgets the password or the link expires, an admin issues a new link. |

#### FR-75 Deactivating an account

Admins can deactivate and reactivate accounts. The system has no account deletion and no sign-up page.

| Item | Description |
|---|---|
| Acceptance criteria | A deactivated account cannot log in and can log in again after it is reactivated. |
| Expected condition | The admin selects an account and confirms, and the system records the change. |
| Exception condition | If a user tries to delete an account or sign up, the system offers no such command. |
| Alternative condition | Open sessions end immediately on deactivation, as proposed in A-05. |

#### FR-76 Last admin

The system rejects any action that would leave no active admin.

| Item | Description |
|---|---|
| Acceptance criteria | The system always has at least one active admin. |
| Expected condition | When there is more than one admin, one of them can be deactivated or lose the role. |
| Exception condition | If only one remains, the system rejects the deactivation or role removal and explains why, including when two people act at the same time. |
| Alternative condition | An admin first gives the role to another account and can then deactivate the earlier one. |

#### FR-77 Name of a deactivated account

The name of a deactivated account still appears in earlier reports, notes, and history.

| Item | Description |
|---|---|
| Acceptance criteria | Earlier reports, notes, and history still show the actor's name after the account is deactivated. |
| Expected condition | An admin deactivates the account, and its open items continue as usual. |
| Exception condition | If an account is deactivated, the system does not delete or hide its name in earlier data. |
| Alternative condition | After reactivation, the user sees their earlier reports again. |

#### FR-78 Event timeline

The event timeline shows every step of the event and its linked reports with the actor and time, and users cannot change or delete it.

| Item | Description |
|---|---|
| Acceptance criteria | Every status change, decision, and linking or detachment has one entry with its actor and time. |
| Expected condition | A permitted user opens the event page and sees the steps of the event and its linked reports in time order. |
| Exception condition | If a user tries to change or delete an entry, the system rejects it. |
| Alternative condition | A report without an event shows its own sequence of work on the report page. |

#### FR-79 Admin history

The system records admin changes to accounts, roles, and the lists of hazard types and hazard agents.

| Item | Description |
|---|---|
| Acceptance criteria | Every account creation, deactivation, reactivation, role change, link issue, and list change has a history entry. |
| Expected condition | The admin saves a change, and the system writes the history with it. |
| Exception condition | If the system cannot write the history, it cancels the change. The history never contains a password or token. |
| Alternative condition | Viewing a screen creates no history. |

### 3.13 Showing long text

#### FR-80 Showing paragraphs

Every free-text field shows paragraphs as the user typed them.

| Item | Description |
|---|---|
| Acceptance criteria | A text with several paragraphs shows the same line breaks that the user typed. |
| Expected condition | The user saves a text with several paragraphs, and the system shows it unchanged. |
| Exception condition | If the text contains HTML code, the system shows it as characters and does not run it. |
| Alternative condition | A text with one paragraph appears as usual. |

#### FR-81 Folding long text

Text longer than 280 characters shows its first 3 lines with a Read more button, which changes to Show less after it is pressed.

| Item | Description |
|---|---|
| Acceptance criteria | A text of 280 characters appears in full, and a text of 281 characters shows 3 lines with a button. |
| Expected condition | The user selects Read more to see the full text and Show less to fold it. |
| Exception condition | The closing summary is not folded, as FR-82 describes. |
| Alternative condition | A text below the limit has no button. |

#### FR-82 Showing the closing summary

The closing summary always appears in full, while the same text in the event timeline is still folded as usual.

| Item | Description |
|---|---|
| Acceptance criteria | A closing summary longer than 280 characters appears in full without a fold button. |
| Expected condition | A permitted user opens a finished event and can read the summary immediately. |
| Exception condition | When an event closes directly during an assessment, the reporter sees only the status until Q-05 is decided. |
| Alternative condition | The same text in the event timeline can be folded and unfolded under FR-81. |

#### FR-83 Headline as the title

A report's headline is its title wherever the system refers to the report.

| Item | Description |
|---|---|
| Acceptance criteria | The inbox, report page, My reports, event form, and list of linked reports all show the same headline. |
| Expected condition | The user enters the headline at submission, and the system uses it on every page. |
| Exception condition | If the headline is empty, the system does not accept the report, as FR-02 describes. |
| Alternative condition | When a user edits the headline before the report closes, every page shows the new one. |

## 4. Permissions by role

| Data or action | Reporter | Assessor | Operation Manager | Admin |
|---|---|---|---|---|
| Submit a report | Yes | Yes | No | No |
| View reports | Own reports only | All reports | Only reports linked to referred events | No |
| Edit a report before it closes | Own reports only | All reports | No | No |
| Triage, verify, detach, and reopen reports | No | Yes | No | No |
| View event status and closing summary | Only events linked to own reports | All events | Only referred events | No |
| View event levels, assessment reasons, notes, and files | No | All events | Only referred events | No |
| Open, assess, monitor, refer, and close events | No | Yes | No | No |
| Search past items | No | All items | Only referred events | No |
| Open the summary page | No | Yes | No | No |
| Add hazard types and hazard agents | No | Yes | No | No |
| Rename, merge, and delete hazard types and hazard agents | No | No | No | Yes |
| Manage accounts and roles | No | No | No | Yes |

When an assessor closes monitoring directly during an assessment, the text that the reporter sees is undecided under Q-05.

## 5. Non-functional requirements

Requirements for security, backups, and performance are in the [technical requirement document](02-technical-requirements.en.md).

## 6. Use case diagram

This diagram shows what each role can do in the system. A solid line connects a role to a task that the role can do. A dashed line with the word extend connects an optional task, which happens only in some cases, to its main task.

![The use case diagram shows the tasks of reporters, assessors, Operation Managers, and admins](diagrams/use-case.en.drawio.png)

An Operation Manager can view and search only referred events. Users in every role must log in before any task in the diagram. Section 4 lists the full permissions.

## 7. Class diagram

This diagram shows what the system stores, what each item can do, and how the items relate. The rules come from the FR items in section 3. The class, attribute, and method names are proposals that the development team can change.

![The class diagram shows the 11 classes of the system and their relationships](diagrams/class-diagram.drawio.png)

The numbers at the ends of a line give the allowed counts. For example, one event has at least one report, and one report links to at most one event. A filled diamond shows that an item exists only with its owner. The hollow diamond shows that a report can be detached from an event.

| Class | What the class represents |
|---|---|
| `User` | This class represents one user account, which can hold several roles. |
| `Report` | This class represents one report, with its triage, verification, linking, detaching, and reopening. |
| `Event` | This class represents one event, with its assessment, monitoring, referral, and closing. |
| `RiskAssessment` | This class represents one risk assessment, with its level, action, and reason. |
| `MonitoringNote` | This class represents one monitoring note. |
| `InvestigationOutcome` | This class represents the investigation outcome of a referred event, and each event has at most one. |
| `Attachment` | This class represents one file, which belongs to exactly one report, assessment, monitoring note, or investigation outcome. |
| `HazardType` | This class represents one hazard type in the list that admins maintain. |
| `HazardAgent` | This class represents one hazard agent in the list that admins maintain. |
| `Province` | This class represents one province that a report or an event refers to. |
| `ActivityEntry` | This class represents one history entry, with the person who acted and the time. |

The [backend schema document](05-backend-schema.en.md) describes the database tables that store the data of these classes.
