---
type: brainstorm
title: Online PDF Editor — intent
initiative: initiative-pdf-editor
source: .memlog.md
date: 2026-12-05
updated: 2026-12-06
---

# Online PDF Editor — Intent

## Why
A free, self-owned web tool for editing PDFs, built for the owner's own use and designed to be extended to more users later. Existing online editors work but cost money and are frustrating to edit with.

## Real use cases (v1 must handle)
1. Sign a document (e.g. for an insurance company).
2. Change existing text, such as a date on a job severance letter, so it looks original.
3. Fill in forms.

## Core value
**Editing that feels native, like a Word document.** Pain points with current editors, to avoid:
- The cursor jumps around the file while editing.
- Edited text shifts and doesn't stay in its correct place.
- Edits look fake. Changed text must look as if it was printed on the original.

**Documents stay private.** Only the user can access their data through the app; admins are kept out by access rules. (Revised 2026-12-06: the server can unlock files to hand them to their owner.)

## Interaction model
- Click anywhere in the document and edit the existing text inline. Editing replaces what is there; it does not only add new content on top.
- Word-style toolbar: font, size, bold, underline, and similar. Start with the basics.
- Inserting content: pick an image or signature from the toolbar, click the target spot, and a movable, resizable frame appears holding it.
- Signatures: draw one on a dedicated signature pad, then place and adjust it. Saved signatures can be reused.
- Text and signatures can be adjusted in size, font and color.

## Scope (MoSCoW)
| | Items |
|---|---|
| **Must** | Inline text editing · Word-style toolbar · fidelity (text stays in place, looks original) · automatic correct indentation · form filling · image upload · signature pad · movable/resizable frame · adjustable text/signature styling · saved signatures (temporary local folder for now) · save/download edited PDF locally, optionally passphrase-locked · encryption at rest · account recovery · 3 previous versions per file · sign-in · per-user data isolation, admin included |
| **Should** | Contextual pop-up above the selection · 2FA identity proof before account recovery · checking uploads for malicious code · scale handling (many uploads, large files, concurrent read/write) |
| **Could** | Multilingual text · user-placed positioning grid · image patch to cover mismatched edits on scanned PDFs · own/cloud storage · sharing by email and social media · simultaneous multi-user editing |
| **Won't (now)** | Certificate-based digital signatures (drawn signatures only) |

## Build order
1. Text editing + saving the PDF locally
2. Signatures and images
3. Sign-in, built last, but the data model and storage are per-user from day one

## Decisions and constraints
- Not production-grade yet: saved signatures live in a temporary local folder. Move to cloud storage later.
- Toolbar-driven model. The selection pop-up is secondary.
- Scanned PDFs: a perfect blend is judged too hard. Editing is allowed even if it looks slightly foreign, with an image patch as a fallback (Could).

## Resolved in the spec (2026-12-06)
- **Encryption and access:** files live on the server, encrypted with keys the server manages. The server unlocks a file only to hand it to its owner; admins and other users are blocked by access rules. Recovery is normal account recovery.
- **Download lock:** the user can lock a download with a passphrase, producing a standard password-protected PDF.
- **Version history:** the server keeps the 3 latest previous versions of each file, and the user can open them.
- **Form filling:** the user chooses automatic (the tool detects fields) or manual (the tool takes the user spot to spot to fill or sign).
- **Fidelity:** keep alignment and reflow the paragraph when an edit changes line length. If the font lacks a character, use the closest matching font and warn the user.
- **One frame component** for images, signatures, the scan patch and form-field text.
- **Architecture:** frontend (the editing website) and backend are deployed separately.

## Still open
- Hosting provider and cloud storage target.
