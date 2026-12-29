# Envi-EBS backend schema document

This document describes the tables, relationships, and rules that the PostgreSQL database must keep. The Thai version is [05-backend-schema.th.md](05-backend-schema.th.md).

The business rules come from the agreed items in the [software requirement specification](03-software-requirements-specification.en.md). Table names, column names, data types, and indexes are proposals that the development team can adjust. A and Q codes refer to the [project requirements document](01-project-requirements.en.md).

Every diagram in this document is a `.drawio.png` file that draw.io can open and edit.

## 1. Table relationships

This diagram shows how the main tables relate. A circle at the end of a line means that zero is allowed, a bar means one, and a three-pronged end means many.

![The diagram shows how the main tables relate](diagrams/er-overview.drawio.png)

The `login_throttles` table has no foreign key, so this diagram leaves it out. Columns that store the person who acted, such as `opened_by` and `assessed_by`, refer to `users`, and the diagram omits those lines to stay readable.

The diagram shows that an event can have zero reports, because a foreign key cannot enforce a minimum count. The app keeps the rule of at least one report, as section 5 describes.

## 2. Fixed values

| Type | Database values and meanings |
|---|---|
| `role` | `reporter` is a reporter, `assessor` is an assessor, `operation_manager` is an Operation Manager, and `admin` is an admin. |
| `report_status` | `awaiting_triage` is awaiting triage, `awaiting_verification` is awaiting verification, `closed_irrelevant` is closed as irrelevant, `closed_unconfirmed` is closed as unconfirmed, and `closed_confirmed` is closed as confirmed. |
| `event_status` | `assessing` is under risk assessment, `monitoring` is monitoring, `referred` is referred, and `closed` is monitoring closed. |
| `source_type` | `health_officer` is a public health officer, `other_agency` is another government agency, `business` is a business establishment, `public` is a member of the public or community leader, `press` is the press, `social_media` is social media, `hotline` is a hotline or complaint system, `ihr_foreign` is IHR or a foreign source, and `other` is any other source. |
| `risk_level` | `very_low` is very low, `low` is low, `moderate` is moderate, `high` is high, and `very_high` is very high. |
| `assessment_action` | `monitor` is monitor, `refer` is refer to the disease investigation team, and `close` is close monitoring. |
| `exposure_medium` | `air` is air, `water` is water, `soil` is soil, and `food` is food. |
| `investigation_result` | `confirmed` is confirmed as an environmental disease, `not_environmental` is not an environmental disease, `inconclusive` is inconclusive, and `not_investigated` is not investigated. |

## 3. Account tables

This diagram shows the columns of the account tables. PK marks a primary key, and FK marks a foreign key.

![The diagram shows the columns of the account tables](diagrams/er-accounts.drawio.png)

### `users`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | uuid | No | This column is the primary key. |
| `email` | text | No | Users log in with this address. The value is stored in lowercase and is unique. |
| `first_name` | text | No | This column stores the user's first name. |
| `last_name` | text | No | This column stores the user's last name. |
| `agency` | text | No | This column stores the agency and prepares for Q-03. |
| `password_hash` | text | Yes | An empty value shows that the user has not set a password. |
| `deactivated_at` | timestamptz | Yes | An empty value shows that the account is active. |
| `created_at` | timestamptz | No | This column stores the time when the account was created. |

### `user_roles`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `user_id` | uuid | No | This column refers to `users` and is part of the primary key. |
| `role` | role | No | This column stores the role and is part of the primary key. |

### `password_links`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | uuid | No | This column is the primary key. |
| `user_id` | uuid | No | This column refers to the user who will set the password. |
| `token_hash` | text | No | The system stores only the hash of the token, and the value is unique. |
| `created_by` | uuid | No | This column refers to the admin who issued the link. |
| `expires_at` | timestamptz | No | The link expires 72 hours after it is created. |
| `used_at` | timestamptz | Yes | This column has a value after the user sets a password. |
| `revoked_at` | timestamptz | Yes | This column has a value when a new link replaces this one, as in A-05. |

### `sessions`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | uuid | No | This column is the primary key. |
| `user_id` | uuid | No | This column refers to the owner of the session. |
| `token_hash` | text | No | The system stores only the hash of the token, and the value is unique. |
| `created_at` | timestamptz | No | The session expires 7 days after this time. |
| `last_used_at` | timestamptz | No | The session expires when 8 hours pass after this time. |

### `login_throttles`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `email` | text | No | This column is the primary key and stores the attempted address, even when no such account exists. |
| `failed_count` | integer | No | This column counts consecutive failures and returns to zero after a successful login. |
| `blocked_until` | timestamptz | Yes | The system accepts no login before this time. The values to use are undecided under Q-06. |

## 4. Surveillance tables

The first diagram shows the columns of reports, events, and reference tables.

![The diagram shows the columns of reports, events, and reference tables](diagrams/er-surveillance.drawio.png)

The second diagram shows the columns of assessments, monitoring notes, investigation outcomes, attachments, and history. These tables connect to reports and events as the diagram in section 1 shows.

![The diagram shows the columns of assessments, notes, outcomes, attachments, and history](diagrams/er-activity.drawio.png)

### `provinces`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `code` | text | No | This column is the primary key and stores the province code. |
| `name` | text | No | This column stores the province name, and the table holds all 77 provinces. |

### `reports`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | uuid | No | This column is the primary key. |
| `status` | report_status | No | A new report starts at `awaiting_triage`. |
| `event_id` | uuid | Yes | This column refers to the event and has a value only when the status is `closed_confirmed`. |
| `headline` | text | No | This column stores the headline, which is the report's title everywhere. |
| `details` | text | Yes | This column stores the news text or details. |
| `reported_at` | timestamptz | No | This column stores the reported time and is used to count the report's age. |
| `submitted_at` | timestamptz | No | The system records the submission time, and the summary page counts reports by this value. |
| `submitted_by` | uuid | No | This column refers to the user who submitted the report. |
| `province_code` | text | No | This column refers to the province of the report. |
| `district` | text | Yes | This column stores the district. |
| `subdistrict` | text | Yes | This column stores the subdistrict. |
| `occurred_on` | date | Yes | This column stores the occurrence date. |
| `occurred_time` | time | Yes | This column stores the occurrence time and can have a value only when the date is present. |
| `affected_count` | integer | Yes | An empty value shows that the number of affected people is unknown. |
| `death_count` | integer | Yes | An empty value shows that the number of deaths is unknown. |
| `links` | text[] | No | This column stores several links and starts as an empty list. |
| `source_type` | source_type | No | This column stores the source type. |
| `source_other` | text | Yes | This column must have a value when `source_type` is `other`. |
| `is_urgent` | boolean | No | This column stores the urgent mark. |
| `opened_by_assessor` | boolean | No | The value true shows that the system created the report when an assessor opened an event directly. |
| `verified_at` | timestamptz | Yes | This column stores the time when verification finished and becomes empty again when the report is detached or reopened. |

The system creates a report from the event form with the event name as the headline, the summary as the details, and the source type that the assessor chose. The province follows A-03.

### `events`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | uuid | No | This column is the primary key. |
| `status` | event_status | No | A new event starts at `assessing` and changes in the same transaction if it is assessed immediately. |
| `name` | text | No | This column stores the event name. |
| `summary` | text | No | This column stores the summary that the assessor wrote. |
| `hazard_type_id` | uuid | No | This column refers to one hazard type. |
| `district` | text | Yes | This column stores the district. |
| `subdistrict` | text | Yes | This column stores the subdistrict. |
| `started_on` | date | Yes | This column stores the start date or the first onset date. |
| `patient_count` | integer | Yes | An empty value shows that the number of patients is unknown. |
| `death_count` | integer | Yes | An empty value shows that the number of deaths is unknown. |
| `exposure_media` | exposure_medium[] | No | This column stores several exposure media and starts as an empty list. |
| `pollution_source` | text | Yes | This column stores the pollution source. |
| `measures` | text | Yes | This column stores the measures taken. |
| `confirmed_on` | date | No | The system records the confirmation date, and the summary page counts events by this value. |
| `has_new_information` | boolean | No | This column stores the new information mark. |
| `opened_by` | uuid | No | This column refers to the assessor who opened the event. |
| `opened_at` | timestamptz | No | This column stores the time when the event was opened. |
| `referred_at` | timestamptz | Yes | This value stays after closing and determines which events an Operation Manager can see. |
| `escalation_reason` | text | Yes | This column has a value only when an assessor referred the event by escalation. |
| `closed_at` | timestamptz | Yes | This column has a value only when the status is `closed`. |
| `closing_reason` | text | Yes | This column stores the reason when an assessor closes the event from monitoring without a re-assessment. |

The latest risk level comes from the latest row in `risk_assessments`, so the `events` table does not store a duplicate.

### `event_provinces` and `event_hazard_agents`

| Table | Primary key columns | Description |
|---|---|---|
| `event_provinces` | `event_id`, `province_code` | This table stores the provinces of an event, and each event must have at least one row. |
| `event_hazard_agents` | `event_id`, `hazard_agent_id` | This table stores the hazard agents of an event, and an event can have no rows when the agent is unknown. |

### `hazard_types` and `hazard_agents`

Both tables have the same columns and start empty.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | uuid | No | This column is the primary key. |
| `name` | text | No | This column stores the value's name, and no two names in the same table match character for character. |
| `created_by` | uuid | No | This column refers to the assessor who added the value. |
| `created_at` | timestamptz | No | This column stores the time when the value was added. |

### `risk_assessments`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | uuid | No | This column is the primary key. |
| `event_id` | uuid | No | This column refers to the assessed event. |
| `level` | risk_level | No | This column stores the level that the assessor chose. |
| `action` | assessment_action | No | This column stores the action that the assessor chose. |
| `reason` | text | No | This column stores the reason and the method used. |
| `assessed_by` | uuid | No | This column refers to the assessor. |
| `assessed_at` | timestamptz | No | This column stores the time when the result was saved. |

### `monitoring_notes`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | uuid | No | This column is the primary key. |
| `event_id` | uuid | No | This column refers to the event. |
| `body` | text | No | This column stores the progress text, which cannot be changed or deleted. |
| `created_by` | uuid | No | This column refers to the author. |
| `created_at` | timestamptz | No | This column stores the time when the note was saved. |

### `investigation_outcomes`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `event_id` | uuid | No | This column is the primary key and refers to the event, so each event has one outcome. |
| `result` | investigation_result | No | This column stores one of the 4 investigation outcomes. |
| `summary` | text | No | This column stores the short summary, which the reporter can see. |
| `recorded_by` | uuid | No | This column refers to the assessor who recorded the outcome. |
| `recorded_at` | timestamptz | No | This column stores the time when the outcome was recorded. |

### `attachments`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | uuid | No | This column is the primary key. |
| `report_id` | uuid | Yes | This column has a value when the file belongs to a report. |
| `monitoring_note_id` | uuid | Yes | This column has a value when the file belongs to a monitoring note. |
| `risk_assessment_id` | uuid | Yes | This column has a value when the file belongs to an assessment. |
| `outcome_event_id` | uuid | Yes | This column has a value when the file belongs to an investigation outcome. |
| `object_key` | text | No | This column stores the random name of the object in storage, and the value is unique. |
| `file_name` | text | Yes | This column stores the original file name and becomes empty after deletion, as in A-06. |
| `content_type` | text | No | The value must be JPG, PNG, or PDF. |
| `size_bytes` | integer | No | The value must not exceed 10 MB. |
| `uploaded_by` | uuid | No | This column refers to the user who attached the file. |
| `uploaded_at` | timestamptz | No | This column stores the time when the file was attached. |
| `deleted_by` | uuid | Yes | This column refers to the user who deleted the file. |
| `deleted_at` | timestamptz | Yes | The app blocks access to the file as soon as this column has a value. |
| `object_removed_at` | timestamptz | Yes | This column has a value after storage deletes the object, and the app uses empty values to find files whose deletion must be retried. |

The maintainer uses `object_key` and `deleted_at` as the list of files to delete again after a restore.

### `activity_log`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | bigint | No | This column is the primary key and increases in the order of recording. |
| `occurred_at` | timestamptz | No | This column stores the time of the action. |
| `actor_id` | uuid | No | This column refers to the actor. |
| `action` | text | No | This column stores the action name, such as `report_detached` or `report_reopened`. |
| `report_id` | uuid | Yes | This column refers to the related report. |
| `event_id` | uuid | Yes | This column refers to the related event. |
| `target_user_id` | uuid | Yes | This column refers to the account that an admin changed. |
| `changes` | jsonb | Yes | This column stores the previous and new values of changed data, and never stores passwords, tokens, or file names. |

The event timeline reads the rows of the event together with the rows of its linked reports. A detachment row stores both `report_id` and `event_id`, so the original event still shows the detachment after the report has left.

## 5. Rules to keep

| ID | Rule | Proposed enforcement |
|---|---|---|
| DB-01 | A report has an `event_id` only when its status is `closed_confirmed`. | The database uses a CHECK on the two columns together. |
| DB-02 | An event always has at least one report. | The app locks the event row and counts its reports before a detachment. |
| DB-03 | An assessor cannot detach or link a report when the event is closed. | The app locks the event row and checks its status before the change. |
| DB-04 | The first assessment has one result, and the first person to save succeeds. | The app changes the status only while it is still `assessing`. |
| DB-05 | An event has at least one province. | The app checks this before saving in the same transaction. |
| DB-06 | A file belongs to exactly one owner. | The database uses a CHECK that allows only one owner foreign key to have a value. |
| DB-07 | Every count of people is zero or more, or empty. | The database uses a CHECK on every count column. |
| DB-08 | Rows in `activity_log` cannot be changed or deleted. | The app's database account can only read and add rows. |
| DB-09 | The system has at least one active admin. | The app locks the admin role rows and counts them before the change. |
| DB-10 | A hazard type or hazard agent in use cannot be deleted. | The foreign keys use RESTRICT. |
| DB-11 | A referred event can close only with an investigation outcome. | The app adds the outcome and changes the status in the same transaction. |
| DB-12 | Accounts, reports, and events cannot be deleted. | The app has no delete command, and its database account has no right to delete rows in these 3 tables. |

## 6. Important transactions

### Detaching a report

1. The app locks the event row and checks that the status is not `closed`.
2. The app counts the linked reports and rejects the request if there is only one.
3. The app clears `event_id` and `verified_at` and changes the report status to `awaiting_verification`.
4. The app adds a `report_detached` row to `activity_log`.

### Reopening a report

1. The app locks the report row and checks that the status is `closed_irrelevant` or `closed_unconfirmed`.
2. The app changes the status as in A-01 and clears `verified_at`.
3. The app adds a `report_reopened` row to `activity_log`.

### Merging hazard types or hazard agents

1. The app changes every event that uses the old value to use the target value.
2. The app reduces duplicate hazard agents in the same event to one row.
3. The app deletes the old value and adds a row to `activity_log` with the old name and the target name.

### Deleting an attachment

1. The app records `deleted_by` and `deleted_at`, clears `file_name`, and adds a row to `activity_log`.
2. After the transaction succeeds, the app deletes the object in storage and records `object_removed_at`.
3. If storage fails to delete the object, the app retries from the rows whose `object_removed_at` is still empty.

## 7. Proposed indexes

| Table | Columns | Reason |
|---|---|---|
| `reports` | `status`, `reported_at` | The inbox reads open reports by age. |
| `reports` | `event_id` | The event page reads linked reports. |
| `reports` | `submitted_by`, `submitted_at` | The My reports page reads the reports of one user. |
| `reports` | `submitted_at` | The summary and search pages filter by submission date. |
| `events` | `status` | The inbox reads events that have not ended. |
| `events` | `confirmed_on` | The summary and search pages filter by confirmation date. |
| `risk_assessments` | `event_id`, `assessed_at` | The app reads the latest level of an event. |
| `monitoring_notes` | `event_id`, `created_at` | The event page reads notes by time. |
| `activity_log` | `event_id`, `occurred_at` | The event page reads the timeline and the latest activity. |
| `activity_log` | `report_id`, `occurred_at` | The report page reads the history of the report. |

A volume of 500 reports per month equals about 6,000 rows per year. Literal text search can therefore start without a text index, and the team can add one later if measurements show that search is slow.
