# Current Architecture — WPITRDA Mail Management System

Source baseline: `bb5b491edc44e1aec39c04cd01abf3767dd371fc`, reviewed on 30 November 2026. This describes repository code, not independently verified production configuration.

## Application boundary and stack

This is one application with four role-specific dashboards and a shared backend. The modules below run within the same Cloudflare Worker application; they are not separately deployed microservices.

The implementation uses TypeScript, React, Next.js conventions, Vinext and Vite. Hono and Django are not the active application frameworks. See [package.json](../package.json) and [vite.config.ts](../vite.config.ts).

The existing diagram is retained with corrected labels. More detailed component and sequence diagrams are separate follow-up work.

```mermaid
flowchart LR
    User(["Users<br/>(Peon, HOD, Officer, Super Authority)"])

    subgraph Edge["External platform identity boundary"]
        Gateway["Sites / ChatGPT identity gateway<br/>(Identity headers)"]
    end

    subgraph App["One Cloudflare Worker application — Vinext / Next.js"]
        WebUI["Web UI and API routes<br/>(React dashboards and server role guards)"]
        Auth["Authentication module<br/>(Platform identity + application session)"]
        Workflow["Correspondence module<br/>(Routing, actions, physical movement, history)"]
        Scans["Scan handlers<br/>(Endpoint-specific validation and view logging)"]
        Credentials["Runtime credential configuration<br/>(WPITRDA_ACCOUNT_CREDENTIALS)"]
    end

    subgraph Storage["Cloudflare managed storage"]
        D1[("D1 database<br/>Workspace JSON, sessions and login attempts")]
        R2[("R2 object storage<br/>PDF and image scans")]
    end

    User -->|"HTTPS"| Gateway
    Gateway -->|"Requests with platform identity"| WebUI
    WebUI -->|"Sign-in and session checks"| Auth
    WebUI -->|"Letter and account operations"| Workflow
    WebUI -->|"Upload and download"| Scans
    Workflow -->|"Resolve actor and permissions"| Auth
    Scans -->|"Resolve actor and permissions"| Auth
    Auth -->|"Read password salts and hashes"| Credentials
    Auth -->|"Read workspace; manage sessions and throttling"| D1
    Workflow -->|"Version-checked workspace JSON writes"| D1
    Scans -->|"Store and fetch files"| R2
    Scans -->|"Read metadata; save uploads; general-route view events"| D1
```

## Active component inventory

| Component | Responsibility | Source |
| --- | --- | --- |
| Web interface | Four dashboards: `/peon`, `/hod`, `/officer`, `/authority`. Server page guards check the session and route users to their assigned dashboard. | [Role page guard](../lib/role-page.ts), [Peon page](../app/peon/page.tsx), [HOD page](../app/hod/page.tsx), [Officer page](../app/officer/page.tsx), [Authority page](../app/authority/page.tsx) |
| Platform identity adapter | Reads the platform user ID and email from `oai-authenticated-user-*` headers. Platform sign-in routes are supplied outside this application's routes. | [Identity adapter](../app/chatgpt-auth.ts), [storage context](../lib/storage.ts) |
| Application authentication | Checks assigned email/password, resolves roles, limits attempts, and manages eight-hour opaque sessions. | [Role authentication](../lib/role-auth.ts), [account mapping](../lib/role-accounts.ts), [session API](../app/api/auth/session/route.ts) |
| Correspondence and account operations | Enforces visibility and permissions; registers letters, delegates HOD ownership, assigns officers, records corrections and actions, moves physical originals, prepares and dispatches replies, and manages people. | [Domain model](../lib/model.ts), [desk API](../app/api/desk/route.ts), [peon API](../app/api/peon/route.ts) |
| Scan handlers | Authorize access to scans, store objects in R2 and return downloads with sandboxed security headers. Validation and view logging differ by endpoint; see below. | [General scan API](../app/api/scan/route.ts), [peon scan API](../app/api/peon/scan/route.ts) |
| Persistence | Reads and saves shared workspace JSON in D1 with a version check; provides the structured tables used by authentication. | [Storage functions](../lib/storage.ts), [schema](../db/schema.ts) |
| Runtime configuration | Declares D1 `DB` and R2 `BUCKET` bindings. Authentication also requires credential configuration supplied at runtime. | [Hosting manifest](../.openai/hosting.json), [role authentication](../lib/role-auth.ts) |

## Two authentication layers

1. **Platform identity:** `context()` requires a platform user from the identity headers. It rejects requests without that identity.
2. **Application account:** the assigned email/password identifies a Peon, HOD, Officer or Super Authority account. The account must map to an active person with the expected role.

The application session is bound to the platform user ID and expires after eight hours. The cookie is HttpOnly and SameSite=Strict, with Secure added for HTTPS requests. Session tokens are hashed before storage in `role_sessions`. Login attempts use `peon_login_attempts`; that historical table name does not mean throttling applies only to Peon accounts.

The email/password login is therefore **not independent of Sites/ChatGPT identity**. Replacing the gateway requires an implementation change to identity resolution and session ownership, not merely removing the sign-in link or changing hosting.

Sources: [role-auth.ts](../lib/role-auth.ts), [storage.ts](../lib/storage.ts), [login form](../app/login/form.tsx).

## Account creation and credential provisioning

The Super Authority can add people and assign operational roles through the domain model. This does not create a password.

Credential verification reads `WPITRDA_ACCOUNT_CREDENTIALS` from the Worker runtime environment. Its configuration maps account emails to password salts and hashes; verification uses PBKDF2-SHA256 with 100,000 iterations. Additional people need corresponding credentials provisioned separately before they can sign in.

Keep this runtime dependency in the architecture. Removing or replacing it requires another credential-management mechanism. The source establishes that the setting is required; this review does not verify its deployed value or how the hosting platform currently manages it. Never commit credential values to this document.

Sources: [role-accounts.ts](../lib/role-accounts.ts), [role-auth.ts](../lib/role-auth.ts), [handover guidance](handover.md).

## Active data and audit model

- The authoritative correspondence store is the `workspaces` table in D1.
- A shared row keyed by `colombo-district-correspondence` stores people, letters, reference counters and each letter's history as one JSON document in `data`.
- Updates replace that JSON document only when its stored `version` matches the version read. A competing write causes the save to fail with a refresh-and-retry message.
- This version check applies across the shared workspace, including edits to different letters; it is not a per-letter lock or automatic merge.
- Application operations append history entries and preserve correction reasons and before/after values. However, that history remains part of the mutable JSON document. It is **not a database-enforced immutable or tamper-evident audit ledger**.
- Current authentication uses `role_sessions` and `peon_login_attempts`. The schema also retains older tables; their presence does not establish active use.
- Scan bytes live in R2; the active letter record stores the scan key and metadata. R2 upload and D1 metadata persistence are separate operations, with cleanup attempted on upload failure.

A future move to relational letter records or an immutable audit store needs a migration plan, not a relabelling of the current database box.

Sources: [storage.ts](../lib/storage.ts), [model.ts](../lib/model.ts), [schema](../db/schema.ts), [handover guidance](handover.md).

## Scan endpoint differences

| Behaviour | `/api/peon/scan` | `/api/scan` |
| --- | --- | --- |
| Access checks | Requires the Peon role plus letter-content permissions | Requires an application session plus letter-content permissions |
| Upload types and size | Declared PDF/JPEG/PNG type, non-empty file, maximum 10 MB | Declared PDF/JPEG/PNG type and maximum 10 MB |
| File-signature check | Checks a leading PDF/JPEG/PNG signature; this is not full document validation or malware scanning | No equivalent file-signature check |
| Upload storage and history | Writes to R2 and saves metadata and attachment history in workspace JSON | Writes to R2 and saves metadata and attachment history in workspace JSON |
| Download history | Does not increment view count or save a scan-open event | Increments view count and saves a scan-open event |
| Download response | No-store, nosniff and sandboxed content-security policy | No-store, nosniff and sandboxed content-security policy |

The existing architecture must not imply uniform file validation or scan-view logging. Consolidating these behaviours is an implementation follow-up; this documentation does not claim that consolidation has happened.

Sources: [Peon handler](../app/api/peon/scan/route.ts), [general handler](../app/api/scan/route.ts).

## Workflow details the high-level diagram abstracts

The domain model tracks physical delivery and action progress separately. A physical receipt does not, by itself, mean the officer has completed the work.

Active behaviours include:
- Ordinary letter registration and workload/department routing to an HOD.
- Sealed-envelope registration with content restrictions.
- Same-office HOD delegation and officer assignment.
- Named physical handovers, officer-confirmed receipt dates and delivery issues.
- HOD-authorized inter-office dispatch and arrival, preserving previous references and office history.
- Receipt corrections with reasons and before/after values.
- Officer action recording and return to the HOD.
- Officer preparation of a physical reply, followed by Peon dispatch with tracking details.
- Super Authority oversight and account management; the authority is not granted operational letter-editing permissions.

Sources: [model.ts](../lib/model.ts), [handover guidance](handover.md).

## Retired workflow and retained data

The older `/correspondence` workflow is not a second active backend:
- Its entry page redirects authenticated users to their current role dashboard.
- Its API, including the earlier attachment endpoints, uses the retirement handler and returns HTTP 410 after authentication.
- The `lib/correspondence/` implementation and `corr_*` tables remain in the repository/schema for historical context and retained data. They are not evidence of active email intake, SMS delivery or notification integrations in the current dashboards.
- The old `peon_sessions` table is retained, while `lib/peon-auth.ts` now delegates to shared role authentication.
- No automatic migration from retired records into the active workspace JSON is established by this architecture.

Do not drop historical tables or present dormant integrations as deployed services without a separate data and integration review.

Sources: [legacy entry page](../app/correspondence/page.tsx), [retirement handler](../lib/retired-correspondence.ts), [legacy API](../app/api/correspondence/route.ts), [legacy attachment API](../app/api/correspondence/attachments/upload/route.ts), [Peon auth adapter](../lib/peon-auth.ts).

## Verification boundary and follow-up decisions

This document verifies code structure at the source baseline above. It does not establish which revision is live, whether credential secrets are provisioned, or the production backup, retention, recovery, hosting-region or cost configuration.

Before choosing replacement infrastructure:
1. Confirm the intended identity provider and how platform-bound sessions would be replaced.
2. Confirm hosting and data-residency requirements with WPITRDA.
3. Decide whether to keep workspace JSON temporarily or migrate to relational records and a stronger audit model.
4. Align scan validation and download-history behaviour across active endpoints.
5. Define account credential provisioning and lifecycle ownership.
6. Check whether retained historical data needs reconciliation or migration.

These are open decisions or implementation tasks, not changes already made by this documentation update.
