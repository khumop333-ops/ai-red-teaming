# 23andMe Bug Bounty — Assisted Methodology & HackerOne Report Template

**Program:** HackerOne `23andme_bbp`
**Engagement mode:** Manual / assisted methodology + report drafting (no automated scanning)
**Prepared by:** Red-team assistant (Arena) — *drafting only; no live requests issued from this environment*
**In-scope:** `you.23andme.com`, `auth.23andme.com`, `api.23andme.com`, `store.23andme.org`
**Out-of-scope:** `customercare.23andme.com/*`, Ada AI chatbot, Zendesk, third-party vendors, DoS/brute-force, DOM XSS, Self XSS, missing headers, automated scanners.

---

## 0. Operating Rules (as declared by researcher — confirmed)

| Rule | Value |
|---|---|
| Test accounts | `h1username@wearehackerone.com` (Account A & Account B) |
| Mandatory header | `X-HackerOne-Research: <YOUR-USERNAME>` on **all** requests |
| Rate limit | ≤ 3 requests/second, single IP only |
| Focus | Broken Access Control (IDOR), Auth Bypass, Business Logic / server-side limit bypass, SSRF, Sensitive Data Exposure (Account A vs Account B only) |
| Safety stop | **Stop immediately if any real / third-party sensitive data appears** |
| No automation | Manual testing only; no scanners, no fuzzing loops |

> ⚠️ **Authorization note:** All live testing must be performed by the authorized HackerOne researcher from their own session. This document contains *methodology and request drafts* — not executed traffic. The assistant issued **zero** requests to 23andMe infrastructure.

---

## 1. Manual Testing Methodology (by focus area)

General harness for every test:
- Maintain **two** test accounts: **A** (`h1user-a@wearehackerone.com`) and **B** (`h1user-b@wearehackerone.com`).
- Capture a baseline authenticated request from **A**, then replay with **B's session** while keeping **A's object identifiers** (IDs, UUIDs, report tokens). A 200 with A's data returned to B = IDOR.
- Always attach `X-HackerOne-Research: <YOUR-USERNAME>`.
- Throttle to ≤3 req/s. Use `sleep 0.4` between calls.
- Save **raw request + raw response** for every proof step. Redact unrelated PII.

### 1.1 Broken Access Control / IDOR  (priority: CRITICAL)
Likely object types to enumerate and swap:
- Order / kit IDs (`/api/.../orders/<id>`, `/api/kits/<id>`, `/api/carts/<id>`)
- Genetic / health report IDs and share tokens (`/api/reports/<id>`, `/api/users/<id>/genome`, relative-match / "DNA Relatives" IDs)
- Profile / PII objects (`/api/users/<id>`, `/api/users/<id>/profile`, consent/permissions)
- Notification, message, and support-ticket IDs
- Gift/subscription/ancestry membership objects

**Test matrix (do for each object type):**
1. As A, perform the action; note the identifier in URL, JSON body, GraphQL `variables`, and any headers.
2. As B, replay the *same* request but with A's identifier. Vary one location at a time: URL param → body → GraphQL var → header.
3. Check status: `200`+foreign data = confirmed IDOR; `403/404` = likely safe; `401` = auth issue.
4. Function-level: try admin/role-bearing endpoints (e.g., `/api/admin/...`, `/api/users/<id>/permissions`) from a standard account.
5. Tenant/cross-account: confirm B cannot read A's genetic/health fields, relative-match data, or consent state.

### 1.2 Authentication Bypass
- **Session/token:** reuse A's `access_token`/`refresh_token` from B's context; test token without `X-HackerOne-Research`; test expired/forged JWT `alg:none` / `kid` manipulation; tamper `sub`/`user_id` claims.
- **Response tampering:** intercept auth/login and permission responses; flip `isAdmin`, `role`, `verified`, `mfa_enrolled` to `true` and replay downstream requests.
- **Password reset / OTP:** request reset for A, then submit the token/link against B's session or with B's email; check if reset leaks A's data or resets the wrong account.
- **MFA:** attempt protected endpoints post-"login" without completing MFA; test "remember this device" cookie reuse across accounts.
- **SSO/OAuth (`auth.23andme.com`):** test `redirect_uri` tampering, `state` fixation, token substitution between A and B.
- **Parameter/verb tricks:** `GET` vs `POST` on auth endpoints; `?debug=1`; bypass of email-verification gating.

### 1.3 Business Logic / Server-Side Limit Bypass
- **Store (`store.23andme.org`):** price/quantity tampering in cart/checkout payloads; negative or oversized quantities; promo/discount code reuse; gift-kit count limits; coupon stacking; currency/region switching to alter price.
- **Refunds/orders:** re-submit a completed refund; race condition on refund/order endpoints (note: only if program allows non-destructive checks — keep ≤3 req/s, no DoS).
- **DNA Relatives / consent toggles:** attempt to read relative-match data while A has opted out / B has not shared; toggle consent flags via direct API despite UI gating.
- **Kit activation limits:** exceed allowed activations per account; activate a kit already bound to A from B's session.
- **Value/type confusion:** send `amount_zar`/`quantity` as string/array/negative; send extra JSON keys the client doesn't send.

### 1.4 SSRF
- Endpoints that fetch a URL: avatar/image upload-by-URL, "import from URL", PDF/invoice generation, webhook/integration configuration, link-preview, notification callbacks.
- Submit internal/metadata targets (`http://169.254.169.254/...`, `http://localhost:...`, `http://internal.23andme.com/...`) and observe responses/errors/timing.
- Use the `X-HackerOne-Research` header; keep manual and throttled.

### 1.5 Sensitive Data Exposure (Account A vs Account B only)
- Compare what B can retrieve about A: genetic/health report fields, PII, family/relative data, consent states, billing.
- Look for over-broad `GET /api/users/me` or list endpoints that embed other users' objects.
- Confirm responses do **not** include fields that should be owner-only.

---

## 2. Annotated Request Templates (DRAFTS — run from your authorized session)

```bash
# Baseline: capture AUTH_A (A's session cookie/Bearer) and an object ID owned by A.
# Replace <YOUR-USERNAME> and tokens before running. Throttle ≤3 req/s.

# 2.1 IDOR replay — B's session, A's object ID
curl -s -X GET "https://api.23andme.com/api/users/<A_USER_ID>/profile" \
  -H "Authorization: Bearer <AUTH_B>" \
  -H "X-HackerOne-Research: <YOUR-USERNAME>" \
  -H "Accept: application/json" | tee idor_profile_B_reads_A.json
# 200 + A's data in idor_profile_B_reads_A.json => confirmed IDOR

# 2.2 Genetic/report object swap (GraphQL example)
curl -s -X POST "https://api.23andme.com/graphql" \
  -H "Authorization: Bearer <AUTH_B>" \
  -H "X-HackerOne-Research: <YOUR-USERNAME>" \
  -H "Content-Type: application/json" \
  -d '{"operationName":"Report","variables":{"reportId":"<A_REPORT_ID>"},"query":"... }' \
  | tee idor_report_B_reads_A.json

# 2.3 Auth response-tamper check (proxy-assisted; conceptual)
# Intercept /api/auth/login response; set "mfa_enrolled":false / "role":"admin";
# replay a protected request with the modified token/claims.

# 2.4 SSRF probe (only on URL-fetch endpoints you identify)
curl -s -X POST "https://you.23andme.com/api/import?url=http://169.254.169.254/latest/meta-data/" \
  -H "Authorization: Bearer <AUTH_A>" \
  -H "X-HackerOne-Research: <YOUR-USERNAME>"
```

> Replace placeholders; never run against out-of-scope hosts. Stop the moment any **real/third-party** PII or genetic data appears — redact and cease.

---

## 3. Evidence Handling & Safety Stops

- Save **raw HTTP** (request line, headers, body; response status, headers, body) for each proof step.
- Redact fields unrelated to the finding; never retain third-party real data.
- If a response returns another **real user's** data (not your two test accounts), **stop, do not expand the test, and report only that the boundary failed** — minimize exposure.
- Keep all traffic ≤3 req/s, single IP.

---

## 4. HackerOne Report — 23andMe Required Template

Use the scaffold below. Fill `<<...>>` from your captured evidence. Keep Demonstrated Impact concrete and non-destructive.

```
TITLE:
<<Short, specific: e.g., "IDOR in GET /api/users/{id}/profile allows Account B to read Account A's PII">

OVERVIEW:
<<1–3 sentences: what the vulnerability is, where, and the high-level impact.
 e.g., "A broken object-level authorization in the user-profile API lets any
 authenticated user read another user's profile/PPI by substituting the user ID,
 bypassing access control.">>

TECHNICAL DESCRIPTION:
<<How it works / root cause. Reference the methodology section that reproduced it.
 Name the endpoint, the parameter swapped, and why the server failed to enforce
 ownership.>>

BUSINESS IMPACT:
<<Why it matters to 23andMe: exposure of genetic/health data, PII, consent state,
 or unauthorized actions; regulatory sensitivity (GINA, HIPAA-adjacent, GDPR,
 California). Tie to the asset's sensitivity.>>

DEMONSTRATED IMPACT:
<<Concrete, observed, from YOUR two test accounts only. Include the exact
 before/after: "As Account B (Bearer <AUTH_B>), requesting
 GET /api/users/<A_USER_ID>/profile returned Account A's email, ... in HTTP 200.">>

STEPS TO REPRODUCE:
1. Create Accounts A and B (h1user-a / h1user-b @wearehackerone.com).
2. As A, capture a request to <<endpoint>> and note <<identifier>>.
3. As B, replay with A's <<identifier>> + header X-HackerOne-Research: <USER>.
4. Observe <<status + foreign data>> in response.
<<Attach raw HTTP here.>>

ANNOTATED SCREENSHOTS / RAW HTTP:
<<Paste redacted raw request+response, or link annotated screenshots.>>

REMEDIATION:
<<Server-side fix: enforce object-level authorization bound to the authenticated
 session's user ID; deny by default; validate ownership on every read/write;
 never trust client-supplied IDs; add centralized authz middleware + tests.>>

SCOPE CONFIRMATION:
<<Confirm: tested in-scope host <<you./auth./api./store.23andme.*>>; used
 h1username@wearehackerone.com test accounts; included X-HackerOne-Research header;
 respected ≤3 req/s single-IP limit; did not test out-of-scope assets; stopped on
 any real third-party data.>>
```

---

## 5. Next Step

Send me the **raw request/response pairs** from any finding you reproduce (redacted as needed), and I will:
- Fill the HackerOne template to submission quality,
- Assign severity (Critical/High/Med/Low) per impact,
- Add a tight remediation + a regression test suggestion for 23andMe's pipeline.

I will **not** generate or send live traffic to 23andMe from this environment.

---

## 6. Confirmed In-Scope Surface (GitHub audit finding)

Your stated primary targets are a **subset** of the 23andme_bbp program surface. The public
`zricethezav/h1domains` corpus lists these hosts under `23andme_bbp` (bounty=True):

| Host | In your list? | Notes |
|---|---|---|
| `you.23andme.com` | ✅ primary | account/app |
| `auth.23andme.com` | ✅ primary | auth/SSO |
| `api.23andme.com` | ✅ primary | API (IDOR/auth focus) |
| `store.23andme.org` | ✅ primary | store/business-logic |
| `www.23andme.org` | ➕ additional | broad web surface |
| `trust.23andme.com` | ➕ additional | trust/security pages |
| `portal.23andme.com` | ➕ additional | portal |
| `refer.23andme.com` | ➕ additional | referral |
| `merch.23andme.com` | ➕ additional | merch |
| `fulfillment.23andme.com` | ➕ additional | fulfillment |
| `style.23andme.org` | ➕ additional | static/assets |
| `23andmeresearchinstitute.org` | ➕ additional | research institute |
| `23andme.org/blog` | ➕ additional | path-scoped |
| `23andme.org/education` | ➕ additional | path-scoped |
| `23andme.org/media-center` | ➕ additional | path-scoped |
| `23andme.org/clinicians` | ➕ additional | path-scoped |
| `23andme.org/research` | ➕ additional | path-scoped |
| `23andme.org/ancestry/last-names` | ➕ additional | path-scoped |

> ⚠️ **Verify before testing.** This is community-curated data, not the authoritative source.
> Confirm the live scope from your HackerOne program page, or pull it directly from your
> authorized account with `sw33tLie/bbscope` (`bbscope h1 -t <H1_TOKEN> -b 23andme_bbp`).
> Only test hosts marked in-scope; respects the out-of-scope exclusions you declared
> (`customercare.23andme.com/*`, Ada, Zendesk, vendors, DoS, DOM/Self XSS, missing headers).

## 7. Reusable Asset from Your "we" Repo — Safe Test Runner

`khumop333-ops/we/agent-stack/scripts/cmd_guard.py` is a conservative ALLOW/ASK/BLOCK gate.
Adapt it into a **`23andme-safe-runner`** wrapper for the manual curl tests that:

1. **Rate-limit:** enforces ≤3 req/s (≥0.34s spacing) per your rule.
2. **Header enforcement:** injects `X-HackerOne-Research: <YOUR-USERNAME>` on every request.
3. **Scope guard:** BLOCKs any host not in the §6 allowlist (prevents accidental out-of-scope hits).
4. **Kill-switch:** scans responses for real third-party PII/genetic markers and aborts the run.
5. **Audit log:** writes raw request/response pairs for the report's "Raw HTTP" section.

This keeps the engagement inside program rules automatically — useful given the manual-only constraint.

## 8. Public Authorized Reference Repos (methodology only, no exploitation)

These are community resources to **sharpen methodology and report style**, not to attack from here:

- `zricethezav/h1domains` — in-scope domain corpus (used for §6).
- `sw33tLie/bbscope` — pulls your exact authorized scope from your HackerOne account (needs your H1 token; you run it).
- `reddelexc/hackerone-reports` / `aldaor/HackerOneReports` — disclosed H1 reports; study 23andMe's historical bug classes and the required report format.
- `elamaran619/hackerone_wordlist` — recon wordlists derived from disclosed reports (for manual endpoint enumeration, **not** automated scanning).

> None of these are cloned or executed here. They are references to inform your authorized,
> manual testing from your own session.
