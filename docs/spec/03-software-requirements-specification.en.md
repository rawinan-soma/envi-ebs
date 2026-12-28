# Envi-EBS software requirement specification

This document describes the system's behavior item by item for the development and test teams to share. The Thai version is [03-software-requirements-specification.th.md](03-software-requirements-specification.th.md).

All terms follow the [GLOSSARY](../../GLOSSARY.md). Items without a label are agreed. Items that cite an A code are proposals awaiting confirmation, and items that cite a Q code are undecided. Both lists are at the end of the [project requirements document](01-project-requirements.en.md).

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

### 3.1 Submitting and editing reports

| ID | Requirement |
|---|---|
| FR-01 | Reporters and assessors can submit reports after login. |
| FR-02 | The system requires the reported date and time, the province, the headline, and the source type. It fills in the current time as the reported time first. |
| FR-03 | Users can optionally enter the news text or details, district, subdistrict, occurrence date and time, number affected, number of deaths, links, and attachments. |
| FR-04 | Users can enter an occurrence date without a time and can enter several links, one per line. |
| FR-05 | The system shows an empty count as unknown and keeps it separate from 0. |
| FR-06 | Users choose one source type from a fixed list of 9 values and must add text when they choose Other. |
| FR-07 | Reporters can edit their own reports, and assessors can edit every report, until the report closes. |
| FR-08 | The system keeps the previous values every time a report is edited. |

The 9 source types are public health officer, other government agency, business establishment, member of the public or community leader, press, social media, hotline or complaint system, IHR or foreign source, and other.

### 3.2 Urgent reports

| ID | Requirement |
|---|---|
| FR-09 | Reporters can set the urgent mark when they submit, and assessors can set or remove it until verification is complete. |
| FR-10 | The system shows the list of 5 serious hazards as guidance beside the urgent box and states that it is an AI proposal that no expert has reviewed. |
| FR-11 | The urgent mark affects only the order in the inbox, and an urgent report must still pass verification. |

The 5 serious hazards are radiation that leaks or a lost radiation source, an explosion, fire, or chemical leak at a business establishment, chemicals or oil entering a water source, toxic gas in a community with several people affected, and an event that meets IHR Annex 2.

### 3.3 Inbox

| ID | Requirement |
|---|---|
| FR-12 | The inbox combines reports that are not closed and events whose monitoring is not closed in one list. |
| FR-13 | The inbox has the 6 groups in the table below, and each item appears only in the first group that matches. |
| FR-14 | The item that has waited longest comes first in each group, and every item shows its age. |
| FR-15 | The system counts a report's age from the reported time, the age of an event awaiting assessment from its opening date, and the age of other events from the latest activity. |
| FR-16 | Color shows only the group of an item, and the status name always appears with it. |

| Order | Group | Items in the group | Color |
|---|---|---|---|
| 1 | Urgent | Urgent reports that await triage or verification | Red |
| 2 | Awaiting risk assessment | Events without a first assessment result | Red orange |
| 3 | New information | Events with the new information mark | Orange |
| 4 | Awaiting verification | Normal reports that await verification | Yellow |
| 5 | Awaiting triage | Normal reports that await triage | Light green |
| 6 | Being monitored | Events that are in monitoring or referred | Gray |

### 3.4 Triage, verification, and correcting mistakes

| ID | Requirement |
|---|---|
| FR-17 | Assessors can triage and verify every report without writing a reason. |
| FR-18 | When an assessor links a report to an existing event, the system shows events in the same province first and does not show events whose monitoring is closed. |
| FR-19 | An assessor can detach a report from an event until monitoring is closed, and the report returns to awaiting verification. |
| FR-20 | The system does not allow the last report of an event to be detached and shows a message that explains why. |
| FR-21 | Detaching a report affects the event data as proposed in A-02. |
| FR-22 | An assessor can reopen a report that was closed as irrelevant or unconfirmed, and the resulting status is as proposed in A-01. |
| FR-23 | The system records the actor and the time when a report is detached or reopened. |

### 3.5 Opening and editing events

| ID | Requirement |
|---|---|
| FR-24 | An assessor can open an event from a report that awaits verification or open one directly without a report. |
| FR-25 | When an assessor opens an event directly, the system creates one source report from the same fields and marks it as opened by an assessor. |
| FR-26 | The system requires a name, a summary, one hazard type, and at least one province. |
| FR-27 | Assessors can optionally enter the district, subdistrict, start date or first onset date, number of patients, number of deaths, several hazard agents, several exposure media, the pollution source, and the measures taken. |
| FR-28 | The system fills in the area, occurrence date, number of patients, and number of deaths from the source report once before the event is created, and the assessor can edit them. |
| FR-29 | The assessor writes the event summary, starting from an empty field. |
| FR-30 | An assessor can open an event and make the first assessment in a single form, or save the event without an assessment. |
| FR-31 | Any assessor can edit the event data until monitoring is closed, and the system keeps the previous values. |
| FR-32 | The system records the confirmation date from the date when the source report was verified, or from the creation date when an assessor opened the event directly. |
| FR-33 | The event page shows the files and links from all linked reports together. |

### 3.6 Risk assessment and monitoring

| ID | Requirement |
|---|---|
| FR-34 | Any assessor can make the first assessment and must choose one of 5 levels, choose one of 3 actions, and write a reason that includes the method used. |
| FR-35 | The system allows every action at every level and does not calculate or suggest a level. |
| FR-36 | If two people make the first assessment at the same time, the system accepts the one saved first and shows that result to the other person, who can re-assess if the event is still in monitoring. |
| FR-37 | Assessors can re-assess only during monitoring, and the system keeps every result. |
| FR-38 | Assessors can add monitoring notes during monitoring and after referral, and cannot change or delete the text of earlier notes. |
| FR-39 | The system shows the new information mark when a report is linked after the latest assessment. |
| FR-40 | The new information mark disappears when an assessor acknowledges it or re-assesses the event. After referral, only acknowledgment is available. |
| FR-41 | An assessor can escalate an event to referred by entering a reason, and the system keeps the latest risk level. |
| FR-42 | The system does not notify the disease investigation team of a referral. The assessor contacts the team outside the system. |

The 5 risk levels are very low, low, moderate, high, and very high. The 3 actions are monitor, refer to the disease investigation team, and close monitoring.

### 3.7 Closing monitoring

| ID | Requirement |
|---|---|
| FR-43 | An assessor can close an event in monitoring by entering a free-text reason. |
| FR-44 | An assessor can close a referred event by choosing one of 4 investigation outcomes and writing a short summary. |
| FR-45 | An event whose monitoring is closed cannot be reopened, and a confirmed new report on the same matter must open a new event. |
| FR-46 | After monitoring is closed, assessors can delete attachments and add files to the investigation outcome, and no other data can be edited. |

The 4 investigation outcomes are confirmed as an environmental disease, not an environmental disease, inconclusive, and not investigated. Renaming or merging hazard types and hazard agents also applies to closed events.

### 3.8 Attachments

| ID | Requirement |
|---|---|
| FR-47 | Users can optionally attach files to a report, a monitoring note, any risk assessment, and an investigation outcome. |
| FR-48 | The system has no attachment field for the escalation reason or for the closing reason of an event that was not referred. |
| FR-49 | Every attachment field shows a warning to mask data that identifies a patient before attaching, and the system does not check file content. |
| FR-50 | Any assessor can delete a file, even after the report closes or monitoring is closed. The system shows who deleted it and when, and does not show the file name. |
| FR-51 | Files can be added later only to the investigation outcome, and the system records this in the event timeline. |
| FR-52 | Operation Managers see the files of referred events, and reporters do not see event files. |

### 3.9 Hazard types and hazard agents

| ID | Requirement |
|---|---|
| FR-53 | Both lists start empty, are shared across the system, and are independent of each other. |
| FR-54 | When an assessor types, the system shows similar values first with the number of times each is used. |
| FR-55 | If an assessor adds a new value while similar values exist, the system asks for confirmation first and still allows the addition. |
| FR-56 | The system rejects a name that matches an existing name in the same list character for character. |
| FR-57 | Admins can rename values, merge duplicates, and delete unused values. The page shows how many events use each value and which values may be duplicates. |
| FR-58 | Renaming or merging a value applies to every event that uses it, and the system records the change. |

### 3.10 Search

| ID | Requirement |
|---|---|
| FR-59 | Assessors can search every item in every status, with an Events tab and a Reports tab, and the Events tab opens first. |
| FR-60 | Operation Managers see only referred events, including those closed after referral, and have no Reports tab. |
| FR-61 | One search term applies to both tabs. The system matches the literal text at any position and shows the number found on each tab. |
| FR-62 | The system searches events by name, summary, hazard agent, and the headlines of linked reports, and searches reports by headline and news text. |
| FR-63 | The Events tab can filter by status, province, confirmation date, hazard type, latest level, and investigation outcome. |
| FR-64 | The Reports tab can filter by status, province, submission date, source type, and urgent mark. The source filter includes the value Opened by an assessor. |
| FR-65 | The system shows the newest items first, 50 per page, and applies no date limit when the page first opens. |

The system does not search monitoring notes, assessment reasons, or the text of investigation outcomes.

### 3.11 Summary page

| ID | Requirement |
|---|---|
| FR-66 | Only assessors can open the summary page, and they can print it as a PDF. |
| FR-67 | The page opens at the current month, and assessors can choose another month, a fiscal year, or a custom date range. |
| FR-68 | The system counts reports by submission date, counts events by confirmation date, and shows the current status of each item. |
| FR-69 | The situation section shows the number of events by status, latest risk level, hazard type, and province, with a note that one event can count in several provinces. |
| FR-70 | The situation section shows the number of events whose monitoring is not closed as of today, regardless of the chosen date range. |
| FR-71 | The work quality section shows report results by source type: received, pending, irrelevant, unconfirmed, and confirmed. |
| FR-72 | Reports that the system created appear in a separate row named Opened by an assessor and are excluded from the proportions of the 9 types. |
| FR-73 | Every percentage shows its actual counts, such as 4/8. |

The indicator formulas are as follows.

| Indicator | Numerator | Denominator |
|---|---|---|
| Proportion of urgent reports confirmed | The number of urgent reports closed as confirmed | The number of urgent reports with verification complete, meaning closed as confirmed or unconfirmed |
| Referral PPV | The number of events whose outcome confirms an environmental disease | The number of events whose outcome is confirmed, not an environmental disease, or inconclusive, excluding events that were not investigated |

The summary page shows the counts of all 4 investigation outcomes with the PPV. The system does not keep closed-period snapshots, so past figures can change as items progress.

### 3.12 Accounts and history

| ID | Requirement |
|---|---|
| FR-74 | An admin creates an account by entering the first name, last name, agency, email address, and roles, and then copies the password link and sends it personally. |
| FR-75 | Admins can deactivate and reactivate accounts. The system has no account deletion and no sign-up page. |
| FR-76 | The system rejects any action that would leave no active admin. |
| FR-77 | The name of a deactivated account still appears in earlier reports, notes, and history. |
| FR-78 | The event timeline shows every step of the event and its linked reports with the actor and time, and users cannot change or delete it. |
| FR-79 | The system records admin changes to accounts, roles, and the lists of hazard types and hazard agents. |

### 3.13 Showing long text

| ID | Requirement |
|---|---|
| FR-80 | Every free-text field shows paragraphs as the user typed them. |
| FR-81 | Text longer than 280 characters shows its first 3 lines with a Read more button, which changes to Show less after it is pressed. |
| FR-82 | The closing summary always appears in full, while the same text in the event timeline is still folded as usual. |
| FR-83 | A report's headline is its title wherever the system refers to the report. |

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

## 6. Acceptance criteria for the new rules

- When an event has 2 reports and its monitoring is not closed, an assessor can detach 1 report. That report returns to awaiting verification, and the event keeps 1 report.
- When an event has 1 report, the system rejects the detachment, and all data stays the same.
- When monitoring is closed, the system rejects the detachment of any report.
- When two assessors each detach a different report from an event with 2 reports at the same time, the system accepts only the one saved first.
- When an assessor reopens a report closed as irrelevant or unconfirmed, the report appears in the inbox again, and the history shows who reopened it and when.
- When a reporter calls the detach or reopen action directly, the system rejects the request.
