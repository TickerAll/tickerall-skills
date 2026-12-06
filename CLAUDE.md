# CLAUDE.md: building on TickerAll

TickerAll is a hosted REST + WebSocket API for MetaTrader 4 and 5 broker accounts. Your code talks to
`https://api.tickerall.com`; TickerAll keeps the broker connection alive. There is no terminal, VPS or EA to run.

These are standing instructions for Claude Code whenever this project reads or trades a broker account through TickerAll.
Full reference: https://tickerall.com/docs. Machine-readable: https://tickerall.com/openapi.json and https://tickerall.com/llms.txt.
This file is a summary; when it and the docs disagree, the docs win. A Claude Code skill with the same content is at
https://tickerall.com/tickerall-skill.zip (unzip into `.claude/skills/`).

## Hard rules (follow these before anything else)

1. **Never trade a live account unless the user explicitly says to, for that account, in this session.** Check `isDemo` on the session response or `GET /v1/accounts` before every trade. When unsure, treat it as live and ask.
2. **Develop and test on a demo account.** Never "try" an order against a live account to see what happens.
3. **Never retry a `409 TRADE_UNCONFIRMED` blindly.** The order may have executed. Read positions/orders/history first (see "Errors"). Never resend it with the same `Idempotency-Key`.
4. **Keep secrets out of code.** The API key (`cf_api_...`) and broker passwords come from environment variables or a secret store. Never commit them, log them, or put them in client-side code. Do not print them in your answers.
5. **Send `Idempotency-Key: <fresh UUID>` on every order, position and pending-order write (place, close, modify, cancel, close-all, cancel-all, OCO place/link).** One key per logical action. A missing key is `400 VALIDATION_ERROR`.
6. **`profit` and `currentPrice` can be `null`. `null` means unknown, never 0.** Leave nulls out of sums. `0` is valid data (zero balance, zero positions, `stopLoss: 0` meaning "no level"). Test for presence, not truthiness.
7. **Do not poll for prices, positions or orders.** Subscribe on the WebSocket (`/v1/stream`).
8. **Prefer the official SDKs over hand-rolled HTTP** (below). They add idempotency keys, typed errors and stream reconnects.
9. **Do not invent endpoints, fields or error codes.** If the docs do not show it, it does not exist; look it up or ask.

## Auth

- Create a key in the dashboard: https://tickerall.com/dashboard/api-keys. It looks like `cf_api_...`.
- Every REST call: `Authorization: Bearer $TICKERALL_API_KEY`. JSON bodies need `Content-Type: application/json`.
- Missing/invalid key: `401 UNAUTHORIZED`. A **read-only** key can read and connect accounts but every trade call is `403 FORBIDDEN`; prefer one for analytics and backtests.
- WebSocket: `wss://api.tickerall.com/v1/stream`, same bearer header on the upgrade. `?token=<key>` also works where headers are awkward (browsers), but it puts the key in the URL, so keep it out of server-side code and logs.
- Error bodies look like `{ "error": "<CODE>", "message": "...", "details": {...} }`. Branch on `error` (the code) and the HTTP status, not on the message text.

## Connect a broker account

`POST /v1/sessions`

```json
{ "broker": "mt5", "server": "YourBroker-Demo", "account": 12345678, "password": "<broker password>" }
```

Returns `{ "accountId": "acc_...", "isDemo": true, "status": "connected", "expiresAt": "..." }`. Use `accountId` in every later `/v1/accounts/:id/...` call.

- `broker` is `"mt4"` or `"mt5"`. `server` is the exact name the broker's terminal shows. `account` is the numeric broker login, not the TickerAll email.
- The password is the **broker** password: master (trading) or investor (read-only). An investor login can read but every trade is `409 BROKER_READ_ONLY`.
- By default the password is held in memory while the connection is live, not stored. Pro and Enterprise can opt in to remembered passwords; only then may `password` be omitted on a reconnect.
- **Never loop on a refused password.** `401 BROKER_AUTH_FAILED` means fix the credentials. Repeated failures lead to `429 RECONNECT_RATE_LIMITED`. If `details.reason` is `"ACCOUNT_NOT_READY"`, the password was fine: wait `Retry-After` seconds.
- `422 BROKER_NOT_FOUND`: bad server name (`details.suggestions` may list close names; never auto-connect to a suggestion).
- Demo vs live: Free plan allows demo accounts (plus one live account in the web Terminal). A live account over the API needs Trader or above, otherwise `403 FREE_TIER_LIVE_REJECTED`.
- A connection can cool. Calls then return `409 BROKER_ACCOUNT_NOT_HOT`: call `POST /v1/sessions` again. To check, read **`hot`** on `GET /v1/accounts` (true = connected right now). The `status` field on that list is a roster state, not liveness.
- `DELETE /v1/sessions/:accountId` disconnects. `DELETE /v1/accounts/:id` removes it from the roster.
- `GET /v1/status` returns per-connection health; each connection has `needsAction` (true means a human must act, with `needsActionReason` `"password-refused"` or `"sign-in-required"`). Use it for alerting, not for per-trade checks. It has no SDK method; read the response rather than assuming more fields.

## Read data

| Need | Call |
|---|---|
| Balance, equity, margin, positions, pending orders | `GET /v1/accounts/:id` (`status: "online"` when live figures were read) |
| Open positions only | `GET /v1/accounts/:id/positions` |
| Pending orders | `GET /v1/accounts/:id/orders` |
| Closed trades (one row per position) | `GET /v1/accounts/:id/history` |
| Individual fills (MT5 only; `501` on MT4) | `GET /v1/accounts/:id/deals-history` |
| Deposits/withdrawals | `GET /v1/accounts/:id/balance-operations` |
| Symbols and specs (lot step, stop level) | `GET /v1/accounts/:id/symbols`, `/symbol-specs` |
| Live quote(s) (MT5 only) | `GET /v1/accounts/:id/symbols/:symbol/quote`, `/quotes?symbols=A,B` |
| OHLC bars | `GET /v1/accounts/:id/candles?symbol=&timeframe=&hours=` or `&from=&to=` |

- Symbols are the broker's own names (`EURUSD`, `EURUSDm`, `GOLD`). List them first; do not assume. Unknown symbol: `404 SYMBOL_NOT_FOUND`.
- Empty arrays are valid (`positions: []` means flat), never an error.
- Times are ISO-8601 UTC. Candle `timestamp` is the bar **open** time in Unix seconds, already UTC: do not subtract the broker's `serverTimeOffsetSeconds`. Timeframes: `M1 M5 M15 M30 H1 H4 D1 W1 MN1`.
- Candles: `from` and `to` go together (or use `hours`). `503 HISTORY_UNAVAILABLE` carries `Retry-After`: wait, then retry. Check `coverage`/`truncated` on the response before treating a series as complete.
- History and deals are paged newest-first: while `hasMore`, pass `cursor=<nextCursor>`. `profit`, `swap`, `commission` are in the account currency.
- MT4 is reduced in places (no `/deals-history`, no W1/MN1 candles, no `/quote`). When a feature must work on both, check the docs for the MT4 note.

## Place, modify, close

`POST /v1/accounts/:id/orders` with `Idempotency-Key`:

```json
{ "type": "market", "symbol": "EURUSD", "side": "BUY", "volume": 0.10, "stopLoss": 1.0800, "takeProfit": 1.1000, "comment": "my-strategy-42" }
```

- `type` is `market`, `limit` or `stop`; `side` is `BUY` or `SELL` (uppercase). Never send combined names like `BUY_STOP` (that is a read-only label on `GET /orders`). A buy-stop is `type: "stop"` + `side: "BUY"`.
- `price` is required for `limit`/`stop`, ignored for `market`. `volume` is lots. `stopLoss`/`takeProfit`: omit or `0` means none.
- `timeType` (`GTC` default, `DAY`, `GTD` with `expirationTime` as an ISO instant with offset) is for pending orders only; on a market order it is `400`. `DAY` and `GTD` are MT5 only.
- **Use `comment` (max 31 chars) as your correlation tag.** It comes back on positions and pending orders, and on `/history` rows (where it can be empty, notably on MT4, so do not rely on history alone). Put a unique tag on each order (a strategy id plus a counter) so you can find it later after an unknown outcome.
- Response: `201` with the `ticket`. Market orders have `status: "open"`; limit/stop have `"pending"`.
- Modify a position: `PATCH /v1/accounts/:id/positions/:ticket` `{ "stopLoss": ..., "takeProfit": ... }`. **`0` removes a level; omitting a field leaves it unchanged.**
- Modify a pending order: `PATCH /v1/accounts/:id/orders/:ticket` (`price`, `stopLoss`, `takeProfit`).
- Close: `DELETE /v1/accounts/:id/positions/:ticket` (optional `{ "volume": 0.05 }` for a partial). `404 TICKET_NOT_FOUND` if it is not open. On MT4 a partial close continues under a new ticket (`remainderTicket`).
- Cancel pending: `DELETE /v1/accounts/:id/orders/:ticket`. Flatten: `POST /v1/accounts/:id/positions/close-all`; cancel all: `POST /v1/accounts/:id/orders/cancel-all`. These return `200` with per-item `results`; check each item's `status`.
- Read `GET .../symbol-specs` (lot step, `stopLevel`) before sending SL/TP; too-tight values come back `422 BROKER_REJECTED`.

### OCO (one-cancels-other) pairs

Pro and Enterprise, MT5 **hedging** accounts only (MT4 and netting accounts are refused).

- `POST /v1/accounts/:id/oco` with `{ "legs": [ {limit|stop order}, {limit|stop order} ] }` places both and arms the pair. When one fills, the other is cancelled. It is not atomic: a fast gap can fill both.
- `POST /v1/accounts/:id/oco/link` `{ "tickets": ["<ticket>", "<ticket>"] }` pairs two pending orders that already rest.
- `POST /v1/oco/:groupId/unlink` disarms and leaves both orders resting. `DELETE /v1/oco/:groupId` cancels both. `GET /v1/accounts/:id/oco` lists groups.
- After a failed OCO call, send the corrected pair with a **new** `Idempotency-Key`.

## Errors: what to do

| Response | Meaning | Action |
|---|---|---|
| `409 TRADE_UNCONFIRMED`, `outcome: "unknown"` | Sent to the broker; the answer never arrived. **It may have executed.** | Do not resend. Read `GET /positions` and `/orders` first and look for your `comment` tag; if it may have opened and already closed, check `/history` by symbol, volume and time. Only if it is absent, place a new order with a **new** key. |
| `422 BROKER_REJECTED`, `outcome: "not_sent"` | Nothing reached the broker (a problem on our side). | Safe to send the same request again. |
| `422` with a broker code (`NO_MONEY`, `MARKET_CLOSED`, `INVALID_VOLUME`, `INVALID_STOPS`, ...) and no `outcome` | The broker refused it. | Fix the request or wait; retrying unchanged will not help. |
| `503 EDGE_UNREACHABLE` (`Retry-After`) | Broker connection is re-establishing; on a trade, nothing was sent. | Wait `Retry-After`, retry (same key is safe). |
| `409 BROKER_ACCOUNT_NOT_HOT` | Account not connected. | `POST /v1/sessions`, then retry. If `details.reason` is `CREDENTIAL_REJECTED`, ask the user for the current password. |
| `409 BROKER_READ_ONLY` | Investor (read-only) login. | Reconnect with the master password, only if the user wants trading. |
| `409 IDEMPOTENCY_KEY_REUSED` | Same key, different request. Nothing ran. | Use a new key per distinct action. |
| `404 SYMBOL_NOT_FOUND` | Broker does not list it on this account. | List `/symbols`; use the exact name. |
| `503 HISTORY_UNAVAILABLE` (`Retry-After`) | No bars could be read yet. | Wait, retry. Not an empty result. |
| `429 rate_limited` (`Retry-After`) | Over budget. | Back off for `Retry-After`. Read the budget with `GET /v1/rate-limits`. |
| `403 FORBIDDEN`, `FREE_TIER_LIVE_REJECTED`, `*_REQUIRES_PRO` | Key or plan cannot do this. | Tell the user; do not work around it. |
| `400 VALIDATION_ERROR` | Bad body or params; `details` lists fields. | Fix the request. |

Idempotency: a key replays the stored answer for 24 hours, but only a successful (`2xx`) response is stored. After an error the same key is sent again, which is why a retry of an unknown outcome can execute twice. Full code list: https://tickerall.com/docs#errors.

Rate limits are per key per minute and metered by class (connect, order, candle, read). Responses carry `RateLimit-Limit`, `RateLimit-Remaining` and `RateLimit-Reset`.

## WebSocket stream

Connect to `wss://api.tickerall.com/v1/stream`, then send:

```json
{ "type": "subscribe", "channels": [
  { "kind": "ticks", "accountId": "acc_...", "symbols": ["EURUSD"] },
  { "kind": "positions", "accountId": "acc_..." },
  { "kind": "orders", "accountId": "acc_..." },
  { "kind": "account", "accountId": "acc_..." }
] }
```

- The reply `subscribed` lists `accepted` and `rejected` channels (a rejection carries a code such as `NOT_HOT`: reconnect the account, then subscribe again). Up to 100 channels per message, 50 symbols per ticks channel. `{ "type": "ping" }` gets a `pong`.
- Channels: `ticks` (per symbol), `positions`, `orders`, `account`, and `history` (closed trades; no snapshot on subscribe, so read `/history` first). All are per `accountId`.
- **`tick`**: `bid`, `ask`, `timestamp` (UTC), `stale: true` for a last-known quote (not a live tick), plus `seq`, `seqEpoch`, `ts` for gap detection. `seq` goes up by exactly 1 per tick of a symbol within one `seqEpoch`. A jump of more than 1 inside the same epoch is the number of ticks you missed. A change of `seqEpoch` means a new run (numbering restarts at 1): treat it as a break, and compare epochs for equality only. `seq`/`seqEpoch`/`ts` can be absent; test for presence.
- **`position_update`**: `event` is `opened`, `updated` or `closed`, with a `position` object. `ts` is the broker's own event time in UTC (`null` when unknown, absent on per-tick P&L updates). `profit`/`currentPrice` can be `null` here too.
- **`order_update`**: the **full** pending-order book, re-sent whole on every change. Replace your local copy; do not merge.
- **`account_update`**: balance changes. Read `/balance-operations` to learn what moved it.
- An `error` frame with code `STREAM_DROPPED` means one account's channels stopped delivering: subscribe again (and `POST /v1/sessions` first if the subscribe is rejected with `NOT_HOT`).
- Reconnect with backoff and re-send your subscriptions after any disconnect. The stream does not replay missed ticks. The SDKs reconnect and resubscribe for you.

## Outbound webhooks (Pro and Enterprise)

Instead of polling, register a public `https://` URL. Always set a `webhookSecret` (it is optional in the API, but without one no signature header is sent and you cannot verify a delivery): `POST /v1/outbound-webhooks` `{ "name": "...", "url": "https://...", "webhookSecret": "<16+ chars>", "accountIds": [], "events": [] }` (empty lists mean all accounts / all events). Events: `position.opened`, `position.closed`, `position.modified`, `order.placed`, `order.modified`, `order.cancelled`, `order.filled`. Each change is sent once, with a 5-second timeout and **no retries**, so reconcile against `/history` if you must not miss one. Fields an event does not carry are `null`; `0` is a real value.

**Verify the signature on the raw body** before trusting a delivery. The header is `X-Tickerall-Signature: sha256=<hex>`, the HMAC-SHA256 of the raw request body keyed by your secret:

```js
import { createHmac, timingSafeEqual } from 'node:crypto'
function verify(rawBody, header, secret) {
  const expected = 'sha256=' + createHmac('sha256', secret).update(rawBody).digest('hex')
  const a = Buffer.from(header ?? ''), b = Buffer.from(expected)
  return a.length === b.length && timingSafeEqual(a, b)
}
```

Use the raw bytes (not re-serialized JSON) and respond fast. Dedupe on the delivery `id`.

## SDKs

Prefer these over raw HTTP; read their README for the full surface.

- TypeScript/JavaScript (Node 18+): `npm install @tickerall/sdk`. `new Tickerall({ apiKey })`, then `ticker.sessions.start`, `ticker.accounts.get`, `ticker.orders.place`, `ticker.positions.close`, `ticker.candles.get`, `ticker.history.*`, `ticker.oco.*`, `ticker.outboundWebhooks.*`, `ticker.stream.connect()`.
- Python (3.9+): `pip install tickerall`. `Tickerall(api_key=...)`, then `client.sessions.start`, `client.orders.place`, `client.positions.close`, `client.accounts.get`, `client.stream.connect()`.
- Both generate an `Idempotency-Key` per write (pass your own to dedupe retries), raise typed errors, and **never retry a `TRADE_UNCONFIRMED`**. Catch it explicitly (`TickerallTradeUnconfirmedError`) and reconcile.
- Packages: https://www.npmjs.com/package/@tickerall/sdk and https://pypi.org/project/tickerall/.

```ts
import { Tickerall, TickerallTradeUnconfirmedError } from '@tickerall/sdk'
const ticker = new Tickerall({ apiKey: process.env.TICKERALL_API_KEY! })

const { accountId, isDemo } = await ticker.sessions.start({
  broker: 'mt5', server: 'YourBroker-Demo', account: 12345678, password: process.env.MT5_PASSWORD!,
})
if (!isDemo) throw new Error('Refusing to trade a live account without explicit user instruction')

try {
  await ticker.orders.place(accountId, { type: 'market', symbol: 'EURUSD', side: 'BUY', volume: 0.01, comment: 'bot-1-0001' })
} catch (err) {
  if (err instanceof TickerallTradeUnconfirmedError) {
    const { positions } = await ticker.accounts.get(accountId)
    // look for comment 'bot-1-0001' in positions (and ticker.orders.listPending / ticker.history.get) before deciding
  } else throw err
}
```

## MCP server (for AI assistants, not for your app's runtime)

Remote MCP server: `https://mcp.tickerall.com`. Create an MCP key at https://tickerall.com/dashboard/mcp. In Claude Code: `claude mcp add --transport http tickerall https://mcp.tickerall.com`. It exposes tools for accounts, trading (`place_order`, `close_position`, `modify_position`, pending orders, OCO), history, candles, symbols, copy trading and webhooks. Use MCP when an assistant should operate an account interactively; when you are writing an application, use the SDK or REST API. The rules above apply to MCP trade tools too: no live trades without the user's explicit say-so.

## Before you finish

- No key or password in the code, logs or commit.
- Demo account used for every test run; a live account touched only on explicit instruction.
- Every write sends a fresh `Idempotency-Key`; `409 TRADE_UNCONFIRMED` has its own reconcile path.
- `null` and `0` handled apart; no polling where the stream works; every symbol name came from `/symbols`.
