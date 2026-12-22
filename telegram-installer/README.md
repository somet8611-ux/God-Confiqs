# Telegram Installer UI (isolated prototype)

This directory contains a standalone Persian-first, mobile-friendly onboarding interface for the planned Telegram Mini App installer.

## Included
- Three-step Cloudflare OAuth Client guide.
- Exact callback URI preview and copy action.
- Client ID input with basic format validation.
- Explicit Private-client confirmation.
- No localStorage, cookies, external JavaScript, or token/secret fields.
- Responsive layout suitable for Telegram WebView and iPhone Safari.

## Deliberate limitations
- This is UI-only. It does not validate Telegram WebApp initData.
- It does not create setup tickets or bind a session to a Telegram user.
- It does not initiate OAuth or exchange authorization codes.
- It does not request, store, or use Cloudflare tokens.
- It does not create Workers or D1 databases.
- The callback URI uses the hosting origin plus `/oauth/callback`; the final fixed HTTPS origin must be selected before the OAuth Client can be created.
- OAuth scopes are intentionally not listed here until their exact IDs and minimum permissions are verified against Cloudflare's live scope catalogue and tested API operations.

## Preview
Serve `index.html` from an HTTPS host and open it in a browser. The GitHub source page is not a running Mini App. Do not configure this prototype as a live bot entry point.

## Safety
Never ask a user to send an API Token, Global API Key, password, recovery code, or OAuth Client Secret. Cloudflare's self-managed OAuth PKCE flow uses a public client with token endpoint auth method `none`; the client secret must not be put in browser code.
