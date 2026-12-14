---
type: epic
title: "Sign in and keep documents privately, with versions"
parent: initiative-pdf-editor
covers: [CAP-7, CAP-8, CAP-9, CAP-12, CAP-14]
after: []
assignee: ""
risk: high
---

# Sign in and keep documents privately, with versions

## Description

The owner signs in with a bootstrap account and keeps their documents on their own server stack, encrypted at rest, with the current version and the three before it. This epic brings up the local Compose stack (Traefik, the auth and document services, their Postgres databases, Redis for rate limiting), the contracts, the operational baseline, and the web app's sign-in, document list, save, open, version and preference screens. It owns CAP-8 for bootstrap sign-in and signed-out refusal (registration is epic-account-lifecycle), CAP-9, CAP-12, CAP-14, and the part of CAP-7 where re-uploading a download starts a new document.

## Outcome

The owner's documents survive between sessions on their own machine, unreadable to anyone but them, and an earlier version is one click away.

## Done when

1. Through Traefik on one HTTPS origin, a signed-in owner uploads, saves, reopens and downloads a document; every API call while signed out is refused with 401.
2. The blob folder and the documents database hold no readable PDF bytes, edit lists, asset bytes, names or profile details.
3. A second bootstrap account gets 404 for every one of the first account's documents, versions and profile.
4. After 5 saves, each of the 3 previous versions opens read-only and one is restored as the new current version; older versions are gone, and a save from a stale tab gets 409.
5. Default font, toolbar settings and form mode set in one session apply in the next, and re-uploading a downloaded PDF creates a new document.
6. Migrations run on start under a lock, the nightly backup and a documented restore drill succeed, body limits hold at the gateway and in the service, and the Go checks and the browser-to-stack end-to-end suite run in CI.

## Boundaries

The server side and the web screens that use it: `gateway/`, `contracts/`, `services/auth` (bootstrap command, sessions, JWT, /verify, origin checks), `services/documents` (encryption, documents, versions, restore, sweeper, user_profile), `deploy/compose`, and the web app's sign-in, document, version and preference screens plus the CSP header. Version saves carry an empty `assetRefs` until epic-signatures-and-images fills it. Not registration, email confirmation or recovery (epic-account-lifecycle), not asset upload (epic-signatures-and-images), not hosting or cloud storage (spec Non-goals).

## References

- parent — _bmad-output/initiative-pdf-editor/initiative-pdf-editor.md
- spec — _bmad-output/initiative-pdf-editor/spec-online-pdf-editor/spec-online-pdf-editor.md, Capabilities CAP-7, CAP-8, CAP-9, CAP-12, CAP-14
- constraint — _bmad-output/initiative-pdf-editor/spec-online-pdf-editor/spec-online-pdf-editor.md, Constraints (encryption with server-managed keys, per-user from day one, local-only v1, 50 MB)
- architecture — _bmad-output/initiative-pdf-editor/architecture-online-pdf-editor/architecture-online-pdf-editor.md, AD-5, AD-7, AD-8, AD-9, AD-10, AD-12, AD-13, AD-14, AD-15, AD-16, AD-22, AD-23, AD-24, Consistency Conventions, Structural Seed (Local deployment, Core entities, Save flow)

## Notes

- Waits on epic-text-editing because: the web save and open need the worker's edit-list serialization and open-from-bytes path; the backend can run beside it. At inception, the web save and open entries name 1.2 (open from bytes) and 1.3 (serialize and open a saved edit list) in `after`.
- Decision: one epic, not split into sign-in and storage (user's decision, 2026-12-14).
- Decision: this epic owns applying the saved preferences in the editor and defines the preferences keys (default font, toolbar settings, form mode) that epic-form-filling reads (2026-12-14).
- Assumption: the second account that proves cross-user refusal comes from running the bootstrap command for a second credentials file; registration arrives only in epic-account-lifecycle.
- Unknown: the owner creates the master key, the signing key, the bootstrap credentials file and the mkcert certificate (hitl); the entries that start the services wait on them.
