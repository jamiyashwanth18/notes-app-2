# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECH-STACK · approved · source: requirements:technology stack

Product owner approved the technology stack for the pilot: FastAPI 0.115 backend, PostgreSQL 16 database, React 19 frontend, and AWS cloud hosting. Chosen for low cost, an offline-capable frontend, and encryption/data-residency fit for a <50-user utility pilot.

Backend: FastAPI 0.115 — authenticates crew members, scopes notes to crew, serves the filtered note list (tag/location/date/author), records the edit-history audit trail, reconciles offline sync with last-write-wins; chosen as a lean, fast Python API for a cheap-to-build-and-run pilot. Cloud: AWS — provides North American regions, managed PostgreSQL (RDS) and encrypted S3 photo storage by default, satisfying security and data-residency expectations; cost-effective for a small pilot that can grow. Database: PostgreSQL 16 — single store for notes, crews, users, tags and the full edit-history audit trail, with strong per-crew data isolation; handles tag/location/date/author search natively at this scale without a separate search engine; encrypts data at rest. Frontend: React 19 — responsive browser app for phones/tablets, no app-store install needed for a <50-user pilot; with a service worker and on-device storage, supports offline note creation (including photos) with auto-sync when back in range; handles rich-text body, photo capture and device geolocation fields. Design must stay to exactly these technologies, no substitutions.

### REQ-SERVICES · approved · source: requirements:services

Two external services approved: Amazon S3 for photo attachment storage, and an SMTP relay for transactional account-setup/password-reset email.

Amazon S3 (saas; env AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION, S3_BUCKET) — stores on-device photo attachments cheaply and encrypted, keeps large images out of the database, hosted in a North American region for data residency. SMTP server (saas; env SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASSWORD) — sends transactional email for account setup and password resets for the email/password login flow; no marketing-email service needed at this scale. Required secrets: AWS_ACCESS_KEY_ID, AWS_REGION, AWS_SECRET_ACCESS_KEY, S3_BUCKET, SMTP_HOST, SMTP_PASSWORD, SMTP_PORT, SMTP_USER — store as placeholders such as <aws-access-key-id>, never as literal values.

### REQ-SCOPE · approved · source: requirements:scope

Scope is a lightweight, web-only field-note pilot for utility crews: sign-in, note CRUD with tags/location/photos, a shared crew list with search/filter, edit-history audit, and offline sync. Work-order/MDM/GIS/asset-management integration and native mobile apps are explicitly excluded.

In scope: crew member sign-in and account setup; create/edit/delete field notes; note fields (title, rich-text body, free-text tags, timestamp, author); location capture (manual or device geolocation); photo attachments; shared crew note list; search/filter by tag, location, date, author; responsive web app for mobile/tablet browsers (no native app). Out of scope: native mobile app (iOS/Android); integration with work-order, MDM, GIS or asset-management systems. Domain-skill note (Energy & Utilities, for human confirmation, not legal advice): this is an internal operational/field tool, not a customer-facing billing or usage portal, and does not touch meter data, SCADA/OT systems or grid-topology integration — confirm no energy-regulator reporting obligations apply at this scope, and confirm crews are not expecting GIS/asset-management context given that integration is explicitly excluded.

### REQ-FEAT-SIGNIN · approved · source: requirements:Sign-in & accounts

Covers crew account setup, sign-in/sign-out, and admin deactivation, all scoping note access to one crew per user.

Set up a crew account: an invited crew member sets up an account with work email and a password meeting minimum strength rules, linked to their assigned crew; rejected with a clear message if the password is too weak or doesn't match the confirmation; an existing email is directed to sign in instead. Sign in and sign out: a crew member signs in with email/password to see only their own crew's notes, and signs out to end their session on a shared device; incorrect details are refused with a generic failure message. Deactivate an account: an administrator can deactivate a crew member's account so they can no longer sign in; deactivation also ends any sessions that account already has.

### REQ-FEAT-NOTE-CRUD · approved · source: requirements:Writing a note

Covers creating, editing and deleting freeform field notes with title, rich-text body and tags.

Create a field note: a signed-in crew member creates a freeform note with title, rich-text body and free-text tags; saved to their crew, stamped with current date/time and the author; blocked with a message if both title and body are empty. Edit a field note: any crew member can edit a note's title, body or tags; the update is shown to the whole crew; blocked if both title and body are cleared; every change is recorded in the note's edit history. Delete a field note: a crew member can delete a note after confirming the action; cancelling the confirmation keeps the note unchanged.

### REQ-FEAT-LOCATION-PHOTO · approved · source: requirements:Location & photos

Covers capturing a note's location (device geolocation or manual entry) and attaching/removing photos.

Capture note location: a crew member sets a note's location using device geolocation (when browser permission is granted) or free-text manual entry (when permission is denied or unavailable); the chosen location is stored and shown with the note. Attach photos to a note: a crew member attaches one or more photos from the device camera or gallery, and can remove a photo so it no longer shows; files that are not a supported image type or exceed the allowed size are rejected with a message stating the supported types and size limit.

### REQ-FEAT-NOTELIST · approved · source: requirements:Crew note list

Covers browsing the shared crew note list and searching/filtering it by tag, location, date and author.

Browse the crew note list: a crew member opens a list of all their crew's notes, each showing at least title, author, location and timestamp, most recent first; an empty-state message invites creating the first note when none exist. Search and filter notes: a crew member filters by tag, location, a date or date range, or author, and can combine filters so only notes matching all criteria show, then clear them to return to the full list; a clear 'no matching notes' message is shown when nothing matches, instead of an error.

### REQ-FEAT-AUDIT · approved · source: requirements:Edit history & audit

Covers per-note edit history and a full create/edit/delete audit trail, including offline-capture timing.

View a note's edit history: a crew member opens a note's edit history and sees each change event in chronological order with the editor's identity and a timestamp; for a note captured offline, the history shows both the original capture time and when the change was recorded on the server. Audit create, edit and delete: every create, edit and delete action on a note is recorded as an audit entry capturing the action type, acting user and timestamp; a deletion event remains visible in the audit record even after the note is removed from the active list.

### REQ-FEAT-OFFLINE · approved · source: requirements:Working offline

Covers offline note creation/editing and automatic sync with last-write-wins conflict handling when connectivity returns.

Work on notes offline: with no network connection, a crew member can still create and edit notes (including tags, manual location, photos), saved locally and marked as pending sync; these stay visible and can be opened while still offline. Automatic sync when online: when connectivity returns, pending notes and their photos upload automatically and status changes to synced; conflicts are resolved by last-write-wins with both edits kept in the edit history; a partial sync failure leaves unsynced notes stored locally with automatic retry.

### NFR-001 · approved · source: requirements:NFR-001

Passwords must meet minimum strength rules at setup and be stored only as a salted hash, never in plain text.

Regulatory trace: critical-infrastructure security rules (e.g. NERC CIP / NIS2) — hardened access control (human to confirm policy specifics). Account passwords must meet minimum strength rules at setup, and each password is stored only as a salted hash, never in plain text.

### NFR-002 · approved · source: requirements:NFR-002

Sign-in failures show a generic message that never confirms whether an email has an account, and leak no note data.

Regulatory trace: critical-infrastructure security rules — account-enumeration prevention / hardened access (human to confirm). When sign-in fails, the user sees a generic failure message that does not reveal whether the email address has an account, and no note data is shown.

### NFR-003 · approved · source: requirements:NFR-003

Sessions end on sign-out and expire after inactivity, requiring re-authentication before any note access.

Regulatory trace: critical-infrastructure security rules / IEC 62443 — session and access control (human to confirm expiry period). A signed-in session ends when the user signs out and expires after a configured period of inactivity; after either, the user must sign in again before reading or creating any notes.

### NFR-004 · approved · source: requirements:NFR-004

Admin deactivation immediately ends existing sessions and blocks further sign-in and data access.

Regulatory trace: critical-infrastructure security rules — access-revocation control (human to confirm). When an administrator deactivates an account, any existing sessions for that account end immediately and the person can no longer sign in or receive any crew note data.

### NFR-005 · approved · source: requirements:NFR-005

Note content is visible only to authenticated members of the owning crew; users never see another crew's notes.

Regulatory trace: data-protection law for security-sensitive operational data (human to confirm applicability) — strict segregation between crews. Note content is returned only to authenticated members of the crew that owns the notes; a user belongs to one crew and never sees notes belonging to any other crew.

### NFR-006 · approved · source: requirements:NFR-006

Notes and photo attachments are encrypted in transit and at rest.

Regulatory trace: critical-infrastructure security rules / IEC 62443 — encryption control for security-sensitive site/asset data (human to confirm). Notes and their photo attachments are encrypted both while moving between the browser and the server and while held at rest.

### NFR-007 · approved · source: requirements:NFR-007

Service is hosted in a North American region to meet the US/Canada utility's data-residency expectation.

Regulatory trace: energy-regulator / data-residency expectations for a US/Canada utility (human to confirm whether any specific regulator reporting rules apply). The service is hosted in a North American region to meet the US/Canada utility's data-residency expectation.

### NFR-008 · approved · source: requirements:NFR-008

Offline notes and photos are never lost: stored locally, viewable offline, and retried automatically on sync failure.

Notes created or edited offline are stored locally and remain viewable offline; when connectivity returns they sync automatically, and a sync that fails partway is retried automatically without losing any captured note or photo.

### NFR-009 · approved · source: requirements:NFR-009

Responsive, touch-friendly layout works across current mobile and tablet browsers.

The app works in current mobile and tablet browsers, with the layout and controls adapting to the screen size so that viewing the list, creating notes, capturing location and attaching photos are all usable by touch.

### NFR-010 · approved · source: requirements:NFR-010

Service is sized for a pilot of fewer than 50 users, not enterprise scale.

Regulatory trace: typical Energy & Utilities NFR — scale deliberately sized below enterprise/critical-infrastructure thresholds (human to confirm no regulator size thresholds are crossed). The service is sized for a small pilot of fewer than 50 users at a North American utility, not for enterprise-wide scale. Target: fewer than 50 users.

### NFR-011 · approved · source: requirements:NFR-011

Accepted risk: treated as a business/IT application, so full NERC CIP operational-technology controls are deliberately out of scope.

Regulatory trace: NERC CIP — full OT controls deliberately out of scope; accepted risk (human to confirm this business/IT classification is acceptable to compliance stakeholders). The product is treated as a business/IT application; good security hygiene (access control, encryption, audit of edits) is still applied.

### NFR-012 · approved · source: requirements:NFR-012

Accepted risk: authentication is email/password only; SSO and MFA are deliberately out of scope at this pilot scale.

Regulatory trace: critical-infrastructure security rules typically expect hardened/MFA access — accepted risk at pilot scale (human to confirm acceptability). Authentication is by email and password only; single sign-on and multi-factor authentication are deliberately out of scope at this pilot scale.

### NFR-013 · approved · source: requirements:NFR-013

Accepted risk: conflicting edits are resolved by simple last-write-wins rather than merging.

When the same note was edited by two people, the conflict is resolved by simple last-write-wins; the pilot accepts that the most recently saved version overwrites the earlier one rather than merging them, though both edits remain visible in edit history.

### NFR-014 · approved · source: requirements:NFR-014

Accepted risk: delivery is a responsive web app only; no native iOS/Android app is provided or expected.

Delivery is a responsive web app only; no native iOS or Android app is provided, and none is expected in an app store at this scope.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-16

**Capabilities in scope:** Crew member sign-in and account setup, Create, edit and delete field notes, Note details: title, rich-text body, free-text tags, timestamp and author, Location capture by manual entry or device geolocation, Photo attachments taken from the device, Shared crew note list to browse all notes, Search and filter notes by tag, location, date and author, Responsive web app for mobile and tablet browsers (no native app)

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The server's job here is modest and well-defined: authenticate crew members, scope notes to their crew, serve the note list with tag/location/date/author filters, record the edit-history audit trail, and reconcile offline notes on sync with last-write-wins. FastAPI is a lean Python API that does this cleanly and fast, and keeps the pilot cheap to build and run at under 50 users. |
| cloud | AWS | You need North American hosting for a US/Canada utility and encryption in transit and at rest; AWS has mature US and Canadian regions, managed PostgreSQL (RDS), and photo storage (S3) with encryption on by default, which directly satisfies your security and data-residency expectations. It is a cost-effective home for a small pilot that can grow if the tool is adopted more widely. |
| database | PostgreSQL | One database covers everything this product stores: notes, crews, users, tags, and the full edit-history audit trail, with strong guarantees that a crew only sees its own notes. At fewer than 50 users PostgreSQL also handles the tag/location/date/author search and filtering natively, so you don't need a separate search engine. It encrypts data at rest and is a safe, well-understood fit for a security-sensitive internal tool. |
| frontend | React | Your crews work from phones and tablets in the field and need to keep writing notes when the signal drops. React runs as a responsive browser app (no app-store install for a <50-user pilot) and, with a service worker and on-device storage, lets a technician create notes offline that sync automatically when they are back in range — exactly the offline-then-sync behaviour you described. It also handles the rich-text body, photo capture and device geolocation your note fields require. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Crew Member Sign-in & Account Setup

Authenticated access for crew members using email/password sign-in. Every user belongs to a crew, and all note data is scoped to that crew. Sessions, sign-out and account deactivation are expressed as outcomes a user or admin can verify. Assumption: email/password authentication is used (no SSO or MFA at this scope); users belong to exactly one crew and notes are scoped to that crew.

### US-001: Set up a crew member account

**Priority:** high

> As a new crew member, I want to set up my account with my email and a password and be assigned to my crew, so that I can start capturing and reading my crew's field notes.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I have been invited to the pilot with my work email and assigned to a crew | I complete account setup by choosing a password that meets the minimum strength rules | my account is created, linked to my crew, and my password is stored only as a salted hash and never in plain text |
| AC-002 | I am completing account setup | I enter a password that does not meet the minimum strength rules or that does not match the confirmation field | account setup is rejected with a message explaining what is required and no account is created |
| AC-003 | an email address already has an account | setup is attempted again for that same email | a duplicate account is not created and the user is directed to sign in instead |

### US-002: Sign in and sign out

**Priority:** critical

> As a crew member, I want to sign in with my email and password and sign out when I am done, so that only I can act under my identity and I can end my session on a shared device.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | I have an active account | I sign in with the correct email and password | I am granted access and can see only notes belonging to my crew |
| AC-005 | I am on the sign-in screen | I enter an incorrect email or password | access is denied with a generic failure message that does not reveal whether the email exists, and no note data is shown |
| AC-006 | I am signed in | I choose to sign out | my session is ended and I must sign in again before I can read or create any notes |
| AC-007 | I am signed in | my session has been inactive beyond the configured expiry period | the session expires and I must sign in again before accessing any notes |

### US-003: Deactivate a crew member account

**Priority:** high

> As a pilot administrator, I want to deactivate a crew member's account, so that a person who has left the crew or organisation can no longer access crew notes.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | an active crew member account | I deactivate it | any existing sessions for that account are ended and the user can no longer sign in |
| AC-009 | a deactivated account | that person attempts to sign in | access is denied and no crew note data is returned |

## EPIC-002: Field Note Capture, Edit & Delete

Core create/read/update/delete of standalone, freeform field notes. A note carries a title, rich-text body, free-text tags, a captured location, a timestamp and the author, plus photo attachments. Assumption: a note's fields are title, rich-text body, free-text tags, location (manual + geolocation), timestamp, author and photo attachments; notes are standalone and do not link to any external work-order or asset system.

### US-004: Create a field note

**Priority:** critical

> As a technician at a site or substation, I want to create a freeform note with a title, rich-text body and tags, so that I can record what I observed on site for my crew.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | I am signed in and viewing my crew's notes | I create a note with a title and rich-text body and save it | the note is saved to my crew, stamped with the current date/time and with me as the author, and becomes visible to my crew |
| AC-011 | I am creating a note | I add one or more free-text tags and save | the tags are stored with the note and can later be used to find it |
| AC-012 | I try to save a note with an empty title and empty body | I attempt to save | saving is blocked with a message that a note needs at least a title or body content |

### US-005: Edit a field note

**Priority:** high

> As a crew member, I want to edit any note belonging to my crew, so that the shared log stays accurate as the crew learns more.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | a note exists in my crew | I change its title, body or tags and save | the updated content is shown to the whole crew and the change is recorded in the note's edit history with my identity and a timestamp |
| AC-014 | I am editing a note | I clear both the title and body entirely and attempt to save | the save is blocked with a message that a note needs at least a title or body content |

### US-006: Delete a field note

**Priority:** medium

> As a crew member, I want to delete a note from my crew's log, so that mistaken or duplicate entries can be removed.

| ID | Given | When | Then |
|---|---|---|---|
| AC-015 | a note exists in my crew | I delete it and confirm the action | the note no longer appears in the crew note list and the deletion is recorded in the audit trail with my identity and a timestamp |
| AC-016 | I choose to delete a note | I am asked to confirm and I cancel | the note is retained unchanged |

## EPIC-003: Location & Photo Capture

Capturing where a note was taken and attaching photos from the device. Location can be entered manually or taken from device geolocation. Photos are captured from the device camera or gallery. Assumption: geolocation uses the browser's location permission; when permission is denied or unavailable the user falls back to manual entry.

### US-007: Capture note location

**Priority:** high

> As a technician, I want to set a note's location either by using my device location or by typing it in, so that the crew knows where the observation was made.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | I am creating or editing a note and my browser grants location permission | I choose to use my device location | the captured geolocation is stored with the note and shown as its location |
| AC-018 | location permission is denied or device location is unavailable | I set the location | I can enter the location manually as free text and it is stored with the note |

### US-008: Attach photos to a note

**Priority:** high

> As a technician, I want to add photos taken on my device to a note, so that the crew can see site conditions visually.

| ID | Given | When | Then |
|---|---|---|---|
| AC-019 | I am creating or editing a note | I attach one or more photos from my device camera or gallery | the photos are saved with the note and visible to my crew when viewing it |
| AC-020 | a note has photo attachments | I remove a photo and save | the removed photo is no longer shown with the note and the change is recorded in the note's edit history |
| AC-021 | I attach a file that is not a supported image type or exceeds the allowed size | I attempt to add it | the attachment is rejected with a message stating the supported types and size limit |

## EPIC-004: Shared Crew Note List, Search & Filter

The crew's shared, collaborative note log: every authenticated crew member can browse all of the crew's notes and find them by tag, location, date and author. Assumption: notes are visible to the whole crew (not private per-person and not org-wide); search is scoped to the signed-in user's crew only.

### US-009: Browse the shared crew note list

**Priority:** critical

> As a crew member, I want to see a list of all notes belonging to my crew, so that I can read the crew's collaborative log of site activity.

| ID | Given | When | Then |
|---|---|---|---|
| AC-022 | my crew has notes | I open the note list | I see all of my crew's notes, each showing at least its title, author, location and timestamp, ordered with the most recent first |
| AC-023 | I belong to one crew | I view the note list | I never see notes belonging to any other crew |
| AC-024 | my crew has no notes yet | I open the note list | I see an empty-state message inviting me to create the first note |

### US-010: Search and filter notes

**Priority:** high

> As a crew member, I want to search and filter my crew's notes by tag, location, date and author, so that I can quickly find relevant notes among many.

| ID | Given | When | Then |
|---|---|---|---|
| AC-025 | my crew has notes with various tags, locations, dates and authors | I filter by a tag, a location, a date or date range, or an author | only the notes matching the selected criteria are shown |
| AC-026 | I have applied one or more filters | I combine them | only notes matching all applied criteria are shown and I can clear the filters to return to the full list |
| AC-027 | no notes match my search or filter criteria | the results are returned | I see a clear 'no matching notes' message rather than an error |

## EPIC-005: Edit History & Audit Trail

A per-note edit history and audit trail so the crew can see how a shared note changed over time and who changed it. Assumption: the audit trail records create, edit and delete events with the actor and timestamp; it is a business/IT audit, not a regulated NERC CIP operational-technology control.

### US-011: View a note's edit history

**Priority:** medium

> As a crew member, I want to see the history of changes to a note, so that I can trust the shared log and understand how it evolved.

| ID | Given | When | Then |
|---|---|---|---|
| AC-028 | a note has been created and later edited | I open its edit history | I see each change event in chronological order with the author/editor identity and a timestamp |
| AC-029 | a note was created offline and synced later | I view its history | the history reflects the original capture time as well as when the change was recorded on the server |

### US-012: Audit create, edit and delete actions

**Priority:** medium

> As a pilot administrator, I want create, edit and delete actions on notes to be recorded, so that we have an accountable trail of who changed what in the shared log.

| ID | Given | When | Then |
|---|---|---|---|
| AC-030 | a crew member creates, edits or deletes a note | the action completes | an audit entry is recorded capturing the action type, the acting user and the timestamp |
| AC-031 | a note has been deleted | I review the audit trail | the deletion event remains visible in the audit record even though the note is no longer in the active list |

## EPIC-006: Offline Capture & Automatic Sync

Crews often work with poor or no connectivity. Notes can be created and edited offline and sync automatically when connectivity returns. Assumption: conflicting edits are resolved with simple last-write-wins; the pilot accepts that a later save overwrites an earlier one rather than merging.

### US-013: Create and edit notes offline

**Priority:** critical

> As a technician in an area with poor connectivity, I want to create and edit notes while offline, so that I can keep working without a network connection.

| ID | Given | When | Then |
|---|---|---|---|
| AC-032 | my device has no network connection | I create or edit a note including tags, manual location and photos | the note is saved locally on my device and I am shown that it is pending sync |
| AC-033 | I have notes pending sync | I view my list while offline | I can still see and open the notes I captured offline, marked as not yet synced |

### US-014: Automatic sync when back online

**Priority:** high

> As a technician, I want my offline notes to upload automatically when connectivity returns, so that the crew sees my updates without me having to remember to sync.

| ID | Given | When | Then |
|---|---|---|---|
| AC-034 | I have notes pending sync | my device regains a network connection | the pending notes and their photos upload automatically and their status changes to synced |
| AC-035 | the same note was edited by two people while one was offline | the offline edit syncs | the conflict is resolved by last-write-wins so the most recently saved version is kept, and the edit history records both edits |
| AC-036 | a sync attempt fails partway | connectivity is still intermittent | unsynced notes remain stored locally and sync is retried automatically without losing any captured note |

## EPIC-007: Responsive Platform, Security & Data Protection

Cross-cutting qualities: a responsive web app for mobile/tablet browsers (no native app), restricted to authenticated crew members, with data encrypted in transit and at rest, hosted in a North American region at pilot scale. Assumptions: delivered as a responsive offline-capable web app rather than a native iOS/Android app; treated as a business/IT application, so full NERC CIP operational-technology controls are not in scope; no payment, billing or subscription functionality; no integration with work-order, MDM, GIS or asset-management systems.

### US-015: Use the app on mobile and tablet browsers

**Priority:** high

> As a technician in the field, I want the app to work well in my phone or tablet browser, so that I can capture notes on the device I already carry without installing a native app.

| ID | Given | When | Then |
|---|---|---|---|
| AC-037 | I open the app in a current mobile or tablet browser | I view the note list, create a note, capture location and attach photos | the layout and controls adapt to my screen size and all core actions are usable by touch |
| AC-038 | the product is a responsive web app | a user looks for a native iOS or Android app in an app store | none is expected, because delivery is web-only at this scope |

### US-016: Protect crew note data

**Priority:** critical

> As a security-conscious pilot administrator, I want crew notes to be accessible only to authenticated crew members and stored securely, so that security-sensitive site and grid details are not exposed.

| ID | Given | When | Then |
|---|---|---|---|
| AC-039 | a request for crew notes | the requester is not an authenticated member of that crew | the request is denied and no note content is returned |
| AC-040 | notes and photos are transmitted and stored | data moves between the browser and the server or is held at rest | it is encrypted in transit and at rest |
| AC-041 | the pilot has fewer than 50 users in a North American utility | the service is hosted | it runs in a North American region and is treated as a business/IT application without full NERC CIP operational-technology controls in scope |
<!-- sdlc:auto:end epics -->
