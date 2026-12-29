# Wolt Bug Bounty — Beginner Plan

**Program:** HackerOne `wolt` (managed by HackerOne, retesting enabled)
**Sources:** Program rules (https://hackerone.com/wolt) and Scope and Rewards (https://hackerone.com/wolt/policy_scopes?type=team), both checked 2026-12-28.
**Status:** Account setup in progress (2026-12-28). HackerOne identity verification approved and alias active; Wolt Account A verification email received but verification not completed; Account B alias method confirmed. No vulnerability testing yet.

---

## 1. Scope (confirmed on the Scope and Rewards page)

| Asset | Type | Max severity | Beginner verdict |
|---|---|---|---|
| `*.wolt.com` | Wildcard (web) | Critical | **Start here.** Web, testable from a browser, with your own accounts. |
| `com.wolt.android`, iOS `943905271` | Mobile customer app | Critical | Later. Needs a device and traffic-interception setup. |
| `com.wolt.courierapp`, iOS `1477299281` | Courier app | Critical | **Skip.** Courier accounts aren't available, and the rules require you to use only your own accounts. |

**Payouts (Tier 2):** Low $100 · Medium $500 · High $1,000 · Critical $2,500. Some findings may move to Tier 1.

**Excluded assets:** the Tier 1 and Excluded Assets sections were empty when checked on 2026-12-28.

---

## 2. Rules you must follow

- **Use only your own accounts and data.** Self-register a customer account at wolt.com.
- **Use your HackerOne alias** for sign-up: `33m00n@wearehackerone.com`. For a second test account, HackerOne allows plus addressing: `33m00n+woltb@wearehackerone.com` (no second HackerOne account needed).
- **Add this header to every request:** `X-HackerOne-Research: <your H1 username>`. Reports without it can lose the bounty.
- **Test user data only on the provided consumer test account:** `user_id` `670fa3e9ead6e49d65cc3614`.
- **Test venue data only on the provided venue test account:** `venue_id` `670e7897e3c56dcc5b5a0989`, or the test venue page.
- **Never touch real customers, couriers, or merchants.**
- **No social engineering.** Customer support staff are real people, and contacting them to probe is forbidden.
- **One vulnerability per report,** unless you need to chain them for impact.
- **Keep reports to about 300–400 words,** with clear reproduction steps.

---

## 3. What's out of scope (highlights)

Don't report these, since they're excluded:
- Missing cookie flags, missing security headers, banner or version disclosure.
- CORS misconfiguration, CSRF, or clickjacking **without proven impact.**
- Rate-limit bypass or the absence of rate limits.
- Username or email enumeration, email bombing.
- Session not invalidated on logout or 2FA changes.
- Subdomain takeover **without proof.**
- Any DoS, brute force, or spam.
- Payment-processor testing.
- Anything requiring access to a victim's device.

The **web** rules are where a beginner has the best chance. Authorization bugs (IDOR, where one account can see or change another account's data) are the strongest category, and you can test them with your two accounts.

---

## 4. First-week plan (web only)

1. **Create two customer accounts** (A and B) on wolt.com using your HackerOne alias.
2. **Map the features** of account A: profile, addresses, orders, payment methods (test only), favourites. Write each one down.
3. **Look for object IDs** in requests (order IDs, address IDs, profile IDs).
4. **Swap IDs** between A and B, one at a time, and record the response. A `403`/`404` means the control held. A `200` showing another account's data is a finding.
5. **Stop at proof.** Don't download, copy, or keep any real data. Use only the test accounts for the proof.
6. **Write the report** in the template below, then wait for triage.

---

## 5. Report template

```
TITLE: <Short: "IDOR on <endpoint> lets account B read account A's <data>">

SUMMARY: <2–3 sentences: what, where, impact.>

STEPS TO REPRODUCE:
1. Create accounts A and B with <h1username>@wearehackerone.com.
2. As A, do <action>; note the <ID>.
3. As B, send the request with A's <ID> and header X-HackerOne-Research: <h1username>.
4. Observe <status and data>.

RAW HTTP: <request and response, redacted of tokens>

IMPACT: <What an attacker could see or change, and for whom.>

SUGGESTED FIX: <Check ownership on the server for every read and write.>
```

---

## 6. Before you submit

- [ ] Used only your accounts and the test entities.
- [ ] Included the `X-HackerOne-Research` header in every request.
- [ ] Confirmed the asset is in scope and the issue isn't on the out-of-scope list.
- [ ] Checked Hacktivity for a similar disclosed report.
- [ ] Kept the report under about 400 words.

---

## 7. What I can help with

- Turn your notes or raw requests into a clean report (remove tokens, check the template).
- Check your findings against Wolt's out-of-scope list before you submit.
- Explain any HTTP response or term you don't understand.

I can't test Wolt myself, and I can't submit reports to HackerOne.

---

## 8. Progress log (2026-12-28)

**HackerOne account.** ID verification approved at 16:27:29 UTC. Alias claimed and active: `33m00n@wearehackerone.com` (forwards to `khumop333@gmail.com`).

**Wolt Account A.** Wolt sent "Welcome to Wolt" to the alias at 16:29:16 UTC (forwarded by HackerOne). The link was a magic-login/verification link. Opening it from a different browser than the one used to register returned Wolt's "One more thing..." page (Wolt binds the flow to the originating browser). **Account A is now verified** (confirmed by the user, 2026-12-28; Wolt sends no separate "verified" email).

**Wolt Account B — next.** Use the plus-addressed alias `33m00n+woltb@wearehackerone.com` (HackerOne allows multiple aliases per account; no second HackerOne account needed). Sign up at wolt.com with that address, in the same clean browser (no VPN, no ad blocker), and open the welcome email in that same browser.

**Account B blocker to plan for:** Wolt ties an account to a phone number, so Account B needs a **different** real mobile number from Account A's, and it must be from a country where Wolt operates (South Africa is not a Wolt market). A number already linked to another Wolt account is refused.

**Do not test the alias by emailing it.** HackerOne only delivers alias mail from addresses that are *not* associated with the HackerOne account, so sending a test from `khumop333@gmail.com` to `33m00n+woltb@wearehackerone.com` will look like a failure by design. The real test is Wolt's own welcome email arriving.

**Wolt program rules re-confirmed.** Use the hacker alias; add `X-HackerOne-Research: 33m00n` to requests; test only the provided consumer test account `670fa3e9ead6e49d65cc3614` and venue test account `670e7897e3c56dcc5b5a0989`; mass account creation is out of scope (two accounts is fine).

**Sources:** HackerOne email alias docs (https://docs.hackerone.com/en/articles/8404308-hacker-email-alias); Wolt program rules and scope (https://hackerone.com/wolt).
