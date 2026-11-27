# Live stream

One HTTP connection that stays open and pushes every price and status change as it happens
([Server-Sent Events](https://html.spec.whatwg.org/multipage/server-sent-events.html), `text/event-stream`).
Up to **50 events** per stream.

```
GET /v1/stream?eventIds=34567890,34567891
```

```bash
curl -N -H "X-API-Key: YOUR_KEY" "{BASE_URL}/v1/stream?eventIds=34567890,34567891"
```

## Messages

| `event:` | `data:` | When |
|---|---|---|
| `subscribed` | `{"eventIds":[…], "rejected":[{"eventId","code"}]}` | First message. `rejected` lists ids we could not follow (`NOT_FOUND`, `SPORT_NOT_ALLOWED`). |
| `event` | the full [event](objects.md#event) with markets | Right after `subscribed`, once per event; again whenever an event's markets are added or changed. Replace what you hold for that event. |
| `market` | one full [market](objects.md#market) (all runners and prices) | Every price or status change. Replace that market. |
| `market_removed` | `{"eventId","marketId"}` | The market is closed and gone. |
| `error` | `{"error":{"code","message"}}` | The stream could not start (for example `TOO_MANY_STREAMS`); it then closes. |

Each message's `id:` is `eventId:revision`. When nothing else is sent for 15 seconds, a comment line `: ping`
keeps the connection open.

```
event: market
id: 34567890:1832
data: {"id":"1.2345","eventId":"34567890","name":"Match Odds","type":"EXCHANGE","status":"open","inPlay":true,"runners":[…]}
```

## Good practice

* Open one stream for the events you show; open a new one to change the list, then close the old one.
* If the connection drops, reconnect. The `event` messages you receive first are the current state.
* Only accept bets on a market whose `status` is `open`.
