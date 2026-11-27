# Objects

## Event

```json
{"id":"34567890","name":"India v Australia",
 "sport":{"id":"4","name":"Cricket"},"competition":{"id":"101480","name":"Test Series"},
 "startTime":"2026-11-28T04:00:00Z","status":"live","markets":[ … ]}
```

| Field | Meaning |
|---|---|
| `status` | `upcoming`, `live` or `closed` |
| `markets` | Only in `/v1/events/{eventId}` and the live stream |

## Market

```json
{"id":"1.2345","eventId":"34567890","name":"Match Odds","type":"EXCHANGE",
 "status":"open","inPlay":true,"runners":[ … ]}
```

| Field | Meaning |
|---|---|
| `type` | `EXCHANGE`, `BOOKMAKER` or `FANCY` (below) |
| `status` | `open`, `suspended`, `ball_running` (closed for a delivery) or `closed`. Accept bets only when `open`. |
| `inPlay` | The event has started |
| `notice` | Optional message for the market |

### Market types

| `type` | What it is | `back` / `lay` cells |
|---|---|---|
| `EXCHANGE` | Match Odds, Tied Match, Completed Match, Over/Under and other exchange markets | `price` = decimal odds, `size` = amount available at that price. Best price first, up to 3 levels. |
| `BOOKMAKER` | Bookmaker markets | `price` = decimal odds, `size` = amount available |
| `FANCY` | Session / fancy markets (runs, wickets …) | `price` = the line (e.g. 45 runs), `size` = the rate (100 = evens, 90 = 0.9). `rate`, when present, is the payout multiplier. Back = YES (line or more), lay = NO. |

## Runner

```json
{"id":"414464","name":"India","status":"open",
 "back":[{"price":1.85,"size":2540.5},{"price":1.84,"size":1200}],
 "lay":[{"price":1.87,"size":1320}]}
```

An empty `back` or `lay` means nothing is offered on that side right now.
