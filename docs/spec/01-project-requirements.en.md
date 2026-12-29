# Envi-EBS project requirements document

This document explains what Envi-EBS is for, who uses it, and what the first release does. The Thai version is [01-project-requirements.th.md](01-project-requirements.th.md).

The content comes from the [decision map](https://github.com/rawinan-soma/envi-ebs/issues/1), its closed tickets, the [GLOSSARY](../../GLOSSARY.md), and the three ADRs as of 28 December 2026. Content without a label is agreed by the system owner. Proposals that are not yet confirmed carry an A code, and undecided matters carry a Q code. Both lists are at the end of this document.

## 1. Background and problem

Information about diseases from the environment and pollution arrives from many sources, such as health officers, the public, the press, and social media. The surveillance team needs one place to receive, triage, verify, and assess this information, and to decide whether to monitor an event or refer it to the disease investigation team.

Envi-EBS is an event-based surveillance system that does this work. It is completely separate from M-EBS, and assessors decide outside the system whether to notify M-EBS.

## 2. Goals

| ID | Goal | How the team sees that the goal is met |
|---|---|---|
| G-01 | The team receives and handles information from every source in one system. | Every report has a status and a history of who did what and when. |
| G-02 | Assessors see what to work on first without relying on notifications. | The inbox groups work by urgency and shows the age of every item. |
| G-03 | The system holds only events that are verified as real. | Every event has at least one source report. |
| G-04 | Executives see the situation, and the team sees the quality of its own work. | Assessors can open the summary page and print it as a PDF for executives. |
| G-05 | Users enter little data, and the system is easy to maintain. | Forms require only the necessary fields, and the system runs as a single app. |

The system owner has not set a numeric target for any indicator.

## 3. Users

| Role | Work in the system |
|---|---|
| Reporter | A reporter submits reports, edits their own reports before the reports close, and looks up the results. |
| Assessor | An assessor triages, verifies, opens events, assesses risk, monitors, refers, and closes monitoring for any item nationwide. |
| Operation Manager | An Operation Manager sees every part of referred events and cannot change any data. |
| Admin | An admin manages accounts, roles, and the lists of hazard types and hazard agents, and does not see reports or events. |

One user can hold several roles and receives the combined permissions of all of them. Executives have no account and receive the summary page as a PDF from an assessor.

## 4. Hazard scope

The system accepts matters in which pollution affects or may affect the health of the public. The boundary depends on who is affected. A matter that affects a community is in scope even when a factory causes it. A matter in which only employees fall ill from their work is out of scope.

[ADR 0001](../adr/0001-scope-excludes-occupational-disease.md) sets eight categories: chemicals and hazardous substances, heavy metals, air pollution, water pollution, waste and soil pollution, radiation, mineral dust that reaches communities, and physical factors from a pollution source. It adds three cases: natural heat or heat stroke, pollution that follows a natural disaster, and chemicals in food. Assessors use this scope only during triage.

## 5. Requirements for the first release

| ID | Requirement | Source |
|---|---|---|
| R-01 | A logged-in user can submit a report, and each report has one source. | [issue 5](https://github.com/rawinan-soma/envi-ebs/issues/5), [issue 23](https://github.com/rawinan-soma/envi-ebs/issues/23) |
| R-02 | Reporters and assessors can mark a report as urgent so that it rises to the top of the inbox. | [issue 3](https://github.com/rawinan-soma/envi-ebs/issues/3), [issue 17](https://github.com/rawinan-soma/envi-ebs/issues/17) |
| R-03 | Assessors do every step from a single inbox that is ordered by urgency. | [issue 18](https://github.com/rawinan-soma/envi-ebs/issues/18), [issue 22](https://github.com/rawinan-soma/envi-ebs/issues/22) |
| R-04 | Every report passes triage and verification before it becomes an event. | [issue 3](https://github.com/rawinan-soma/envi-ebs/issues/3) |
| R-05 | An assessor can detach a report from the wrong event until monitoring is closed, and the event must keep at least one report. | The system owner decided this on 28 December 2026. |
| R-06 | An assessor can reopen a report that was closed by mistake, and the system records the reopening. | The system owner decided this on 28 December 2026. |
| R-07 | Any assessor can assess risk by choosing a level and an action and giving a reason. | [issue 17](https://github.com/rawinan-soma/envi-ebs/issues/17), [issue 22](https://github.com/rawinan-soma/envi-ebs/issues/22) |
| R-08 | Assessors can monitor an event with monitoring notes, re-assess it, and escalate it. | [issue 8](https://github.com/rawinan-soma/envi-ebs/issues/8) |
| R-09 | An assessor records the investigation outcome before closing a referred event. | [issue 2](https://github.com/rawinan-soma/envi-ebs/issues/2) |
| R-10 | Users can attach images or PDFs at defined points, and the files must not identify a patient. | [issue 25](https://github.com/rawinan-soma/envi-ebs/issues/25) |
| R-11 | Assessors can add hazard types and hazard agents, and admins maintain these lists. | [issue 21](https://github.com/rawinan-soma/envi-ebs/issues/21) |
| R-12 | Assessors and Operation Managers can search past items within their permissions. | [issue 24](https://github.com/rawinan-soma/envi-ebs/issues/24) |
| R-13 | Assessors can open the summary page for a date range and print it as a PDF. | [issue 19](https://github.com/rawinan-soma/envi-ebs/issues/19) |
| R-14 | The system records the actor, the action, and the time of every step without extra input from users. | [issue 9](https://github.com/rawinan-soma/envi-ebs/issues/9), [issue 22](https://github.com/rawinan-soma/envi-ebs/issues/22) |
| R-15 | Admins can create, deactivate, and reactivate accounts, and cannot delete them. | [issue 9](https://github.com/rawinan-soma/envi-ebs/issues/9), [issue 20](https://github.com/rawinan-soma/envi-ebs/issues/20) |

## 6. What the first release does not do

- The system does not accept reports directly from the public, because a channel without login adds spam, PDPA, and triage work.
- The system does not import news or social media automatically, so users enter the information themselves.
- The system has no deadlines and sends no notifications on any channel, so users must open the system to see their work.
- The system does not calculate a risk level or enforce QIRA, because assessors choose their own assessment method.
- The system does not manage disease investigations, such as teams, missions, and laboratory results, because investigations happen outside it.
- The system does not record work handed on to provincial operation units, because outside agencies have no accounts.
- The system does not connect to M-EBS, record notifications to M-EBS, or use the DCIR or SME criteria.
- The system has no Excel or CSV export, map, or trend chart in this release.

## 7. Constraints and accepted risks

- The team designs the system for 50 to 500 reports per month, because the real volume is unknown.
- The system does not warn about waiting items, so assessors must open the inbox regularly.
- The system does not prompt anyone to notify M-EBS, so a serious event may not reach M-EBS if the assessor does not report it.
- Statistics by hazard type are only as reliable as the admin's merging of duplicates, because the list starts empty and assessors name the values.
- The pilot uses real data on a personal Proxmox machine. If the whole machine fails, up to about one week of data can be lost, as [ADR 0003](../adr/0003-pilot-with-real-data-on-personal-proxmox.md) records.

The list of serious hazards shown as guidance for urgent reports and the nine source types are AI proposals that the system owner chose to use. No expert has reviewed them.

## 8. Undecided matters

| ID | Matter | Effect on the first release |
|---|---|---|
| Q-01 | The system owner has not set when or under what condition the pilot ends, or where the system moves next. | Development can start, and every part of the system must be portable. |
| Q-02 | The system owner has not set when Google Authenticator arrives or which roles must use it. | The first release uses an email address and a password. |
| Q-03 | The system owner has not set how the system expands to several agencies, such as regional or provincial offices. | The system stores provinces and agencies and does not yet filter access by area. |
| Q-04 | The system owner has not set how to handle high volume during PM2.5 season. | The first release has no work assignment and no help with finding duplicate reports. |
| Q-05 | It is undecided which text a reporter sees when an assessor closes monitoring directly during an assessment. Reporters may see the closing summary but not the assessment reason, and in this case both are the same text. | Until this is decided, the system shows only the status to the reporter in this case. |
| Q-06 | The system owner agreed to limit wrong password attempts and has not set the number of attempts or the waiting time. | The team makes these values configurable at deployment. |

## 9. Proposals awaiting confirmation

These proposals fill in details that the earlier decisions do not specify. The system owner can change any of them.

| ID | Proposal |
|---|---|
| A-01 | A report closed as irrelevant returns to awaiting triage, and a report closed as unconfirmed returns to awaiting verification. The urgent mark stays as it was. A report closed as confirmed is returned by detaching it from its event. |
| A-02 | Detaching a report does not change the event's data, confirmation date, or new information mark. An assessor edits the event data if needed. |
| A-03 | When an assessor opens an event directly with several provinces, the report that the system creates uses the first province. |
| A-04 | After login, an assessor lands on the inbox, an Operation Manager on the search page, a reporter on My reports, and an admin on the accounts page. A user with several roles gets the first match in this order. |
| A-05 | Deactivating an account ends all of its sessions immediately, and issuing a new password link disables the previous link. |
| A-06 | When an assessor deletes an attachment, the system also clears the file name from the database, because the name may contain a patient's name. |
| A-07 | Details of each FR that the earlier agreements do not specify, such as rejecting a request, keeping typed text, and showing 0/0, follow the [software requirement specification](03-software-requirements-specification.en.md). |

## 10. Related documents

- The [technical requirement document](02-technical-requirements.en.md) explains the technology, deployment, security, and backups.
- The [software requirement specification](03-software-requirements-specification.en.md) explains the system's behavior item by item.
- The [app flow document](04-app-flow.en.md) explains the screens and the steps for each role.
- The [backend schema document](05-backend-schema.en.md) explains the tables, relationships, and database rules.
