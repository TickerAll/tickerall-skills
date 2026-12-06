---
name: tickerall
description: Build, debug or review code that uses the TickerAll API (api.tickerall.com, the @tickerall/sdk npm package, the tickerall Python package, or the mcp.tickerall.com MCP server) to connect MT4/MT5 broker accounts, read balances, positions, orders, history and candles, place, modify or close trades, stream ticks over WebSocket, or receive outbound webhooks. Use whenever the task mentions TickerAll, a TickerAll API key (cf_api_...), Idempotency-Key on a trade, TRADE_UNCONFIRMED, or driving a MetaTrader account from code without a terminal or VPS.
---

# TickerAll

TickerAll is a hosted REST + WebSocket API for MetaTrader 4 and 5 broker accounts. Base URL `https://api.tickerall.com`, stream `wss://api.tickerall.com/v1/stream`, docs https://tickerall.com/docs, OpenAPI https://tickerall.com/openapi.json.

The full endpoint, stream, webhook and SDK reference is in `references/reference.md` (read it when you need exact fields or codes). This file is the working procedure and the rules. If it disagrees with the docs, the docs win. Never invent an endpoint, field or error code.

## Hard rules

1. Never trade a live account unless the user explicitly says to, for that account, in this session. Check `isDemo` before every trade; when unsure, treat the account as live and ask.
2. Develop and test only on a demo account.
3. Never retry `409 TRADE_UNCONFIRMED` blindly: the order may have executed. Reconcile first (below). Never resend it with the same `Idempotency-Key`.
4. Keys and broker passwords come from environment variables or a secret store. Never put them in code, logs, commits or your answers.
5. Every order, position and pending-order write (place, close, modify, cancel, close-all, cancel-all, OCO place/link) sends `Idempotency-Key: <fresh UUID>`, one per logical action. The SDKs generate it for you.
6. `profit` and `currentPrice` can be `null`: null is unknown, never 0, and stays out of sums. `0` is valid data. Test for presence, not truthiness.
7. Stream with the WebSocket; do not poll prices, positions or orders.
8. Prefer `@tickerall/sdk` (npm) or `tickerall` (PyPI) over hand-rolled HTTP.

## Procedure

1. **Auth.** Key from https://tickerall.com/dashboard/api-keys (`cf_api_...`), sent as `Authorization: Bearer $TICKERALL_API_KEY`. A read-only key cannot trade (`403 FORBIDDEN`); use one for analytics and backtests.
2. **Connect.** `POST /v1/sessions` `{ broker: "mt4"|"mt5", server, account, password }` returns `accountId`, `isDemo`. The password is the broker's (master = trading, investor = read-only, trades then fail `409 BROKER_READ_ONLY`). Never loop on `401 BROKER_AUTH_FAILED`; fix the credentials. If `details.reason` is `ACCOUNT_NOT_READY` wait `Retry-After`. Free plan: demo only over the API (`403 FREE_TIER_LIVE_REJECTED`).
3. **Check it is live and demo.** `GET /v1/accounts`: `hot` true means connected now (the list's `status` is not liveness); `isDemo` true before any test trade. `409 BROKER_ACCOUNT_NOT_HOT` means call `POST /v1/sessions` again.
4. **Read.** `GET /v1/accounts/:id` (balance, equity, positions, pending orders), `/positions`, `/orders`, `/history` (closed trades), `/deals-history` (MT5 only), `/balance-operations`, `/symbols` and `/symbol-specs`, `/candles`. Use the broker's exact symbol names from `/symbols` (`404 SYMBOL_NOT_FOUND` otherwise). Candle `timestamp` is bar-open Unix seconds in UTC; do not subtract the broker offset. `503 HISTORY_UNAVAILABLE` has `Retry-After`: wait and retry. Pages are newest-first: follow `nextCursor` while `hasMore`.
5. **Trade.** `POST /v1/accounts/:id/orders` `{ type: "market"|"limit"|"stop", side: "BUY"|"SELL", symbol, volume, price?, stopLoss?, takeProfit?, comment? }`. Never send `BUY_STOP`-style types: a buy-stop is `type:"stop"` + `side:"BUY"`. Put a unique tag in `comment` (31 chars max); it comes back on positions and pending orders, and on history rows (which can be empty, notably on MT4). Modify a position with `PATCH /positions/:ticket` (`0` removes a level, omitting a field keeps it); close with `DELETE /positions/:ticket` (optional `volume` for a partial). OCO pairs (`/oco`, `/oco/link`, `/v1/oco/:groupId/unlink`) are Pro/Enterprise and MT5 hedging only.
6. **Stream.** Subscribe to `ticks`, `positions`, `orders`, `account` (and `history`) per `accountId`. Detect tick gaps with `seq` within one `seqEpoch`; a changed `seqEpoch` is a break, not an error. `order_update` is the whole pending book: replace, do not merge. `position_update.ts` is the broker's event time. Reconnect with backoff and resubscribe; ticks are not replayed.
7. **Webhooks (Pro/Enterprise).** Always set a `webhookSecret` (optional in the API, but without it no signature is sent), then verify `X-Tickerall-Signature: sha256=<hex>` (HMAC-SHA256 of the raw body, constant-time compare) before trusting a delivery. Delivery has no retries; reconcile against `/history`.

## Errors

| Response | Do this |
|---|---|
| `409 TRADE_UNCONFIRMED` (`outcome: "unknown"`) | Do not resend. Read `/positions`, `/orders` and `/history`, look for your `comment` tag there, and in `/history` by symbol, volume and time if it may have closed. Only if it is absent, place again with a **new** key. |
| `422 BROKER_REJECTED` with `outcome: "not_sent"` | Nothing reached the broker; safe to send again. |
| `422` broker code (`NO_MONEY`, `MARKET_CLOSED`, `INVALID_VOLUME`, `INVALID_STOPS`, ...), no `outcome` | Broker refused. Fix the request; an unchanged retry will not help. |
| `503 EDGE_UNREACHABLE` | Connection re-establishing; wait `Retry-After`, retry (same key is safe). |
| `409 BROKER_ACCOUNT_NOT_HOT` | `POST /v1/sessions`, then retry. `details.reason: "CREDENTIAL_REJECTED"` means ask for the current password. |
| `409 IDEMPOTENCY_KEY_REUSED` | New key per distinct action. |
| `429 rate_limited` | Back off `Retry-After`; budget at `GET /v1/rate-limits`. |
| `403 FORBIDDEN`, `*_REQUIRES_PRO`, `FREE_TIER_LIVE_REJECTED` | Plan or key limit: tell the user, do not work around it. |

A key replays the stored answer for 24 hours, but only a `2xx` is stored: after an error the same key sends the request again. That is why an unknown outcome must be reconciled, not retried.

## SDK reconcile pattern (TypeScript)

```ts
import { Tickerall, TickerallTradeUnconfirmedError } from '@tickerall/sdk'
try {
  await ticker.orders.place(accountId, { type: 'market', symbol, side: 'BUY', volume: 0.01, comment: tag })
} catch (err) {
  if (!(err instanceof TickerallTradeUnconfirmedError)) throw err
  const { positions } = await ticker.accounts.get(accountId)   // also ticker.orders.listPending, ticker.history.get
  // search for `tag` before deciding; do not call place again with the same tag until you know
}
```

Python: `from tickerall import Tickerall`; the same condition is `TickerallTradeUnconfirmedError` (`err.outcome_unknown`).

## MCP

For interactive assistant use (not an app's runtime): `claude mcp add --transport http tickerall https://mcp.tickerall.com`, with an MCP key from https://tickerall.com/dashboard/mcp. The same rules apply to its trade tools.
