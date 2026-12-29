# Security and verification review

Audit date: 27 November 2026. Scope: read-only inspection of the deployed `god-confiqs-installer` Worker and its source. No changes were made to `god-confiqs`, `god-confiqs-fixed`, or `vless-admin-panel`.

## Verified from the deployed source/configuration

- The installer Worker has no configured bindings.
- The Cloudflare `workers.dev` subdomain is enabled for the installer and the latest listed deployment has 100% traffic.
- The local CLI uses Wrangler OAuth Device Authorization Grant (`--device`) and requests OS-keyring storage (`--use-keyring`).
- The landing page/CLI do not contain an API-token input flow. The installer does not ask users to paste tokens into its page.
- The CLI requires Node.js 20+, asks the user to approve Cloudflare access, displays the requested scopes, and requires the user to type `YES` before creating resources.
- Worker and D1 names are randomly generated. The CLI refuses to reuse an existing local destination folder and contains no Worker/D1 deletion or overwrite command.
- The CLI generates a random one-time bootstrap code, stores only its SHA-256 hash in the D1 bootstrap table, and writes the raw code to a local file.
- The customer template uses a one-time first-admin registration gate, PBKDF2 password hashing, IP-based rate limiting, HttpOnly/Secure/SameSite=Strict session cookies, and same-origin checks for state-changing API calls.
- Customer-owned user/proxy/settings queries are scoped by `account_id`.
- The panel health check requires the expected D1 tables and reports `legacyPanelConnected:false`.
- The template includes no service binding to the legacy `vless-admin-panel`.

## Cloudflare account state checked read-only

- `god-confiqs-tenants` exists and contains the earlier multi-tenant schema, but its inspected account/session/customer/workspace/user/proxy tables all have zero rows. It is not treated as a successful live tenant installation.
- The existing `god-confiqs-fixed` Worker still has a service binding named `PANEL_BACKEND` targeting `vless-admin-panel`, plus its existing D1 bindings. Neither Worker was modified in this audit.
- The separate `god-confiqs-installer` Worker is independent and has no bindings.

## Important limitations / blockers

1. **OAuth is not resource-granular.** Cloudflare documents that Wrangler OAuth does not currently support granular authorization. Creating a new Worker requires the Workers product Admin role. The requested access can therefore reach existing resources in the user's account; the script's no-delete/no-overwrite behavior is an application safeguard, not a Cloudflare permission boundary.
2. **Not a browser-only installer.** Each user needs a computer, Node.js 20+, and a terminal. The phone can approve the device code but cannot run Wrangler itself.
3. **Not end-to-end tested on a second Cloudflare account.** Device authorization, account selection, D1 creation, deployment, and rollback have not been exercised with a fresh external account.
4. **Runtime endpoint not independently verified in this environment.** Cloudflare API confirms the deployment and enabled subdomain, but the external fetch environment denied access to the workers.dev host.
5. **Health version mismatch.** Deployment annotation is `0.2.6.1`; the source's `/health` endpoint returns `0.2.6-preview`.
6. **Feature scope incomplete.** The customer panel is a minimal independent account/user prototype; proxy management, actual VLESS configuration/subscription workflows, production UI, and broader operational controls are unfinished.

## Required release test matrix

- [ ] Approve the device flow from a fresh Cloudflare test account; verify cancellation creates no resources.
- [ ] Verify the granted scopes and account selected by Wrangler.
- [ ] Create a new Worker and D1; verify unique names, tables, workers.dev URL, and `/health`.
- [ ] Register the first admin using the one-time bootstrap code; verify the code cannot be reused and public registration remains closed.
- [ ] Verify login/logout, session expiry, rate limiting, and CSRF/origin protections.
- [ ] Create two distinct owner accounts in two isolated test installations and confirm neither can read or mutate the other's records.
- [ ] Confirm no existing Worker or D1 is overwritten or deleted.
- [ ] Verify the generated panel URL is reachable from an external browser and matches the selected account.
- [ ] Correct the health version string and verify the installer release version consistently.


## 27 November 2026 follow-up — hardening patch prepared

- `wrangler whoami` reports the OAuth token type and where credentials are stored, but does **not** return the granted OAuth scope list. The previous CLI version attempted to parse scope labels from this output and therefore stopped before creating any resources, even after a successful device login. The 0.2.7 source patch removes that invalid check and instead requires both an OAuth token and encrypted keyring storage. The Cloudflare consent screen is explicitly identified as the authoritative place to review granted permissions.
- The CLI now removes inherited `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_API_KEY`, `CLOUDFLARE_EMAIL`, and `CLOUDFLARE_ACCOUNT_ID` from child processes. This prevents a shell-level API credential or stale account selection from silently overriding the explicit Wrangler device-flow authorization.
- The Windows install instructions previously used `node .god-confiqs-installer.mjs`, which did not match the downloaded filename. The command is corrected to `node god-confiqs-installer.mjs`.
- The Worker health version is aligned with the proposed source version 0.2.7, and the embedded installer, panel, SQL schema, and landing page are regenerated from the separately maintained files.
- The `god-confiqs-tenants` D1 database contains its earlier schema (13 tables were visible through `sqlite_master`) but the D1 list metadata field `num_tables` reports 0. Direct counts for the inspected account, session, customer, workspace, user, proxy, settings, and recovery tables are all zero. Do not rely on the stale `num_tables` metadata field as proof that the database is empty or initialized.
- The `god-confiqs-fixed` Worker still has its legacy service binding to `vless-admin-panel` and a `TENANTS_DB` binding to `god-confiqs-tenants`. It remains outside this patch and was not modified.

The proposed 0.2.7 changes are on a separate branch and are **not deployed yet**. The existing installer deployment remains 0.2.6.1 until the updated CI checks pass and a controlled runtime test is completed.


## 27 November 2026 CLI verification follow-up

- The optional target Account ID is now validated as exactly 32 hexadecimal characters before the user is asked to confirm resource creation. This prevents malformed IDs from reaching Wrangler or creating partial resources.
- A new mocked CLI integration suite exercises the success, explicit-cancel, malformed-account-ID, and API-token-rejection paths. It verifies that inherited `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_API_KEY`, `CLOUDFLARE_EMAIL`, and `CLOUDFLARE_ACCOUNT_ID` values are not passed to Wrangler; the installer host receives only unauthenticated GET template/health requests; the bootstrap code is stored locally with restrictive permissions; and no real Cloudflare resource is created during the test.
- These tests improve local safety verification but do not prove real Cloudflare OAuth approval, D1 creation, or external `workers.dev` reachability. Those live tests remain release blockers.


## 27 November 2026 deployment URL parser fix

- The mocked CLI integration test exposed a real post-deploy bug: the URL regular expression required an extra hostname label and did not match the valid `worker.workers.dev` form. The installer could therefore deploy a new Worker and D1, then stop before reporting the panel URL and health result.
- The parser now accepts both `worker.workers.dev` and `worker.account-subdomain.workers.dev`. The static suite checks the parser pattern, and the CLI mock exercises the single-label form.
- This fixes the source-level defect; actual Wrangler output and a live `workers.dev` health request still need to be verified on a separate test account.


## 27 November 2026 public OAuth prerequisite review

- Cloudflare's self-managed third-party OAuth clients support Authorization Code (PKCE for browser/public clients), but not Device Authorization. Cloudflare requires a public client's URL domain to be verified by publishing a DNS TXT record.
- The current installer has only a `workers.dev` hostname, whose DNS zone is not controlled by this project. Without a domain and DNS zone the project can verify, the public browser-only OAuth route is blocked. Do not claim public OAuth is available.
- The implemented alternative is Cloudflare's own Wrangler Device Authorization Grant, executed locally with `--use-keyring`. It avoids exposing tokens to the installer but requires a computer/Node.js and grants broad, non-resource-granular permissions. The consent screen remains authoritative.
- References: https://developers.cloudflare.com/fundamentals/oauth/create-an-oauth-client/ and https://developers.cloudflare.com/workers/wrangler/commands/general/.


## 28 November 2026 — staging upload and account-state recheck

- Uploaded the branch's v0.2.7 Worker as version 13, ID 62f96f79-aab2-43cc-8219-45869508bb00, with the staging alias. The alias is https://staging-god-confiqs-installer.zeus-n73k47.workers.dev/.
- Enabled Version URLs on god-confiqs-installer only. The Worker still has **zero bindings**.
- The active production deployment remains version 11 (v0.2.6.1) at 100%; version 13 has not been promoted. The prior version 11 deployment remains available for rollback.
- Rechecked the protected Workers after staging: god-confiqs, god-confiqs-fixed, and vless-admin-panel retain their previous modified timestamps and script etags. The PANEL_BACKEND service binding on god-confiqs-fixed still targets vless-admin-panel; its existing D1 bindings are unchanged.
- Requeried the old god-confiqs-tenants database: the inspected accounts, sessions, customers, workspaces, customer sessions, tenant users, proxies, settings, and recovery-code tables each contain zero rows. Its earlier schema is present, but the new installer does not use it.
- External HTTP requests to the root and staging workers.dev hosts could not be resolved from this verification environment. Therefore, the staging URL, health response, and browser rendering remain unverified here. No live second-account installation was attempted.


## 29 November 2026 — staging and account-state recheck

- Cloudflare read-only API confirms Worker version 13 remains tagged `staging` for v0.2.7; it is a preview version, not a traffic deployment. Production remains on version 11 (v0.2.6.1) at 100% traffic. The Installer Worker still has no bindings.
- External DNS resolution for the staging workers.dev URL failed from this verification environment; no HTTP response was obtained, so public runtime behavior remains unverified.
- Read-only inspection confirms `god-confiqs-fixed` has its existing `PANEL_BACKEND` service binding to `vless-admin-panel`, plus D1 bindings including `TENANTS_DB` to `god-confiqs-tenants`. No protected Worker or database was changed.
- The current D1 query API inspection of the previously provisioned `god-confiqs-tenants` database returned `SQLITE_AUTH`; current contents could not be rechecked. The previous audit recorded the inspected tables as empty, but that is not asserted as current state.
- The source snapshot's health handler reports `0.2.7`; the production version's older health string may remain mismatched until a future promotion. Staging is not promoted.
- No real second-account installation, registration, deployment, tenant-isolation, or externally reachable panel test has been completed. Release remains blocked on those tests.


## 1 December 2026 — read-only recheck and origin-pinning patch

- Read-only Cloudflare settings show `god-confiqs-installer` has no bindings. Version 15 is the current `staging` alias (v0.2.8); version 14 was superseded after aligning the page and health version strings. The active root traffic deployment remains version 11 (v0.2.6.1) at 100%. Version 15 has not been promoted.
- The downloaded CLI previously hard-coded its template host to the production root even when the script itself was downloaded from the staging alias. This made staging verification depend on production template responses. The source patch replaces the hard-coded host with an origin marker and the Installer Worker injects the current request origin, only for `workers.dev` hostnames. The CLI's SHA-256 checks remain in place. CI tests both root and staging origins and verifies that template downloads stay on the same origin. The page label and `/health` response are aligned to v0.2.8.
- The old `god-confiqs-tenants` D1 database was queried read-only for table names only. It currently exposes the legacy tables `accounts`, `sessions`, `auth_rate_limits`, `gc_customer_auth_limits`, `gc_customer_sessions`, `gc_customer_workspaces`, `gc_customers`, `tenant_proxies`, `tenant_recovery_codes`, `tenant_settings`, and `tenant_users` (plus SQLite internal tables). No row contents were read. The D1 list's `num_tables: 0` field is not reliable evidence of an empty database. The new installer does not use this D1.
- `god-confiqs-fixed` remains unchanged and retains `PANEL_BACKEND` to `vless-admin-panel`, `TENANTS_DB` to `god-confiqs-tenants`, and its existing D1 bindings. `god-confiqs` and `vless-admin-panel` remain unchanged. This run uploaded only new versions 14 and 15 to the separate Installer Worker, with version 15 assigned to the staging alias; no protected Worker or D1 resource was written.
- The external HTTP environment still cannot open the root or staging `workers.dev` host, so public HTTP reachability and live browser rendering remain unverified. No fresh second-account device authorization, D1 creation, customer Worker deployment, first-admin registration, or two-account isolation test has been completed.
- Wrangler's current official documentation confirms `wrangler login --device`, `--scopes`, and `--use-keyring`; third-party self-managed OAuth still does not support Device Authorization and public clients require domain verification. The no-domain route remains local Wrangler Device Flow, not browser-only OAuth.


## 2 December 2026 — first-deploy health propagation hardening

The previous CLI checked the newly deployed panel six times with 1.5-second pauses (about nine seconds total). Cloudflare's official Workers getting-started guide documents that first-time workers.dev DNS propagation can temporarily return HTTP 523 and says to wait about a minute. This could cause a false installation failure after the Worker and D1 had already been created. The CLI now retries up to 12 times, using an 8-second per-request timeout and five-second pauses; it retries network errors, 523/5xx, 404, and 429, and stops early on other permanent 4xx responses. On exhaustion it clearly warns that resources may already exist and tells the user not to rerun the installer. The one-time bootstrap code remains in the private local project folder. The mocked CLI integration test returns HTTP 523 twice before returning a valid health response. This source patch is not deployed yet; CI must pass before a staging upload.


## 26 December 2026 — live read-only recheck

- GitHub branch HEAD is `4edeb554b8107b58ba9c09b0107ea51b7320fa3b`; PR #3 remains open and Draft. CI run #100 on this HEAD completed successfully, including syntax checks, security invariants, mocked CLI integration, and in-memory customer Worker integration tests. Branch protection is disabled.
- Both Cloudflare connections returned successful account-list and account-detail API reads. Account IDs were retrieved separately but are intentionally omitted from this public file. The dedicated `whoami` call was not retried because that path had previously been denied by the tool. The account-detail response did not expose a suspension flag; the previous `suspended:true` claim for Test Account could not be reproduced in this check.
- `god-confiqs-installer` still has no bindings; workers.dev and Version URLs are enabled. Version 16 is annotated as `staging` and points to commit `079f3bd3a2639948b454d7027c624e98571eb119`; the active production deployment remains version 11 at 100%. The staging source is behind the current GitHub branch HEAD.
- The external fetch tool could not open either the root or staging workers.dev URL at `/` or `/health`. This is not evidence of a Worker HTTP failure; public reachability remains unverified.
- Test Account currently lists four Workers and four D1 databases. Two separate test Workers, `god-confiqs-7b29f566ab` and `god-confiqs-94c5e621d0`, each have a separate same-named D1 binding. Each D1 exposes `admins`, `sessions`, `settings`, and `users`; direct read-only counts for all four tables in both databases are zero. This confirms resource-binding separation only, not a live runtime/session-isolation test.
- The legacy `god-confiqs-tenants` D1 was inspected with direct read-only SQL against `sqlite_master`: 11 application tables plus the internal `_cf_KV` table exist. Counts for all 11 application tables are zero. No row contents were read, and this database was not used for a new installation.
- CI tests remain mock/in-memory evidence only. They exercise explicit cancellation, OAuth/keyring checks, inherited credential cleanup, bootstrap single-use, login/logout, CSRF/origin checks, rate limiting, and two independent in-memory installations. They do not prove a real Cloudflare Device Flow, live provisioning, first-admin registration, external health, or cross-account isolation.
- Customer panel remains a prototype: complete VLESS/proxy management, subscriptions, devices, traffic, and actual expiry enforcement are unfinished.
- No Cloudflare resources were created or changed. Protected Workers and the legacy D1 remain read-only.

### Updated release checklist

- [x] Recheck GitHub branch, PR, commit and CI; note that branch protection is disabled.
- [ ] Verify root/staging workers.dev health and public rendering from an external browser.
- [ ] Complete a fresh local Wrangler Device Flow and review actual consent scopes.
- [ ] Create one explicitly approved fresh Worker/D1 pair in Test Account; verify schema, bindings, security settings and URL.
- [ ] Verify live cancellation creates no resources.
- [ ] Verify bootstrap, first-admin registration, login/logout, session expiry, rate limiting and CSRF/origin on the live customer Worker.
- [ ] Run runtime isolation tests between two fresh installations/accounts.
- [ ] Verify production deployment and external health without promoting staging prematurely.
- [ ] Complete VLESS/proxy/subscription/device/traffic/expiry functionality.
- [x] Record this dated audit without changing protected Cloudflare resources.

No Worker or D1 write, deployment, deletion, rename, or overwrite was performed during this audit.


## 27 December 2026 — live governance and deployment recheck

- The installer source branch head is `245934c3f348527b2403da2eb179cedb120b3516`; PR #3 remains open and Draft. GitHub Actions run 110 on this head completed successfully. Comparing the preceding daily-report commit to this head shows only the report file changed; no application-source changes were introduced in that interval.
- GitHub's branch endpoint reports `protected: false` and protection disabled. The separate detailed branch-protection endpoint returned HTTP 403 to the connected integration, so the exact ruleset configuration could not be inspected. Treat the absence of branch protection as a governance risk; require appropriate review/status protections before merging or releasing.
- Both Cloudflare connections independently authenticated and returned their account inventories. Primary inventory has 41 Workers / 10 D1 databases; Test Account has 5 Workers / 4 D1 databases and no `god-confiqs-installer`. Its two existing customer-like Worker/D1 pairs are pre-existing and are not evidence of fresh provisioning by this installer.
- Cloudflare confirms installer version 16 (v0.2.9) is tagged `staging`, has zero bindings, and is not promoted. Production remains version 11 at 100% traffic. The workers.dev subdomain is enabled; no custom domain was observed.
- External opens of root and staging `/` and `/health` were unavailable to the verification environment. This is an inability to verify external reachability, not proof of Worker failure.
- Direct `sqlite_master` inspection of legacy `god-confiqs-tenants` found 11 application tables. Separate read-only counts for every application table returned zero. No row contents were read; do not reuse this legacy database for new installs.
- The source still uses local Wrangler Device Flow and OS-keyring storage, with broad non-resource-granular scopes and explicit consent review. It does not offer a public browser-only OAuth route. The customer panel remains incomplete for full proxy/configuration management, subscriptions, devices, traffic accounting, and actual expiry enforcement.
- CI/mock evidence remains distinct from live evidence. No fresh account installation, live cancellation, first-admin registration, deployed tenant session/security test, or cross-tenant runtime isolation test was completed.
- No Cloudflare resource, binding, route, alias, secret, or deployment was changed in this recheck.


## 28 December 2026 — live governance and CI integration recheck

- Branch `installer-hardening-2026-11-27` is at `4355debc48a1d31ae7073485b6b6e06d09396ab9`; PR #3 remains open and Draft. GitHub's branch endpoint explicitly reports `protected: false` and protection disabled. A direct protection endpoint read returned HTTP 403 to the connected integration, so no additional ruleset details are claimed.
- GitHub Actions run #114 for this exact HEAD completed successfully. This confirms the configured source/static and mock/in-memory tests only; it is not evidence of live OAuth, provisioning, deployment, external HTTP, or tenant isolation.
- Cloudflare Git Integration's PR comment updated 2026-12-28 16:19 UTC reports a failed preview build targeting the separate protected `god-confiqs-fixed` Worker, with deployment state `Not deployed`. Keep this failure distinct from the successful GitHub Actions run and from the Installer Worker's Cloudflare version state. Do not change the protected Worker as part of this audit.
- Cloudflare API still reports Installer version 16 tagged `staging`, with version 11 serving 100% of active production traffic. The Installer Worker has zero bindings. External root/staging `/` and `/health` opens remain unavailable in this verification environment; reachability is unverified, not a confirmed runtime failure.
- Both Cloudflare connections authenticated independently. The primary account contains the Installer and protected legacy Workers; the separate Test Account has no Worker named `god-confiqs-installer`. Existing customer-like resources in that account are pre-existing, not fresh installs.
- Direct `sqlite_master` inspection of legacy `god-confiqs-tenants` found 11 application tables. Separate read-only `COUNT(*)` queries returned zero for each. No row contents were read; this database remains prohibited for new installs.
- No Cloudflare resource or setting was changed. The release gate remains closed pending branch governance, resolution of the unrelated protected-Worker preview failure, external HTTP verification, and fresh-account live provisioning/isolation tests.


## 29 December 2026 — current inventory and feature-scope verification

- Both Cloudflare connections were independently identified through the permitted identity path and account inventory read. Current inventory reads returned 41 Workers / 10 D1 databases in Primary and 5 Workers / 4 D1 databases in Test Account. Account IDs and private identity details are omitted from this public review.
- Test Account has two pre-existing GOD CONFIQS-named Worker/D1 pairs. Read-only settings show each Worker has its own distinct D1 binding. This is configuration-level separation only; it does not prove a fresh installer execution or runtime tenant isolation.
- Installer version 16 remains tagged staging; production version 11 serves 100% of active traffic. Installer bindings remain empty. workers.dev is enabled. External root and /health requests for production and staging could not be opened by the verification environment, so reachability remains unverified rather than classified as failure.
- The customer template's implemented routes are limited to first-admin registration, login/logout, current-account identity, basic tenant-user list/create/update/delete, proxy list read, and settings read. There are no proxy mutation routes, VLESS configuration generation routes, subscription routes, device routes, or traffic-accounting routes. The expire_at field is stored and editable, but no expiry enforcement or scheduled expiry workflow is implemented. Do not describe these features as available.
- Current source review confirms a 30-day HttpOnly/Secure/SameSite=Strict session cookie, IP-hash login/registration throttling, same-origin checks for state-changing API requests, account-scoped tenant queries, one-time bootstrap-code hash, and no legacy service binding in the customer template. These are source findings, not live deployed security test results.
- GitHub Actions runs #117 (push) and #118 (pull_request) both passed on branch HEAD dcbf11714c9ab93ae52660c93d187707cd1eabf3. They remain static/mock/in-memory evidence only.
- Branch protection remains disabled. The detailed protection endpoint is inaccessible to the connected integration (HTTP 403); no stronger protection claim is made.
- The legacy god-confiqs-tenants D1 contains 11 application tables plus internal _cf_KV; separate read-only counts for all 11 application tables are zero. No row contents were read.
- No Cloudflare resources or settings were modified during this audit.


## 29 December 2026 — Wrangler host-platform support note

Cloudflare's current Wrangler installation documentation (updated 2026-11-30) lists supported host platforms as Windows 11+, macOS 13.5+, and Linux distributions that support glibc 2.35. The installer itself checks only for Node.js 20+, so that Node check does not imply every Windows/macOS/Linux release is supported by Wrangler. Users should run the local CLI on a documented supported host. This is a host-tool requirement; it does not change the workers.dev hosting model.
