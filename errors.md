# Errors

Every error has the same shape:

```json
{"error":{"code":"IP_NOT_ALLOWED","message":"Requests from 198.51.100.1 are not allowed for this key."}}
```

| HTTP | `code` | Meaning | What to do |
|---|---|---|---|
| 400 | `BAD_REQUEST` | A parameter is missing or wrong (the message says which) | Fix the request |
| 401 | `INVALID_API_KEY` | No key, or not a valid key | Check the `X-API-Key` header |
| 403 | `IP_NOT_ALLOWED` | This server's address is not registered for your key | Send us the address |
| 403 | `PARTNER_DISABLED` | Access is switched off | Contact us |
| 403 | `KEY_EXPIRED` | Access has ended | Contact us |
| 403 | `SPORT_NOT_ALLOWED` / `NOT_ALLOWED` | Your access does not include that sport or market type | Contact us to extend it |
| 404 | `NOT_FOUND` | No such event or market | Check the id |
| 429 | `RATE_LIMITED` | Too many requests this second | Wait `Retry-After` seconds and retry |
| 500 | `SERVER_ERROR` | Something went wrong on our side | Retry; tell us if it continues |

Live stream only (sent as an `error` message, then the stream closes):

| `code` | Meaning |
|---|---|
| `TOO_MANY_STREAMS` | All your live streams are in use; close one first |
| `BAD_REQUEST` | `eventIds` missing, or more than 50 |
