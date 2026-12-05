# Bull settle-plan silently drops template fields — PoC

Bug: POST /api/v1/settle-plan accepts template-specific fields, returns
ok true with a feasible plan, and silently drops every one of them from the
plan's open_agreement step body. The step body only ever carries
{template, chain, payer, payee, asset, amount, arbiter, terms, expiryHours}.
Dropped with no error and no risks entry: windowHours, afterHours,
milestones, payees/shares, k/arbiters, payments. Executing the plan's own
open step verbatim via POST /api/v1/templates then either 400s or silently
opens the deal on different terms.

## 1. Optimistic windowHours dropped, 1h becomes 24h

```bash
curl -s -X POST https://www.bull.family/api/v1/settle-plan \
  -H 'Content-Type: application/json' \
  -d '{"buyer":"0x1111111111111111111111111111111111111111","seller":"0x2222222222222222222222222222222222222222","amountUsd":25,"template":"optimistic","windowHours":1,"policy":{"maxUsd":50}}'
```

Observed: 200, ok true. open_agreement step body is
{"template":"optimistic","chain":"base","payer":"0x1111...1111","payee":"0x2222...2222","asset":"usdc","amount":"25"}.
No windowHours anywhere in the response. Executing that step body opens the
deal with the 24-hour default window (condition value now+86400) instead of
the requested 1 hour (now+3600). Same for confirmed_with_cooling: omitted
gives a veto of 86400s, windowHours 1 gives 3600s.

## 2. Milestones plan tells the agent to bridge first, then fails

```bash
curl -s -X POST https://www.bull.family/api/v1/settle-plan \
  -H 'Content-Type: application/json' \
  -d '{"buyer":"0x1111111111111111111111111111111111111111","seller":"0x2222222222222222222222222222222222222222","amountUsd":25,"template":"milestones","milestones":[{"amountUsd":10},{"amountUsd":15}],"policy":{"maxUsd":50,"allowedChains":["robinhood"]}}'
```

Observed: 200, steps [bridge, wait_bridge, check_balance, open_agreement,
release], bridge 25.725 USDC. Executing its own open_agreement step body
returns HTTP 400 "Missing: milestones."

## 3. Same drop, other templates

- scheduled_payment with afterHours -> 400 "Missing: afterHours"
- split_payment with payees/shares -> 400 "Missing: payees, shares"
- panel with k/arbiters -> 400 "Missing: arbiters, k"
- recurring_payment with payments -> 400 "Missing: payments"
- arbiter_escrow with no arbiter -> 400 "Missing: arbiter"
- arbiter set to buyer, seller, zero address, burn address or a token
  contract -> planner returns 200, templates returns 400

## Impact

No attacker is needed. The server is the adviser and its own plan
contradicts the request, so any agent executing plans verbatim opens a deal
on silently different terms or fails after moving funds. The optimistic
variant is a silent term change: seller waits 24x longer for payment and
payer holds a 24x longer objection window than agreed. The milestones
variant wastes the bridge fee and leaves the settlement stuck, because the
agent is told to bridge before it discovers the deal cannot open. Bounded by
the plan amount and policy maxUsd.

## Fix

Carry every template field through the plan's open_agreement step body and
400 when a passed template field cannot be represented; verifySettlePlan
should compare template terms against the request, not just amount and
policy.
