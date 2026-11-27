# Results

Every settled market, whether or not it was traded through us.

| Call | Returns |
|---|---|
| `GET /v1/results?eventId=34567890` | All settled markets of one event |
| `GET /v1/results?marketIds=1.2345,1.2346` | The settled ones among up to 50 markets |
| `GET /v1/results?since=2026-11-28T10:00:00Z` | Every market settled since that time (at most 48 hours back), oldest first |

For continuous settlement, poll `since` every minute with the latest `settledAt` you have seen.

## Result

```json
{"marketId":"1.2345","eventId":"34567890","eventName":"India v Australia",
 "sport":{"id":"4","name":"Cricket"},"competition":{"id":"101480","name":"Test Series"},
 "marketName":"Match Odds","type":"EXCHANGE","settledAt":"2026-11-28T12:03:41Z",
 "status":"settled","winner":{"runnerId":"414464","name":"India"}}
```

| Field | Meaning |
|---|---|
| `status` | `settled`, or `void` — every bet on that market is returned |
| `winner` | `EXCHANGE` and `BOOKMAKER` markets: the winning runner |
| `value` | `FANCY` markets: the actual result (for example runs) |

Fancy examples:

```json
{"marketId":"9.876","type":"FANCY","marketName":"10 over runs IND","status":"settled","value":81}
{"marketId":"9.877","type":"FANCY","marketName":"Fall of 3rd wkt IND","status":"void"}
```

A `FANCY` back (YES) bet at line `L` wins when `value >= L`; a lay (NO) bet wins when `value < L`.
