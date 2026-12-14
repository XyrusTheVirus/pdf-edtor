---
type: epic
title: "Sign and place images in movable frames"
parent: initiative-pdf-editor
covers: [CAP-3, CAP-5, CAP-6]
after: []
assignee: ""
risk: medium
---

# Sign and place images in movable frames

## Description

The owner draws a signature once, keeps it, and places it or an image anywhere on a page in a frame they move and resize until download burns it in. The epic builds the one Frame type that every placed object uses (image, signature, formText; scanPatch stays Could tier), the signature pad, and asset upload, serving, deletion and reference pinning in the document service. It owns CAP-5, CAP-6, and CAP-3 for signature colour and stroke width.

## Outcome

The owner signs the insurance document with a saved signature — the spec's first success case — without drawing it again.

## Done when

1. A signature drawn and saved in one session is placed in a later session without drawing it again.
2. An image or signature frame appears at the clicked spot, drag-moves and resizes freely, and the download shows it at its final position, size and stacking order.
3. After a stored document is saved and reopened, its frames still move and resize.
4. Signature colour and stroke width from the toolbar survive in the download; bold and underline are disabled for signatures.
5. Clicking a page area with no text layer places a formText frame, and its text survives in the download.
6. Deleting a saved signature hides it from the picker and leaves every kept version that uses it intact; an edit list naming another user's asset is refused with 422.

## Boundaries

The Frame type and its command set across ui, editmodel and engine; the signature pad and stroke schema; asset endpoints and `assetRefs` validation and pinning in `services/documents` and `contracts/documents.yaml`. Not form-field detection or the stepper (epic-form-filling), not the scan patch or certificate signatures (`scope-tiers.md`).

## References

- parent — _bmad-output/initiative-pdf-editor/initiative-pdf-editor.md
- spec — _bmad-output/initiative-pdf-editor/spec-online-pdf-editor/spec-online-pdf-editor.md, Capabilities CAP-3, CAP-5, CAP-6
- constraint — _bmad-output/initiative-pdf-editor/spec-online-pdf-editor/spec-online-pdf-editor.md, Constraints (one frame component for every placed object)
- architecture — _bmad-output/initiative-pdf-editor/architecture-online-pdf-editor/architecture-online-pdf-editor.md, AD-4, AD-11, AD-12, AD-14, AD-19, AD-21

## Notes

- Waits on epic-text-editing because: frames are edit-model commands rendered and flattened by the engine.
- Waits on epic-private-storage because: saved signatures, reopened frames and asset references need stored documents, versions and the documents contract.
- Decision: this epic ships the formText frame kind and the click on a page with no text layer, which epic-form-filling reuses (2026-12-14).
