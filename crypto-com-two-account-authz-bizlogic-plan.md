# Crypto.com Bug Bounty — Focused Test Plan: Two-Account Authorization & Server-Side Business Logic

**Program:** HackerOne `crypto` (Crypto.com)
**Scope of this plan:** two-account authorization boundaries and server-side business logic only.
**Explicitly excluded:** AI/LLM red-teaming, the HackerOne program landing page (`hackerone.com/crypto`), marketing and `www` pages, and all non-listed assets.
**Mode:** manual, assisted. This document is a plan and a drafting aid. The assistant issued **zero** requests to any Crypto.com asset.
**Date:** 2026-12-27

---

## 0. Scope (from the official Scope and Rewards page)

| Asset | Type | Max severity | Notes for this plan |
|---|---|---|---|
| `https://crypto.com/exchange` | URL | Critical | Exchange web app. Authenticated trading and funds flows. |
| Crypto.com mobile app APIs that require an account (incl. BFF APIs) | API | Critical | Primary target for two-account IDOR and business logic. |
| Crypto.com Exchange APIs that require an account (incl. BFF APIs) | API | Critical | Trading, orders, balances, withdrawals. |
| `app.mona.co` | Domain | Critical | In scope. Test only authenticated flows. |

> ⚠️ **Coverage caveat:** the page fetched shows only the Extreme Tier table. Other tiers are collapsed, so the list may be incomplete. Confirm every asset on the live Scope and Rewards page before testing. Anything not listed as in scope is out of scope. Under Open Scope, owned assets can still qualify on impact, but confirm with hackerone@crypto.com first.

### 0.1 Excluded from this plan
- `hackerone.com/crypto` (program landing page), `www` and marketing pages, blog and help-centre content.
- Vendor assets (e.g. `help.crypto.com`) unless the flaw is a Crypto.com misconfiguration.
- Any user or staff targeting, social engineering, deceptive software, unauthorized data collection, or malware (see §4).
- Denial of service, brute force, and automated scanners.

---

## 1. Prerequisites

- **Two accounts, both your own, both KYC-verified.** The App requires KYC, so you cannot test two-account flows without it. Do not try to bypass KYC to reach anyone else's data.
- Account **A** (attacker-controlled) and account **B** (victim-controlled). You control both.
- Each account holds small test balances. Use amounts you can afford to lose.
- Separate sessions and tokens for A and B. Keep a log of every request and response.

---

## 2. Two-Account Authorization Matrix

For every object type below, run the same test. Create the object as **B**, then try to read, modify, or act on it as **A** (and the reverse).

| Object | Read as A (B's ID) | Modify as A | Act as A (e.g. cancel, withdraw) | Expected |
|---|---|---|---|---|
| Orders | 403 / 404 | 403 / 404 | 403 / 404 | Denied |
| Balances / positions | 403 / 404 | n/a | n/a | Denied |
| Withdrawal records and destination addresses | 403 / 404 | 403 / 404 | 403 / 404 | Denied |
| Deposit addresses | 403 / 404 | n/a | n/a | Denied |
| Trade history / fills | 403 / 404 | n/a | n/a | Denied |
| KYC documents and profile PII | 403 / 404 | 403 / 404 | n/a | Denied |
| Payment methods / bank links | 403 / 404 | 403 / 404 | 403 / 404 | Denied |
| Referral and rewards records | 403 / 404 | 403 / 404 | n/a | Denied |
| API keys (list, create, delete) | 403 / 404 | n/a | 403 / 404 | Denied |
| Sub-account and linked-account objects | 403 / 404 | 403 / 404 | 403 / 404 | Denied |

**Procedure per object**
1. As B, create the object. Record the ID and the request that created it.
2. As A, send the same read, modify, or act request with B's ID. Vary one location at a time: path, query, JSON body, header.
3. Record the status and response. A `200` with B's data, or a successful state change, confirms an IDOR. A `403`/`404` means the control held.
4. Also test the reverse direction (B acting on A's objects).
5. Test function-level access: call admin or internal endpoints from a standard account. Do not probe internal infrastructure or other tenants.

**Authorization checks beyond object IDs**
- **Stale or revoked sessions:** after logout or password change, do old tokens still work for B's objects?
- **Token scope:** can a read-only or limited token call write or withdrawal endpoints?
- **Step-up on sensitive actions:** do withdrawals, API-key creation, and address changes require re-authentication or 2FA? Test whether the server enforces the 2FA step or only the UI does.
- **Parameter and header tampering:** user-ID, account-ID, and tenant headers that the server trusts blindly.

---

## 3. Server-Side Business Logic Test Cases

Validate every rule on the **server**. For each, confirm the UI blocks it, then send the request directly to the API.

### 3.1 Limits and thresholds
| # | Test | Method | Pass condition |
|---|---|---|---|
| L1 | Withdrawal above daily limit | Split into several requests that sum above the cap | Server rejects the cumulative total, not only each request |
| L2 | Withdrawal limit reset | Trigger a limit-reset condition early (e.g. timezone or cutoff edge) | Limit still applies across the reset boundary |
| L3 | KYC tier gating | Call a higher-tier endpoint from a lower-tier account | Server enforces the tier on the endpoint |
| L4 | Order size and notional caps | Submit orders just above and below the cap | Server enforces the cap, not only the client |

### 3.2 Numeric and value handling
| # | Test | Method | Pass condition |
|---|---|---|---|
| N1 | Negative amounts | Negative quantity or price on order and transfer endpoints | Rejected |
| N2 | Zero and near-zero amounts | Zero and smallest-unit amounts | Rejected or handled without a balance change |
| N3 | Precision and rounding | Amounts with more decimals than the asset allows | Rounding is consistent and cannot be exploited to gain value |
| N4 | Type confusion | Strings, arrays, or objects where numbers are expected | Rejected |
| N5 | Overflow and large values | Values near integer or decimal limits | Rejected, no wrap or state change |
| N6 | Fee calculation | Edge sizes around fee tiers | Fee is not avoidable by splitting or sizing tricks |

### 3.3 State, sequencing, and concurrency
| # | Test | Method | Pass condition |
|---|---|---|---|
| S1 | Double spend on withdrawal | Submit the same withdrawal twice, with the same and with different idempotency keys | Only one debit occurs |
| S2 | Race on balance | Send parallel orders or withdrawals against the same balance (low volume, manual) | Balance is never overdrawn |
| S3 | Cancel after fill | Cancel an order that has already filled | Server refuses, or the refund is correct |
| S4 | Order state machine | Skip states (e.g. confirm before pending) | Server enforces the state order |
| S5 | Replay | Replay a signed or confirmation request later | Rejected after use |

**Concurrency rule:** keep to 2–3 parallel requests at most, a handful of times, to show a race exists. Do not run sustained load. Stop once you have one clear reproduction.

### 3.4 Address and destination controls
| # | Test | Method | Pass condition |
|---|---|---|---|
| A1 | Whitelist bypass | Withdraw to a non-whitelisted address through the API | Server enforces the whitelist |
| A2 | Address change then withdraw | Change the destination and withdraw within the cooling-off period | Server enforces the delay |
| A3 | Memo and tag handling | Omit or change the destination tag | Server validates it |

### 3.5 Referral, promo, and rewards
| # | Test | Method | Pass condition |
|---|---|---|---|
| R1 | Self-referral | Refer your own second account | Server blocks it |
| R2 | Promo reuse | Reuse a single-use code | Rejected |
| R3 | Reward stacking | Stack incompatible rewards in one request | Server enforces exclusivity |

---

## 4. Hard Stops (Program Rules)

Stop the test and report to hackerone@crypto.com if:
- You see **real** data from a third-party account. Do not download, copy, or expand the test. Record only that the boundary failed, and redact.
- A test would **drain or lock another user's funds** or block their access. This is an automatic ineligibility under the Smart Contracts rules and is never acceptable.
- A test would require **social engineering, malware, deceptive software, or data collection** from users or staff. These are prohibited.
- A test requires **sustained load** or anything that could degrade service.

---

## 5. Evidence and Reporting

For each confirmed finding:
- Raw request and response, with tokens and personal data redacted. Use your own account IDs and balances.
- The exact A/B setup and the step that broke the boundary.
- The NOVELTY line from the report template (why impact exceeds a standard or known issue).
- A severity justification using the published CVSS 3.1 CIA matrix for Low–Critical, or the Extreme Tier criteria only if the impact is loss of funds or mass PII exposure.
- A remediation: the server-side check to add, and a regression test.

Use the report template in `crypto-com-bbp-methodology-and-report-template.md` (§6 and §6.1 for the duplicate check).

---

## 6. Suggested Order of Work

1. Confirm the live scope and asset list on the Scope and Rewards page.
2. Set up two KYC-verified accounts (A and B).
3. Run the §2 authorization matrix on the mobile API and the Exchange API (the highest-value assets).
4. Run the §3.1 and §3.3 business-logic cases (limits, concurrency, state).
5. Run the §3.4 address controls and the §3.2 numeric checks.
6. Write up each confirmed issue using §5, after the duplicate check.

---

## 7. What This Plan Does Not Cover

- AI or LLM red-teaming (out of scope for this task).
- Non-listed assets, the landing page, and marketing content.
- Any action against third parties, staff, or other users.
- Smart-contract analysis. Mainnet contracts are a separate workstream, and the program requires an impact-based PoC that does not touch other users' funds.

*This document is a manual test plan. It has not been executed against Crypto.com.*
