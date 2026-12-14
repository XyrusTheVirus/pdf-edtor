---
type: epic
title: "Register and recover an account"
parent: initiative-pdf-editor
covers: [CAP-8, CAP-13]
after: []
assignee: ""
risk: high
---

# Register and recover an account

## Description

New users register with a confirmed email, and a user who loses access recovers it through that email and finds all their files again. It completes the sign-in model the bootstrap account started, using the same tables, so no data moves. It owns CAP-8 for registration and email confirmation, and CAP-13.

## Outcome

Anyone can get an account without the owner running a setup command, and nobody loses their files by forgetting a password.

## Done when

1. A new user registers and cannot sign in until they confirm their email through the link in Mailpit.
2. A user who forgot their sign-in completes recovery through their confirmed email, signs in, and sees every stored document and signature under the same user id.
3. Recovery and password change revoke every existing session of that user.
4. Repeated failed sign-in and recovery attempts on one account are throttled.
5. Recovery mail goes only to a verified email, and the public auth endpoints refuse requests from another origin.

## Boundaries

`services/auth` registration, email verification, recovery, password change and throttling; SMTP settings with Mailpit; the web app's register, confirm and recover screens. The gateway's public-route list already names these routes (AD-7). Not Google sign-in or 2FA (`scope-tiers.md`, Should), not a production email provider (architecture, Deferred).

## References

- parent — _bmad-output/initiative-pdf-editor/initiative-pdf-editor.md
- spec — _bmad-output/initiative-pdf-editor/spec-online-pdf-editor/spec-online-pdf-editor.md, Capabilities CAP-8, CAP-13
- architecture — _bmad-output/initiative-pdf-editor/architecture-online-pdf-editor/architecture-online-pdf-editor.md, AD-7, AD-8, AD-9, AD-22, Structural Seed (Local deployment)
- scope — _bmad-output/initiative-pdf-editor/spec-online-pdf-editor/scope-tiers.md, Should (2FA, Google sign-in deferred)

## Notes

- Waits on epic-private-storage because: it extends the auth service, sessions and gateway, and needs stored documents to prove they come back.
- Waits on epic-signatures-and-images because: Done when 2 includes stored signatures.
