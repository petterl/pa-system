# Contract: Hub HTTP API

Served by `pa-hub` over HTTPS at `https://pa.<owner-domain>/` (fallback `https://pa-hub.local/`).
JSON everywhere except the audio upload and the media download. All times are ISO 8601 UTC.
Entities are defined in [../data-model.md](../data-model.md).

## Authentication

One shared PIN (FR-011). A successful `POST /api/session` sets an HTTP-only signed cookie
`pa_session` carrying the display name; every `/api/*` route except `POST /api/session` and
`GET /api/health` requires it and answers `401 {"error": "pin_required"}` otherwise. Wrong PIN:
`403 {"error": "wrong_pin"}`. The PIN is set in the hub config and shown on the setup page.

## Routes

### `POST /api/session`
Request `{"pin": "1234", "name": "Alice"}` (name 1 to 40 characters).
Response `200 {"name": "Alice"}` plus cookie.

### `GET /api/health` (no auth)
`200 {"status": "ok", "snapserver": true, "version": "0.1.0"}`.

### `POST /api/messages` (multipart/form-data, field `audio`)
Accepts `audio/webm`, `audio/mp4`, `audio/ogg`, `audio/wav` (anything ffmpeg decodes).
- `202 {"id": "01J...", "status": "queued", "position": 2, "duration_s": 7.4}`
- `422 {"error": "too_long", "max_s": 20}` | `{"error": "empty"}` | `{"error": "undecodable"}`
- `503 {"error": "no_rooms_online"}` when no Snapcast client, Sonos or Cast room is online (the
  message is not queued; the game master sees why).

### `GET /api/messages/{id}`
`200 {"id", "sender", "received_at", "duration_s", "status", "position", "played_at", "missed_rooms": ["kitchen"], "error"}`.
`404` for unknown or pruned ids.

### `GET /api/status`
Everything the web app shows on one screen, polled every 2 s:
```json
{
  "now_playing": {"id": "01J...", "sender": "Alice", "started_at": "..."} ,
  "queue": [{"id": "01K...", "sender": "Bob", "position": 1}],
  "theme": {"chime_id": "ferry-bell", "filter_id": "old-ferry-pa"},
  "rooms": [{"id": "b8:27:eb:..", "room_name": "Kitchen", "kind": "pi", "online": true}]
}
```

### `GET /api/themes`
`200 {"chimes": [{"id", "name", "duration_s"}], "filters": [{"id", "name", "description"}], "active": {"chime_id", "filter_id"}}`.

### `PUT /api/theme`
Request `{"chime_id": "ferry-bell", "filter_id": "old-ferry-pa"}`. `200` with the new active theme.
`404 {"error": "unknown_chime"}` or `{"error": "unknown_filter"}`. Applies to messages received
after the call (US2 scenario 1).

### `POST /api/themes/rescan`
Rescans `assets/chimes` and `assets/filters` (FR-006) and dry-run renders new filters.
`200 {"chimes": 4, "filters": 3, "errors": [{"filter_id": "broken", "message": "..."}]}`.

### `GET /api/rooms`
`200 [RoomNode]` with live `online`, `last_seen`, `latency_ms`, `volume`, `kind`, `address`.

### `PATCH /api/rooms/{id}`
Request any of `{"room_name": "Kitchen", "latency_ms": 180, "volume": 80}`. `200 RoomNode`.
Latency and volume are pushed to snapserver (`Client.SetLatency`, `Client.SetVolume`) and
persisted in `state.json`.

### `POST /api/test-sound`
Queues the active chime alone, to every room, as a normal message with `sender` = `"test"`.
`202 {"id": "..."}`. Used by the setup page (US3 scenario 2).

### `POST /api/setup/wifi`
Request `{"ssid": "VenueNet", "password": "..."}`. Starts provisioning (research D6):
discovers nodes, pushes credentials, then switches the hub itself. `202 {"job": "wifi-01J..."}`.
`409 {"error": "provisioning_in_progress"}`.

### `GET /api/setup/status`
```json
{
  "hub": {"ssid": "VenueNet", "ip": "192.168.1.20", "hostname": "pa.example.net", "dns_updated": true},
  "job": {"id": "wifi-01J...", "state": "running"},
  "nodes": [{"id": "...", "room_name": "Kitchen", "kind": "pi", "status": "provisioned"},
            {"id": "...", "room_name": "Hall", "kind": "esp32", "status": "failed", "error": "auth_failed"}]
}
```
`status` is one of `discovered`, `provisioning`, `provisioned`, `failed`. A failed node stays on the
bootstrap network and can be retried with a new `POST /api/setup/wifi` (edge case "wrong
credentials").

### `GET /media/{id}.wav` (no auth, LAN only)
The rendered clip for Sonos and Cast playback (research D8). Ids are unguessable ULIDs; the route
is rate-limited and serves only messages still on disk.

### `GET /` and static files
The web app (`hub/web/`). The setup page is `/setup`, linked from the main page.

## Errors

All errors are `{"error": "<snake_case_code>", "message": "<human readable>"}`; the web app shows
`message` verbatim (edge case "clear message to the sender").
