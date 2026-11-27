# Authentication & limits

## API key

Send your API key in the `X-API-Key` header on **every** request:

```bash
curl -H "X-API-Key: YOUR_KEY" "{BASE_URL}/v1/events"
```

* Keep the key on your servers. Never put it in a website, app or anything a user can download.
* If you think the key has leaked, tell us — we issue a new one and the old one stops working at once.

## IP addresses

Your key works only from the server IP addresses you registered with us. A request from any other address is
refused with `403 IP_NOT_ALLOWED`. Send us every address you will call from (IPv4 or IPv6), and tell us before
you move servers.

## Limits

Each key has:

| Limit | What happens above it |
|---|---|
| Requests per second | `429 RATE_LIMITED` with a `Retry-After: 1` header. Wait and retry. |
| Live streams open at the same time | The new stream sends an `error` message `TOO_MANY_STREAMS` and closes. |

Your limits are agreed with you. Use the [live stream](live-stream.md) for prices instead of calling
`/v1/events/{eventId}` in a loop — it is faster and does not count against the request limit after it opens.

## What your key can see

A key may be limited to some sports or market types (`EXCHANGE`, `BOOKMAKER`, `FANCY`). Sports and markets
outside your access are left out of lists; asking for them directly returns `403`.

## Format

* All answers are JSON: `{"data": ...}` on success, `{"error": {"code": "...", "message": "..."}}` otherwise.
* Times are UTC, ISO 8601 (`2026-11-28T10:00:00Z`).
* `GET {BASE_URL}/v1/health` checks the service and needs no key.
