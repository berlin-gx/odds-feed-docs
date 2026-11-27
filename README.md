# Odds Feed API

Live sports odds, markets and results for your platform — exchange, bookmaker and fancy markets, updated in
real time, with settlement results.

* **REST** for lists and snapshots: sports, competitions, events, full markets, results.
* **Live stream** (Server-Sent Events) for every price and status change as it happens.
* **Results** for every settled market, to settle your bets.

## Getting started

1. **Get your access details from us:** your **base URL** and your **API key**.
2. **Send us the IP addresses of your servers.** Requests are accepted only from those addresses.
3. Make your first call:

```bash
curl -H "X-API-Key: YOUR_KEY" "{BASE_URL}/v1/sports"
```

```json
{"data":[{"id":"4","name":"Cricket","live":3,"upcoming":11},{"id":"1","name":"Soccer","live":12,"upcoming":149}]}
```

Throughout these pages `{BASE_URL}` stands for the base URL we sent you.

## Typical integration

1. List events with [`GET /v1/events`](endpoints.md#list-events).
2. For the events you show, take the full markets with [`GET /v1/events/{eventId}`](endpoints.md#one-event).
3. Keep them current with one [live stream](live-stream.md) per group of up to 50 events.
4. Settle bets with [results](results.md).

## Contents

* [Authentication & limits](authentication.md)
* [REST endpoints](endpoints.md)
* [Live stream](live-stream.md)
* [Results](results.md)
* [Objects](objects.md)
* [Errors](errors.md)
