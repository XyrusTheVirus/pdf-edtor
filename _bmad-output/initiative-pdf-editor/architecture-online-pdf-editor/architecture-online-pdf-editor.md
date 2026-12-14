---
name: 'Online PDF Editor'
type: architecture-spine
purpose: build-substrate
altitude: feature
paradigm: 'Thick client over gateway-fronted microservices; client-side edit model (original + ordered edit list, single writer in a Web Worker); database-per-service'
scope: 'v1 of the online PDF editor: browser editor (CAP-1..7), auth service (CAP-8, CAP-13), document service (CAP-5 storage, CAP-9, CAP-12), Traefik gateway, local deployment'
status: final
created: '2026-12-08'
updated: '2026-12-14'
binds: [CAP-1, CAP-2, CAP-3, CAP-4, CAP-5, CAP-6, CAP-7, CAP-8, CAP-9, CAP-12, CAP-13]
sources:
  - ../spec-online-pdf-editor/spec-online-pdf-editor.md
  - ../spec-online-pdf-editor/scope-tiers.md
companions: []
---

# Architecture Spine — Online PDF Editor

## Design Paradigm

**Thick client over gateway-fronted microservices.**

- **The browser does all PDF work.** It parses, renders, typesets, edits and writes PDFs with MuPDF (WebAssembly) inside one Web Worker.
- **The server never interprets PDF content.** It authenticates users and stores encrypted bytes.
- **Every browser request enters through Traefik.** Traefik routes it and asks the auth service to authenticate it, on every request.
- **Each service owns its own Postgres database.**
- **In the editor, the document state is the original PDF plus an ordered edit list,** owned by one controller in the worker.
- **The target platform is desktop browsers.**

| Layer | Lives in | Owns |
| --- | --- | --- |
| UI (toolbar, page view, frames, signature pad, form stepper) | `apps/web/src/ui` | Rendering results, user gestures, caret display. Emits commands. |
| Edit model (runs in the worker) | `apps/web/src/editmodel` | Edit-list schema, commands, validation, undo/redo, schema migrations |
| Document controller (Web Worker) | `apps/web/src/engine` | The MuPDF document, applying the edit list, coordinate conversion, page rendering, flattening, download encryption |
| Typesetting | `apps/web/src/engine/typeset` | Text extraction, redaction, font choice, line layout, content-stream writing |
| API client | `apps/web/src/api` | HTTP calls to the gateway, generated from `contracts/` |
| Gateway | `gateway/` | Routing, ForwardAuth, header stripping, rate limiting, per-route body limits |
| Auth service | `services/auth` | Users, identities, credentials, sessions, JWT, `/verify`, recovery, login throttling |
| Document service | `services/documents` | Documents, versions, assets, asset references, encryption at rest, blob storage |

```mermaid
flowchart LR
  subgraph Browser
    UI[ui] -->|commands| W
    subgraph W[Web Worker]
      EM[editmodel] --> ENG[engine + typeset<br/>MuPDF]
    end
    W -->|revisioned renders + layout| UI
    UI --> API[api client]
  end
  API --> GW[Traefik gateway]
  GW -->|ForwardAuth every protected request| AUTH[auth service]
  GW -->|/api/auth/*| AUTH
  GW -->|/api/documents/*| DOCS[document service]
  AUTH --> ADB[(auth Postgres)]
  DOCS --> DDB[(documents Postgres)]
  DOCS --> BLOB[(blob store<br/>encrypted)]
  GW --> RDS[(Redis<br/>gateway only)]
```

Arrows show who may depend on whom. Nothing points back up the chain. Services never touch each other's data stores. Traefik's ForwardAuth call to `auth` is the only call from one backend component to another.

## Invariants & Rules

### AD-1 — MuPDF in the browser is the only PDF engine [ADOPTED]

- **Binds:** CAP-1, CAP-2, CAP-3, CAP-4, CAP-6, CAP-7; `apps/web`, all services
- **Prevents:** The on-screen preview and the saved file coming from two different engines, and server-side PDF code growing in parallel.
- **Rule:**
  - All PDF parsing, rendering, text extraction and replacement, form-field handling, flattening and download encryption use the `mupdf` npm package inside `apps/web/src/engine`. The version is pinned exactly (see AD-18).
  - No service imports a PDF library or reads PDF bytes. Uploads are checked only for size and the `%PDF-` magic bytes.
  - No other PDF library enters the frontend.
  - MuPDF has no built-in API for replacing text. The in-house typesetting pipeline in AD-6 provides it.

### AD-2 — The state is the original PDF plus an ordered edit list [ADOPTED]

- **Binds:** CAP-1 to CAP-6, CAP-12
- **Prevents:** Each feature changing the PDF in its own way, which breaks undo and saves, makes the cursor jump, and burns in frames that can then no longer be moved.
- **Rule:**
  - A document's state is `{ base PDF, edit list }`.
  - The base PDF is fixed when the document is created and is never modified. Every version references the same base. A new base means a new document.
  - Every user action is one `editmodel` command.
  - Text edits are applied live to a working copy.
  - Frames (AD-19) and form values (AD-20) stay live objects until download flattens them (AD-11).

### AD-3 — The worker owns the only copy of the edit list [ADOPTED]

- **Binds:** `apps/web`
- **Prevents:** Two copies of the edit list (React state and the worker) drifting apart, saves capturing a different state from the one on screen, and the cursor jumping because of asynchronous round trips.
- **Rule:**
  - `editmodel` and `engine` run inside one Web Worker, which holds the only copy of the edit list and the MuPDF document. Commands are processed in order, one at a time.
  - The UI holds a read-only projection tagged with a monotonic `revision`. Every reply and render carries `revision`, and the UI drops stale ones. The UI never holds a MuPDF object.
  - **One gesture produces one command:** a drag gives one `moveFrame` on drop, and a typing burst gives one `replaceText` amendment.
  - **Undo and redo rebuild state:** base PDF (or a cached checkpoint) plus `list[0..n-1]`. There are no inverse operations.
  - Save first flushes any pending gesture, then serializes the list at a known `revision`.
  - **The UI owns the caret** as a logical position `{anchorId, offset}`, never as pixels. After each command, the worker returns the updated layout and the caret's new logical position.

### AD-4 — One coordinate space, converted only by the engine [ADOPTED]

- **Binds:** CAP-1, CAP-2, CAP-4, CAP-6; the edit-list schema
- **Prevents:** Positions drifting with zoom, pixel density, page rotation or CropBox offsets, which is why edits shift in other editors.
- **Rule:**
  - Every stored position and size is in the page's **unrotated PDF user space** (MediaBox coordinates, points, y up). Pages are addressed by `pageIndex`, which is 0-based in the base PDF.
  - Only `engine` converts between this space and MuPDF's page space, taking CropBox, `/Rotate` and UserUnit into account.
  - The UI's single viewport transform is built from page geometry the engine supplies. Stored data never contains pixels.
  - Frames store their own `rotation` in degrees, relative to the page.

### AD-5 — The edit-list schema is versioned and owned by the frontend; the server never reads it [ADOPTED]

- **Binds:** CAP-12; `apps/web/src/editmodel`, `services/documents`
- **Prevents:** Server and client holding different ideas of what an edit is, old saved documents breaking, and a stale tab dropping commands it doesn't understand.
- **Rule:**
  - The edit list is JSON with a top-level `schemaVersion`. `editmodel` owns the schema and migrations from every earlier version.
  - Opening a document runs those migrations before applying the list.
  - **An app build refuses to open or save a document whose `schemaVersion` is newer than it understands.** It asks the user to reload and never drops unknown commands.
  - The document service stores the edit list as an encrypted blob it never reads. The only plaintext it receives alongside it is `assetRefs` (AD-21).

### AD-6 — One text-replacement pipeline and one font policy [ADOPTED]

- **Binds:** CAP-1, CAP-2, CAP-3; `engine/typeset`
- **Prevents:** Features each removing and writing text in their own way. That leads to black boxes and deleted table lines, fonts that differ by entry point, and text that re-renders differently when a document is reopened.
- **Rule:**
  - **Pipeline.** Text replacement always runs these steps, all inside `engine/typeset`:
    1. Extract the original line from `StructuredText`: characters, font, size, colour, baseline.
    2. Remove its glyphs through **one helper** that calls `applyRedactions(false, REDACT_IMAGE_NONE, REDACT_LINE_ART_NONE, REDACT_TEXT_REMOVE)`. The redaction rectangle is exactly the union of the edited characters' quads, so backgrounds, images, rules and neighbouring lines survive.
    3. Choose the font (see below).
    4. Lay out the text with the in-house line breaker, keeping the original indentation, alignment and baseline grid.
    5. Write a new content stream under a page `/Font` resource.
  - **Font order**, applied when a command is **created** and never at replay:
    1. The original embedded font, when it can be re-embedded (`addFont` accepts TrueType, TTC or CFF) and has every glyph needed.
    2. MuPDF's built-in metric-compatible substitutes (Nimbus Sans, Roman or Mono for Helvetica/Arial, Times or Courier).
    3. A bundled OFL font for gaps (for example Calibri or Cambria metrics). These are loaded lazily from `apps/web/public/fonts` as immutable, versioned files.

    Choices 2 and 3 flag the edit, and the UI shows the "may not match exactly" warning. Toolbar style changes (CAP-3) go through the same order.
  - **The chosen font is recorded in the command**, as `embedded:<fontRef>`, `builtin:<name>` or `bundled:<family>@<version>`. Replay uses the recorded font.
  - **No fonts from third-party CDNs.** Complex scripts (RTL and Indic shaping) are not supported in v1.

### AD-7 — Every protected request is authenticated through Traefik ForwardAuth [ADOPTED]

- **Binds:** CAP-8, CAP-9; `gateway`, all services
- **Prevents:** Forged identities and services each implementing their own token checks.
- **Rule:**
  - **A headers middleware on every router**, public ones included, strips client-sent `X-User-Id`.
  - **ForwardAuth to `auth /verify`** runs on every route except this exhaustive public list:
    - the web app's static routes (`/`, `/assets/*`)
    - `POST /api/auth/login`, `/register`, `/recovery/*`
    - the Google callback (later)

    Adding to the list is a gateway change that needs review.
  - **`/verify` answers either 200 with `X-User-Id`, or 401.** It never answers 200 without the header. Traefik forwards the header through `authResponseHeaders`.
  - **Services reject any request that lacks `X-User-Id`.** That includes the auth service's own protected endpoints, which use the header and never read the cookie directly.
  - **Services publish no ports.** Only Traefik is reachable from the host. `/healthz` and `/readyz` stay on the internal network and return status only.
  - The gateway holds no logic beyond routing, ForwardAuth, header stripping, rate limiting and body limits.

### AD-8 — The auth service is the single owner of identity and sessions [ADOPTED]

- **Binds:** CAP-8, CAP-13; `services/auth`
- **Prevents:** Two sources of user records, user IDs changing when a sign-in method is added or an account is recovered (which would orphan files), hijacking through account linking, and frontend and auth each guessing token lifetimes differently.
- **Rule:**
  - **Users and sign-in methods.**
    - The auth service mints user IDs (UUIDv7) and they never change.
    - One user has many identities (`password`, later `google`) and many factors (later TOTP).
    - Passwords are hashed with argon2id.
    - The auth service stores only sign-in data: username, verified email, credentials, identities, factors and sessions. Profile details (name, phone, preferences) never live here (AD-24).
    - Registration requires a verified email.
  - **Bootstrap account.** The first build ships a minimal login. The owner's account is created by a setup command (`auth bootstrap`) from a git-ignored credentials file. Registration, recovery and Google sign-in arrive in build step 3, and they use the same tables, so no data is migrated. There is no gateway bypass and no fixed user ID.
  - **Sessions and tokens.**
    - Login creates a server-side session with an idle timeout and an absolute lifetime.
    - The session is issued as a JWT signed with an asymmetric key. Claims: `sub`, `sid`, `exp`, where `exp` equals the absolute lifetime. There is no refresh token.
    - `/verify` is the only authority on whether a session is alive, and it extends the idle timeout.
    - On a 401 the UI keeps the in-worker edit list, has the user sign in again, then retries the save.
  - **The signing key** is read from `AUTH_SIGNING_KEY_FILE` and carries a `kid` for rotation. It is backed up offline, like AD-13's key.
  - **Revocation.** Logout, password change and recovery revoke sessions. Recovery revokes all of the user's sessions and keeps the same user ID, so the user's files come back (CAP-13).
  - **Linking.**
    - Only a **verified** email can be a link target or receive recovery mail.
    - A Google identity attaches to an existing user only when both emails are verified.
    - Unverified password identities with that email are removed when the link is made.
    - Once linked, Google is the default sign-in method.
  - **Throttling.** The auth service throttles login and recovery attempts per account, and stores the counters in its own Postgres.

### AD-9 — The JWT travels in an httpOnly cookie, on one origin [ADOPTED]

- **Binds:** CAP-8; `apps/web`, `services/auth`, `gateway`
- **Prevents:** Tokens stored in different places, page scripts reading the token, and a hosted frontend breaking the cookie model.
- **Rule:**
  - The auth service sets the JWT in a `Secure; HttpOnly; SameSite=Lax; Path=/` cookie. Frontend code never reads or stores it.
  - The web app and the API share one origin through Traefik.
  - When hosted, the frontend is built to static files and deployed as its own artifact (container or bucket), and Traefik serves it on the same origin. Moving the frontend to another origin requires revising this AD.

### AD-10 — Database per service, and every query is scoped to the user [ADOPTED]

- **Binds:** CAP-9; all services
- **Prevents:** Data leaking from one user to another, and services coupling through a shared schema.
- **Rule:**
  - `auth` and `documents` each own a separate Postgres database and their own migrations. Neither connects to the other's.
  - The document service has no credentials or sign-in data. `owner_id` is the value of `X-User-Id`. Its only per-user table is `user_profile` (AD-24).
  - Every query and every blob key is filtered by `owner_id`, in the repository layer.
  - The owner filter runs in the same statement as any version check, so an item that exists but belongs to someone else always returns 404, never 403 or 409.

### AD-11 — Downloads are flattened, clean and built in the browser [ADOPTED]

- **Binds:** CAP-7
- **Prevents:** Downloads leaking the edit list or replaced text, the passphrase reaching the server, and the download differing from the screen.
- **Rule:**
  - To download, `engine` applies the edit list, then burns in frames in the same order as the screen (AD-19) and form widgets (AD-20).
  - It saves a standalone PDF with no edit list and no replaced text.
  - An optional passphrase produces an AES-256 password-protected PDF, built in the browser. One helper quotes the passphrase for MuPDF's option string. The passphrase is never sent anywhere.
  - Re-uploading a downloaded file creates a new document with no frames.

### AD-12 — Envelope encryption at rest, inside the document service only [ADOPTED]

- **Binds:** CAP-9; `services/documents`
- **Prevents:** Plaintext reaching storage, a database row decrypting the wrong file without anyone noticing, users' data sharing storage through deduplication, and teams disagreeing on what may be stored unencrypted.
- **Rule:**
  - **Encryption.** Every stored object is encrypted with its own random data key using AES-256-GCM. That includes base PDFs, edit lists, signature assets, images, and document and asset names.
    - The associated data binds the ciphertext to `owner_id`, object kind, object ID and master-key ID.
    - The data key is wrapped by the master key and stored in Postgres with the master-key ID.
  - **Blob keys** are random and prefixed by owner. There is no content deduplication.
  - **Blob store access.** Ciphertext goes only through the `BlobStore` interface (a local folder in v1).
  - **Plaintext allowed in Postgres:** IDs, `owner_id`, timestamps, version numbers, sizes, `schemaVersion`, `assetRefs` and object kind. Nothing else. Profile details (name, phone) are encrypted like any other object.

### AD-13 — Service secrets are read from mounted files [ADOPTED]

- **Binds:** `services/documents`, `services/auth`, `deploy`
- **Prevents:** Keys ending up in git, images or logs, and different key code for each environment.
- **Rule:**
  - The document service reads the master key from `DOCS_MASTER_KEY_FILE`, and the auth service reads its signing key from `AUTH_SIGNING_KEY_FILE`. Each refuses to start without its key.
  - **Locally,** these are git-ignored files.
  - **Hosted,** the source of truth is a GitHub Actions secret. The deploy workflow copies it into the platform's secret store, which mounts it as the file.
  - Every key version has an offline backup.
  - Rotation adds a new key ID, and old IDs stay readable until re-wrapped.

### AD-14 — Versions are immutable, keep current plus 3, and saves use optimistic concurrency [ADOPTED]

- **Binds:** CAP-12
- **Prevents:** Lost work when two tabs or replicas save at once, edits to old versions always failing, and files deleted while still in use.
- **Rule:**
  - A version is an immutable `{ number, edit-list blob, assetRefs }` on the document's fixed base.
  - **Save.**
    - Every save sends `baseVersion`. The new row's number is `baseVersion + 1`, and the database enforces `UNIQUE(document_id, number)`. On a conflict it returns `409` with `currentVersion`.
    - The edit-list blob is written **before** the transaction.
    - Inside the transaction, versions older than current minus 3 are deleted and their blobs are marked unreferenced.
    - A sweeper deletes unreferenced blobs after commit. Orphan blobs are harmless.
  - **Old versions** open read-only. `POST /api/documents/{id}/versions/{n}/restore` copies version *n* into a new current version (with `baseVersion` = current) and goes through the same pruning.

### AD-15 — Services are stateless and scale horizontally [ADOPTED]

- **Binds:** `gateway`, all services
- **Prevents:** State held inside one instance breaking once there are several replicas, and a Redis shared between services coupling them.
- **Rule:**
  - No service keeps per-request or session state in memory.
  - Each service's shared state lives in its own Postgres.
  - Redis is used only by Traefik's distributed rate limiter, which keys by client IP. Traefik trusts `X-Forwarded-For` only from configured proxy addresses.
  - Each service exposes `/healthz` and `/readyz` internally.

### AD-16 — Services share only contracts [ADOPTED]

- **Binds:** the monorepo
- **Prevents:** Services coupling through shared code, which stops them being split or scaled separately.
- **Rule:**
  - Each Go service is its own module, joined by `go.work`. Services never import one another.
  - API shapes are defined once as OpenAPI 3.0.3 in `contracts/<service>.yaml`, including one shared `Problem` schema.
  - Server stubs and the TypeScript client are generated from these contracts (Stack).

### AD-17 — Licence is AGPL-3.0-or-later [ADOPTED]

- **Binds:** the monorepo
- **Prevents:** Breaching MuPDF's licence.
- **Rule:**
  - The repository's own code is licensed AGPL-3.0-or-later.
  - Bundled third-party assets keep their own licences, which are listed in `THIRD_PARTY.md`. For example, OFL fonts are shipped unmodified, with their licence files.
  - The web app shows a link to its source.
  - New dependencies must be compatible with the AGPL.

### AD-18 — Text edits are anchored to the base PDF [ADOPTED]

- **Binds:** CAP-1, CAP-2, CAP-3; `editmodel`, `engine`
- **Prevents:** Edits that point at positions in the working copy, which move after reflow, after undo, or after a `mupdf` upgrade, so a saved document edits the wrong words.
- **Rule:**
  - Every text command anchors to the **base PDF only**: `{pageIndex, anchorId, charRange, originalText, bbox}`. `anchorId` is derived deterministically from the base extraction.
  - A later edit to text that has already been edited **amends** that command, with a range inside the command's new text. Commands never point at positions in the working copy.
  - Before applying a command, the engine checks `originalText` and `bbox`. If they don't match, it flags the edit and doesn't apply it.
  - Upgrading `mupdf` requires the golden test set to pass on saved edit lists from every earlier `schemaVersion`.

### AD-19 — One frame type serves every placed object [ADOPTED]

- **Binds:** CAP-3, CAP-4, CAP-5, CAP-6; `ui`, `editmodel`, `engine`
- **Prevents:** Each epic building its own movable object, screen and download disagreeing on stacking order, and signatures that can't be recoloured.
- **Rule:**
  - **One `Frame` type** with `kind: image | signature | formText | scanPatch`, one UI component, and one command set: `placeFrame`, `moveFrame`, `resizeFrame`, `styleFrame`, `reorderFrame`, `deleteFrame`.
  - **Identity and order.**
    - Each frame has a client-minted UUIDv7 `frameId` and an explicit integer `z`. Only `reorderFrame` changes `z`; selecting a frame never does.
    - The screen and the flattened download both sort frames by `(pageIndex, z, frameId)`. Frames always sit above page content.
  - **Content.** Image and signature frames reference an asset by `assetId` (AD-21). They never embed bytes in the edit list.
  - **Signatures** are vector stroke documents, stored as JSON with their own `schemaVersion` and owned by `editmodel`. They are burned in as PDF vector paths. Colour and stroke width are frame style; size is the frame rectangle. Bold and underline are disabled for signatures.
  - **Scanned pages.** Clicking a page area with no text layer places a `formText` frame. The scan patch (Could tier) is the same frame type, with `kind: scanPatch`.

### AD-20 — Form fields have one identity and one fill path [ADOPTED]

- **Binds:** CAP-4
- **Prevents:** Automatic mode writing field values while manual mode places frames over the same spot, entries vanishing or appearing twice in the download, and radio and checkbox fields that share a name being filled inconsistently.
- **Rule:**
  - **Automatic mode.**
    - A detected field is identified by `{fullyQualifiedName, widgetObjectNumber}` in the base PDF.
    - Text fields are filled with `fillField`, and checkboxes and radios with `setFieldState`. The engine writes the value and regenerates the widget's appearance.
    - Download flattens the widgets: their appearance is burned in and the form is removed.
  - **Manual mode.** The engine returns `candidateSpots: [{pageIndex, rect, hint: text | signature}]` from heuristics such as underlines, empty boxes and "Signature:" labels. The stepper walks those spots and any spots the user adds, in reading order. Each stop places a `formText` or `signature` frame.
  - **Validation.** `editmodel` refuses a frame that overlaps a widget already holding a `fillField` value.

### AD-21 — Assets are references with server-tracked lifetimes [ADOPTED]

- **Binds:** CAP-5, CAP-6, CAP-12; `editmodel`, `services/documents`
- **Prevents:** Deleting a saved signature breaking old versions, one user's edit list referencing another user's asset, and bytes being embedded inside the edit list.
- **Rule:**
  - **Uploads.** Assets (signatures, images) are uploaded separately: images as PNG or JPEG (magic bytes are checked), signatures as stroke JSON.
  - **References.** Every save sends a plaintext `assetRefs` list. The document service checks every referenced asset belongs to the same owner (if not, it answers 422) and pins them to the version.
  - **Deletion.** Deleting an asset only hides it from the picker. The asset is removed once no kept version references it.
  - **Serving.** Assets are served as `application/octet-stream` with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`.

### AD-22 — Cross-site defence has named owners [ADOPTED]

- **Binds:** CAP-8, CAP-9; `services/auth`, `apps/web`, `gateway`
- **Prevents:** Cross-site request forgery (CSRF) slipping through because each team assumes another one handles it. SameSite gives no protection across ports on localhost. Login CSRF needs no cookie at all.
- **Rule:**
  - **Every request that changes state must pass an origin check.** `/verify`, and the public auth endpoints themselves, reject it unless `Origin` (or `Sec-Fetch-Site: same-origin`) matches the configured app origin.
  - **Request format.** All API calls send JSON with the header `X-Requested-With: pdf-editor`.
  - **Google sign-in.** The OAuth state uses its own short-lived `SameSite=Lax` cookie (later).
  - **Content Security Policy.** The web app sends a strict CSP: no inline script, `worker-src 'self' blob:`, and `'wasm-unsafe-eval'` for MuPDF only.

### AD-23 — Operations: migrations, backups, limits [ADOPTED]

- **Binds:** all services, `deploy`
- **Prevents:** Replicas racing each other's migrations, data loss without a restore path, and API routes with no body limit.
- **Rule:**
  - **Migrations** are plain SQL. Each service runs its own on startup, under a Postgres advisory lock, and only adds within a release.
  - **Backups.** A nightly `pg_dump` of both databases, plus a copy of the blob folder, is kept apart from the offline key backups. A documented restore drill is run.
  - **Body limits** are set per route at Traefik and repeated in the service: 50 MB for a PDF upload, 10 MB for an asset upload, 5 MB for an edit-list save.
  - **Request tracing.** Traefik's OpenTelemetry tracing is enabled. Services log the trace ID from `traceparent`, or generate one when it is missing.

### AD-24 — User profile lives in the document service [ADOPTED]

- **Binds:** CAP-3 preferences, CAP-9; `services/documents`, `services/auth`
- **Prevents:** Two owners of user details, and a document service that depends on calling the auth service.
- **Rule:**
  - The document service owns `user_profile`, keyed by `user_id` (the `X-User-Id` value): display name, phone, preferences such as the default font, toolbar settings and the preferred form mode, and other non-sign-in details.
  - The row is created on the first request that carries a new `X-User-Id`. The services never call each other to provision it.
  - Name and phone are encrypted at rest (AD-12). The preferences are a versioned JSON object owned by `apps/web`.
  - Email and username stay in the auth service. The UI reads them from `GET /api/auth/me`, and they are never copied into `user_profile`.
  - Phone is profile data only. Using it for sign-in or 2FA would be a new auth-service decision.

## Consistency Conventions

| Concern | Convention |
| --- | --- |
| IDs | UUIDv7. Services use Go's standard-library `uuid.NewV7()`. Frames are minted by the client. Sent as strings. |
| Timestamps | RFC 3339 in UTC. Stored as `timestamptz`. |
| JSON | `camelCase` fields; `snake_case` database columns |
| Routes | `/api/<service>/...` through Traefik. Assets live under `/api/documents/assets/*`. |
| Errors | RFC 9457 `application/problem+json`, with a stable `type` per error, from the shared `Problem` schema |
| Status codes | `404` means not found or not yours. `409` means a version conflict and carries `currentVersion`. `413` means too large. `422` means an invalid `assetRefs` entry. `401` means not signed in. |
| Logging | JSON via `log/slog`, with `traceId` on every line. Never log content, names, keys, tokens or passphrases. |
| Config | Environment variables. Secrets come from `*_FILE` paths. |
| Worker protocol | Typed messages `{type, revision, payload}`, defined in `apps/web/src/engine/protocol.ts` |
| Edit commands | Named in the imperative (`replaceText`, `placeFrame`, `fillField`); defined only in `editmodel` |
| Fidelity tests | A golden corpus of real PDFs, each rendered after edits and compared against the expected output. The corpus includes text over images, text over table rules, rotated and cropped pages, and form fields. It tracks the "original font kept" rate. |

## Stack

| Name | Version |
| --- | --- |
| Go | 1.27 (toolchain go1.27.5) |
| Node.js | 26 LTS |
| React | 19.3 |
| Vite (TypeScript) | 8.4 |
| mupdf (npm, MuPDF.js) | 1.28.6 (exact pin) |
| oapi-codegen (strict server) | v2.9 |
| openapi-typescript + openapi-fetch | 7.13 |
| Traefik | v3.8 |
| PostgreSQL | 18.7 |
| Redis | 8.12 |
| Mailpit | v1.35.1 |
| Docker (Compose) | 28 |

## Structural Seed

```text
pdf-editor/
  apps/web/
    src/ui/              # toolbar, page view, Frame component, signature pad, form stepper
    src/editmodel/       # schema, commands, validation, undo/redo, migrations (runs in worker)
    src/engine/          # worker entry, protocol.ts, MuPDF document, coordinates, flatten, encrypt
    src/engine/typeset/  # extract, redact helper, font choice, line layout, content-stream writer
    src/api/             # generated client
    public/fonts/        # versioned OFL fallback fonts
  services/auth/         # Go module: users, identities, sessions, JWT, /verify, recovery, throttling
  services/documents/    # Go module: documents, versions, assets, refs, crypto, BlobStore, sweeper
  gateway/               # Traefik static + dynamic config
  contracts/             # auth.yaml, documents.yaml (OpenAPI 3.0.3)
  deploy/compose/        # local stack
  deploy/k8s/            # later
  testdata/golden/       # fidelity corpus
  go.work
  LICENSE                # AGPL-3.0-or-later
  THIRD_PARTY.md
```

### Local deployment (v1)

```mermaid
flowchart TB
  subgraph host[Owner's machine]
    V[Vite dev server<br/>apps/web]
    subgraph compose[Docker Compose: private network]
      T[Traefik :443] --> A[auth]
      T --> D[documents]
      T --> R[(Redis)]
      A --> AP[(Postgres auth)]
      A --> M[Mailpit]
      D --> DP[(Postgres documents)]
      D --> F[(./data/blobs<br/>encrypted)]
      K1[master key file] -.mount.-> D
      K2[signing key file] -.mount.-> A
    end
  end
  Browser --> T
  T -->|/ static, via host-gateway| V
```

Only Traefik publishes a port. The Vite server is reached through Traefik (Compose `host-gateway`, with Vite `allowedHosts` and `server.hmr.clientPort` set), so the app and the API share one origin. A local TLS certificate comes from mkcert.

### Core entities

```mermaid
erDiagram
  USER ||--o{ IDENTITY : "signs in with"
  USER ||--o{ SESSION : has
  USER ||--o{ FACTOR : "2FA (later)"
  DOCUMENT ||--|| BLOB : "fixed base PDF"
  DOCUMENT ||--|{ VERSION : "current + 3"
  VERSION ||--|| BLOB : "edit list"
  VERSION }o--o{ ASSET : "assetRefs (pinned)"
  ASSET ||--|| BLOB : "stroke JSON / image"
  BLOB ||--|| WRAPPED_KEY : "encrypted by"
  USER_PROFILE ||--o{ DOCUMENT : "owner_id (no FK to auth)"
```

`USER`, `IDENTITY`, `SESSION` and `FACTOR` live in the auth database. Everything else, including `USER_PROFILE`, lives in the documents database, where every row carries `owner_id`. There are no foreign keys between the two databases.

### Save flow

```mermaid
sequenceDiagram
  participant UI
  participant W as Worker (editmodel + engine)
  participant T as Traefik
  participant AU as auth
  participant DS as documents
  UI->>W: flush gesture, serialize @revision
  W-->>UI: editList (schemaVersion) + assetRefs
  UI->>T: PUT /api/documents/{id} (baseVersion, editList, assetRefs)
  T->>T: strip X-User-Id
  T->>AU: ForwardAuth /verify (cookie, Origin)
  AU-->>T: 200 X-User-Id | 401
  T->>DS: request + X-User-Id
  DS->>DS: encrypt + write blob (pre-tx)
  DS->>DS: tx: owner filter, insert version baseVersion+1 (UNIQUE) or 409, validate+pin assetRefs, prune > current-3
  DS-->>UI: 200 {version}
  DS->>DS: sweeper deletes unreferenced blobs
```

## Capability → Architecture Map

| Capability | Lives in | Governed by |
| --- | --- | --- |
| CAP-1 inline text editing | `engine/typeset`, `ui` | AD-1, AD-2, AD-3, AD-4, AD-6, AD-18 |
| CAP-2 edit fidelity and reflow | `engine/typeset` | AD-4, AD-6, AD-18 |
| CAP-3 toolbar styling | `ui`, `editmodel` | AD-6, AD-19 |
| CAP-4 form filling (automatic and manual) | `engine`, `ui` stepper | AD-19, AD-20 |
| CAP-5 signature pad and reuse | `ui`, document service assets | AD-19, AD-21, AD-12 |
| CAP-6 movable, resizable frames | `ui` Frame, `editmodel` | AD-4, AD-19 |
| CAP-7 download, optional passphrase | `engine` | AD-11 |
| CAP-8 sign-in | auth service, gateway | AD-7, AD-8, AD-9, AD-22 |
| User profile and preferences | document service | AD-24, AD-12 |
| CAP-9 per-user encrypted storage | document service | AD-10, AD-12, AD-13 |
| CAP-12 current version plus 3 previous | document service, `editmodel` | AD-5, AD-14, AD-21 |
| CAP-13 account recovery | auth service, SMTP | AD-8 |

## Open Questions

None blocking. The fidelity spike (below) is a gate, not an open question.

## Delivery Gates

| Gate | Rule |
| --- | --- |
| Fidelity spike before Epic 1 [ADOPTED] | A time-boxed test on the owner's real PDFs. Stage 1: replace text within one line (the severance-letter date) using the original embedded font, on the original baseline, with nothing else on the page moving. Stage 2: reflow a paragraph, keeping its indent and alignment. Passing it confirms AD-1 and AD-6. Failing it reopens the engine choice before any feature work. |

## Deferred

| Item | Why it can wait |
| --- | --- |
| Google SSO, 2FA (TOTP) | The user chose to implement these later. AD-8 and AD-22 already define the model and the CSRF handling. |
| A signed internal identity token between the gateway and services | v1 runs on one private Compose network, and AD-7 strips headers. Add the token when the system is hosted on shared infrastructure. |
| Hosting provider, Kubernetes manifests, HPA settings, CI/CD pipeline | v1 runs on the owner's machine. AD-9, AD-13 and AD-15 already fix the parts that hosting must keep. |
| Cloud blob storage, production email provider | Hidden behind `BlobStore` (AD-12) and SMTP settings. |
| Metrics and dashboards | Logs and traces (AD-23) are enough for one user. Add them when hosted. |
| Mobile layout | Desktop browsers are the target (spec assumption). |
| Upload malware scanning (Should tier) | When added, it becomes its own service behind Traefik and must keep AD-1 (no PDF editing on the server). |
| Selection pop-up toolbar (Should tier) | UI only. It sends the same `editmodel` commands. |
| Multilingual and complex-script text (Could tier) | MuPDF.js exposes no shaping engine. Revisit together with AD-6. |
| Go router and database library, frontend UI-state library | Seed choices. They cannot cause divergence, because the edit state lives only in the worker (AD-3) and APIs come from the contracts (AD-16). |
