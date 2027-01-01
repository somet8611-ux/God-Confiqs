# GOD CONFIQS Installer — source snapshot

This folder is a source-controlled snapshot of the deployed `god-confiqs-installer` Worker, retrieved from Cloudflare on **26 November 2026**. The `installer-hardening-2026-11-27` branch contains a proposed 0.2.7 security and consistency patch; that patch is not deployed until its checks and runtime verification pass. All changes remain isolated from the protected application Workers.

## Files

- `worker.mjs` — exact deployed Worker entry point.
- `index.html` — installer landing page served at `/`.
- `installer.mjs` — local Node.js provisioning program downloaded by the landing page.
- `templates/customer-worker.js` — isolated customer panel template.
- `templates/schema.sql` — fresh D1 schema used for each installation.
- `SECURITY-REVIEW.md` — current audit findings and uncompleted tests.

## Current deployment

- Worker: [god-confiqs-installer](https://god-confiqs-installer.zeus-n73k47.workers.dev/)
- Deployment annotation: `GOD CONFIQS installer v0.2.6.1`
- Deployment created: 25 November 2026, 14:35 UTC
- Cloudflare reports the `workers.dev` subdomain enabled and this deployment at 100%.
- The source's `/health` response still says `0.2.6-preview`; this does not match the deployment annotation and must be corrected before a release.
- The public runtime could not be independently reached from the current verification environment, so the URL is not declared production-ready.

## Authorization model

The installer does **not** collect a Cloudflare API token or password in its web page. It downloads a local Node.js script which invokes Wrangler's built-in OAuth Device Authorization Grant:

```sh
npx wrangler@4.119.0 login --device --use-keyring --scopes "account:read user:read workers:write workers_scripts:write d1:write"
```

The user reviews and approves the request directly at Cloudflare. Wrangler stores OAuth credentials locally using the operating system credential store/keyring. The installer then asks the user to type `YES` before provisioning. No Cloudflare OAuth credential is sent to the installer Worker. The CLI removes inherited API-token/key/email and account-ID environment overrides from its Wrangler child processes so a shell-level token cannot silently replace the device-flow identity.

Cloudflare documents this device flow and `--use-keyring` in [Wrangler general commands](https://developers.cloudflare.com/workers/wrangler/commands/general/).

### Why browser-only public OAuth is not enabled

Cloudflare's self-managed third-party OAuth clients support Authorization Code (with PKCE for browser/public clients), but not Device Authorization. A public client also requires a verified client URL domain; Cloudflare verifies ownership through a DNS TXT record. This project currently uses only a `workers.dev` hostname and cannot publish a TXT record in that DNS zone. Therefore a public browser-only OAuth client cannot be enabled yet without a domain whose DNS we control. The supported no-domain alternative is the Cloudflare-owned Wrangler Device Flow run locally with OS-keyring storage. See [Create your OAuth client](https://developers.cloudflare.com/fundamentals/oauth/create-an-oauth-client/) and [Wrangler login](https://developers.cloudflare.com/workers/wrangler/commands/general/).

**Important permission limitation:** Cloudflare's [Workers authorization documentation](https://developers.cloudflare.com/workers/authorization/) says Wrangler's OAuth login does not currently support granular authorization. Creating a new Worker requires the Workers product Admin role. Therefore the OAuth grant must be treated as broad account/product access, not a grant limited to one new Worker or one D1 database. The landing page discloses broad Workers/D1 permissions; users must understand and explicitly accept them. Wrangler's `whoami` output does not expose the granted scope list; the Cloudflare consent screen is the authoritative review. The proposed 0.2.7 CLI checks that the active identity is an OAuth token and that credentials are stored in the encrypted OS keyring, but it does not claim to independently verify the granted scope list.

## Local requirements and flow

1. A computer with Node.js 20 or newer and a terminal (Windows, macOS, or Linux).
2. Open the installer page and download/run its local script.
3. Approve Wrangler's device code directly in Cloudflare.
4. Select the target account if multiple accounts are available.
5. Type `YES` to confirm creation.
6. The script downloads templates and checks their SHA-256 hashes, creates randomly named Worker/D1 resources, applies the schema, deploys to `workers.dev`, and checks `/health`.
7. The one-time first-admin code is written to a local `.bootstrap-code` file with restrictive permissions and printed to the terminal. Keep it private and delete it after first admin registration.

An iPhone can approve the device code in a browser, but it cannot run the Wrangler installer by itself. This is a secure local-CLI alternative, not yet the requested browser-only few-button flow. If you enter an Account ID, the installer validates that it is exactly 32 hexadecimal characters before any resource-creation command runs.

## Scope

This installer creates a separate Worker and D1 database for each person who runs it. It does not install Xray/V2Ray or provision a VLESS server. The customer template currently provides first-admin registration/login and basic user records; full proxy/configuration management remains incomplete.

Do not use this preview for real customer data until the end-to-end authorization, deployment, registration, session, and isolation tests in `SECURITY-REVIEW.md` pass.


## Automated installer checks

The GitHub Actions workflow runs static source/security checks, customer Worker integration tests against isolated in-memory D1 databases, and a mocked CLI integration suite. The CLI suite verifies OAuth-only acceptance, encrypted-keyring confirmation, removal of inherited API credential overrides, explicit cancellation, Account ID validation, D1 binding creation, single- or multi-label `workers.dev` URL parsing, health-check handling, and private local bootstrap-code output. It mocks Wrangler and HTTP responses; it does not replace the still-required live test on a separate Cloudflare account.


## 28 November 2026 — v0.2.7 staging version uploaded

- Uploaded the 0.2.7 Worker source as Cloudflare Worker version **13** (62f96f79-aab2-43cc-8219-45869508bb00) from commit 1c3ef531fe2b3dcc59551f106f6258f394b1aa04.
- Created the public version alias staging: https://staging-god-confiqs-installer.zeus-n73k47.workers.dev/
- Enabled Version URLs for the installer Worker only. Its current bindings remain empty.
- **The production/root route was not promoted:** Cloudflare still reports version 11 (v0.2.6.1) at 100% traffic. Version 13 is a staging URL only.
- The version URL uses the installer's existing Worker configuration/resources; it is not an isolated Cloudflare account or separate environment.
- The verification environment could not resolve/fetch the public workers.dev host. Open /health and / in an external browser before promoting the version. Do not treat this preview as production-ready.


## 29 November 2026 recheck

Version 13 is still a `staging` preview of v0.2.7; production remains version 11 (v0.2.6.1) at 100% traffic. The staging URL could not be resolved from the current verification environment. The Installer Worker has no bindings. The `god-confiqs-fixed` Worker still has its existing service binding to `vless-admin-panel` and a `TENANTS_DB` binding to `god-confiqs-tenants`; no protected resources were changed. The D1 contents could not be rechecked this run because the read-only query was rejected with `SQLITE_AUTH`. The installer remains preview-only and is not ready for public production use.


## 1 December 2026 — installer version-origin pinning

The downloaded CLI now receives its template base URL from the exact `workers.dev` host that served it. A script downloaded from the staging alias fetches the Worker and SQL templates from that same staging origin rather than silently falling back to the production root. The Worker only performs this substitution for `workers.dev` hostnames, and the CLI continues to verify both templates against pinned SHA-256 hashes. CI now exercises root and staging origins and checks that template requests stay on the same origin. This source/CI improvement was uploaded to the Installer Worker as version 15 (v0.2.8) with the staging alias. Version 14 was superseded after the page/health version strings were aligned. The root production deployment remains version 11 at 100%; version 15 has not been promoted.

Cloudflare confirms the Installer Worker has no bindings, version 15 is the current `staging` alias, and the root traffic deployment remains version 11 at 100%. The old `god-confiqs-tenants` database currently exposes its legacy schema tables, including `accounts`, `sessions`, `gc_customers`, `gc_customer_workspaces`, `tenant_users`, `tenant_proxies`, and `tenant_settings`; no row contents were queried, and the new installer does not use this database. `god-confiqs-fixed` retains its existing `PANEL_BACKEND` service binding and `TENANTS_DB` binding. Protected Workers were not modified.


## 2 December 2026 — first-deploy workers.dev health retry

The first-deploy health probe now allows for workers.dev DNS propagation. Cloudflare's Workers getting-started guide notes that a newly enabled workers.dev hostname can temporarily return HTTP 523 and recommends waiting about a minute. The installer now makes up to 12 health attempts, with an 8-second request timeout and 5-second pauses between attempts. It retries transient network failures, HTTP 523/5xx, 404 during propagation, and 429; other permanent 4xx responses stop early. If health never becomes ready, the message warns that the Worker and D1 may already exist and explicitly says not to rerun the installer, avoiding accidental duplicate resources. The CLI integration test now simulates two 523 responses before a healthy response. This v0.2.9 source change is on the draft PR branch and has not yet been uploaded to Cloudflare.


## 4 December 2026 — deployment-state correction

The 2 December v0.2.9 change **was uploaded** to Cloudflare as Worker version 16 and assigned the `staging` alias. Cloudflare's current read-only API reports version 16 at the staging alias, while the active root percentage deployment remains version 11 at 100%. Version 16 has not been promoted to production. See [STATUS-2026-12-04.md](./STATUS-2026-12-04.md) for the exact readback and remaining release blockers.


## 26 December 2026 — current live readback

- Cloudflare read-only API currently reports version 16 tagged `staging` (commit `079f3bd3a2639948b454d7027c624e98571eb119`). The active root production deployment remains version 11 at 100% traffic. Version 16 has not been promoted.
- The current GitHub installer branch HEAD is `4edeb554b8107b58ba9c09b0107ea51b7320fa3b`; staging therefore does not match the branch HEAD.
- The Installer Worker still has no bindings; workers.dev and Version URLs are enabled.
- GitHub Actions run #100 passed source syntax, security invariants, mocked CLI integration, and in-memory customer Worker integration tests. These are not live Cloudflare provisioning or public reachability tests.
- External requests to the root and staging workers.dev URLs could not be opened from the verification environment. Open `/` and `/health` from an external browser before any production promotion.
- Two existing Test Account Worker/D1 pairs were observed with separate D1 bindings and matching basic table sets. Their table counts are zero; this is configuration-level separation, not proof of live runtime isolation.
- The `god-confiqs-tenants` legacy D1 remains separate and must not be reused for new installations.
- No protected Worker or D1 was modified. Do not treat the Installer as production-ready until live device authorization, provisioning, registration, session/security, isolation and external health checks pass.
