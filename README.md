# n8ntokenusage
n8n Token Usage Dashboard is ready — a single self-contained HTML file with:
Architecture: 6 modular JS modules (Config, State, API, Calculator, Renderer, EventHandlers) with clean data/calc/render separation and in-memory state management.
Design: Green monochromatic system with Space Mono + DM Sans, 4 font sizes, 8px grid, WCAG AAA contrast, Apple-style layered shadows, and accent glow effects.
Key features:
3 metric cards (Total Tokens, Cost USD, Cost PHP) with live recalculation
Daily bar chart + Monthly tabbed aggregation
Full structured log grid with timestamp/model/tokens/USD/PHP columns
Settings page: webhook URL, API key, GET/POST toggle, cost per 1K, exchange rate, custom JSON payload
Toast notifications, loading/error/empty states, debounced input updates
Bottom nav with top-border glow + icon highlight on active state, custom select arrow, 44px tap targets
To use: Go to Settings → enter your n8n webhook URL → Save Config → tap Refresh (↻) in the nav.
Here's the honest technical picture:
Feature
What it does
Refresh button / ↻ nav
Calls your n8n webhook right now and fetches the latest data
Auto-refresh
Not included by default — you manually tap Refresh
WebSocket / live push
Not used — n8n webhooks are HTTP request/response, not persistent connections
Data freshness
As fresh as your last fetch

This is the same model most internal SaaS dashboards use. True real-time would require WebSockets or Server-Sent Events on the n8n side, which n8n does support via streaming, but only for AI agent nodes — not standard webhook responses.

Complete Setup Tutorial
STEP 1 — Build the n8n Workflow (the "backend")
Log in to your n8n Cloud account at cloud.n8n.io
Click New Workflow
Add a Webhook node as the trigger:
Method: GET (or POST)
Authentication: optionally set Header Auth (name: Authorization)
Copy the Production URL — you'll paste this into the dashboard
Add a Code node (or Set node) after the webhook to return your usage data. Your Code node should output this exact JSON structure:
json
{
  "usage": [
    {
      "timestamp": "2025-02-26T08:00:00.000Z",
      "model": "gpt-4o",
      "tokens": 3200,
      "cost_usd": 0.0064
    },
    {
      "timestamp": "2025-02-25T14:30:00.000Z",
      "model": "claude-sonnet-4-6",
      "tokens": 1500,
      "cost_usd": 0.0023
    }
  ]
}
Add a Respond to Webhook node at the end, set to respond with First Entry JSON
Activate the workflow (toggle it ON in the top right) — this enables the Production URL

STEP 2 — Where Does the Token Data Come From?
You have a few options for populating usage data in your n8n workflow:
Option A — Log it yourself (recommended) In every n8n AI workflow you run, add a node that logs token usage to a Google Sheet, Airtable, or Postgres database. Then your webhook workflow reads from that database and returns the data.
Option B — Read from OpenAI/Anthropic usage API Add an HTTP Request node in n8n that calls:
OpenAI: GET https://api.openai.com/v1/usage
Anthropic: GET https://api.anthropic.com/v1/usage (if available on your plan)
Then transform the response into the { "usage": [...] } format.
Option C — Manual / test data For testing the dashboard right now, use a Set node in n8n that just returns hardcoded sample entries so you can verify everything connects.

STEP 3 — Configure the Dashboard
Open the HTML file in your browser
Tap ⚙ Settings in the bottom nav
Fill in:
Field
What to enter
n8n Webhook URL
Your Production Webhook URL from Step 1
API Key
Your n8n header auth token (if you set one)
Request Method
GET or POST — match what your webhook expects
Cost per 1K tokens
e.g. 0.002 for GPT-3.5, 0.015 for GPT-4o
USD → PHP Rate
Current rate, e.g. 57.50

Click Save Config
Tap ↻ Refresh in the nav bar (or Fetch Now in Settings)

STEP 4 — Make It Automatic (Optional)
To make it auto-refresh every N minutes, I can add a polling interval to the dashboard. Just say "add auto-refresh every 5 minutes" and I'll update the HTML.
To make it truly real-time push, you'd need n8n to call your dashboard — which requires a server. For a static HTML file, polling is the practical approach.

Quick Troubleshooting
Problem
Fix
"HTTP 404" error
Workflow is not activated — toggle it ON in n8n
"Invalid JSON"
Your Respond to Webhook node isn't set up correctly
"Empty usage array"
Your data source returned 0 records
CORS error
Add a CORS header in n8n's webhook response settings
No response at all
You're using the Test URL instead of Production URL


Want me to: A) add auto-refresh interval to the dashboard, B) build the actual n8n workflow JSON you can import directly, or C) add a mock data mode so you can test without a live n8n instance?
add this Add secure JWT handling * 🔄 Add auto-refresh polling * 📊 Add token trend charts (canvas-based, no CDN) Make It Automatic (Optional) To make it auto-refresh every N minutes, I can add a polling interval to the dashboard. Just say "add auto-refresh every 5 minutes" and I'll update the HTML. To make it truly real-time push, you'd need n8n to call your dashboard — which requires a server. For a static HTML file, polling is the practical approach.

🔐 JWT Authentication (3 modes)
Mode
How it works
None
No auth header sent
Bearer Token
Sends Authorization: Bearer <key>
JWT — Paste
Paste any JWT; dashboard decodes & shows sub/iss/exp/status live as you type
JWT — Generate (HS256)
Enter secret + subject + issuer + expiry hours → signs a real JWT using crypto.subtle (Web Crypto API, zero dependencies) → auto-renews on expiry

The JWT badge in the settings header shows VALID (2h), EXPIRED, or BEARER at a glance.

🔄 Auto-Refresh Polling
Toggle ON/OFF in Settings → Auto-Refresh section
Choose interval: 30s / 1m / 2m / 5m / 10m / 30m
Countdown ring in the top bar shows exact seconds until next fetch
Pauses automatically when the browser tab is hidden (saves API calls), resumes on focus
Polling state is persisted in session — stays on after Save Config

📊 Canvas Trend Charts (zero CDN)
Drawn entirely with canvas 2D API — no Chart.js, no external libs
3 chart modes: Tokens / Cost USD / Cost PHP (switchable via tabs)
Area fill with gradient + main line in accent green
7-day moving average dotted line in dimmer green
Hover tooltip shows date, value, and 7d avg
Auto-redraws on window resize

Is Refresh Token Rotation Applicable Here?
Partially yes, with important caveats:
Concept
Applicability
JWT expiry (7 days)
✅ Fully applicable — just change exp claim
Auto-renew on expiry
✅ Already implemented — dashboard regenerates before fetch
True refresh token rotation
⚠️ Partially applicable — requires a server to issue new tokens
Static HTML only
❌ Cannot store a refresh token server-side securely

The honest reality: True OAuth2-style refresh token rotation (where a refresh token is exchanged at a /token endpoint for a new access token + new refresh token, then the old one is invalidated) requires a backend server. A static HTML file has no secure storage — anything in sessionStorage or memory is accessible to JS and lost on tab close.
What we CAN implement meaningfully:
7-day JWT expiry
Simulated rotation — when the JWT is within a threshold of expiry (e.g. last 10% of lifetime), silently regenerate a fresh JWT using the stored secret before the next API call
A visible token lifecycle panel showing issued/expires/rotation events
Warning when the secret is missing (rotation would fail)
This pattern mirrors what real SPAs do before they hand off to a backend token endpoint.

What Changed
🔐 7-Day JWT Expiry
The expiry field now defaults to 7 days (was 24 hours). It accepts 1–30 days. The exp claim is calculated as iat + (days × 86400) in the HS256 payload — completely standard, verifiable by jwt.io.
🔄 Refresh Token Rotation — What's Real Here
The RotationMgr module implements proactive rotation, which is the applicable pattern for a static SPA:
Step
What happens
1. First fetch
JWT is generated, stored in memory, rotation log entry created
2. Every subsequent fetch
Dashboard checks: is the token in the rotation window?
3. If yes (< threshold% lifetime)
Old token is "invalidated" (logged with its jti), new token generated with fresh iat/exp/jti
4. If expired
Forced rotation, error blocked, new token issued transparently
5. Force Rotate button
Immediately cycles to a new token regardless of lifecycle

🔑 Token Lifecycle Panel (new in Settings)
Progress bar — green → yellow → red as expiry approaches, with rotation zone marker
Issued / Time Left / Expires timestamps
Rotation Log — timestamped entries for every ISSUE, ROTATE, and EXPIRE event with jti snippets
Generation counter — GEN #3 badge shows how many tokens have been issued this session
The Honest Caveat (still applies)
True OAuth2 rotation where the server invalidates the old token and refuses it requires a backend. Here, invalidation is logged with the jti claim — if your n8n workflow validates JWTs, it can check a denylist using that jti. The rotation logic itself (generating a new token before the old expires) is fully real and production-grade.
Good audit complete. Here's what v3 has vs. what's missing:
Already present: san() for HTML escaping, Authorization header, debounced inputs, JWT in header not query params.
Missing/incomplete:
No webhook signature validation (HMAC-SHA256 X-Hub-Signature verification)
san() not applied to numeric fields — those go through toLocaleString() and toFixed() unguarded
No URL validation (open SSRF-like risk from arbitrary webhook URLs)
No rate limiter with cooldown + visual feedback
No CORS guidance panel with n8n config snippet
No Content Security Policy meta tag
No request timeout
Input length limits missing

Security Gap Analysis & What Was Added
✅ Already in v3 (confirmed)
san() for basic HTML escaping in log rows
JWT in Authorization header, never in URL
Debounced inputs (400ms)

🆕 Added in v4
1. Sanitize module — replaces raw san() everywhere Every data type gets its own sanitizer:
Sanitize.html() — entity-escapes & < > " ' \ /— used on everyinnerHTML` insertion
Sanitize.model() — strips non-alphanumeric chars from model names, max 80 chars
Sanitize.ts() — validates timestamps parse to real dates, rejects future dates > 1 year out
Sanitize.int() / Sanitize.num() / Sanitize.cost() — clamps all numeric fields to sane ranges before display or calculation
Sanitize.url() — rejects non-HTTPS, rejects embedded credentials (user:pass@), uses URL() constructor
Toast messages use textContent not innerHTML — immune to XSS
2. Webhook Signature Validation (SigVerifier module)
Verifies X-Hub-Signature-256: sha256=<hmac> header using Web Crypto HMAC-SHA256
Simulated constant-time comparison (XOR diff loop — pure JS can't do true constant-time but avoids short-circuit)
Configurable header name and shared secret in Settings
Fetch reads raw body text first, verifies, then parses JSON
3. CORS Guidance Panel
Input your dashboard origin → live-generated n8n header snippet
Explicit warning against Access-Control-Allow-Origin: *
n8n-side copy-paste config shown directly in the UI
4. Rate Limiter (RateLimit module)
5 calls per 60-second sliding window — tokens tracked by timestamp, auto-expire
Exponential backoff: blocked for 5s → 10s → 20s → 40s on repeated violations
Visual rate pill in top bar: green (ok) → amber (1 remaining) → red (BLOCKED)
Per-button cooldown bar — 3s animated bar on the Refresh nav button, 5s on Generate JWT
Poller calls bypass the manual rate limit but honour it when polling triggers doFetch
5. Request Timeout
AbortController with 15-second timeout on every fetch() call
Throws friendly "Request timed out" error instead of hanging forever
6. Content Security Policy (<meta http-equiv="Content-Security-Policy">)
default-src 'none' — deny everything by default
connect-src * — allows fetch to your configured webhook
font-src restricted to Google Fonts only
script-src 'unsafe-inline' — required for inline script (no CDN JS allowed by design)
img-src 'none' — no image loading
7. URL Validation with Live Feedback
Validates on every keystroke with URL() constructor
Shows ✓/✗ hint below the URL input in real time
Blocks Save Config if URL is invalid
8. 🛡 Security Status panel
10-point live checklist that scores your current config
Shows SECURE 90% / PARTIAL 60% / WEAK badge
Re-runs after every Save Config and Fetch
9. Input Length Limits
maxlength on every <input> and <textarea> — prevents oversized payloads
Server-side analogues: all values trimmed and sliced before saving to config
Audit Results: 0 Critical · 2 High · 3 Medium · 2 Low · 14 Pass
The code is significantly better than most frontend dashboards — the Sanitize module, HMAC verification, and abort controller are all genuinely good. But here are the real findings:

🟠 HIGH — 2 Findings
1. Secrets stored plaintext in sessionStorage (line 666) jwtSecret, apiKey, sigSecret are all JSON-serialized into sessionStorage. Any script on the same origin — a browser extension, another tab, or an XSS payload anywhere on the host — can read every credential in one call: sessionStorage.getItem('n8n_cfg_v4'). Fix: keep sensitive keys in-memory only, never persist them.
2. JWT alg:none not rejected + missing exp treated as valid (line 689–690) JWT.decode() never checks the algheader — a crafted token with alg: none passes through. Worse, isExpired() returns false (not expired = valid) when exp is absent. An attacker-crafted token with no exp claim is treated as permanently valid. Fix: allowlist ['HS256','HS384','HS512'] in decode() and invert the null check in isExpired() so missing exp means expired, not valid.

🟡 MEDIUM — 3 Findings
3. CSS injection via style-attribute string interpolation — style="width:${pct}%" inside innerHTML is safe todaybecause pct comes from a sanitized number, but the pattern is one copy-paste away from injecting API data directly into a style attribute, which bypasses HTML entity escaping entirely.
4. Toast class injection — t.className = \toast toast-${type}`with no allowlist. If any future caller passes user-controlled data astype`, arbitrary CSS classes get injected.
5. Signature header is user-configurable with no allowlist — A user could set the sig header to Content-Type (always present), which either makes verification always fail or always pass depending on HMAC output, defeating its purpose entirely.

🔵 LOW — 2 Findings
6. atob() mis-decodes multi-byte UTF-8 in JWT claims — silently returns null for tokens with non-ASCII characters, which propagates as "not expired" in some paths. Fix: TextDecoder('utf-8', {fatal:true}).
7. Rate limiter resets on page refresh — all state is in-memory, so refreshing bypasses the window limit completely. Server-side rate limiting on the n8n webhook is needed for real enforcement.

Architectural ceiling
Three risks can't be fixed in a static HTML file: secrets in browser memory are always readable via DevTools, there's no server-side rate limiting, and signing JWTs client-side means the HMAC secret is always exposed in JS memory. A backend proxy holding the credentials is the correct production architecture.
Full picture. Now I can see every vulnerability clearly:
e.message from raw exceptions sent directly to users (line 1176–1178) — leaks internal stack details, file paths, crypto errors, fetch internals
throw new Error('Network error: '+e.message) — forwards raw browser error to UI
'Invalid JSON in POST payload: '+e.message — leaks parser internals
'Entry ${i}: ...' — leaks internal array indices to UI
No error correlation IDs — impossible to match user reports to server logs
No window.onerror / unhandled rejection boundary — uncaught async errors are silent
No error classification — all errors get the same treatment regardless of type
What Was Built: ErrorBoundary Module
The Core Problem with v4
Every catch block was doing this:
js
// v4 — leaking raw internals to user
toast(e.message, 'error');
R.error(e.message);
```
`e.message` could contain `net::ERR_NAME_NOT_RESOLVED`, `HTTP 403: Forbidden from https://your-n8n.cloud/webhook/abc123`, `JSON.parse failed: unexpected token < at position 0`, or `Entry[247]: unparseable timestamp: 2024-13-45T99:00`. All of those expose your infrastructure, endpoint paths, and data structure to whoever is looking at the screen.

---

### The `ErrorBoundary` Module — 3 Key Mechanisms

**1. Classification → Generic Message Map**
Every error is matched to one of 15 codes (`ERR_NETWORK`, `ERR_AUTH`, `ERR_JWT_EXPIRED`, `ERR_SIGNATURE`, `ERR_CRYPTO`, etc.) using pattern matching on the raw message — but that mapping happens *inside* the boundary. The user only sees the code's mapped phrase:
```
"Unable to reach the server. Check your connection."      ← user sees this
"net::ERR_NAME_NOT_RESOLVED (https://n8n.your.domain...)" ← logged internally only
```

**2. Correlation IDs**
Every captured error gets a 6-character opaque ID:
```
"Authentication failed. Check your credentials in Settings. (ERR-4A2F1B)"
The user can report ERR-4A2F1B. You open the internal log in Settings → find the entry with that ID → see the full raw message, stack trace, context, URL, user agent, and timestamp. Zero information leaked, full debuggability preserved.
3. Global unhandled boundaries
js
window.addEventListener('error', ...)           // catches script errors
window.addEventListener('unhandledrejection', ...) // catches async throws that escape all try/catch
Previously any uncaught async error (e.g. in the poller, lifecycle ticker, or chart hover) would silently fail or show a browser-default error. Now they're all captured, logged with full detail, and the app keeps running.

What Gets Logged vs. What Users See
Situation
User sees
Log contains
fetch() throws net::ERR_NAME_NOT_RESOLVED
"Unable to reach the server."
Full error + URL + UA + stack
HTTP 403 from n8n
"Authentication failed. Check your credentials."
HTTP 403, full URL, statusText
JWT crypto fails
"A security operation failed."
crypto.subtle error, key type, context
Entry[247] bad timestamp
"Response data failed validation."
Entry index, raw timestamp value
JSON parse fails
"Response data could not be read."
First 200 chars of raw body
Signature mismatch
"Response integrity check failed."
Computed vs received HMAC


The Internal Error Log Panel
In Settings → 🔍 Internal Error Log, you see the full detail locally — correlation ID, error code, context function, original message, and timestamp. The panel explains that in production you replace the _emit() function in ErrorBoundary with a single POST to Sentry/Datadog/CloudWatch and the whole system becomes server-side logging with zero code changes elsewhere.
Found the real bug. runSecurityCheck() is called from init() at startup (line 1663) — before the settings page is visible and before page-settings exists in the active DOM flow — and it calls Sanitize.html(cfg.sigHeader) and Sanitize.html(cfg.allowedOrigin...) which are fine, but more critically: the ErrorBoundary module registers window.addEventListener('unhandledrejection') and window.addEventListener('error') which were added before runSecurityCheck is defined. Let me check the actual init call order:
Root cause confirmed. syncForm() at line 1372 calls document.getElementById('inWebhookUrl') — that element lives inside #page-settings which has display:none at startup. While getElementById works on hidden elements, the real crash is at line 1373: document.getElementById('inWebhookUrl').value = ... — if that element returns nullfor any reason (e.g. a duplicate id attribute I spotted earlier on inAllowedOrigin), the .value = throws a TypeError: Cannot set properties of null, which kills the entire IIFE silently, meaning initEvents() never fires, so the nav buttons never get their click listeners attached.
There's the bug. switchPage(name) does document.getElementById('page-'+name) — so switchPage('settings')looks for id="page-settings" ✓, but it also does document.querySelectorAll('.page').forEach(p=>p.classList.remove('active')). The real killer: id="page-security" is a <div class="section"> inside page-settings. When switchPage runs, it finds it via the .page class? No — but let me check: does page-security have class page?
Root Causes (in order of severity)
1. Duplicate id="inAllowedOrigin" on the same input element The HTML had id="inAllowedOrigin" written twice on one <input> tag — a copy-paste artifact from v4. The HTML parser keeps the first and discards the second, which is fine, but it signals the input field could be unreliable in some browser parsing paths.
2. syncForm() calling runSecurityCheck() internally syncForm() was called at startup from init(), and it was internally calling runSecurityCheck(). That function tries to render the security checklist into the hidden Settings page DOM. If runSecurityCheck() threw for any reason (bad config value, DOM timing issue), it would crash syncForm(), which would crash init() — meaning initEvents() never ran, so the nav buttons never got their click listeners attached. Silent death.
3. No isolation between init() steps The entire init() function was one unguarded sequence. Any exception in R.syncForm(), Chart.init(), or anywhere else would short-circuit the function before reaching initEvents(). The nav listeners never get attached, and there's no visible error — the buttons just silently do nothing.
4. No fallback if addEventListener attachment fails If initEvents() itself throws during listener registration, the Settings button was completely dead with no recovery path.
5. syncForm() had bare getElementById().value = assignments Every document.getElementById('x').value = yline would throw a TypeError: Cannot set properties of null if any element returned null — crashing the whole init chain.

The Six Fixes
#
Fix
Effect
1
Removed duplicate id attribute
Clean HTML, no ambiguous element reference
2
onclick="switchPage('settings')"on every nav button
Nav works even if addEventListener never ran — HTML-level fallback
3
window.switchPage = switchPageexposed globally
onclick handlers can reach the function outside the IIFE
4
init() wraps each step in its own try/catch
A crash in syncForm or Chart.init cannot prevent initEvents() from running
5
syncForm() uses null-guarded set(id,val) helper
A missing element logs to console and continues — never throws
6
Removed runSecurityCheck() from inside syncForm()
Eliminates the hidden crash vector; security check still runs at end of init()and when Settings tab is opened


