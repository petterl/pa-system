# Data Model: Portable Multi-Room PA System

Derived from `spec.md` (Key Entities, FR-001 to FR-014, edge cases). The hub owns all state. Nodes
hold only their own configuration (room name, speaker pairing, latency offset) and are otherwise
stateless. There is no database: assets are files, mutable state is one JSON file, and the message
queue lives in memory and starts empty when the hub starts (Constitution VI, Simplicity).

## Entities

### Message

A recorded voice clip, its sender, and the time it was sent.

| Field | Type | Notes |
|-------|------|-------|
| `id` | string (ULID) | Assigned by the hub on upload; sortable by time |
| `sender` | string | Game master display name entered at PIN login, 1 to 40 characters |
| `received_at` | datetime (UTC) | Hub clock |
| `duration_s` | float | Measured after upload; MUST be greater than 0.5 s and at most 20 s (FR-002) |
| `original_path` | path | Upload as received (`audio/webm`, `audio/mp4`, ...) |
| `rendered_path` | path | Chime plus filtered message, 48 kHz, 16-bit, stereo WAV |
| `theme` | Theme snapshot | Chime id and filter id in effect when rendered (copied, not referenced) |
| `status` | enum | See state machine below |
| `played_at` | datetime? | When playback started in the rooms |
| `missed_rooms` | list of RoomNode id | Rooms offline when the message played (FR-014, edge case "room missed") |
| `error` | string? | Reason when `rejected` or `failed`, returned to the sender |

**Validation** (FR-002, edge case "empty or too long"): reject uploads that cannot be decoded,
that are shorter than 0.5 s or effectively silent (RMS below a fixed threshold), or longer than
20 s. Rejection happens synchronously in the upload response so the sender sees a clear message.

**State machine**

```text
received -> rendering -> queued -> playing -> played
               |                      |
               v                      v
            rejected               failed
```

- `received` to `rendering`: validation passed.
- `rendering` to `queued`: ffmpeg produced `rendered_path`.
- `queued` to `playing`: the previous message finished; strictly FIFO by `received_at`, one message
  at a time (User Story 1 scenario 2, edge case "same moment").
- `playing` to `played`: the rendered clip has been streamed to the end.
- `failed`: render or streaming error; the queue continues with the next message.

**Retention**: in-memory queue plus the last 50 messages on disk for troubleshooting, pruned
oldest-first; cleared at hub start. Messages are not a record of the event.

### Chime

A short audio clip played before each message.

| Field | Type | Notes |
|-------|------|-------|
| `id` | string (slug) | Derived from the filename, for example `ferry-bell` |
| `name` | string | Display name shown to game masters |
| `file` | path | `assets/chimes/<id>.wav` (any format ffmpeg decodes is accepted) |
| `duration_s` | float | Measured at load; at most 5 s (assumption) |

Added by dropping a file into the chimes directory (FR-006); the hub rescans at start and on request.

### Filter

An audio effect applied to a message.

| Field | Type | Notes |
|-------|------|-------|
| `id` | string (slug) | From the filename, for example `old-ferry-pa` |
| `name` | string | Display name |
| `description` | string | One line shown in the theme picker |
| `filtergraph` | string | ffmpeg filter chain applied to the message, see `contracts/filter-definition.md` |
| `output_gain_db` | float | Optional make-up gain, default 0 |

Stored as `assets/filters/<id>.yaml` (FR-006). Built-in filters: `old-ferry-pa` (FR-005) and
`clean` (no processing). **Validation**: schema check plus a dry-run render of a one-second test
tone at load, so a broken filter is reported at hub start rather than during a session.

### Theme

The active combination of chime and filter.

| Field | Type | Notes |
|-------|------|-------|
| `chime_id` | Chime id | |
| `filter_id` | Filter id | |
| `updated_at` | datetime | |
| `updated_by` | string | Sender name of the game master who changed it |

Exactly one active theme, persisted in `state.json`. Default on a fresh installation: the default
chime and `old-ferry-pa` (User Story 2 scenario 2). Changing the theme affects messages received
after the change; queued messages keep the theme they were rendered with.

### RoomNode

A device in a room that plays audio to one or more speakers.

| Field | Type | Notes |
|-------|------|-------|
| `id` | string | Stable identity: Snapcast client id for Pi and ESP32 nodes, Sonos UID, Cast UUID |
| `room_name` | string | Owner-assigned, defaults to the node hostname |
| `kind` | enum | `pi`, `esp32`, `sonos`, `cast` |
| `online` | bool | Pi/ESP32: snapserver reports the client connected. Sonos/Cast: seen on the LAN within the last 60 s |
| `last_seen` | datetime | |
| `latency_ms` | int | Per-node playback offset to compensate speaker latency (Snapcast kinds only) |
| `volume` | int | 0 to 100 |
| `address` | string? | IP address, Sonos and Cast only |

Room names, latency offsets and volumes are persisted in `state.json` keyed by `id`; `online`,
`last_seen` and `address` are live values and never persisted.

### GameMaster (session only)

A person allowed to send messages and change the theme. There are no accounts (FR-011,
Constitution VI). A correct PIN creates a signed session cookie carrying the chosen display name;
that name becomes `Message.sender`. Nothing is persisted.

### VenueSetup (transient)

Held in hub memory only while User Story 3 runs.

| Field | Type | Notes |
|-------|------|-------|
| `ssid` | string | Venue network name |
| `password` | string | Never logged, never written to the repository |
| `nodes[]` | list | Per discovered node: `id`, `status` in `discovered`, `provisioning`, `provisioned`, `failed`, `error` |

After provisioning, the hub keeps the venue network in its own Wi-Fi configuration and each node
keeps it in its own; the hub does not retain the password.

## Relationships

- Theme refers to one Chime and one Filter by id.
- Message carries a Theme snapshot (copy), so later theme changes do not rewrite history.
- Message.missed_rooms refers to RoomNode ids.
- RoomNode has no relationship to Message beyond `missed_rooms`; every message goes to every room (FR-007).

## Files on the hub

```text
/var/lib/pa-hub/state.json          # active theme, room names, latency offsets, volumes
/var/lib/pa-hub/assets/chimes/      # *.wav, copied from the repository's assets/chimes at install
/var/lib/pa-hub/assets/filters/     # *.yaml, copied from the repository's assets/filters at install
/var/lib/pa-hub/messages/<id>/      # original and rendered audio, pruned to the last 50
```
