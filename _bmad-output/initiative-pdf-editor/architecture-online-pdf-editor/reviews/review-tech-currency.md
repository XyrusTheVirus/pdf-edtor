---
review: tech-currency
target: ../architecture-online-pdf-editor.md
decision-log: ../.memlog.md
reviewer: independent (tech-currency / reality-check lens)
date: '2026-12-13'
---

# Tech-Currency Review: Architecture Spine for the Online PDF Editor

## Verdict

**Every pinned version is real and current. Several capability claims are only partly true.** Each version in the Stack table exists today (npm, GitHub releases, Docker Hub, go.dev), and the memlog shows it was checked with `npm view` or GitHub. The capability claims that AD-1, AD-6, AD-7 and the Conventions rely on were not checked the same way. The weakest is AD-6, which assumes MuPDF.js has a text-replacement API. It does not: the core `mupdf` package has no `insertText`, no text layout, and no reflow. Replacing text needs about 3 hand-built parts (redaction, font re-embedding, and writing content streams). Its redaction defaults also damage pages: they draw black boxes and blank out images and line art. Fix the Critical and High items before AD-6 and AD-1 are treated as settled.

## How this was checked

- `npm view`: mupdf, react, react-dom, vite, create-vite, @vitejs/plugin-react, openapi-typescript, openapi-fetch, @hey-api/openapi-ts, orval
- `npm pack mupdf@1.28.6`: read `dist/mupdf.d.ts` and `dist/mupdf.js`, and ran `strings` on `mupdf-wasm.wasm` to find the built-in fonts and the write-option names
- GitHub API: releases for traefik, redis, moby, docker/compose, mailpit, oapi-codegen, openapi-typescript, ogen, google/uuid, gofrs/uuid and liberation-fonts. Also golang/go#62026, and MuPDF C source on branch `1.28.x` (`pdf-font-add.c`, `options.c`)
- Docker Hub tags API: traefik, postgres, redis, golang
- go.dev: `/dl/?mode=json`, the Go 1.27 release notes, and pkg.go.dev/uuid
- Web docs: mupdf.readthedocs.io, mupdfjs.readthedocs.io, doc.traefik.io, vite.dev, hub.docker.com/_/postgres, openfontlicense.org

## Version scorecard

| Spine pin | Reality (2026-12-13) | Status |
| --- | --- | --- |
| mupdf 1.28.6 | latest 1.28.6, published 2026-11-09, AGPL-3.0-or-later | OK |
| React 19.3 | react / react-dom 19.3.1 | OK |
| Vite 8.4 | vite 8.4.2 (2026-12-08); needs Node `^20.19.0 \|\| >=22.12.0`; @vitejs/plugin-react 6.3.1 (peer vite ^8) | OK. Node is not pinned (see L-1) |
| Go 1.27 | go1.27.5 is the latest stable (go1.26.12 is the previous line) | OK. Pin the patch level (L-2) |
| Traefik v3.8 | v3.8.2 (2026-12-10); Docker tag `v3.8` exists | OK |
| PostgreSQL 18.7 | Docker tags `18.7` and `19.0` both exist | OK. The image layout changed in 18 (M-6) |
| Redis 8.12 | 8.12.2 (2026-12-08); Docker tag `8.12.2` exists | OK |
| Docker 28 | Docker Engine 29.10.2 (2026-12-10) is current | Behind by one major version (L-3) |
| Mailpit `latest` | v1.35.1 (2026-12-13) | Not pinned (L-3) |

## MuPDF.js capability check (mupdf 1.28.6)

| Capability the spine relies on | Found | Evidence |
| --- | --- | --- |
| (a) Remove existing text | **Yes, through redaction.** You create a `Redact` annotation and then call `PDFPage.applyRedactions(blackBoxes, imageMethod, lineArtMethod, textMethod)`. **Defaults are `(true, REDACT_IMAGE_PIXELS, REDACT_LINE_ART_REMOVE_IF_COVERED, REDACT_TEXT_REMOVE)`**, which is destructive for an editor (C-2). | `mupdf.d.ts:579-588`; `mupdf.js:2269`; [PDFPage docs](https://mupdf.readthedocs.io/en/latest/reference/javascript/types/PDFPage.html) |
| (a) Insert or replace text | **No high-level API.** There is no `insertText`, text-edit, Story or layout API in the core package. The old `mupdfjs` helper module, which had `insertText`, is deprecated and removed. It is now a copy-paste example that uses `new Font("Times-Roman")`, `addSimpleFont`, and hand-written content-stream operators (C-1). | [deprecated modules](https://mupdfjs.readthedocs.io/en/latest/deprecated.html); [page-insert-text.ts](https://github.com/ArtifexSoftware/mupdf.js/blob/master/examples/tasks/page-insert-text.ts) |
| (b) Reuse the document's embedded font | **Possible, with conditions.** `StructuredText.walk` → `onChar(..., font: Font, ...)` gives an `fz_font`. `PDFDocument.addFont(font)` re-embeds it as an Identity-H CID font. In the C source, `pdf_font_writing_supported` accepts only TrueType, TTC and PostScript/CFF fonts that carry a buffer and are embeddable. Substitute fonts (non-embedded fonts) are refused. Type3 fonts are not covered. Embedded fonts are usually subsets, so `Font.encodeCharacter` will often miss glyphs (H-1). | `mupdf.d.ts:110-133, 248-256, 493-495`; [pdf-font-add.c (1.28.x)](https://github.com/ArtifexSoftware/mupdf/blob/1.28.x/source/pdf/pdf-font-add.c); [Font docs](https://mupdf.readthedocs.io/en/latest/reference/javascript/types/Font.html) |
| (b) Load custom font files | **Yes.** `new Font(name, data: ArrayBuffer)`, then `addFont` or `addSimpleFont`. The WASM build also contains Nimbus Sans, Nimbus Roman and Nimbus Mono PS, Standard Symbols, Dingbats, and Source Han Serif (M-4). | `mupdf.d.ts:121-123`; `strings mupdf-wasm.wasm` |
| (c) Save with AES-256 | **Yes.** `saveToBuffer("encrypt=aes-256,user-password=...,owner-password=...,permissions=N")`. The options are a comma-separated list. A value that contains `,` must be written in double quotes, with `""` standing for a quote inside it (M-1). | [PDF write options](https://mupdf.readthedocs.io/en/latest/reference/common/pdf-write-options.html); [options.c](https://github.com/ArtifexSoftware/mupdf/blob/1.28.x/source/fitz/options.c) |
| (d) Detect and fill form fields | **Yes.** `PDFPage.getWidgets()`, `PDFWidget.getFieldType/getName/getLabel/isText/isCheckbox/isRadioButton/isComboBox/getOptions/getMaxLen/isComb`, `setTextValue`, `setChoiceValue` and `toggle`. `PDFDocument.bake(bakeAnnots, bakeWidgets)` flattens both, which matches AD-11's "burn in". | `mupdf.d.ts:553, 575, 790-834`; [PDFWidget docs](https://mupdf.readthedocs.io/en/latest/reference/javascript/types/PDFWidget.html) |
| (e) Run in a Web Worker | **Yes.** The official simple-viewer example runs MuPDF in `worker.js`, and the WASM loader detects `WorkerGlobalScope`. The module is **ESM-only with top-level await** (`const libmupdf = await libmupdf_wasm(...)`), so the worker must be a module worker (L-4). | [simple-viewer/worker.js](https://github.com/ArtifexSoftware/mupdf/blob/master/platform/wasm/examples/simple-viewer/worker.js); `mupdf.js:23-27` |

---

## Critical

### C-1. AD-6 and the memlog claim an "insertText with fonts" API that the core `mupdf` package does not have, and there is no reflow or layout engine

- **Where:** memlog line `(version) MuPDF.js ... offers render, text extraction, destructive redaction, insertText with fonts`; AD-1 ("text replacement"); AD-6 ("Paragraph reflow ... happens inside `engine`"); CAP-2.
- **Reality:**
  - The `mupdf@1.28.6` type definitions have no `insertText`, no text-editing method, and no `Story` or HTML layout class.
  - The `mupdf/mupdfjs` helper module is deprecated and removed. Its `insertText` survives only as a copy-paste example. That example draws text with one simple font (`Times-Roman` by default) by appending raw `BT ... Tj ET` content-stream operators.
  - The building blocks that do exist are:
    - `Font.encodeCharacter` and `Font.advanceGlyph`, for measuring
    - `PDFDocument.addFont` and `addSimpleFont`, for adding fonts
    - `PDFObject`/`addStream`, plus editing the page's `Contents` and `Resources`, for writing new content
    - `StructuredText.walk`, for reading the original lines, chars, fonts, sizes and colours
  - Line breaking, justification, keeping indentation, bidi and shaping are all **custom code you have to write**. MuPDF has HarfBuzz internally, but it is not exposed in the JS API. `Text.showString` does not shape text.
- **Why it matters:** CAP-1 and CAP-2 are the product's main differentiator. The spine presents text replacement as a built-in engine capability. In practice it is a sizeable piece of custom typesetting code, and that cost is missing from the architecture.
- **Sources:**
  - https://mupdfjs.readthedocs.io/en/latest/deprecated.html
  - https://github.com/ArtifexSoftware/mupdf.js/blob/master/examples/tasks/page-insert-text.ts
  - https://mupdf.readthedocs.io/en/latest/reference/javascript/types/PDFPage.html (no text-insertion method listed)
  - https://mupdf.readthedocs.io/en/latest/reference/javascript/types/PDFDocument.html
- **Proposed fix:**
  1. Correct the memlog entry.
  2. Add a sub-rule to AD-6 that names the text-replacement pipeline: extract with `StructuredText`, remove with a redaction, select a font (embedded via `addFont`, or a fallback), lay out with an in-house line-breaker, and emit a content stream under a new `/Font` resource.
  3. Place the layout module in `engine/typeset/`.
  4. Add a time-boxed **spike before Epic 1**. It must prove, on a test set of real PDFs, that one paragraph can be replaced with the original embedded font and that indentation is kept. Make the spike's result a gate on AD-1 staying ADOPTED.
  5. Record that complex scripts (RTL and Indic) are not supported in v1, because no shaping is exposed.

### C-2. The redaction defaults would black out, pixel-blank and delete line art under every edited line

- **Where:** AD-6 ("Replacing text removes the original glyphs from the page content") and AD-11.
- **Reality:**
  - `applyRedactions(black_boxes = true, image_method = 2 /*REDACT_IMAGE_PIXELS*/, line_art_method = 1 /*REMOVE_IF_COVERED*/, text_method = 0)` (`mupdf.js:2269`), and `PDFAnnotation.applyRedaction` has the same defaults (`mupdf.js:2925`).
  - With these defaults, a text edit over a coloured background, a table rule or a logo would leave a black box and blank pixels, and would delete vector lines.
- **Sources:**
  - `mupdf@1.28.6/dist/mupdf.js` lines 2269 and 2925
  - https://mupdf.readthedocs.io/en/latest/reference/javascript/types/PDFPage.html
- **Proposed fix:**
  1. Add a rule to AD-6 that every text removal calls `page.applyRedactions(false, PDFPage.REDACT_IMAGE_NONE, PDFPage.REDACT_LINE_ART_NONE, PDFPage.REDACT_TEXT_REMOVE)` through a single `engine` helper.
  2. Make each redaction rectangle exactly the union of the edited line's character quads (from `StructuredText`), so glyphs on neighbouring lines survive.
  3. Add golden tests with text over images and over table rules.

## High

### H-1. "Use the original embedded font when it has every glyph" will rarely succeed, and the spine has no rule for that

- **Where:** AD-6, bullet 2.
- **Reality:**
  - `addFont` can re-embed an `fz_font` taken from the page only if it is TrueType, TTC or CFF/Type1, has a font buffer, and is embeddable. This is `pdf_font_writing_supported` in `pdf-font-add.c`, which refuses substitute (non-embedded) fonts and Type3 fonts.
  - Most embedded fonts are **subsets**, so `Font.encodeCharacter(u)` returns 0 for any glyph not used in the original document.
  - Symbolic and CID subsets often have no usable cmap, so a Unicode lookup fails even for glyphs that are present.
  - In practice the fallback path will be the common path, not the exception.
- **Sources:**
  - https://github.com/ArtifexSoftware/mupdf/blob/1.28.x/source/pdf/pdf-font-add.c (`pdf_font_writing_supported`, `pdf_add_font_file` returning NULL for `ft_substitute`)
  - https://mupdf.readthedocs.io/en/latest/reference/javascript/types/Font.html
- **Proposed fix:**
  1. Write the font decision in AD-6 as an ordered rule:
     1. The embedded font is writable and `encodeCharacter` is non-zero for every code point → re-embed it with `addFont` (deduplicated per document).
     2. Otherwise → the metric-matched fallback, chosen by `isSerif`/`isMono`/`isBold`/`isItalic` and the font name, with the warning flag set.
  2. Add a rule that the measured "original font kept" rate is a tracked fidelity metric in the golden tests.
  3. Make this part of the C-1 spike.

### H-2. "Every line carries `requestId`, taken from Traefik's request ID": Traefik OSS does not generate a request ID

- **Where:** Consistency Conventions → Logging.
- **Reality:** Traefik Proxy has no built-in X-Request-Id generator. Community answers point to third-party plugins. The `headers` middleware only sets static values, and its docs show no templating. Traefik's own correlation identifier is the OpenTelemetry `traceparent`, and only when tracing is enabled.
- **Sources:**
  - https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/headers/
  - https://community.traefik.io/t/is-there-a-way-to-add-a-request-id-to-all-incoming-requests/2189
  - https://plugins.traefik.io/plugins/6501c073dcbc6186ead068a9/x-request-id
- **Proposed fix:** Choose one of the following and write it into the convention:
  - **(a)** Enable Traefik OTel tracing and log `traceId` taken from `traceparent`.
  - **(b)** Each Go service reads `X-Request-Id` and generates a UUIDv7 when it is absent. ForwardAuth must then send the same ID to `/verify`. Note that a generated ID will differ between the `/verify` call and the backend call unless Traefik creates it.

  Prefer (a). Do not count on an unofficial plugin.

### H-3. The ForwardAuth exemption list leaves out the web app itself, and nothing strips a client-sent `X-User-Id` on public routes

- **Where:** AD-7 and the local deployment diagram (`T -->|/ static| V`).
- **Reality:**
  - AD-7 applies ForwardAuth to "every route except public auth endpoints". The `/` route that serves the SPA, including the login page, is not on that list. Taken literally, an anonymous user could never load the login screen.
  - On protected routes, Traefik replaces `authResponseHeaders` with the values from the auth response, as the docs say ("replacing any existing conflicting headers"). On the **exempt** routes, a client-supplied `X-User-Id` passes straight through to `auth`.
- **Source:** https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/forwardauth/
- **Proposed fix:**
  1. Add `/` (static web app and its assets) and `/healthz` and `/readyz` to the exemption list.
  2. Add a rule: a `headers` middleware with `customRequestHeaders: { X-User-Id: "" }` (an empty value removes the header) runs on **every** router, before ForwardAuth.
  3. Set `authRequestHeaders` to `[Cookie, X-Request-Id, traceparent]`.

## Medium

### M-1. The passphrase is passed inside MuPDF's comma-separated option string

- **Where:** AD-11.
- **Reality:** `saveToBuffer` options are parsed as CSV `key=value` pairs. A passphrase containing `,`, or starting with `"`, is cut short or mis-parsed unless it is written in double quotes with `""` escaping (`fz_parse_options_csv`). Non-ASCII passphrases (AES-256 R6 uses UTF-8 with SASLprep) are not documented anywhere.
- **Sources:**
  - https://github.com/ArtifexSoftware/mupdf/blob/1.28.x/source/fitz/options.c
  - https://mupdf.readthedocs.io/en/latest/reference/common/pdf-write-options.html
- **Proposed fix:**
  1. Add a rule to AD-11 that `engine` builds the option string through one `quoteOption()` helper (always quote, double any `"`).
  2. Set `owner-password` to a random value distinct from the user password.
  3. Add round-trip tests that open the output in a second reader (pdf.js in a test only, Acrobat or qpdf) using passphrases with commas, quotes and non-ASCII characters.

### M-2. Serving the Vite dev server through Traefik needs configuration the spine does not mention

- **Where:** Local deployment diagram (Vite on the host, Traefik in Compose).
- **Reality:**
  - Vite 8 binds to `localhost` by default.
  - Vite accepts only `localhost`, `*.localhost` and IP hosts unless `server.allowedHosts` lists others.
  - HMR goes over a WebSocket. Its proxy options now live under `server.ws` (`clientPort` and friends), not `server.hmr`.
  - On Linux, a Traefik container reaches the host only through `extra_hosts: ["host.docker.internal:host-gateway"]`, plus a file-provider router, because Docker labels do not apply to a host process.
- **Source:** https://vite.dev/config/server-options
- **Proposed fix:** Add a short "dev routing" note to the Structural Seed:
  - A Traefik file-provider service pointing at `http://host.docker.internal:5173`
  - Vite `server.host: true`, `server.allowedHosts: ['<gateway host>']` and `server.ws.clientPort: 443`
  - Compose `extra_hosts` for host-gateway
  - A production-like profile where `vite build` output is served by a static container instead

### M-3. Liberation fonts: licence boundary and Reserved Font Name are not addressed, and the project is dormant

- **Where:** AD-6 (bundled fallback fonts) and AD-17 ("The whole repository is AGPL-3.0-or-later").
- **Reality:**
  - Liberation 2.1.5 (the latest release is from 2021-09-30) is SIL OFL 1.1, **with Reserved Font Names "Liberation", "Arimo", "Tinos" and "Cousine"**.
  - Bundling OFL fonts with AGPL software is allowed, but the fonts are **not** relicensed. They stay OFL.
  - Embedding subsets in PDFs is allowed and is not treated as modification.
  - Serving a **subsetted or optimised** web font counts as modification and "would not normally allow the use of RFNs".
  - Liberation is metric-compatible with Arial, Times New Roman and Courier New only. It has no Calibri, Cambria or Georgia equivalents, and no CJK, Arabic or Hebrew.
- **Sources:**
  - https://github.com/liberationfonts/liberation-fonts (README, LICENSE)
  - https://openfontlicense.org/ofl-faq/
- **Proposed fix:**
  1. Change AD-17 to "AGPL-3.0-or-later except `apps/web/public/fonts/**`, which is OFL-1.1, with `OFL.txt` shipped alongside". Consider REUSE-style `LICENSES/`.
  2. Add a rule: ship the TTFs unmodified, and let only MuPDF subset them at PDF embed time. If size forces subsetting, rename the fonts.
  3. Consider adding Carlito and Caladea (OFL, metric-compatible with Calibri and Cambria) for Office-born PDFs.
  4. State the supported scripts for v1.

### M-4. Fallback fonts duplicate what is already inside the MuPDF WASM

- **Where:** AD-6 ("No font is downloaded at runtime"; Liberation bundled in `public/fonts`).
- **Reality:**
  - `mupdf-wasm.wasm` already contains the URW base-35 fonts: Nimbus Sans, Roman and Mono PS in 4 styles each, which are metric-compatible with Helvetica/Arial, Times and Courier. It also contains Standard Symbols, Dingbats and Source Han Serif.
  - `new mupdf.Font("Helvetica")` and similar calls use these fonts with no extra download.
  - The WASM is about 10.4 MB raw and 3.6 MB with Brotli.
  - Adding Liberation adds roughly 4–5 MB of TTFs, which the browser must download and the server must serve, even though "no runtime download" is stated.
- **Source:** `strings mupdf@1.28.6/dist/mupdf-wasm.wasm` (Nimbus*, StandardSymbolsPS, Dingbats, SourceHanSerif)
- **Proposed fix:** Rewrite AD-6's fallback rule as "the MuPDF built-in base-14 substitutes first, and bundled OFL families only for gaps (for example Calibri and Cambria metrics)". Load bundled fonts lazily on first use, and clarify that "no runtime download" means "no third-party font CDN".

### M-5. Redis-backed rate limit: missing details about failure mode and key

- **Where:** AD-15.
- **Reality:** The Redis option of the OSS `rateLimit` middleware (added in v3.4) is real. It covers `endpoints`, auth, TLS and timeouts. The docs **do not state** what happens when Redis is unreachable; only the Traefik Hub distributed limiter has an explicit fail-open/closed flag. Without other settings, `sourceCriterion` is the remote address. `requestHeaderName` can key requests by user instead.
- **Sources:**
  - https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/ratelimit/
  - https://traefik.io/blog/traefik-proxy-3-4-chaource-is-ready-to-serve
- **Proposed fix:**
  1. State the key: client IP on public auth routes, and `X-User-Id`, placed after ForwardAuth, on protected routes.
  2. Add a compose healthcheck dependency on Redis.
  3. Write a test of what happens when Redis is down, and record whether the system fails open or closed.

### M-6. The PostgreSQL 18 image changed its data directory

- **Where:** Stack (Postgres 18.7) and `deploy/compose`.
- **Reality:** From 18 onwards, the official image's `PGDATA` is `/var/lib/postgresql/18/docker` and its `VOLUME` is `/var/lib/postgresql`. Older compose snippets that mount `/var/lib/postgresql/data` will silently put the data in an anonymous volume.
- **Source:** https://hub.docker.com/_/postgres
- **Proposed fix:** Add to the compose conventions: "mount Postgres volumes at `/var/lib/postgresql`". Also note that PG 18 has a native `uuidv7()` if a database-side default is ever wanted (AD-8 keeps minting in the service).

## Low

### L-1. Node.js is not pinned

Vite 8.4.2 requires Node `^20.19.0 || >=22.12.0`. The current LTS is Node 26 (v26.15.0, LTS "Lithium"); Node 24 (v24.24.0, LTS "Krypton") is the previous LTS. **Fix:** add `Node 26 LTS` to the Stack table and to `.nvmrc` / `engines`. Source: https://nodejs.org/dist/index.json; `npm view vite@8.4.2 engines`.

### L-2. Go: the standard library now has UUIDv7, so the spine can say so

- Go 1.27 added the standard-library `uuid` package (golang/go#62026, milestone Go1.27) with `uuid.NewV7()`.
- `UUID` implements `TextMarshaler`/`TextUnmarshaler`. **It does not list** `sql.Scanner`/`driver.Valuer`, so check that pgx maps it correctly (store it as `uuid`, and convert through `[16]byte` or text if needed).
- `log/slog` is in the standard library (since 1.21).
- RFC 9457 has no standard-library or dominant library. A 30-line `Problem` type, or a `ProblemDetails` schema in the OpenAPI contracts, is enough.
- **Fix:**
  - Pin `go 1.27` with `toolchain go1.27.5` in each `go.mod`.
  - Name `uuid` (stdlib) and `log/slog` as the defaults.
  - Define `components/schemas/Problem` once per contract.
- Sources:
  - https://go.dev/doc/go1.27 ("New uuid package")
  - https://pkg.go.dev/uuid
  - https://github.com/golang/go/issues/62026
  - https://pkg.go.dev/log/slog
  - https://www.rfc-editor.org/rfc/rfc9457

### L-3. Infrastructure pins

- Docker 28 is the owner's local version, but the current Engine is 29.10.2 and Compose is v5.8.1. **Fix:** state "Docker Engine ≥ 28, tested on 28.3.3".
- Mailpit `latest` makes builds non-reproducible. **Fix:** pin `axllent/mailpit:v1.35`.
- Pin Docker images to minor tags (`traefik:v3.8`, `postgres:18.7`, `redis:8.12`).
- Sources: GitHub releases for moby/moby, docker/compose and axllent/mailpit; https://hub.docker.com/_/traefik

### L-4. Vite and module-worker settings for MuPDF

`mupdf` is ESM-only, uses top-level await, and loads `mupdf-wasm.wasm` through `new URL(..., import.meta.url)`. **Fix:** add these to the `engine` seed notes:
- `new Worker(new URL('./worker.ts', import.meta.url), { type: 'module' })`
- `worker.format: 'es'`
- `optimizeDeps.exclude: ['mupdf']`
- `build.target` set to at least `es2022`
- Serve `.wasm` with the `application/wasm` MIME type through Traefik

Source: `mupdf@1.28.6/dist/mupdf.js:23-27`, `mupdf-wasm.js`.

### L-5. OpenAPI code generators are not named, and their OpenAPI version support differs

- oapi-codegen v2.9.0 (2026-11-21) is actively maintained. It requires Go ≥ 1.25, has had recent security releases (v2.8.1 and v2.8.2), and its OpenAPI 3.1 support is described as "initial".
- openapi-typescript 7.13.0 (last release 2026-02-11) is still maintained, with repo activity in November 2026, and supports 3.0 and 3.1.
- ogen v1.27.0 is a maintained Go alternative.
- **Fix:**
  - Name `oapi-codegen` (strict-server mode) with `oapi-codegen/runtime ≥ 1.9`, plus `openapi-typescript` and `openapi-fetch`.
  - Write contracts as **OpenAPI 3.0.3** until oapi-codegen's 3.1 support matures.
  - Pin generator versions in `tools.go` / `package.json`.
- Sources: https://github.com/oapi-codegen/oapi-codegen/releases ; https://github.com/openapi-ts/openapi-typescript ; https://github.com/ogen-go/ogen/releases

### L-6. Redis licence note is accurate but not needed

Redis 8.x is tri-licensed RSALv2 / SSPLv1 / AGPLv3 (confirmed in `LICENSE.txt` at 8.12.2). Redis runs as a separate, unmodified container and is not distributed as part of the app, so AGPL compatibility is not a constraint here. No change is needed. The memlog rationale could simply say "unmodified separate service". Source: https://github.com/redis/redis/blob/8.12.2/LICENSE.txt

### L-7. Undo replays a destructive pipeline

Redactions are irreversible. Undo therefore means "reopen the base PDF and replay N−1 commands", which is O(N) for each undo on documents up to 50 MB. MuPDF exposes a journal (`enableJournal`, `beginOperation`, `undo`, `redo`), which could serve as a cache layer. **Fix:** note in AD-2 that the edit list stays the source of truth, and that `engine` may checkpoint (per page or by journal) for performance. Source: `mupdf.d.ts` (PDFDocument journal methods); https://mupdf.readthedocs.io/en/latest/reference/javascript/types/PDFDocument.html

## Verified as stated (no action)

- Traefik ForwardAuth with `authResponseHeaders` overwrites headers of the same name on the forwarded request. Any non-2xx response from `/verify` is returned to the client as-is. https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/forwardauth/
- Traefik `buffering.maxRequestBodyBytes` returns 413 above the limit. Bodies above `memRequestBodyBytes` (1 MiB by default) spill to disk, and setting `disableRequestBuffer: true` disables the limit. Fine for 50 MB; the document service must still use `http.MaxBytesReader`. https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/buffering/
- The Redis distributed rate limit has existed since Traefik v3.4. https://traefik.io/blog/traefik-proxy-3-4-chaource-is-ready-to-serve
- MuPDF form-field detection and filling, `bake()` flattening, AES-256 encryption, and running in a worker all exist (see the capability table).
- mupdf 1.28.6 is licensed AGPL-3.0-or-later, consistent with AD-17.
