---
type: epic
title: "Fill in a form, automatically or step by step"
parent: initiative-pdf-editor
covers: [CAP-4]
after: []
assignee: ""
risk: medium
---

# Fill in a form, automatically or step by step

## Description

The owner fills a form in the mode they choose: automatic, where the tool detects the form's fields and fills them, or manual, where a stepper moves them from spot to spot to type or sign. Both paths follow AD-20 so an entry is never written twice or lost in the download. It owns CAP-4.

## Outcome

The owner completes a real form in each mode and gets a download with every entry in place — the spec's third success case.

## Done when

1. The owner completes a real form with detectable fields in automatic mode; text fields, checkboxes and radio groups sharing a name fill consistently.
2. The owner completes a real form without detectable fields in manual mode, stepping through the suggested spots and spots they add, in reading order, typing or signing at each.
3. The downloaded PDF shows every entry in the right place, with the form's widgets flattened.
4. A frame placed over a widget that already holds a value is refused.
5. The editor opens in the form mode saved in preferences.

## Boundaries

Field detection, fill and flatten in the engine; candidate-spot heuristics; the stepper in the UI. Reuses the Frame type and signature frames from epic-signatures-and-images without changing them. Not scanned-form fidelity (spec Non-goals).

## References

- parent — _bmad-output/initiative-pdf-editor/initiative-pdf-editor.md
- spec — _bmad-output/initiative-pdf-editor/spec-online-pdf-editor/spec-online-pdf-editor.md, Capability CAP-4, Assumptions (manual mode on forms without fields)
- architecture — _bmad-output/initiative-pdf-editor/architecture-online-pdf-editor/architecture-online-pdf-editor.md, AD-11, AD-19, AD-20, AD-24

## Notes

- Waits on epic-signatures-and-images because: manual mode places formText and signature frames.
- Waits on epic-text-editing because: detection, fill and flatten run in the engine.
- Waits on epic-private-storage because: the preferred form mode lives in the preferences object.
- Open question: which real forms make up the two demo cases and join the golden corpus; the owner supplies them (hitl).
