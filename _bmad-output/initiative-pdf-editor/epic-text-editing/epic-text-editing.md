---
type: epic
title: "Edit a PDF's text so it looks printed"
parent: initiative-pdf-editor
covers: [CAP-1, CAP-2, CAP-3, CAP-7]
assignee: ""
risk: high
---

# Edit a PDF's text so it looks printed

## Description

The owner opens a PDF from their machine in the browser, clicks into existing text and edits it like a Word document, and downloads a PDF whose edits cannot be told from the original. All PDF work runs in the browser on MuPDF inside one Web Worker; there is no server yet. The epic opens with the fidelity spike that gates the engine choice, then sets up the repository, the web app, the golden corpus and CI that later epics build on. It owns CAP-1, CAP-2, CAP-3 for text styling (signature styling is epic-signatures-and-images), and CAP-7 except re-upload (epic-private-storage).

## Outcome

The owner changes the date on their severance letter in the browser and downloads a copy a viewer cannot tell from the original — the spec's second success case.

## Requirements

- CAP-1: Click anywhere in the PDF and edit its existing text inline; the caret never jumps to another spot. (spec, CAP-1)
- CAP-2: Replaced text matches font, size, baseline and position; a missing glyph uses the closest font and warns; a changed line length reflows the paragraph, keeping indentation and alignment. (spec, CAP-2)
- E1.1 (CAP-3): Toolbar font, size, bold, underline and colour change the selected text and survive in the download. Signature styling is epic-signatures-and-images. (spec, CAP-3)
- E1.2 (CAP-7): Download a standalone PDF with edits burned in, no edit list and no replaced text, optionally AES-256 passphrase-locked in the browser. Re-upload is epic-private-storage. (spec, CAP-7; architecture, AD-11)
- E1.3: AGPL-3.0-or-later licence with a source link, THIRD_PARTY.md for bundled assets, uploads refused over 50 MB, nothing paid. (spec, Constraints; architecture, AD-17)
- E1.4: The document state is the base PDF plus a versioned edit list held only in the worker, with undo, redo, migrations and serialization at a revision. (architecture, AD-2, AD-3, AD-5)
- E1.5: A golden corpus of dummy PDFs checks fidelity on every push in GitHub Actions. (architecture, Consistency Conventions, Fidelity tests)

## Done when

1. On the golden corpus of dummy PDFs, a one-line replacement keeps font, size, baseline and position, and nothing else on the page moves; a paragraph edit reflows with its original indentation and alignment.
2. Clicking a word places the caret there; typing, deleting, selecting, undo and redo never move the caret to another spot in the file.
3. An edit needing a glyph the embedded font lacks uses the fallback order of AD-6 and shows the "may not match exactly" warning.
4. Font, size, bold, underline and colour from the toolbar change the selected text and survive in the downloaded PDF.
5. The download opens in a standard PDF viewer with every edit burned in and no replaced text left in the file; a passphrase-locked download opens only after the passphrase is entered.
6. The app runs on the owner's machine from the Vite dev server, rejects files over 50 MB, links to its source, and CI on GitHub Actions runs the web tests and the golden corpus on every push.

## Boundaries

`apps/web` only: ui, editmodel, engine, typeset, the worker protocol; plus repository setup (git, LICENSE, THIRD_PARTY.md, `testdata/golden`, the CI workflow). Not storage, sign-in or the gateway (epic-private-storage), not frames, images or signatures (epic-signatures-and-images), not forms (epic-form-filling). Not right-to-left or complex-script text, not scanned-PDF fidelity (spec Non-goals).

## References

- parent — _bmad-output/initiative-pdf-editor/initiative-pdf-editor.md
- spec — _bmad-output/initiative-pdf-editor/spec-online-pdf-editor/spec-online-pdf-editor.md, Capabilities CAP-1, CAP-2, CAP-3, CAP-7
- constraint — _bmad-output/initiative-pdf-editor/spec-online-pdf-editor/spec-online-pdf-editor.md, Constraints (build order, licence, 50 MB) and Assumptions (digital PDFs with a text layer)
- architecture — _bmad-output/initiative-pdf-editor/architecture-online-pdf-editor/architecture-online-pdf-editor.md, AD-1, AD-2, AD-3, AD-4, AD-5, AD-6, AD-11, AD-17, AD-18, Consistency Conventions (worker protocol, fidelity tests), Delivery Gates
- scope — _bmad-output/initiative-pdf-editor/spec-online-pdf-editor/scope-tiers.md, Failures in existing editors

## Notes

- Decision: the fidelity spike is this epic's first entry and gates the rest; failing it reopens AD-1 and AD-6 before other feature work (user's decision, 2026-12-14).
- Decision: CI runs on GitHub Actions from this epic; the repository exists (git@github.com:XyrusTheVirus/pdf-edtor.git, SHA-256 objects, branch main); this epic adds the workflow, and epic-private-storage adds the Go checks (user's decision, 2026-12-14).
- Decision: tests use dummy PDFs only, committed in the project's tests directory; nothing real or sensitive enters the repository. The owner's real PDFs are used only in the spike, on their machine (user's decision, 2026-12-14).
- Decision: no UX design before building; the builder lays out a plain Word-style toolbar (user's decision, 2026-12-14).
- Decision: the epic is built unattended (bmad-build-auto); high-risk entries carry a plan checkpoint and the spike a done checkpoint (user's decision, 2026-12-14).
- Decision: a closing browser end-to-end suite runs the severance-letter case through the UI, in CI (user's decision, 2026-12-14).
- Decision: entry 2 is the tracer bullet — a local PDF opened, rendered by the worker and downloaded back unchanged (2026-12-14).
- Decision: an edited test case is checked against an independently authored 'after' PDF exported from the same tool, within a tolerance, and the owner reviews new expected renders at a done checkpoint on entries 7 to 10 (user's decision, 2026-12-14).
- Decision: a paragraph that grows by a line takes the free space below it when the line fits; otherwise the edit applies and the owner is warned that it overlaps the content below (user's decision, 2026-12-14).
