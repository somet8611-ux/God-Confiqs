# GOD CONFIQS Telegram Installer — OAuth UX and Security Plan

Status: design/implementation contract only. This branch is not deployed. No Cloudflare resources are created by this document.

## Product goal

A customer starts from the GOD CONFIQS Telegram bot, taps one secure link, completes a guided Cloudflare authorization, reviews the exact resources to be created, and receives a private panel URL. The flow must work on iPhone and desktop without Node.js, terminal commands, API tokens, or passwords being sent to the bot.

## Cloudflare OAuth facts that constrain the design

- Self-managed Cloudflare OAuth clients support Authorization Code. For browser/mobile clients, Cloudflare documents token endpoint authentication method "none" and PKCE S256; a client secret must not be used in a browser.
- Cloudflare does not support Device Authorization for self-managed third-party OAuth clients.
- New OAuth clients are private by default. A private client can only be authorized by members of its parent Cloudflare account. Each customer therefore creates a private OAuth client inside the same Cloudflare account they intend to connect.
- Making a client public requires domain ownership verification for its client URL. This project currently relies on a workers.dev hostname and must not claim public OAuth is available without a domain the project can verify.
- The customer must have a Cloudflare role that permits creating an OAuth client. The setup wizard cannot create a customer's OAuth client without already having an authorized credential, which would defeat the authorization boundary.
- Scope identifiers must be resolved from Cloudflare's official OAuth scopes endpoint / dashboard picker and validated against the exact API operations used. Do not guess scope IDs or request unrelated account permissions.

Official references:
- https://developers.cloudflare.com/fundamentals/oauth/create-an-oauth-client/
- https://developers.cloudflare.com/fundamentals/oauth/integrate-with-cloudflare/
- https://developers.cloudflare.com/api/d1/d1-api/
- https://developers.cloudflare.com/api/workers/scripts/

## Customer experience

### Entry point

- Add a Persian-first bot button: «ساخت پنل اختصاصی من».
- Bot creates a cryptographically random, opaque, one-time setup ticket bound to the Telegram user ID.
- Ticket is stored server-side as a hash only, expires after 10 minutes, and can be consumed once.
- Bot sends a single HTTPS Mini App URL with the opaque ticket. Do not put Telegram IDs, account IDs, OAuth tokens, client secrets, or personal data in the URL.
- Mini App validates Telegram WebApp initData on the server. Never trust a Telegram user ID supplied by browser JavaScript.

### Guided one-time OAuth client setup

The user should not be expected to understand OAuth terminology. Show a short wizard with screenshots and copy buttons. Explain that this is a one-time Cloudflare-side setup, not an API token.

1. Open Cloudflare Dashboard in the system browser and select the account they own.
2. Open **Manage Account → OAuth clients → Create client**.
3. Display the exact GOD CONFIQS callback URL with a copy button.
4. Configure:
   - Client name: GOD CONFIQS — Personal Installer
   - Response type: Code
   - Grant type: Authorization Code only for one-time installation (do not request refresh tokens unless a reviewed feature later proves renewal is necessary)
   - Token endpoint authentication method: None (PKCE)
   - Redirect URL: the exact HTTPS callback URL shown by the Mini App
   - Visibility: Private (do not promote to public)
   - Scopes: show only the exact, verified scopes needed for Worker create/deploy and D1 create/query/bind. Resolve these identifiers from Cloudflare's current OAuth scope catalogue before release.
5. After creation, the customer copies only the Client ID into the Mini App. Never ask for a Client Secret, API Token, Global API Key, password, or recovery code.
6. The Mini App validates the Client ID format and begins the authorization redirect using a fresh PKCE verifier/challenge and cryptographically random state. Store verifier/state server-side, bound to the one-time setup ticket and Telegram user.
7. Cloudflare shows its own consent page. The customer checks the app identity and permissions, then approves or cancels.
8. Callback verifies state, PKCE transaction, exact redirect URI, expected issuer, and account identity. Never trust a browser-supplied account ID. Obtain the authorized account from the validated OAuth identity/authorized account API response.
9. Before any writes, show the selected account label and the exact unique Worker/D1 names, explain that resources are new and independent, and require a final explicit «تأیید ساخت» action.
10. Provision only newly generated names. Never update, delete, rename, or bind to existing Workers or D1 databases. Never use legacy god-confiqs-tenants.
11. Run schema and health checks, then return the new panel URL and one-time first-admin code through the same Telegram-bound session. Show the code once and instruct the user to store it privately.
12. Revoke the OAuth grant/access token after successful provisioning if the Cloudflare OAuth revocation flow supports this client/grant. If revocation cannot be confirmed, clearly tell the user how to revoke the app in Cloudflare and mark the grant as still active until verified.

### Error and cancellation behavior

- Cancel before final confirmation: create no Cloudflare resources and discard OAuth transaction state.
- OAuth denial, bad state, wrong PKCE verifier, expired ticket, wrong Telegram user, or invalid Client ID: stop safely and provide a Persian recovery instruction.
- If provisioning fails after a resource has been created, do not automatically delete it and do not suggest rerunning blindly. Show exactly which resources may exist and provide a safe resume/recovery path.
- Rate-limit ticket creation, OAuth starts, callbacks, and provisioning attempts.
- Do not leak OAuth codes, access tokens, refresh tokens, Client IDs, account IDs, or bootstrap codes into logs, analytics, GitHub, or Telegram bot logs.

## Security architecture

- Mini App: static UI served over HTTPS; no Cloudflare credentials in client-side storage, URL fragments, localStorage, or Telegram messages.
- Bot/Worker backend: validate Telegram initData using Telegram's documented HMAC process; consume one-time ticket; create OAuth transaction; handle callback.
- PKCE: S256 per authorization attempt. State is random, single-use, short-lived, and bound to Telegram user + ticket + client ID.
- Token handling: keep tokens server-side only; encrypt any persisted token material at rest with an application encryption key held as a Worker secret. Prefer short-lived in-memory use and immediate revocation after install. Never expose tokens to Mini App JavaScript.
- Provisioner: allowlist only the specific Cloudflare API routes and methods required. Validate resource names against a strict generated prefix/suffix format. Before each write, check the target name does not already exist; on collision, generate a new name rather than overwrite.
- Isolation: each Telegram user gets a separate setup record; each installation gets its own Worker and D1. No cross-customer token reuse.
- Audit: record non-secret event IDs, state transitions, resource names and timestamps; redact authorization headers, codes, tokens, bootstrap code, and personal account data.
- Browser hardening: CSP, no third-party JS dependencies on OAuth pages, Cache-Control no-store, Referrer-Policy no-referrer, strict origin checks, CSRF defenses, and rate limits.

## Required implementation milestones

1. **OAuth capability proof (no writes):** verify the exact Cloudflare scopes and authorization/token/revocation response shape against official docs and a disposable test OAuth client. Verify account identity and private-client authorization behavior. Do not create Worker/D1 resources.
2. **Telegram ticket + Mini App UI:** signed/opaque one-time link, Persian guided wizard, client ID entry, copyable callback URL, clear consent explanation.
3. **OAuth backend:** PKCE/state, callback validation, account selection and cancellation tests. Tokens remain server-side.
4. **Dry-run provision plan:** show names and intended API operations, no Cloudflare writes.
5. **Explicitly authorized live test:** use a dedicated test Cloudflare account and fresh unique names only after user approval. Test cancellation leaves zero resources.
6. **Hardening and release:** two-account isolation, token revocation, retries, partial-failure recovery, security review, CI, external iPhone/desktop tests.

## Acceptance criteria

- A non-technical customer can complete the guided flow from iPhone Safari / Telegram Mini App without terminal access.
- The only customer-supplied value is the OAuth Client ID; no client secret or API token is collected.
- Cloudflare itself presents the consent screen.
- The customer sees the account and exact resource names before creation and must explicitly confirm.
- Cancel means zero resources created.
- No existing or legacy resource is modified, deleted, renamed, or reused.
- No customer can access another customer's OAuth state, tokens, Worker, D1, or panel.
- The panel URL is not called production-ready until real external health, login, isolation, revocation, and failure-recovery tests pass.

## Current non-goals

- Do not change the active telegram-vless-bot Worker or its D1 binding.
- Do not change god-confiqs, god-confiqs-fixed, vless-admin-panel, god-confiqs-tenants, or any existing customer resources.
- Do not deploy this branch or create OAuth clients/resources as part of this design commit.
