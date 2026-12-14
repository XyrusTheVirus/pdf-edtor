---
review: adversarial (seam attack)
target: ../architecture-online-pdf-editor.md (status draft, updated 2026-12-08)
inputs: ../.memlog.md, ../../spec-online-pdf-editor/spec-online-pdf-editor.md, ../../spec-online-pdf-editor/scope-tiers.md
date: 2026-12-13
lens: Build pairs of units one level down that each obey every AD exactly and still produce incompatible systems. Every pair is a hole. Each one gets a proposed new or tightened AD.
---

# Adversarial Review: Online PDF Editor Architecture Spine

## Verdict

The paradigm is sound: one engine, base plus edit list, a single writer, ForwardAuth, and database per service. But the spine fixes where things live and leaves open what the shared data looks like. Three things are underspecified: what the edit list references (text, assets, frames, fields), who owns asset and blob lifetimes once the server is blind to the edit list, and what exactly the gateway guarantees about identity headers and cross-site requests. Two teams can follow every AD to the letter and still ship a system that loses signatures from old versions, applies text edits to the wrong words after an upgrade, or lets any container on the private network act as any user. The spine is **not ready as a build substrate** until the Critical and High items are closed.

Counts: 4 Critical, 9 High, 9 Medium, 5 Low.

---

## Critical

### C1. Identity header trust has three bypass paths that no AD forbids
**Units:** `gateway` config team vs `services/documents` team (and any future sidecar such as the Should-tier upload scanner).

**Divergence:**
1. **Public routes carry a spoofed header.** AD-7 exempts login, register, recovery, the Google callback and health from ForwardAuth. On those routers Traefik never runs ForwardAuth, so a client-sent `X-User-Id` reaches the backend untouched. Suppose the gateway team exposes `/api/documents/healthz` as public, as AD-7 permits, using a prefix router such as `PathPrefix(/api/documents/healthz)`. Or suppose the auth team reads `X-User-Id` on a public recovery-completion handler ("if present, it's the logged-in user"). Then a forged header is trusted. Every AD is satisfied.
2. **`/verify` answers 200 without the header.** Example: a bug, or an endpoint that returns 200 for "anonymous allowed". The "replacing any value the client sent" guarantee in AD-7 depends on the auth response carrying the header. The spine does not say what happens when it doesn't. The documents team trusts whatever value arrives.
3. **The private network is not a trust boundary.** AD-7 says services "accept traffic only from Traefik on the private network". In the compose seed, Redis, Mailpit, both Postgres instances, auth, and any later scanning service share that network. Nothing in the documents service can tell Traefik apart from another container that sets `X-User-Id` itself. The spine never says how "only from Traefik" is enforced. Each team will assume the other enforces it.

**Proposed rule (tighten AD-7):**
- Every Traefik router, public or not, starts with a headers middleware that **deletes** `X-User-Id` (and any `X-Auth-*`) before ForwardAuth runs.
- `/verify` returns either 200 with a non-empty `X-User-Id` or 401. It never returns 200 without the header.
- Services reject (401) any non-health request that lacks `X-User-Id`. Health routes are served on a separate internal port that Traefik does not route.
- Identity is not a bare header. `/verify` returns a short-lived (60 s) internal JWT with `aud=<service>` (for example `X-Identity-Token`), signed with the auth key. Services verify it with the auth public key, delivered as a `*_FILE`. This turns "only from Traefik" from a network assumption into a cryptographic check. It costs one signature verification per request.

### C2. CSRF protection rests on SameSite=Strict, which gives no protection in the v1 deployment, and no unit owns CSRF
**Units:** `services/auth` (sets the cookie) vs `gateway` (AD-7 says no logic beyond routing, ForwardAuth, rate limits and size) vs `services/documents`.

**Divergence:**
- SameSite is about the *site*, not the origin. v1 runs on the owner's machine, where every `localhost:<port>` is the same site. Any other local web app the owner runs, a malicious npm dev server, or a page served from another port can send a `PUT /api/documents/{id}` that carries the Strict cookie. When hosted later, any sibling subdomain under the same registrable domain gets the same power.
- **Login CSRF** needs no cookie at all. A cross-site form POST to the public `/api/auth/login` signs the victim into the attacker's account. The victim then draws a signature or uploads a document, and it lands in the attacker's storage. That defeats CAP-9's privacy intent.
- Each team has a valid reason to skip CSRF. The gateway team: "AD-7 forbids logic in the gateway." The services: "AD-9 SameSite=Strict covers it." Auth: "login is public."
- The deferred Google SSO callback is a cross-site top-level navigation. A Strict `state` or nonce cookie is not sent on that navigation, so the auth team will quietly loosen the cookie to Lax for everything to make SSO work.

**Proposed rule (new AD, "Cross-site request defence"):**
- `/verify` rejects (403) any state-changing method (POST, PUT, PATCH, DELETE) whose `Sec-Fetch-Site` is not `same-origin`, or whose `Origin` header is not the configured app origin.
- Public auth endpoints apply the same check in the auth service itself. Login, register and recovery get it too.
- All mutating endpoints require `Content-Type: application/json` or a declared multipart type, plus a custom header (`X-Requested-With: pdf-editor`) that the generated client always sends.
- OAuth `state` lives in a separate short-lived Lax cookie. The session cookie stays Strict.

### C3. Assets referenced from an opaque edit list have no owner for their lifetime
**Units:** signatures epic (CAP-5) vs versions and storage (CAP-12, AD-14) vs images epic (CAP-6).

**Divergence:**
- AD-5 makes the edit list an encrypted blob the server never reads. AD-14 says "a blob is deleted only when no remaining version references it". But the server cannot know which assets a version references, because those references live inside the opaque edit list. So:
  - **The signatures epic** builds "delete saved signature" as a hard delete of the asset row and blob. That is correct by AD-10 and AD-12. Every stored version whose edit list holds `placeFrame{assetId}` now fails to reopen, and CAP-12's three previous versions are silently broken.
  - **The images epic** sees the same risk and embeds image bytes inline (base64) in the edit list. That is also allowed: the edit list is the frontend's to shape. The result is two incompatible frame-content models in one schema. Edit-list blobs also grow past 50 MB, and AD-12's per-object handling for "uploaded image" never runs.
- **Cross-user and stale references:** a hand-crafted or buggy edit list can hold a different user's `assetId`. AD-10 turns that into a 404 at reopen. Nothing fails at save time, so the version is stored already broken.
- The ER diagram has no VERSION→ASSET edge at all.

**Proposed rule (new AD, "Asset references are declared, pinned and validated"):**
- Frame content is always an `assetId` reference. Image or signature bytes never appear inline in the edit list.
- Every save request carries a plaintext, server-readable `assetRefs: uuid[]` next to the opaque edit list. This is metadata, not content. The engine derives it from the list, so the UI cannot drift from it.
- The document service checks, in the save transaction, that every ref exists and has the same `owner_id`. On failure it answers `422` with problem type `asset-ref-invalid`. It records `version_asset` rows.
- Deleting an asset is a **soft delete**: it is hidden from the library. The blob and row are garbage-collected only when no retained version references them. Pruning a version (AD-14) releases its refs.

### C4. Version save and prune race across replicas, and the "blob deleted in the transaction" rule cannot be made atomic
**Units:** documents service replica A vs replica B (AD-15 explicitly allows several), and the save path vs the open-previous-version path.

**Divergence:**
- AD-14 says "check baseVersion == current, else 409". A team can implement this as `SELECT current; if equal INSERT`. Under READ COMMITTED with two replicas, two tabs saving at once both pass the check. The rule is obeyed and work is lost.
- "In the same transaction as the save, versions older than current minus 3 are deleted" plus "a blob is deleted only when no remaining version references it". The blob store is a folder, not part of the transaction:
  - If the file is deleted inside the transaction and the transaction rolls back, the version rows survive with their blob gone.
  - If the file is deleted after commit while another request is streaming that version (the user opened version N-3 a moment earlier), that request reads a missing file or a half-unlinked one.
- **Dedupe:** a storage engineer optimising the shared base blob, or the same signature uploaded twice, may move to content-addressed keys (`sha256(plaintext)`) to "dedupe". That obeys AD-12's wording ("own random data key" still holds per row). But across users it leaks whether a given file exists (a confirmation-of-file attack), and it makes AD-10's per-owner blob key scoping meaningless.

**Proposed rule (tighten AD-14 and AD-12):**
- Uniqueness is enforced by the database: `UNIQUE(document_id, number)`. A save inserts `number = baseVersion + 1` and a unique violation maps to 409. Alternatively, use `UPDATE documents SET current = current+1 WHERE id=$1 AND owner_id=$2 AND current=$base` and treat zero rows as 409.
- Blobs are written *before* the transaction under a fresh key. The transaction only marks blobs as unreferenced (tombstones). A background sweeper deletes tombstoned or orphaned blobs after a grace period (≥ 1 h, longer than any request). Blob files are never deleted inside a request.
- Blob keys are `<owner_id>/<uuidv7>`. They are never derived from content. There is no cross-object dedupe. A data key encrypts exactly one object once, with a random 96-bit nonce.

---

## High

### H1. The edit list can reference text by unstable identifiers
**Units:** text-editing epic (CAP-1/2) vs toolbar-styling epic (CAP-3) vs whoever later upgrades `mupdf`.

**Divergence:**
- The text team anchors `replaceText` on MuPDF structured-text indices (`page/block/line/char`), because that is what the engine hands back.
- The styling team anchors `styleText` on the *working copy* after earlier edits were applied. After a reflow edit (AD-6), block and line indices shift, so edit 2 refers to text as it existed after edit 1.
- Undoing edit 1 orphans edit 2. Upgrading `mupdf` 1.28.6 to 1.29 changes stext segmentation, so every saved document applies its edits to different words.
- AD-5 migrations cannot repair this, because they are pure JSON transforms with no engine.

**Proposed rule (new AD, "Text anchors"):**
- Every text command anchors to the **base PDF only**: `{pageIndex, contentStreamRef/char range in base extraction, originalText, bbox}`.
- A later edit to already-edited text **amends the existing command**. Its range is a range within that command's new text. It never chains onto working-copy coordinates.
- The engine checks `originalText` and `bbox` before applying. On mismatch it fails loudly with a flagged edit, and never edits silently.
- The `mupdf` version is pinned exactly. Bumping it requires the golden-test corpus to pass on saved edit lists from every earlier `schemaVersion`.

### H2. There are two owners of the live edit list (`editmodel` on the main thread vs the worker)
**Units:** `editmodel` (owns "command set, undo and redo", AD-2) vs `engine` (holds "the applied edit list", AD-3).

**Divergence:**
- The frames epic keeps frame positions in React state while dragging and commits one `moveFrame` on drop. The text epic sends each keystroke as a command, and undo lives in an `editmodel` store on the main thread.
- The save flow serializes from the worker. A save during a drag, or before a debounced keystroke batch is flushed, writes a list that differs from the screen.
- Undo implemented as "apply inverse" in `editmodel` and as "replay from base" in the engine gives different working copies whenever text reflow is involved.

**Proposed rule (tighten AD-3):**
- `editmodel` code runs **inside the worker**. The worker's list is the only copy.
- The UI holds a read-only projection tagged with a monotonic `revision`. Every command reply and render result carries `revision`, and the UI drops stale renders.
- Undo means rebuilding from base, or from a cached checkpoint, plus `list[0..n-1]`. There are no inverse operations.
- Each gesture produces exactly one command: a drag gives one `moveFrame`, and a typing burst coalesces into one `replaceText` amendment. Save first flushes pending UI gestures, then requests serialization at a known `revision`.

### H3. Frame identity and z-order are not defined, so flatten order differs from screen order
**Units:** UI frame component (CAP-6) vs engine flatten (AD-11) vs form-mode epic (CAP-4).

**Divergence:**
- The UI renders frames in DOM order, by most recently selected, so a clicked frame comes to the front. The engine burns frames in edit-list order, by creation.
- The form epic places field-text frames and expects them above images. The signatures epic expects signatures on top.
- The download shows an image covering a signature that looked visible on screen. That breaks CAP-6's "saved PDF shows the content at the final position" and the WYSIWYG premise of AD-1.
- The Conventions say IDs are "minted by the service that owns the entity", but frames are owned by no service. One team uses an incrementing integer and another uses `crypto.randomUUID()` (v4).

**Proposed rule (new, under AD-2):**
- Frames carry a client-minted UUIDv7 `frameId` and an explicit `z` integer, changed only by `reorderFrame`.
- The UI and the flatten step both sort by `(pageIndex, z, frameId)`. Frames always sit above base page content.
- "Bring to front" is a command. Selection never changes the order.

### H4. Form-field identity and fill path are ambiguous (AcroForm value vs frame)
**Units:** form auto-mode epic vs frames epic vs flatten.

**Divergence:**
- AD-2 lists a "fill field" command. The spec's constraint says one frame component serves "form-field text".
- Team A fills detected fields by writing AcroForm `/V`, keyed by field *name*. Names are shared across kids: radio groups and duplicate names show one value in several widgets.
- Team B places a frame over each widget's rect.
- Flatten (AD-11) "burns in every frame". If it ignores widget values, auto-mode entries disappear from the download, or they render through `NeedAppearances` differently in each viewer.
- When the same form is filled in manual mode, that produces frames, and switching modes double-renders the entries.

**Proposed rule (new AD, "Form fields"):**
- A detected field is identified by `{fullyQualifiedName, widgetObjectNumber in base PDF}`.
- Text fields are filled by a `fillField` command whose value the engine writes to the widget and regenerates the appearance for. Checkboxes and radios are filled by `setFieldState`.
- At download, the engine flattens widgets (appearance burned, AcroForm removed), exactly as it does frames.
- Manual mode places ordinary frames.
- One document may use both modes, but a widget that has a `fillField` cannot also receive an overlapping frame. The UI enforces this through `editmodel` validation.

### H5. "PDF user-space points with the PDF's own origin" clashes with MuPDF's page space
**Units:** engine team (uses MuPDF APIs) vs UI viewport-transform team.

**Divergence:**
- MuPDF.js reports page coordinates in *fitz page space*: origin at the top-left of the CropBox, y pointing down, with `/Rotate` already applied.
- AD-4 literally says PDF user space with the PDF's own origin: bottom-left, y up, unrotated MediaBox.
- The engine team stores what MuPDF returns. The UI team implements AD-4 literally. On a rotated page, or one with a non-zero CropBox origin (very common in scanned and insurance forms), every frame is mirrored or offset.
- Both teams obey AD-4, because the engine team considers fitz space "PDF page space".

**Proposed rule (tighten AD-4):**
- Name exactly one space. The recommendation is the **unrotated PDF user space of the page (MediaBox coordinates, y up)**, because it survives engine changes.
- The engine is the only code that converts between it and MuPDF page space, using the page's CropBox, Rotate and UserUnit.
- The viewport transform is computed from data the engine provides, not recomputed in the UI.
- `pageIndex` is 0-based in the base PDF.
- Frames store their own `rotation` (degrees, relative to the page).

### H6. Account linking by email allows pre-hijacking (data model fixed now, feature later)
**Units:** auth team (password registration in v1) vs auth team (Google linking later, AD-8).

**Divergence:**
- v1 registration does not verify email. Nothing requires it, and AD-8 only says the *Google* email must be verified.
- An attacker registers `victim@example.com` with a password. Later the victim signs in with Google, and AD-8 links Google to the attacker-created user and makes Google the default.
- The attacker keeps the password identity and reads everything the victim then uploads.
- The reverse case: recovery sends mail to an unverified address.

**Proposed rule (tighten AD-8):**
- An identity's email is a link target only if it is `verified`.
- Password registration starts unverified and verification happens by email (Mailpit locally). Recovery only sends to verified addresses.
- Linking into an account that has an unverified password identity removes that identity and revokes all its sessions.
- Linking requires a live session or a fresh verification of the existing account.

### H7. The edit-list `schemaVersion` has no forward-compatibility rule, so a stale tab silently drops commands
**Units:** a deployed new client vs a stale SPA tab of the old build, both obeying AD-5.

**Divergence:**
- After a deploy, an old tab opens a document saved by the new build at `schemaVersion: 4`. The old build knows up to 3.
- One defensible reading of AD-5 skips unknown commands. The old tab applies the list partially. The user makes one edit and saves with `baseVersion = current` (no 409), writing `schemaVersion: 3`. The v4 commands are gone permanently, and the loss propagates through pruning (AD-14).
- Migrations that call the engine (for example to re-anchor text) also cannot run in the pure JSON migration path.

**Proposed rule (tighten AD-5):**
- A client refuses to open an edit list whose `schemaVersion` is greater than its own and prompts a reload. It never skips an unknown command type: that is fatal.
- Save sends `schemaVersion` as plaintext metadata. The server rejects (409 `client-outdated`) a save whose `schemaVersion` is lower than the current version's. This keeps AD-5's "never reads the list": the server compares only the declared number.
- Migrations are pure, deterministic JSON→JSON functions with golden fixtures.

### H8. Restoring a previous version always conflicts, and no unit owns the restore path
**Units:** CAP-12 UI epic vs documents service (AD-14).

**Divergence:**
- The user opens version N-2 (CAP-12) and edits it. Save sends `baseVersion = N-2`, which is not current, so AD-14 returns 409 every time.
- The UI team either retries with `baseVersion=current`, which is a silent overwrite of exactly the kind AD-14 forbids, or never lets the user act on old versions.
- The services team may add a `PUT ?force=true`. That is not forbidden either.

**Proposed rule (extend AD-14):**
- Previous versions open **read-only**.
- "Restore" is an explicit `POST /api/documents/{id}/versions/{n}/restore {baseVersion: current}`. It creates version current+1 that reuses version n's blob refs and asset refs, and it obeys the same concurrency check.
- No force or overwrite parameter exists.

### H9. Ciphertext is not bound to its owner or object, so a row-to-blob mix-up decrypts silently
**Units:** documents repository layer vs `BlobStore` implementation vs the future cloud `BlobStore`.

**Divergence:**
- AD-12 uses per-object keys but says nothing about authenticated data.
- Suppose a repository bug, a migration, or a later cloud-storage move points user A's version row at user B's blob key along with B's wrapped key. That can happen when keys are copied together during a restore or a re-wrap job. The service decrypts and serves B's PDF to A.
- AD-10's owner filter was applied to the *row*, which is A's, so every rule held.

**Proposed rule (tighten AD-12):**
- AES-GCM AAD = `owner_id || object_kind || object_id || master_key_id`.
- The wrapped data key's own AAD includes `owner_id` and `object_id`.
- A decryption failure is a 500 with an alert, never a fallback.

---

## Medium

### M1. The `/api/assets/*` route contradicts the route-prefix convention
The diagram routes `/api/documents/* /api/assets/*` to the documents service. The Conventions say "the route prefix matches the service name". The gateway team writes `/api/assets`, while `contracts/documents.yaml`, as generated, uses `/api/documents/assets`. Both are justified by the spine.
**Rule:** Assets live under `/api/documents/assets/*`. Drop `/api/assets` from the diagram.

### M2. The SPA itself is not on the public route list
AD-7 says ForwardAuth runs on *every* route except the listed auth endpoints. The static `/` route (Vite or the built SPA) is not listed. Under a literal reading, the login page needs auth to load. The gateway team must break either AD-7 or login.
**Rule:** List public routes exhaustively in AD-7: the SPA shell and static assets, the auth public endpoints, and nothing else. Every route also gets the header-strip middleware from C1.

### M3. Rate-limit keys and login brute force have no owner
Traefik's Redis limiter keys by client IP by default. Behind any proxy, or with `forwardedHeaders.insecure`, the IP is spoofable or shared. The auth team assumes "gateway rate limiting" covers password guessing. The gateway team keys by IP only, which does not throttle per account.
**Rules:**
- Traefik trusts `X-Forwarded-For` only from configured proxy CIDRs.
- The auth service owns per-account login and recovery throttling, stored in the auth Postgres.
- Redis is the gateway's store only. Services do not use it. This stops the auth team from reusing it for a session cache that would couple stores (AD-10/15).

### M4. Session lifetime, JWT expiry and refresh are unspecified
The frontend team builds silent refresh against a `/refresh` endpoint. The auth team issues 30-day JWTs and relies on `/verify`'s session check. Or the reverse: 15-minute JWTs with no refresh, which logs the user out mid-edit and loses unsaved commands.
**Rule:**
- Sessions are server-side with an idle TTL and an absolute TTL in the auth database.
- The JWT `exp` equals the absolute TTL, and cookie `Max-Age` matches it.
- `/verify` is the only liveness authority, and it slides the idle TTL.
- On a 401 the UI keeps the in-worker edit list and re-authenticates before retrying the save.

### M5. Fallback-font resolution is not recorded, so reopening renders differently
AD-6 resolves the fallback font at apply time. After a font-bundle update (Liberation 2.1 to 2.2), or a change in the "closest" heuristic, reopening a saved document picks a different font and reflows differently. That is the "edited text shifts" failure the spec forbids.
**Rule:**
- `replaceText` records the resolved font (`embedded:<fontRef>` or `bundled:<family>@<bundleVersion>`).
- Bundled fonts are immutable versioned files, and old versions stay shipped.
- The selection heuristic runs only when a command is created, never at replay.

### M6. The signature asset format is unspecified, while CAP-3 requires restyling signatures
The signatures epic stores a PNG raster. The toolbar epic must apply colour (CAP-3: "styles edited text and placed signatures") and needs vector strokes. The images epic stores whatever the user uploads.
**Rule:**
- A signature asset is a vector stroke document (a JSON path schema owned by `editmodel`, versioned with `schemaVersion`).
- Colour and stroke width are frame properties, not baked into the asset.
- Image assets are PNG or JPEG only.

### M7. Serving assets from the app origin enables stored XSS (SVG and HTML sniffing)
An image upload of `image/svg+xml`, or a mislabelled HTML file, served from `/api/.../assets/{id}` on the same origin as the session cookie executes script. AD-1 stops the server parsing PDFs but says nothing about other content.
**Rules:**
- Upload accepts only PNG and JPEG, with a magic-byte check (not interpretation).
- Downloads are served as `application/octet-stream` with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`.
- The app sends a strict CSP: no inline script, `worker-src 'self' blob:`, `wasm-unsafe-eval` scoped as MuPDF needs.

### M8. Document metadata classification ("no plaintext content" in Postgres)
The listing team stores the filename and page count in plaintext for the document list. Another team reads AD-12's "Postgres holds no plaintext content" and encrypts filenames, which breaks server-side sorting and search. A filename like "severance-letter-Acme.pdf" is sensitive.
**Rule:** Define the allowed plaintext metadata explicitly: ids, owner, timestamps, version numbers, sizes, `schemaVersion`, `assetRefs`. Encrypt filename and title as an object like any other.

### M9. Concurrent DB migrations on replica startup; base-blob immutability unstated
- Migrations are "applied on startup". With N replicas (AD-15) they race. Each team picks its own lock.
- The ER diagram allows each VERSION its own base blob. A text team optimising reopen speed can save the working copy (text edits applied) as a new base and obey AD-14. That breaks AD-2 ("base never modified") and AD-11's removal of replaced text across versions.

**Rules:**
- The migrations runner takes a Postgres advisory lock.
- The base blob is fixed at document creation, and every version references the same base. A new base means a new document.

---

## Low

- **L1. Ownership must be checked before the 409.** A 409 carrying `currentVersion` for someone else's document reveals that it exists and how many times it was saved. Rule: the owner filter and the concurrency check are one statement (see C4), so a non-owner always gets 404.
- **L2. `/healthz` and `/readyz` exposure.** Readiness bodies can list dependency hosts. Rule: health routes stay internal only (see C1), with status-only bodies.
- **L3. The Mailpit `latest` tag is unpinned**, which breaks reproducibility. Pin it like everything else.
- **L4. Per-route size limits are unspecified.** 50 MB applies to "upload". Edit-list PUT and asset uploads need their own Traefik `buffering` limits, for example 5 MB and 10 MB, so no route is unlimited.
- **L5. Auth handlers have two identity paths.** Auth's own protected endpoints (logout, change password) could read the cookie directly instead of `X-User-Id` or the internal token, giving a second verification path inside the same service. Rule: auth handlers behind ForwardAuth use the same identity input as other services.

---

## Proposed AD changes, summarised

| ID | Change | Closes |
| --- | --- | --- |
| AD-7 (tighten) | Strip identity headers on every router. `/verify` returns 200-with-header or 401. Services require identity. Internal signed identity token with `aud`. Health routes internal. Public routes listed exhaustively. | C1, M2, L2, L5 |
| AD-new "Cross-site defence" | Origin or Sec-Fetch-Site check in `/verify` and on public auth endpoints. Custom header plus JSON content type. Separate Lax OAuth-state cookie. | C2 |
| AD-new "Asset refs" | Assets are references only. Plaintext `assetRefs` on save, owner-validated (422). `version_asset` pins. Soft delete and GC. | C3 |
| AD-14 (tighten) | DB-enforced version uniqueness. Blobs written before the transaction, tombstoned in it, swept later. Read-only old versions and an explicit restore endpoint. | C4, H8, L1 |
| AD-12 (tighten) | Random, owner-prefixed blob keys, no dedupe. AAD binds owner, kind, id and key id. Explicit allowed-plaintext metadata list. Base blob fixed per document. | C4, H9, M8, M9 |
| AD-new "Text anchors" | Anchor to the base PDF with an `originalText`/`bbox` check. Amend, don't chain. Pinned `mupdf` with a golden corpus. Record the resolved font. | H1, M5 |
| AD-3 (tighten) | `editmodel` runs in the worker. Revisioned projection. Replay-based undo. One command per gesture. | H2 |
| AD-2 (extend) | `frameId` UUIDv7 plus explicit `z`. One sort rule for screen and flatten. Form-field identity and a widget fill/flatten path. | H3, H4 |
| AD-4 (tighten) | One named coordinate space (unrotated MediaBox, y up). The engine is the only converter. 0-based `pageIndex`. Frame rotation. | H5 |
| AD-8 (tighten) | Only verified emails can be link targets or receive recovery mail. Unverified identities are removed on link. Session TTLs, with `/verify` as the sole liveness authority. | H6, M4 |
| AD-5 (tighten) | Refuse newer schemas. Unknown commands are fatal. Server rejects schema downgrade on save. Pure migrations. | H7 |
| Conventions | Asset routes under `/api/documents/`. Per-route size limits. Advisory-locked migrations. IP-trust CIDRs and per-account throttling in auth. Redis is gateway-only. Asset MIME allowlist, nosniff/attachment, CSP. Mailpit pinned. Vector signature format. | M1, M3, M6, M7, M9, L3, L4 |
