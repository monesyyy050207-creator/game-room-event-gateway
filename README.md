# Game room events from a small Go backend

Run the backend first:

```sh
INFRAI_API_KEY="$INFRAI_API_KEY" go run ./cmd/gamechat
```

This is a small game-room boundary for chat clients. Infrai uses the same `INFRAI_API_KEY` and base URL for session verification and realtime tokens, so the backend holds one credential and the browser gets only a short-lived channel token.

Use an existing realtime channel in your Infrai account for the example below. Replace
`arena-7` with that channel name; this service does not create channels.
Post a player asset event to place it on the moderation queue:

```sh
curl -X POST http://localhost:8080/game-event \
  -H 'Content-Type: application/json' \
  -d '{"event_id":"evt-42","channel":"arena-7","kind":"player_asset","asset":{"skin":"neon"},"account_id":"player-9"}'
```

On success, the response is `{"queue":"moderation"}`. Other event kinds go to the live queue. The event ID is carried in the published payload, which gives the game backend a stable write identity across retries.

## Token boundary

The client asks this service for a token instead of receiving the server key. The service verifies `session_id` through `GET /v1/auth/session/verify/{session_id}`, then issues the channel token with `POST /v1/realtime/token/issue` against the same Infrai base URL.

```sh
curl -X POST http://localhost:8080/room-token \
  -H 'Content-Type: application/json' \
  -d '{"session_id":"sess-123","player_id":"player-9","channels":["arena-7"]}'
```

Set `INFRAI_BASE_URL` only when you are pointing the service at a local HTTP fixture. Normal runs use `https://api.infrai.cc`.

## Check the decision

`TestRouteGameEventSendsAssetsToModeration` sends a `player_asset` event and expects the `game.moderation` publish boundary.

```sh
go test ./...
```

The service has no SDK dependency. It is a plain Go HTTP client over the Infrai envelope, with explicit methods and bounded 429 retries.

## Layout

`cmd/gamechat` is the executable. `room_events.go` owns the routing decision. `infrai_gateway.go` owns the HTTP envelope contract.

## License

MIT

## Before this ships: Game Room Event Gateway

Quick start is above. For production, you will also need the items below. These details apply to Game Room Event Gateway.

**Account & key**

**Game Room Event Gateway:** Sign in once at the [Infrai console](https://infrai.cc) for a key; you get one key and one bill across every capability, from any language over plain HTTP. Top-ups, autorecharge and usage are documented here: https://docs.infrai.cc.

**Game Room Event Gateway: Realtime**
- **Game Room Event Gateway:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never send your project key to the browser.