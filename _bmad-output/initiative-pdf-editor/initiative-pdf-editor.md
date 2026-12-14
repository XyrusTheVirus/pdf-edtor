---
type: initiative
title: "PDF Editor"
parent: none
covers: [CAP-1, CAP-2, CAP-3, CAP-4, CAP-5, CAP-6, CAP-7, CAP-8, CAP-9, CAP-12, CAP-13, CAP-14]
assignee: ""
risk: high
---

# PDF Editor

## Description

A free, self-owned web tool where editing a PDF feels like editing a Word document and the owner's documents stay private to them. The spec owns the capabilities, constraints and non-goals; the architecture spine owns the decisions every epic adopts. This initiative delivers every v1 Must (CAP-1 to CAP-9, CAP-12, CAP-13, CAP-14) on the owner's machine.

## Outcome

The owner uses the tool, at no cost, for their three real cases and gets a usable PDF each time; the spec's success signal is the measure.

## Done when

1. The owner completes all three real cases on the local stack and downloads a usable PDF each time: sign an insurance document, change the date on a severance letter so it looks original, and fill in a form. The cursor never jumps and edited text never shifts.
2. Every v1 Must works end to end on the local stack, signed in as a registered account, not only the bootstrap account.
3. Stored documents, signatures and profile details are unreadable straight from the blob folder and the databases, and a second account is refused every one of the first account's files.
4. The build uses no paid SDK or service; the repository is AGPL-3.0-or-later and the app links to its source.
5. The golden fidelity corpus passes on the pinned `mupdf` version, in CI.

## Boundaries

Capabilities, cut along the spec's build order: one owner with agent lanes. v1 runs on the owner's machine only (Docker Compose). Not hosting, cloud storage, Google sign-in, 2FA, the selection pop-up, multilingual or right-to-left text, the scan patch, or certificate signatures: see the spec's Non-goals and `scope-tiers.md`. Tracer path across epics: the severance-letter date edited and downloaded in the browser (epic 1), then saved, reopened and restored as a version through the gateway (epic 2).

- Touch point: Redis — configured only for Traefik's distributed rate limiter; owner: epic-private-storage
- Touch point: mkcert — local TLS certificate for the single origin; owner: epic-private-storage
- Touch point: Mailpit (SMTP) — configured for confirmation and recovery mail; owner: epic-account-lifecycle
- Touch point: GitHub — repository and Actions runners for CI; owner: epic-text-editing

## References

- spec — _bmad-output/initiative-pdf-editor/spec-online-pdf-editor/spec-online-pdf-editor.md, section Capabilities
- constraint — the same spec, sections Constraints and Non-goals
- scope — _bmad-output/initiative-pdf-editor/spec-online-pdf-editor/scope-tiers.md
- architecture — _bmad-output/initiative-pdf-editor/architecture-online-pdf-editor/architecture-online-pdf-editor.md, sections Invariants & Rules, Delivery Gates, Deferred
- brainstorm — _bmad-output/initiative-pdf-editor/brainstorm-online-pdf-editor/brainstorm-online-pdf-editor.md, for history only

## Notes

- Decision: five epics in this order — text editing, private storage, signatures and images, form filling, account lifecycle. The spec's build step 1 is epics 1 and 2, step 2 is epics 3 and 4, step 3 is epic 5 (user's decision, 2026-12-14).
- Decision: form filling comes after signatures and images because manual mode places frames; the spec does not place it (user's decision, 2026-12-14).
- Decision: no separate platform-baseline epic. Web scaffold and GitHub Actions CI open epic 1 after the fidelity spike; the Compose stack opens epic 2 and adds the Go checks to CI (user's decision, 2026-12-14).
- Decision: epic-private-storage stays one epic, not split into sign-in and storage, because neither half is checkable alone (user's decision, 2026-12-14).
- Decision: the fidelity spike is the first entry of epic 1, not its own epic; failing it reopens AD-1 and AD-6 before any other epic-1 work (user's decision, 2026-12-14).
- Decisions that more than one epic adopts are settled in the architecture spine: edit-list schema and anchoring (AD-5, AD-18, epic 1), contracts and Problem schema (AD-16, epic 2), Frame type (AD-19, epic 3), asset references (AD-21, AD-14, field shipped by epic 2 and filled by epic 3), profile preferences (AD-24, epic 2).
