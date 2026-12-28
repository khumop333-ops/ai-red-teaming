# Crypto.com Bug Bounty — Assisted Methodology & Report Template

**Program:** HackerOne `Crypto.com` (launched May 2018; Open Scope; Gold Standard Safe Harbor)
**Engagement mode:** Manual / assisted methodology + report drafting (no automated scanning, no live traffic from this environment)
**Prepared by:** Red-team assistant (Arena) — *drafting only; zero requests issued to Crypto.com infrastructure*
**Key program constraints:** Open Scope (impact-based, owned assets); KYC-gated App; smart-contract mainnet-only; strict no-user/no-staff-targeting rule; valid PoC required.

---

## 0. Non-Negotiable Guardrails (from the program page)

| Rule | What it means for testing |
|---|---|
| **Open Scope** | Any asset *within Crypto.com's control* is in scope, even if unlisted. Impact drives rewards. (No fixed host allowlist to verify against — scope by asset ownership + impact.) |
| **No user/personnel targeting** | ❌ Social engineering of staff/users; ❌ deceptive software (incl. **IDE/browser extensions, AI skills, public code packages**); ❌ unauthorized data collection from user/staff machines; ❌ malware. **I will not assist any of these.** |
| **Smart contracts** | Only **latest mainnet** releases. ❌ draining another individual's funds or blocking their access (auto-ineligible). ❌ purely theoretical governance / third-party-oracle / sybil / low-liquidity claims without PoC. Scored on **potential impact to user funds + cryptographic security**. |
| **KYC crown jewels** | The Crypto.com App requires KYC. Test only with **your own** verified account; do not attempt to bypass KYC to reach others' data. |
| **Signal requirement** | Past-year Signal **≥ -1.0**; hackers below it must use **trial reports**. (Submission-formality note, not a testing constraint.) |
| **Safe Harbor** | Gold Standard Safe Harbor applies — good-faith, in-scope testing is protected. Stay in scope. |

> ⚠️ **Authorization note:** All live testing is performed by the authorized researcher from their own session/accounts. This document is methodology + drafting only. The assistant issued **zero** requests to Crypto.com.

---

## 1. Authorized Testing Model

- **Only** Crypto.com-owned assets. For vendor assets (e.g., `help.crypto.com`), in-scope **only if** the vuln was caused by a **Crypto.com misconfiguration**.
- Use **your own** accounts/assets. Never access another user's data; **stop immediately** if real third-party data appears.
- Manual only; no scanners, no fuzzing loops, no DoS/resource exhaustion.
- Keep proof non-destructive: for smart contracts, PoC must **not** drain or lock another user's funds.

---

## 2. Asset Classes & Manual Methodology

### 2.1 Web / Owned Domains (`crypto.com`, `*.crypto.com` owned assets)
- **IDOR / Broken Access Control:** swap object IDs (orders, withdrawals, addresses, tickets, referrals) between two of *your* accounts (A↔B). 200 + foreign data = confirmed.
- **Auth Bypass:** 2FA/OTP reuse, session fixation, JWT `alg:none`/`kid` tampering, `sub`/`user_id` claim swap, response tampering (`isAdmin`/`verified` flip), OAuth/`redirect_uri` tampering, MFA bypass on protected endpoints.
- **Business Logic / limit bypass:** withdrawal limits, fee/discount logic, referral & rewards abuse, promo/coupon stacking, price/quantity tampering, negative/oversized values, race conditions on withdrawals/orders (≤ safe manual rate; no DoS).
- **SSRF:** URL-fetch endpoints (avatar/upload-by-URL, link preview, webhook/integration config, PDF/invoice gen).
- **Sensitive Data Exposure:** over-broad list endpoints; owner-only fields leaking across accounts.

### 2.2 App / Mobile API
- Same as web, plus: **mobile API authz**, **deep-link / app-handoff abuse**, **push/notification spoofing**, **biometric/FIDO bypass** on privileged actions.
- **Mobile app (iOS/Android):** secrets in local storage / plist / SharedPreferences, **certificate pinning** bypass, **WebView** injection via deeplinks, clipboard/autofill leakage.

### 2.3 Smart Contracts (mainnet only — highest payout class)
- **Scope:** only the latest mainnet releases; no "Mock"/"Test" assets.
- **What counts:** flaws with **potential impact to user funds** or **cryptographic security**.
- **Review for:** reentrancy, missing/weak access control on privileged functions, signature **replay** (missing nonce/`chainId`), integer overflow/underflow, oracle/price-manipulation (first-party only), upgrade/initialization bugs, broken permit/approval flows.
- **PoC rule:** must be a **valid, non-destructive PoC**; demonstrate impact **without** draining/locking another user's funds. Theoretical/sybil/governance/low-liquidity claims are **not** accepted without PoC.

---

## 3. Focus Areas (aligned to Crypto.com impact)

| Area | Why it matters here |
|---|---|
| Broken Access Control / IDOR | Direct path to another user's funds/PII |
| Auth Bypass (2FA/session/JWT) | Account takeover = fund loss |
| Business Logic / limit bypass | Withdrawal/referral/rewards abuse |
| SSRF | Internal access, metadata exfil |
| Sensitive Data Exposure | KYC/PII leakage |
| Smart-contract fund/crypto flaws | Highest bounty tier ($4.4k–$201k) |

---

## 4. PROHIBITED — do NOT do (explicit program ban)

- ❌ Social engineering of Crypto.com staff or users.
- ❌ Deceptive/malicious software: IDE extensions, browser extensions, **AI skills**, **public code packages**, baiting apps.
- ❌ Unauthorized data collection / beacons / telemetry from user or staff machines.
- ❌ Malware, viruses, trojans, destructive payloads.
- ❌ Draining or blocking another user's funds (smart-contract auto-ineligibility).
- ❌ Sabotaging/disrupting operations; violating HackerOne Code of Conduct.

---

## 5. Annotated Request Templates (DRAFTS — run from your authorized session)

```bash
# 5.1 IDOR replay — your Account B session reads your Account A object
curl -s -X GET "https://crypto.com/api/v1/<object_type>/<A_OBJECT_ID>" \
  -H "Authorization: Bearer <AUTH_B>" \
  -H "Accept: application/json" -H "User-Agent: Mozilla/5.0" \
  | tee idor_A_read_by_B.json
# 200 + Account A's data => confirmed IDOR

# 5.2 Auth response-tamper (proxy-assisted; conceptual)
# Intercept /auth/login response; flip "mfa_enrolled":false / "role":"admin";
# replay a protected request with modified token/claims.

# 5.3 Smart-contract non-destructive PoC (conceptual)
# Deploy PoC against a *test* artifact you control; demonstrate the flaw path
# (e.g., replay a signed message lacking nonce) WITHOUT touching others' funds.
```

> No `X-HackerOne-Research` header is specified by Crypto.com; follow their submission flow. Keep manual, respectful rate; never DoS.

---

## 6. HackerOne Report Template (Crypto.com-aligned)

```
TITLE:
<<Specific: e.g., "IDOR in GET /api/v1/withdrawals/{id} lets Account B read Account A's
 withdrawal records and destination addresses">>

SUMMARY:
<<2–3 sentences: vulnerability, location, high-level impact.>>

STEPS TO REPRODUCE:
1. Create/use two of your own verified accounts (A and B).
2. As A, perform <<action>>; note <<identifier>>.
3. As B, replay with A's <<identifier>> + your session token.
4. Observe <<status + foreign data>>.
<<Attach raw HTTP (redacted).>>

IMPACT:
<<Concrete impact to Crypto.com or users — funds, KYC/PII, account takeover,
 or (smart contracts) potential user-fund/cryptographic impact. Tie to program priorities.>>

NOVELTY / WHY IMPACT EXCEEDS STANDARD FINDINGS:
<<One line. State why this is not a known or standard issue and what makes its impact
 greater than a typical report of this class (e.g., "Same IDOR class as previously known
 issues, but it exposes withdrawal destination addresses, which the earlier reports did
 not"). Crypto.com may decline internally known issues unless severity or impact is greater.>>

PROOF OF CONCEPT:
<<Valid, non-destructive PoC. For smart contracts: show the flaw path without
 draining/locking another user's funds.>>

REMEDIATION:
<<Server-side fix: enforce object-level authz bound to session identity; deny by
 default; validate ownership; centralize checks; add tests.>>

SEVERITY JUSTIFICATION:
<<Impact-based. For smart contracts, justify via potential user-fund / crypto-security
 impact, not CVSS alone.>>

SCOPE CONFIRMATION:
<<Confirm: tested Crypto.com-owned asset; used your own accounts; no user/staff
 targeting, social engineering, malware, or deceptive software; smart-contract PoC
 (if any) is mainnet-class and non-destructive; stopped on any real third-party data.>>
```

---

## 6.1 Pre-Submission Duplicate / Known-Issue Check

Run before submitting. Crypto.com may decline bounties for internally known issues.

- [ ] Searched Hacktivity (https://hackerone.com/crypto/hacktivity) for the same endpoint and bug class.
- [ ] Checked the Crypto.com updates and changelog for known fixes or disclosed issues.
- [ ] Confirmed the asset is in scope on the Scope and Rewards page (not in Excluded Assets).
- [ ] Confirmed the finding is not in the out-of-scope list (see §0.1).
- [ ] Confirmed the finding is not publicly available credentials.
- [ ] Recorded why impact exceeds the standard finding (NOVELTY line above).
- [ ] Confirmed a valid, manually verified, non-destructive PoC exists.

## 7. Reusable Asset from Your "we" Repo — Safe Test Runner

`khumop333-ops/we/agent-stack/scripts/cmd_guard.py` (ALLOW/ASK/BLOCK gate) can be adapted into a
**`crypto-safe-runner`** that:
1. Enforces a respectful manual rate (no DoS).
2. Blocks any request to **out-of-scope/vendor** hosts unless a Crypto.com-misconfig condition is met.
3. **Hard-blocks** any pattern matching the prohibited categories (social-engineering payloads, deceptive-software drops, user-targeting).
4. Embeds a stop-on-real-third-party-data kill-switch and writes raw request/response audit logs.

---

## 8. Next Step

Send me:
- The **asset class** you want to prioritize (Web/API · Mobile · Smart Contracts), and
- Any **raw request/response pairs** you reproduce (redacted),

and I will (a) tighten the methodology to that surface, (b) fill the HackerOne template to submission quality, and (c) grade severity by Crypto.com's impact-based standard. I will **not** generate or send live traffic to Crypto.com from this environment.
