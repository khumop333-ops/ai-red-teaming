# Crypto.com — Weak-Point Hypotheses (Passive, Public Sources Only)

**Program:** HackerOne `crypto`
**Status:** HYPOTHESES ONLY. Nothing here is confirmed. No requests were sent to any Crypto.com asset from this environment.
**Date:** 2026-12-27
**Method:** Public docs, the published security contact, public Hacktivity metadata. Each hypothesis must be verified manually from the researcher's own KYC-verified accounts, following `crypto-com-two-account-authz-bizlogic-plan.md`.

---

## 0. Ground Rules Applied
- Only the assets listed on the Scope and Rewards page are in scope (Exchange web, mobile and Exchange APIs requiring an account, `app.mona.co`).
- The UAT sandbox (`uat-api.3ona.co`) is **not** a listed asset. Do not test it.
- No scanning, no load, no social engineering, no staff or user targeting.

---

## 1. Public Surface Observed

| Item | Source | Observation |
|---|---|---|
| Security contact | `crypto.com/.well-known/security.txt` | **Not published.** The fetch returned the marketing homepage instead. Report through HackerOne only. |
| Program disclosures | `hackerone.com/crypto/hacktivity` | Recent resolved and awarded reports range from about $50 to $2,200. Report bodies are not visible, so bug classes cannot be inferred from this page. |
| Exchange API v1 | Official docs and migration guide | REST, WebSocket and FIX; private methods use HMAC-SHA256 signing. Documented wallet endpoints include `private/create-withdrawal`, `private/get-withdrawal-history`, `private/get-deposit-address`, and sub-account endpoints such as `private/get-accounts` and `private/create-subaccount-transfer`. |

Sources: [1](https://exchange-docs.crypto.com/?python=) · [2](https://exchange-developer.crypto.com/exchange/v1/docs/api/rest/crypto-com-exchange-api-v-1) · [5](https://static2.crypto.com/exchange/assets/documents/Crypto.com%20Exchange%20Spot%20v2.1%20to%20Exchange%20v1%20API%20Migration%20Guide.pdf)

---

## 2. Ranked Hypotheses

Ranking reflects potential funds impact and how testable each item is from two KYC-verified accounts.

### H1 — Withdrawal controls enforced in the UI but not on the API (HIGH priority)
- **Hypothesis:** The whitelist, the post-whitelist lock, or the destination checks hold in the app but are not enforced on `private/create-withdrawal`.
- **Public basis:** Withdrawals to non-whitelisted addresses return a specific error code (5000811), so the API does check the whitelist. A third-party summary also describes a 24-hour lock on newly whitelisted addresses [4](https://www.cube.exchange/what-is/crypto-com-exchange). That is a secondary source and needs verification in the official docs.
- **Test (own accounts only):** Whitelist an address on account A. Call the API withdrawal endpoint immediately and check whether the lock applies. Repeat with a `network_id` that was not whitelisted.
- **Pass:** lock and whitelist enforced on every channel.

### H2 — Fee and amount handling on withdrawals (HIGH priority)
- **Public basis:** The docs say the withdrawal `amount` is gross and includes the fee [3](https://skills.lc/NeverSight/learn-skills.dev/neversight-learn-skills-dev-data-skills-md-crypto-com-crypto-agent-trading-crypto-com-exchange-skill-md). Logic that computes the fee separately is a common source of mismatch.
- **Test:** Send small withdrawals at amounts where fee rounding matters. Compare debited balance, recorded amount, and `fee` in history.
- **Pass:** debit, record, and fee agree exactly for every case.

### H3 — Sub-account and master-account authorization (HIGH priority)
- **Public basis:** The API exposes sub-account balances, transfers, and account listings (`private/get-accounts`, `private/create-subaccount-transfer`, `private/get-subaccount-balances`).
- **Test (two accounts, one master and one not linked):** As the unlinked account, call sub-account balance and transfer endpoints with the master or sub-account IDs. Also check whether an API key scoped to one account can act on another.
- **Pass:** every cross-account call is refused.

### H4 — API key permission and IP-restriction enforcement (MEDIUM-HIGH priority)
- **Public basis:** Keys default to read-only. Permissions are changed in the web UI, and an optional IP whitelist can be set [1](https://exchange-docs.crypto.com/?python=).
- **Test:** Create a read-only key and try each write method (create-order, create-withdrawal, create-subaccount-transfer). Then create a key with an IP whitelist and call from an IP outside that list.
- **Pass:** every write is refused with the read-only key, and the IP whitelist is enforced.

### H5 — Rate limits applied per key, not per account (MEDIUM priority, low-volume test only)
- **Public basis:** Limits are documented per method and per API key [1](https://exchange-docs.crypto.com/?python=).
- **Hypothesis:** Several keys on one account may bypass per-account limits. Note that this is a business-logic claim that depends on the documented scope.
- **Test:** Keep it short: two or three parallel calls, a handful of times, with two keys on one account. Do **not** run sustained load.
- **Pass:** limits are enforced at the account level as documented. Stop at the first clear result.

### H6 — Fiat withdrawal endpoints (MEDIUM priority)
- **Public basis:** The official changelog lists fiat endpoints added in 2025 (deposit info, deposit and withdraw history, create withdrawal, bank accounts). Newer endpoints often get less scrutiny. Confirm the list in the live docs before testing.
- **Test:** Apply the H1 and H2 checks to the fiat withdrawal path, plus bank-account ownership (can account A attach or withdraw to account B's bank account?).

### H7 — Two-account IDOR on order, trade, and history endpoints (MEDIUM priority)
- **Public basis:** History endpoints accept ID or page parameters (`get-withdrawal-history`, `get-deposit-history`, `get-order-detail`, `get-trades`).
- **Test:** Follow the §2 matrix in the plan document. Create an object as B, read it as A.

### H8 — Replay and nonce handling on signed requests (LOW-MEDIUM priority)
- **Public basis:** Requests use a `nonce` (timestamp in ms) and HMAC over the parameters [2](https://exchange-developer.crypto.com/exchange/v1/docs/api/rest/crypto-com-exchange-api-v-1).
- **Test:** Capture one of your own signed requests and replay it after a delay and within the window. Check whether a replayed `create-withdrawal` is accepted. Use only your own key and a tiny amount, and only once.
- **Pass:** replays are rejected. Note: send a replay only if the first request is harmless. A successful replay of a real withdrawal is a funds issue, so do not do it with real funds.

---

## 3. What I Could Not Determine

- **Actual bug classes** on resolved Crypto.com reports. Report bodies are private.
- **The full in-scope asset list.** The Scope page shows only one tier. Confirm it live.
- **Whether the security.txt file exists.** It did not resolve.
- **Live behaviour of any endpoint.** This requires your own authorized testing.

---

## 4. Recommended Next Step

1. Start with **H1 and H2** (withdrawal controls and fee handling). They have the highest funds impact and can be tested with small amounts on your own accounts.
2. Run **H3 and H4** next (sub-account authorization and API key scope).
3. Log every request and response, and use the report template in `crypto-com-bbp-methodology-and-report-template.md` (including the §6.1 duplicate check).

Send me the raw request and response pairs (redacted) for any test you run, and I will assess the result against the program's severity definitions.
