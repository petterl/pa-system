# Contract: Room Node

A room node is any device that plays the hub's stream in a room. Two implementations exist (Pi
node, ESP32 node); both must satisfy this contract so the hub treats them identically. Sonos and
Cast speakers are *not* nodes; the hub drives them directly (research D8).

## 1. Identity

- Each node has a stable `id`: the Snapcast client id (MAC-based, assigned by snapclient).
- Each node has a `room_name` (default: hostname) stored in its local config (Pi: `node.yaml`;
  ESP32: NVS). The hub may rename a room via `Client.SetName`; the node need not persist that.
- Hostname pattern `pa-node-<room>` so nodes are recognisable in router UIs.

## 2. Audio

- Runs a Snapcast client that connects to the hub's snapserver, found by mDNS (`_snapcast._tcp`)
  or by the fixed hostname `pa-hub.local`; reconnects forever on loss.
- Pi node: `snapclient --player pulse --hostID <room>` through pipewire-pulse; the Bluetooth
  speaker (A2DP sink) is the default PipeWire sink. Pairing is done once per speaker at install;
  the speaker MAC lives in `node.yaml`.
- ESP32 node: the ESP32 Snapcast client with the board's I2S DAC; output is wired.
- The node applies no processing; all audio decisions happen on the hub. Playback offset is set
  by the hub via `Client.SetLatency` and lives in the hub's `state.json`.

## 3. Bluetooth supervision (Pi node only)

- Every 10 s: if the configured speaker is not connected, run `bluetoothctl connect <MAC>`.
  (Edge case "speaker disconnects or sleeps".)
- Exposes connection state in `/health` (below) so the hub can show "speaker disconnected"
  separately from "node offline".

## 4. Provisioning endpoint (plain HTTP, port 8750, no auth, LAN only)

Advertised over mDNS as `_pa-node._tcp` with TXT records `kind=pi|esp32`, `room=<room_name>`,
`version=<node software version>`.

### `GET /health`
`200 {"id": "b8:27:eb:..", "room_name": "Kitchen", "kind": "pi", "version": "0.1.0", "ssid": "OwnerPhone", "ip": "172.20.10.4", "snapclient_connected": true, "speaker_connected": true}`

### `POST /wifi`
Request `{"ssid": "VenueNet", "password": "secret"}`.
- `202 {"status": "connecting"}`: credentials stored with higher priority than the bootstrap
  network; the node switches within 5 s. If association fails, the node removes the entry and
  returns to the bootstrap network within 60 s, so the hub sees it again with
  `GET /health` reporting the bootstrap `ssid` and `"last_error": "auth_failed"` (edge case
  "wrong credentials").
- `400 {"error": "invalid"}` for missing fields or an SSID longer than 32 bytes.

### `POST /identify`
Plays a 1 s tone locally (Pi: `paplay`; ESP32: generated tone) so the owner can find which box
is which room during setup. `202 {}`.

## 5. Networks

- Stores the bootstrap network (owner's phone hotspot) at install time, priority 0.
- Stores every provisioned venue network at priority 10, keeping the last 10; never deletes the
  bootstrap network.
- Never creates an access point.

## 6. Reproducibility (Constitution IV)

- Pi node: a fresh Raspberry Pi OS Lite image plus `nodes/pi/install-node.sh` with a
  `node.yaml` yields a working node with no manual steps other than Bluetooth pairing, which the
  script drives interactively once.
- ESP32 node: a prebuilt `.bin` per board from the release page, flashed with esptool or the
  web flasher; room name and bootstrap network are entered over the same `/wifi` and a
  `POST /config {"room_name": ...}` call from the hub's setup page while the node is on the
  bootstrap network.
