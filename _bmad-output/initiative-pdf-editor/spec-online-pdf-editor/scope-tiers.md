# Scope tiers

v1 Musts are CAP-1 to CAP-9, CAP-12, CAP-13 and CAP-14 (CAP-10 and CAP-11 retired) in `spec-online-pdf-editor.md`. Below is everything outside v1, plus the failures in existing editors that v1 must avoid.

## Should (next after v1)

| Item | Note |
|---|---|
| Pop-up above the selection with relevant actions | Comes second to the toolbar |
| 2FA (authenticator-app codes) at sign-in and before account recovery | Adds identity proof to CAP-8 and CAP-13 |
| Sign in with Google | Links to the existing account when the verified email matches; becomes the default sign-in once linked |
| Hosting on a provider | v1 runs on the owner's machine only |
| Checking uploaded PDFs for malicious code | Sanitize or validate before processing |
| Handling scale | Many uploads, large files, concurrent reads and writes, slow performance |

## Could

| Item | Note |
|---|---|
| Multilingual text | |
| User-placed positioning grid | Grid appears where the user asks, for aligning content |
| Image patch over mismatched edits on scanned PDFs | Fallback for the scan non-goal |
| Own or cloud storage for edited files | Replaces the encrypted local folder |
| Sharing by email and social media | |
| Simultaneous multi-user editing | |

## Won't (now)

- Certificate-based digital signatures. Signatures are drawn only.

## Failures in existing editors (CAP-1 and CAP-2 must avoid these)

- The cursor jumps around the file while editing.
- Edited text shifts and does not stay in its correct place.
- Edits look fake instead of looking printed on the original.
- Editing feels unintuitive and irritating.
