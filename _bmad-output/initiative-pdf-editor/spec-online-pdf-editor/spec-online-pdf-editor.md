---
id: SPEC-online-pdf-editor
companions:
  - scope-tiers.md
  - ../architecture-online-pdf-editor/architecture-online-pdf-editor.md
sources:
  - ../brainstorm-online-pdf-editor/brainstorm-online-pdf-editor.md
---

> **Canonical contract.** This SPEC and the files in `companions:` are the complete, preservation-validated contract for what to build, test, and validate. Source documents listed in frontmatter are for traceability — consult them only if you need narrative rationale or prose color this contract intentionally omits.

# Online PDF Editor

## Why

Pain plus vision. Existing online PDF editors cost money and are frustrating to edit with: the cursor jumps, edited text shifts, and edits look fake. The owner wants a free, self-owned web tool for their own use where editing a PDF feels like editing a Word document and their documents stay private to them. It should be built so it can later grow to serve more users.

## Capabilities

- **CAP-1**
  - **intent:** User can click anywhere in a PDF and edit its existing text inline, replacing what is there rather than layering new text on top.
  - **success:** Clicking a word places the cursor there; typing, deleting and selecting change that text, and the cursor never jumps to another spot in the file.
- **CAP-2**
  - **intent:** Replaced text looks as if it were printed on the original and stays where it belongs.
  - **success:** Changing a date on a digital letter gives a result a viewer cannot tell from the original: same font, size, baseline and position. If the embedded font lacks a character the edit needs, the tool uses the closest matching font and warns the user the edit may not match exactly. When an edit changes a line's length, the paragraph reflows and keeps its original indentation and alignment.
- **CAP-3**
  - **intent:** User styles edited text and placed signatures from a Word-style toolbar: font, size, bold, underline, color.
  - **success:** Each toolbar control visibly changes the selected text or signature, and the change survives in the saved PDF. Bold and underline apply to text only.
- **CAP-4**
  - **intent:** User fills in forms in one of two modes of their choice: automatic, where the tool detects the form's fields, or manual, where the tool moves the user from spot to spot to fill or sign each one.
  - **success:** The owner completes a real form in each mode, and the downloaded PDF shows every entry in the right place.
- **CAP-5**
  - **intent:** User draws a signature on a dedicated signature pad, saves it, and reuses it later.
  - **success:** A signature drawn once is still available to place in a later session without drawing it again.
- **CAP-6**
  - **intent:** User picks an image or saved signature from the toolbar, clicks a spot, and gets a frame holding it that can be moved and resized.
  - **success:** The frame appears at the clicked spot, drag-moves and resizes freely, and the saved PDF shows the content at the final position and size. After a stored document is saved and reopened, its frames can still be moved and resized.
- **CAP-7**
  - **intent:** User saves or downloads the edited PDF to their own machine, optionally locking it with a passphrase first.
  - **success:** The downloaded file opens in a standard PDF viewer with every edit intact. A passphrase-locked download is a standard password-protected PDF that opens only after the passphrase is entered. The download is final: its edits are burned in, and re-uploading it starts a new document.
- **CAP-8**
  - **intent:** User signs in to their own account with a username and password.
  - **success:** Only a signed-in user can reach their documents and signatures; signed-out access is refused. Registering an account requires confirming an email address.
- **CAP-9**
  - **intent:** Each user's documents and signatures are stored encrypted, and only that user can view, edit or download them; the server unlocks a file only to hand it to its owner.
  - **success:** Stored files are unreadable straight from storage. Another user, or an admin working through the app, is refused access to a user's files.
- **CAP-12**
  - **intent:** User can open the 3 latest previous versions of each of their stored documents.
  - **success:** After a document is saved 5 times, the user can open each of the 3 versions before the current one; older versions are no longer kept. A previous version opens read-only, and the user can restore it as the new current version.
- **CAP-13**
  - **intent:** A user who loses access to their account can regain it, along with their files.
  - **success:** A user who forgot their sign-in completes recovery through their confirmed email and sees all their stored documents and signatures again.
- **CAP-14**
  - **intent:** User keeps profile details (name, phone) and editor preferences (default font, toolbar settings, form mode).
  - **success:** Preferences set in one session apply automatically in the next, and profile details are stored encrypted like documents.

## Constraints

- It costs the user nothing, ever. No paid tiers or paywalled features.
- Files are encrypted at rest with keys the server manages, so the server can unlock a file to hand it to its owner. Admins and other users are kept out by access rules, not by encryption.
- Data model and storage are per-user from day one, even though full sign-in is built last.
- Build order: a fidelity spike first (one-line text replacement, then paragraph reflow, on real PDFs), which gates the engine choice; then (1) text editing and local save, with a minimal login against a bootstrap account; (2) signatures and images; (3) full sign-in: registration and recovery.
- Interaction is driven by the toolbar. The pop-up above a selection is secondary (Should).
- Not production-grade yet: v1 runs only on the owner's machine, and stored files live in an encrypted local folder until cloud storage replaces it.
- Toolbar scope starts with the basics. Advanced formatting waits.
- Documents are stored on the server, which keeps the current version plus the 3 previous ones of each.
- Frontend and backend are deployed separately. The frontend is the website where PDFs are edited.
- One movable, resizable frame component serves images, drawn signatures, the scan patch and form-field text.
- The product and its source are licensed AGPL-3.0-or-later, because its PDF engine is; the hosted app must offer its source to users.
- Uploaded PDFs are limited to 50 MB each.

## Non-goals

- Edits on scanned PDFs blending in perfectly. Editing a scan is allowed even if the result looks slightly foreign. An image patch over the area is a Could fallback.
- Could-tier items in v1: multilingual text, a positioning grid, the scan patch, own or cloud storage, sharing by email or social media, simultaneous multi-user editing. See `scope-tiers.md`.
- Right-to-left and complex-script text in v1.
- Production-grade hosting or cloud storage in v1.
- Google sign-in and two-factor authentication in v1 (Should; see `scope-tiers.md`).
- Certificate-based digital signatures. Signatures are drawn only.

## Success signal

- The owner uses the tool, at no cost, for all three real cases and downloads a usable PDF each time: sign an insurance document, change the date on a severance letter so it looks original, and fill in a form. The cursor never jumps and edited text never shifts.

## Assumptions

- The fidelity target is digital PDFs with a text layer. Scanned PDFs get best effort.
- No paid PDF SDKs or services, so the build stays free as well as the product.
- The saved PDF does not keep the replaced original text hidden under the edit.
- Desktop browser is the main platform. The input says nothing about mobile.
- In CAP-4's manual mode, the user steps through the places to fill or sign on forms that have no detectable fields.

## Open Questions

- None. Hosting provider and cloud storage are deferred past v1 (see `scope-tiers.md`).
