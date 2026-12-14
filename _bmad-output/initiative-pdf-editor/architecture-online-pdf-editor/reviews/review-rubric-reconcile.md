---
reviews: architecture-online-pdf-editor.md (status draft, updated 2026-12-08)
against: SPEC-online-pdf-editor + scope-tiers.md; decision log .memlog.md
reviewer: independent (rubric + reconcile)
date: 2026-12-13
---

# Review: Rubric and Reconcile — Online PDF Editor architecture spine

## Verdict

The spine is strong on the client edit model (AD-1..AD-6), identity (AD-7..AD-10) and storage (AD-12..AD-14). It is **not yet ready to drive epics**. The one critical gap: the adopted "every request through ForwardAuth" rule (AD-7) gives the spec's build order nowhere to run. Steps 1 and 2 come before sign-in, but the document service cannot be reached without an identity. The spine also has no rule for the "per-user from day one" owner ID. Four high findings cover cross-unit seams the spine leaves open: asset references hidden inside an edit list the server never reads, the single frame component and form-field filling, the recovery channel, and header spoofing on public routes. Fix the critical and high items and the spine can drive epics.

---

## Part 1 — Rubric

| Check | Result | Notes |
| --- | --- | --- |
| Fixes the real divergence points for epics, misses none | **Partial** | Misses: pre-auth identity (C1), asset references across versions (H1), the frame component and form-field model (H2), caret and text-target identity (M2), signature data format (M3) |
| Every AD Rule is enforceable and prevents its divergence | **Mostly** | AD-7 has two holes (H4). AD-14's "same transaction" cannot cover a filesystem blob store (M5). AD-2's "fill field and similar" is open-ended (H2). |
| Nothing under Deferred could let two units diverge | **Fails on 3 rows** | The frontend state library, the testing strategy (golden-test harness) and the Go migrations runner, all shared across epics or services (M4) |
| Covers every spec capability (CAP-1..9, 12, 13) | **Yes in the map, thin in places** | CAP-4 manual mode (M1), CAP-5 before sign-in (C1), CAP-13 recovery channel (H3) |
| Every owned dimension decided, deferred, or an open question | **Partial** | Deployment: local only, decided. Infra: Compose, decided. Operations: data backup and restore, migration locking and metrics are missing (M5, L5). Security: session lifetime and JWT signing-key handling are missing (M6), and the header strip has a hole (H4). The spine has **no Open Questions section**, and the memlog's token-lifetime question was never carried over (M6, L5). |

---

## Findings

### CRITICAL

#### C1 — The build order cannot run: steps 1 and 2 have no identity, and "per-user from day one" has no owner ID
- **Spec:** Build order (1) text editing and local save, (2) signatures and images, (3) sign-in. The data model and storage are per-user from day one. CAP-5 requires a signature to survive into a later session, and that requirement lands in step 2, before sign-in.
- **Spine:** AD-7 (adopted) runs ForwardAuth to `auth /verify` on every non-public route. AD-10 takes `owner_id` only from `X-User-Id`. AD-8 says only the auth service mints user IDs. So before the auth service exists, the document service is unreachable. Asset storage for CAP-5 in step 2 cannot work. Nothing says which `owner_id` pre-auth data gets, or how it joins the real account when sign-in lands. Without a rule, each epic will improvise: step 1 may save to IndexedDB, step 2 may store signatures in localStorage or hard-code an ID in a handler. That is exactly the divergence and orphaned data AD-8 exists to prevent.
- Step 1's "local save" is satisfiable as a browser download (AD-11), so step 1 can run with no backend. Server-side editability (memlog [ADOPTED]: base plus edit list per version) and step 2's reusable signatures cannot.
- **Fix:** add **AD-18 "Pre-auth bootstrap identity"**:
  - Before the auth service ships, a Compose profile `preauth` swaps ForwardAuth for a Traefik `headers` middleware. That middleware sets `X-User-Id` to a fixed owner UUID read from config (`OWNER_USER_ID_FILE`).
  - The document service code is identical in both modes. It never knows which mode it runs in.
  - The auth service's first migration seeds the owner user **with that same UUID** (a documented exception to "auth mints IDs"), so all step 1 and 2 data belongs to the real account when sign-in lands.
  - The `preauth` profile is forbidden outside local Compose and is removed once AD-7 is live.
  - Add a matching Deferred or roadmap note saying the gateway rule (AD-7) is fully enforced from build step 3.

### HIGH

#### H1 — Asset references live inside the edit list, which the server never reads, so pruning, deletion and old versions break
- AD-5 says the document service never reads the edit list. AD-14 says a blob is deleted only when no remaining version references it, and that versions are immutable.
- Placed signatures and images (CAP-5, CAP-6) are `ASSET` rows. The edit list must refer to them somehow: by asset ID or by embedded bytes, and the spine does not say which. If it is by ID, the server cannot know which assets a version uses. Deleting a saved signature then silently breaks CAP-12's previous versions and later downloads. If images are embedded, the edit list grows and duplicates per version.
- **Fix:** amend AD-5 and AD-14:
  - Frames reference content by `assetId` only, never inline bytes.
  - Every save request carries a top-level `assetRefs: [assetId]` alongside the opaque edit list. The service stores these refs per version and checks ownership in the repository layer.
  - An asset referenced by any retained version cannot be hard-deleted. A user's "delete signature" hides it from the picker (soft delete), and the asset is collected when its last referencing version is pruned.
  - Add `VERSION }o--o{ ASSET` to the entity diagram.

#### H2 — "One frame component" and form-field filling are not fixed by any AD
- **Spec constraint:** one movable, resizable frame component serves images, drawn signatures, the scan patch and form-field text.
- **Spine:** the CAP map says "ui (one frame component)", but no AD rule says it. AD-2 lists "fill field and similar", which leaves open a separate field-value path.
- For CAP-4 automatic mode the spine does not decide between two approaches:
  - (a) Write the value into the AcroForm widget.
  - (b) Place a form-text frame over the widget's rectangle.
- It also does not say what flattening does with the original widgets. Left open, the forms epic and the frames epic will build two models, and downloads may show duplicated or still-interactive fields.
- **Fix:** add **AD-19 "One frame model"**:
  - One `Frame` edit-model type with `kind: image | signature | formText | scanPatch` (`scanPatch` is reserved for the Could tier). It has page-space `rect` (AD-4), optional `assetId`, and optional `text` plus `style`.
  - One `ui/frame` component renders every kind.
  - The commands are `placeFrame`, `moveFrame`, `resizeFrame`, `updateFrame`, `deleteFrame`, and nothing kind-specific.
  - Automatic mode creates `formText` frames at the detected widget rectangles.
  - On download, the engine removes or flattens the AcroForm widgets those frames cover, so no live field remains under the burned-in text.
  - Replace "fill field and similar" in AD-2 with a closed list of commands.

#### H3 — CAP-13 recovery has no guaranteed channel
- The memlog [ADOPTED] decision says the auth service uses "username+password". The spine says recovery goes by email through SMTP (Mailpit), but AD-8 never requires a user to have a verified email.
- A username-only account cannot complete CAP-13 ("a user who forgot their sign-in ... sees all their stored documents again").
- **Fix:** add to AD-8:
  - Registration requires an email address, verified before recovery is allowed. It is stored on the `password` identity and is unique per user.
  - Recovery links are single-use, short-lived (for example 30 minutes) and stored hashed. Completing recovery revokes all sessions.
  - Note that 2FA-before-recovery (Should) will slot in as a factor check before the reset step.

#### H4 — AD-7 has two enforceability holes: spoofed `X-User-Id` on public routes, and the static app route
1. Traefik replaces `X-User-Id` through `authResponseHeaders` only on routes that use ForwardAuth. On the public auth routes (login, register, recovery, health), a client-supplied `X-User-Id` passes straight through to the auth service. Any future handler that reads it is spoofable.
2. AD-7's exception list does not include the web app's own static route (`/`), which Traefik also serves (deployment diagram). Read literally, the login page itself needs a valid session.
- **Fix:** amend AD-7:
  - A global Traefik `headers` middleware strips `X-User-Id` from **every** incoming request before any other middleware runs.
  - The public exceptions are: the static web app routes, login, register, recovery, the Google callback (later) and health.
  - The auth service's public handlers must never read `X-User-Id`.

### MEDIUM

#### M1 — CAP-4 manual mode: where the "spots" come from is undecided
- The spec assumption says manual mode steps the user through places to fill or sign on forms **with no detectable fields**. The spine assigns "ui (stepper)" but never says what supplies the stops. They could be an engine heuristic (underscores, empty boxes, "Signature:" labels), spots the user marks, or both. If the forms epic and the engine epic each assume the other produces them, nothing does.
- **Fix:** decide in the spine:
  - The engine returns `candidateSpots: [{page, rect, hint: text|signature}]` in page space (heuristic detection in `engine` only).
  - The stepper walks those spots and any frames the user added, in reading order. Each stop places a `formText` or `signature` frame (AD-19).
  - If you would rather not decide now, list this as an Open Question owned by the forms epic.

#### M2 — Caret and text-target identity across the worker boundary (CAP-1 "cursor never jumps")
- AD-3 serializes commands, but the spine does not say:
  - who owns the caret (UI or worker);
  - how a caret position is addressed;
  - how `replaceText` identifies its target so it can be re-applied on a reopened base PDF.
- An async round trip with no addressing rule is the classic source of cursor jumps.
- **Fix:** add to AD-3 and AD-4:
  - The engine returns a text-layout model with stable IDs (`page`, `blockId`, `lineId`, character offsets). These IDs are derived deterministically from the unmodified base PDF.
  - `replaceText` targets `{page, blockId, start, end}`.
  - The UI owns the caret as `{blockId, offset}` and never as pixels. After each command the worker returns the updated layout and the caret's new logical position. The UI does not move the caret optimistically by pixel.

#### M3 — Signature data format and CAP-3 styling of signatures
- CAP-3 lets the user style "edited text **and placed signatures**" (size, color). Whether a signature is stored as a raster PNG or as vector strokes decides whether color can change, how it scales, and what the engine burns in. Two epics (the signature pad and the toolbar) touch this format.
- **Fix:** decide in AD-12 or AD-19:
  - The signature asset is stored as vector strokes (for example SVG path or stroke JSON, in page-independent units).
  - The frame carries `style.color`, and size is the frame rectangle.
  - The engine renders strokes as PDF vector paths on flatten.
  - Bold and underline do not apply to signatures, and the toolbar disables them.

#### M4 — Deferred rows that can let units diverge
- **"Frontend state library":** the UI work is spread across several epics (editing, frames, forms, auth screens). The first one to need state picks for all, or each picks its own.
- **"Go libraries ... migrations runner":** two services. The Migrations convention ("plain SQL, applied on startup") needs one runner behaviour, including locking across replicas (AD-15).
- **"Testing strategy per epic":** the golden-test harness compares fidelity across CAP-1, 2, 4, 6 and 7. Per-epic harnesses will diverge.
- **Fix:** move these three out of Deferred:
  - Name one frontend state approach now. A small store is enough, since edit state lives in the worker.
  - Name one Go migration runner for both services, with a Postgres advisory lock.
  - Name one shared golden-test harness in `apps/web/test/golden` (render the base PDF and the saved PDF with MuPDF, then compare pixels and text against a tolerance) that every editing epic uses.

#### M5 — Operations: data backup, migration races, and the blob store outside transactions
- Only the master-key backup is mandated. Postgres (wrapped keys) and `./data/blobs` have no backup or restore rule. Losing the wrapped-key table loses everything, just as losing the master key does.
- AD-14 says pruning happens "in the same transaction", but filesystem deletes cannot be transactional.
- "Applied on startup" migrations race once there is more than one replica (AD-15).
- **Fix:**
  - Add an operations AD: a nightly `pg_dump` of both databases plus a copy of the blob folder, kept with but separate from the offline key backup, and a documented restore drill.
  - Blob deletion runs **after** commit, as an idempotent sweep of unreferenced blobs. Writes go blob first, then the row (orphan blobs are harmless and swept later).
  - Migrations take a Postgres advisory lock.

#### M6 — Session and JWT lifetime, refresh, and signing-key handling are undecided
- The memlog question "implies token lifetime/refresh/revocation design" was only half resolved. Revocation is covered by the per-request `/verify`. Lifetime, sliding renewal and the JWT signing key (storage, rotation, `kid`) are not.
- AD-13 covers only the documents master key.
- **Fix:** add to AD-8:
  - A session absolute lifetime and an idle timeout, for example 7 days and 24 hours. `/verify` slides the idle window.
  - The JWT `exp` equals the session expiry, with no refresh token, since `/verify` already checks liveness.
  - The signing key is loaded from `AUTH_SIGNING_KEY_FILE` and carries a `kid` for rotation, with an offline backup like AD-13's.
  - Password hashing uses argon2id.

#### M7 — Editing scanned PDFs (best effort) has no mechanism
- The non-goals allow editing a scan "even if the result looks slightly foreign". AD-6 assumes a text layer, which scans lack, so the spine says nothing about what clicking on a scan does.
- **Fix:** add to AD-6: when a page has no text layer under the click, the editor places a `formText` frame there, using the AD-19 frame. The "scan patch" (Could) is the same frame with `kind: scanPatch`, which keeps the spec's frame constraint.

#### M8 — "Frontend and backend deployed separately" versus the same origin in AD-9
- AD-9 needs one origin, and its `SameSite=Strict` cookie is scoped to the gateway. The spec requires the frontend to be deployed separately. Locally this works: the Vite server runs on the host, behind Traefik. For hosting, nothing says how a separately deployed frontend (CDN or its own container) keeps the one origin.
- **Fix:** state the hosted shape in AD-9:
  - The frontend is built to static files and deployed as its own artifact (its own container or bucket).
  - Traefik still fronts it on the same origin.
  - If it ever moves to a different origin, that requires revisiting AD-9. It is not an epic-level choice.

#### M9 — Opening a previous version versus AD-14's 409 rule
- CAP-12 only requires opening a previous version. But a user who edits an opened older version and saves will always get a 409, because its base is not the current version. The UI and API epics will invent "restore" differently.
- **Fix:** in AD-14, either declare previous versions read-only in v1 (the UI offers "Download" and "Restore as new version"), or define restore as `POST /versions/{n}/restore`. Restore creates a new current version from version n, takes `baseVersion = current`, and goes through the normal prune.

### LOW

- **L1 — Provenance tags disagree with the memlog.**
  - AD-3 (single writer) and AD-12 (envelope encryption) are tagged [ADOPTED], but their memlog entries are plain architect decisions.
  - AD-4, AD-6 and AD-9 were user-confirmed on 2026-12-13 but are untagged.
  - AD-5 is tagged [ADOPTED], but the memlog lists it under architect proposals, not among the confirmed ADs.
  - The frontmatter `updated` (2026-12-08) predates the confirmations, and `status: draft`.
  - **Fix:** realign the tags with the memlog, bump `updated`, and set status after the fixes.
- **L2 — Plaintext metadata.** "Postgres holds no plaintext content" is ambiguous about document titles and filenames, and signature names. **Fix:** either encrypt user-supplied names under AD-12, or state explicitly that names are allowed in plaintext.
- **L3 — Local TLS and pinning.** Traefik `:443` locally needs a certificate decision (mkcert or the Traefik default). Mailpit is pinned to "latest". **Fix:** name the cert approach and pin the Mailpit version.
- **L4 — Style-driven font fallback.** Toolbar bold or font changes (CAP-3) can require a variant the embedded subset lacks. **Fix:** AD-6 should say style changes go through the same fallback policy and warning.
- **L5 — No Open Questions section, and observability is missing.** **Fix:** add an Open Questions section (M1 if not decided; the restore semantics if M9 stays open). Add metrics and tracing to Deferred with a reason, since only logging is decided now.
- **L6 — Desktop-browser assumption not recorded.** **Fix:** add one line to the paradigm or Deferred: desktop browsers are the target, and mobile layout is deferred.
- **L7 — `SameSite=Strict` lands as signed out on external links** (for example a link from an email). **Fix:** accept this and note it, or use `Lax` for the session cookie together with the CSRF protection of `/api` accepting only JSON or a custom header.

---

## Part 2 — Reconcile (spec → spine)

Legend: **L** = landed · **P** = partial · **M** = missing · **X** = contradicted or blocked

### Capability success criteria

| Item | Status | Where / gap |
| --- | --- | --- |
| CAP-1 cursor placed at click, never jumps | P | AD-3 and AD-4. Caret addressing is not defined (M2). |
| CAP-2 indistinguishable font, size, baseline and position; fallback plus warning; reflow keeps indent and alignment | L | AD-6. Style-driven fallback (L4). |
| CAP-3 toolbar changes survive the save, **including on signatures** | P | Text is covered by AD-2 and AD-6. Signature styling needs a signature format (M3). |
| CAP-4 real form completed in **each** mode, entries in place | P | Automatic: detection in the engine, but fill versus frame and widget flattening are undecided (H2). Manual: spot source is undecided (M1). |
| CAP-5 signature available in a later session without redrawing | X (before step 3) / L (after) | The asset lives in the document service behind ForwardAuth and cannot be reached in build step 2 (C1). Deleting a signature can break old versions (H1). |
| CAP-6 frame at the clicked spot, move and resize, saved at the final position | P | AD-2 and AD-4. The one-frame rule is not an AD (H2). |
| CAP-7 opens in standard viewers; passphrase gives a standard password PDF | L | AD-11 (AES-256 in the browser). |
| CAP-8 only signed-in users reach their data | P | AD-7 to AD-9. Header-strip and static-route holes (H4). |
| CAP-9 unreadable from storage; other users and admins refused | L | AD-10, AD-12 and AD-13. Plaintext metadata ambiguity (L2). Data backup (M5). |
| CAP-12 after 5 saves, the 3 previous versions open and older ones are gone | P | AD-14 keeps current plus 3. Asset references (H1) and the restore and open semantics (M9). |
| CAP-13 forgotten sign-in recovered, all files back | P | Same user ID on recovery (AD-8). No guaranteed recovery channel with username+password (H3). |

### Constraints

| Constraint | Status | Notes |
| --- | --- | --- |
| Costs nothing, ever | L | Free stack (MuPDF AGPL, Traefik, Postgres, Redis). Hosting is deferred and must stay free. Worth one line in Deferred. |
| Server-managed keys; admins and other users kept out by access rules | L | AD-10, AD-12 and AD-13 |
| **Per-user data model and storage from day one, though sign-in is built last** | **X** | The data model is per-user (`owner_id`), but nothing supplies an owner before step 3 (C1) |
| **Build order 1 → 2 → 3** | **X** | Step 1 works if "local save" means download. Step 2 (and server saves in step 1) is blocked by AD-7 without a bootstrap identity (C1). |
| Toolbar-driven; pop-up secondary | L | Deferred row: same commands |
| Signatures in a temporary local folder until cloud storage | L | `BlobStore` local folder (AD-12). "Temporary" is satisfied by the interface swap. |
| Basic toolbar scope first | L | Implicit. Nothing contradicts it. |
| Server keeps current plus 3 previous versions | L | AD-14 |
| Frontend and backend deployed separately; the frontend is the editing site | P | Local split exists. Hosted same-origin shape is unstated (M8). |
| **One frame component for images, signatures, scan patch and form text** | **P** | Only in the CAP map row. No AD, and the forms path is open (H2). |

### Assumptions

| Assumption | Status | Notes |
| --- | --- | --- |
| Fidelity target is digital PDFs with a text layer; scans best effort | P | AD-6 covers text-layer PDFs. The scan path is undefined (M7). |
| No paid PDF SDKs or services | L | AD-1, AD-17 |
| Saved PDF does not keep the replaced text hidden | L | AD-6 removes glyphs. AD-11 saves clean. |
| Desktop browser is the main platform | M | Not stated (L6) |
| Manual mode steps through places on forms with no detectable fields | P | Stepper named, spot source undecided (M1) |

### Non-goals

| Non-goal | Status | Notes |
| --- | --- | --- |
| Perfect blending on scans; scan patch is Could | P | Not contradicted. The mechanism is missing (M7). Reserve `kind: scanPatch` (H2). |
| Could items (multilingual, grid, scan patch, cloud storage, sharing, multi-user editing) kept out of v1 | L | Nothing builds them. Optimistic concurrency (AD-14) does not imply live co-editing. Note: bundled Latin fallback fonts limit multilingual. Acceptable, since it is Could. |
| No production-grade or cloud storage in v1 | L | Local `BlobStore` |
| No certificate-based digital signatures | L | Drawn signatures only |

### Should-tier items and spine additions (consistency check)

- Google SSO and 2FA were promoted into the model but deferred in the build. This is consistent with scope-tiers ("2FA before recovery" is Should). No conflict.
- Malicious-upload scanning (Should) is deferred to a separate service that respects AD-1. Consistent.
- Scale (Should): AD-15 and Redis rate limiting go beyond v1 needs but are user-adopted. They are not inconsistent. Redis and Traefik are also unnecessary for build steps 1 and 2. The C1 `preauth` profile can leave Redis out.

## Adopted-decision consistency notes

- AD-7 [ADOPTED] versus the spec build order: these are internally inconsistent unless a bootstrap mode is added (C1). The fix preserves AD-7 unchanged from build step 3 onward.
- AD-8 [ADOPTED] "auth service mints user IDs" versus C1's seeded owner UUID: the fix needs one explicit, documented exception (the seed migration). Ask the user to confirm it.
- The memlog's [ADOPTED] "username+password" versus email-based recovery (CAP-13): the user should confirm that registration collects an email (H3).
