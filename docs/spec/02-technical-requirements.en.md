# Envi-EBS technical requirement document

This document explains the technology, deployment, security, file storage, and backups of the system. The Thai version is [02-technical-requirements.th.md](02-technical-requirements.th.md).

The main decisions come from [issue 20](https://github.com/rawinan-soma/envi-ebs/issues/20), [issue 25](https://github.com/rawinan-soma/envi-ebs/issues/25), [issue 26](https://github.com/rawinan-soma/envi-ebs/issues/26), and the three ADRs. The status column shows whether each item is agreed or is a proposal awaiting confirmation. The A and Q codes refer to the lists at the end of the [project requirements document](01-project-requirements.en.md).

## 1. System overview

The system is a single SvelteKit app that holds both the screens and the server logic. The app reads and writes data in PostgreSQL through Drizzle and keeps attachments in object storage that uses the S3 API. Users reach the system over the internet through Cloudflare Tunnel.

| Component | Responsibility |
|---|---|
| SvelteKit app | The app shows the screens, checks permissions, applies the system rules, and delivers attachments to users. |
| PostgreSQL | The database stores accounts, reports, events, and the activity history. |
| RustFS | RustFS stores attachments and serves the app through the standard S3 API. |
| Cloudflare Tunnel | The tunnel carries connections from the internet to the app. |

## 2. Technology and deployment

| ID | Requirement | Status |
|---|---|---|
| TR-01 | The system is built with SvelteKit, Drizzle, PostgreSQL, and daisyUI as a single app, as [ADR 0002](../adr/0002-sveltekit-single-app.md) records. | Agreed |
| TR-02 | The system has no API for outside systems in the first release. | Agreed |
| TR-03 | Every part of the system runs as a container that Docker Compose manages. | Agreed |
| TR-04 | The pilot runs on a personal Proxmox machine with real data, as [ADR 0003](../adr/0003-pilot-with-real-data-on-personal-proxmox.md) records. | Agreed |
| TR-05 | The system is exposed to the internet through Cloudflare Tunnel. | Agreed |
| TR-06 | The database and the object storage accept connections only from the internal Docker Compose network. | Proposal |
| TR-07 | Secrets and values that differ between machines are kept in environment variables and stay out of the repository. | Proposal |
| TR-08 | Database structure changes are made through Drizzle migrations that are kept in the repository. | Proposal |

## 3. Accounts and login

| ID | Requirement | Status |
|---|---|---|
| TR-09 | Users log in with the email address of their account and a password. | Agreed |
| TR-10 | The system does not send email. An admin copies the password link and sends it to the user. | Agreed |
| TR-11 | A password link works once and expires after 72 hours. | Agreed |
| TR-12 | A session expires after 8 hours without activity or 7 days after login. | Agreed |
| TR-13 | The system limits wrong password attempts. The number of attempts and the waiting time are undecided under Q-06. | Agreed in principle |
| TR-14 | The database stores passwords as Argon2id hashes and stores link and session tokens as hashes. | Proposal |
| TR-15 | The session cookie uses HttpOnly, Secure, and SameSite. | Proposal |
| TR-16 | Deactivating an account and issuing a new link behave as A-05 describes. | Proposal |

Google Authenticator is planned for later, and its details are undecided under Q-02.

## 4. Permissions and confidentiality

| ID | Requirement | Status |
|---|---|---|
| TR-17 | The server checks the role and the visible scope every time a user reads or changes data. Hiding a button on the screen is not sufficient. | Proposal |
| TR-18 | The server sends a reporter only the fields that the reporter may see. Risk levels, assessment reasons, monitoring notes, and event files therefore never reach the reporter's browser. | Proposal |
| TR-19 | The system has no fields for personal data about sources or affected people and stores only counts. | Agreed |
| TR-20 | The system records every change with its actor and time and does not record views. | Agreed |
| TR-21 | The database account that the app uses can add rows to the activity table and cannot change or delete existing rows. | Proposal |

Data in the system is confidential under section 9 of the Occupational and Environmental Disease Control Act B.E. 2562 (2019). If personal data appears in free text or in a file, the system has no mechanism to detect it, and users have the duty to keep it confidential.

## 5. Attachments

| ID | Requirement | Status |
|---|---|---|
| TR-22 | The app stores files in object storage through the standard S3 API, so the team can replace RustFS with another product. | Agreed |
| TR-23 | The system accepts JPG, PNG, and PDF files of up to 10 MB each. A user can attach up to 10 files at a time to an event. | Agreed |
| TR-24 | Users open files only through the app, which checks permissions first, and the bucket is never public. | Agreed |
| TR-25 | The server checks the file type from the actual content together with the extension and names each object with a random value. | Proposal |
| TR-26 | When an assessor deletes a file, the app deletes the actual object and keeps a trace of who deleted it and when. | Agreed |
| TR-27 | If deleting an object fails, the app blocks access to the file immediately and retries until the deletion succeeds. | Proposal |

## 6. Backup and restore

| ID | Requirement | Status |
|---|---|---|
| TR-28 | The system backs up the database and the attachments every night in Proxmox and keeps 7 nights. | Agreed |
| TR-29 | The maintainer copies an encrypted backup off the machine once a week and keeps the latest 4 copies. | Agreed |
| TR-30 | The maintainer deletes the oldest off-site copy after the new copy succeeds. | Agreed |
| TR-31 | The team passes a restore test before entering real data. | Agreed |
| TR-32 | After a restore, the maintainer deletes again every attachment that was deleted after the backup date, before the system reopens. | Agreed |

If the disk still works, at most about one day of data is lost. If the whole machine fails, up to about one week of data can be lost.

A restore brings back files that were deleted after the backup date and also loses the record of those deletions. If the old database is still readable, the maintainer uses its deletion list. If it is not readable, the maintainer tells the assessors to delete the files themselves. The restore manual must contain this step, and the system needs no extra screen for it.

A file that an assessor deleted can remain in the Proxmox backups for up to 7 nights. It can remain in the off-site copies for about 5 weeks if copying happens every week.

## 7. Moving the system when the pilot ends

The end of the pilot is undecided under Q-01. The agreed steps for the move are as follows.

1. The team moves the database and the attachments to the new machine.
2. The team checks that the new system has its own backups and has passed a restore test.
3. The team deletes the data from the personal machine and deletes every off-site copy.

## 8. Correctness and performance

| ID | Requirement | Status |
|---|---|---|
| TR-33 | The system supports 50 to 500 reports per month. | Agreed |
| TR-34 | The status change, the data change, and the history entry of one step are in a single transaction. | Proposal |
| TR-35 | The app checks the current status inside the transaction before it changes the status, so that the first person to save succeeds when two people act at the same time. | Proposal |
| TR-36 | Search uses literal text matching in PostgreSQL, and the first release needs no separate search engine. | Proposal |
| TR-37 | The database stores times in UTC, and the app shows times and divides days in the Asia/Bangkok time zone. | Proposal |

The system owner has not set a numeric target for response time or uptime.

## 9. Testing

The team proposes automated tests for the following areas.

- Tests check that allowed status changes succeed and that all other status changes are rejected.
- Tests check that each role sees and does only what it may, including when a user calls the server directly.
- Tests check that two users who do the same step at the same time get the result that the rules describe.
- Tests check that the summary formulas give correct values, including when a denominator is zero.
- Restore tests check that the database and the attachments come back in agreement.
