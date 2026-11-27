# REST endpoints

All paths are relative to your base URL and need the `X-API-Key` header.

| Call | Returns |
|---|---|
| `GET /v1/sports` | Sports with live and upcoming event counts |
| `GET /v1/competitions` | Competitions |
| `GET /v1/events` | Events, without markets |
| `GET /v1/events/{eventId}` | One event with all its markets and prices |
| `GET /v1/markets/{marketId}` | One market with its prices |
| `GET /v1/results` | Settled markets — see [Results](results.md) |
| `GET /v1/health` | Service check (no key needed) |

## Sports

```
GET /v1/sports
```

```json
{"data":[{"id":"4","name":"Cricket","live":3,"upcoming":11}]}
```

## Competitions

```
GET /v1/competitions?sportId=4
```

`sportId` is optional.

```json
{"data":[{"id":"101480","name":"Test Series","sport":{"id":"4","name":"Cricket"},"events":2}]}
```

## List events

```
GET /v1/events?sportId=4&competitionId=101480&status=live
```

All filters are optional. `status` is `live`, `upcoming` or `closed`. Events come by start time.

```json
{"data":[{"id":"34567890","name":"India v Australia","sport":{"id":"4","name":"Cricket"},
  "competition":{"id":"101480","name":"Test Series"},"startTime":"2026-11-28T04:00:00Z",
  "status":"live","marketCount":24}]}
```

## One event

```
GET /v1/events/{eventId}
```

The [event](objects.md#event) with every market you have access to, with runners and prices.

## One market

```
GET /v1/markets/{marketId}
```

One [market](objects.md#market) with its runners and prices.
