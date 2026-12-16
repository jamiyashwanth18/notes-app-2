# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Provides authenticated access for crew members via email/password sign-in, scoping all note data to the user's crew, including session handling, sign-out and admin-driven deactivation.

Assumption: email/password authentication is used (no SSO or MFA at this scope); users belong to exactly one crew and notes are scoped to that crew (human to confirm).

**Related:** US-001, US-002, US-003

### EPIC-002 · approved · source: planning:EPIC-002

Covers core create/read/update/delete of standalone freeform field notes, including title, rich-text body, tags, location, timestamp, author and photo attachments.

Assumption: a note's fields are title, rich-text body, free-text tags, location, timestamp, author and photo attachments; notes are standalone and do not link to any external work-order or asset system.

**Related:** US-004, US-005, US-006

### EPIC-003 · approved · source: planning:EPIC-003

Covers capturing where a note was taken (manual entry or device geolocation) and attaching photos from the device camera or gallery.

Assumption: geolocation uses the browser's location permission; when permission is denied or unavailable the user falls back to manual entry.

**Related:** US-007, US-008

### EPIC-004 · approved · source: planning:EPIC-004

Covers the crew's shared, collaborative note log: browsing all of the crew's notes and finding them by tag, location, date and author.

Assumption: notes are visible to the whole crew (not private per-person and not org-wide); search is scoped to the signed-in user's crew only.

**Related:** US-009, US-010

### EPIC-005 · approved · source: planning:EPIC-005

Covers a per-note edit history and audit trail so the crew can see how a shared note changed over time and who changed it.

Assumption: the audit trail records create, edit and delete events with the actor and timestamp; it is a business/IT audit, not a regulated NERC CIP operational-technology control (human to confirm acceptable).

**Related:** US-011, US-012

### EPIC-006 · approved · source: planning:EPIC-006

Covers offline creation/editing of notes and automatic sync when connectivity returns, for crews working with poor or no connectivity.

Assumption: conflicting edits are resolved with simple last-write-wins; the pilot accepts that a later save overwrites an earlier one rather than merging.

**Related:** US-013, US-014

### EPIC-007 · approved · source: planning:EPIC-007

Cross-cutting platform qualities: responsive web app for mobile/tablet browsers (no native app), restricted to authenticated crew members, data encrypted in transit/at rest, hosted in a North American region at pilot scale.

Assumptions: delivered as a responsive offline-capable web app rather than a native iOS/Android app; treated as a business/IT application, so full NERC CIP operational-technology controls are not in scope (human to confirm); no payment, billing or subscription functionality; no integration with work-order, MDM, GIS or asset-management systems.

**Related:** US-015, US-016
<!-- sdlc:auto:end narrative -->
