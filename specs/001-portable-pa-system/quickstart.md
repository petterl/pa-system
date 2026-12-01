# Quickstart: validating the Portable Multi-Room PA System

A run-and-verify guide. Implementation detail lives in `tasks.md` and the code; API shapes are in
[contracts/hub-api.md](contracts/hub-api.md), node behaviour in
[contracts/node-contract.md](contracts/node-contract.md).

## A. Developer machine (no hardware)

Prerequisites: Linux or macOS with `ffmpeg`, `snapserver`, `snapclient` (Debian/Ubuntu:
`apt install snapserver snapclient ffmpeg`; macOS: Homebrew `snapcast ffmpeg`), `uv`.

1. Install and run the unit tests:

   ```bash
   cd hub && uv sync && uv run pytest tests/unit
   ```

   Expected: all green; the filter fixtures render; the queue tests prove FIFO order and the
   state machine in `data-model.md`.

2. Run the system tests (they start snapserver, two `snapclient --player file` instances and the
   hub on free ports):

   ```bash
   cd hub && uv run pytest tests/system
   ```

   Expected: `test_broadcast_reaches_all_rooms` posts a 3 s fixture and finds chime-then-voice in
   both client output files within 5 s (SC-001); `test_two_messages_play_in_order` finds no
   overlap; `test_offline_room_is_reported_missed` stops one client and sees it in
   `missed_rooms` (FR-014).

3. Run the hub by hand with the same virtual rooms:

   ```bash
   snapserver -c deploy/snapserver.conf
   snapclient --player file:filename=/tmp/room-a.pcm --hostID room-a &
   snapclient --player file:filename=/tmp/room-b.pcm --hostID room-b &
   cd hub && PA_HUB_PIN=1234 uv run pa-hub --dev
   ```

   Open `http://localhost:8000`, enter the PIN and a name, record (localhost counts as a secure
   context), send. Expected: status shows `room-a` and `room-b` online, the message moves
   queued → playing → played, and `/tmp/room-a.pcm` grows during playback.

## B. Hub on a Raspberry Pi 4/5

1. Flash Raspberry Pi OS Lite 64-bit, boot, log in, then:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/petterl/pa-system/main/deploy/install-hub.sh | sudo bash
   ```

   The script asks for: PIN, hostname (`pa.<owner-domain>`), DNS provider token for DNS-01
   (optional; skipping selects the self-signed fallback), bootstrap SSID and password.
   Expected: `systemctl status snapserver pa-hub caddy` all active; `https://pa-hub.local/`
   answers.

2. Re-run the script. Expected: no changes reported (idempotent, Constitution IV).

## C. Pi room node

1. Flash Raspberry Pi OS Lite (32-bit for Pi 1/2), plug in dongles on Pi 1/2, then:

   ```bash
   sudo ./nodes/pi/install-node.sh --room Kitchen --speaker-mac AA:BB:CC:DD:EE:FF
   ```

   The script pairs the speaker once (put it in pairing mode when prompted).
   Expected: `curl http://pa-node-kitchen.local:8750/health` reports
   `"snapclient_connected": true, "speaker_connected": true`; the hub's rooms list shows Kitchen
   online.

2. Power-cycle the speaker. Expected: reconnected within 20 s without touching the node.

## D. ESP32 room node

1. Flash the release binary for the board (`esptool.py write_flash 0x0 pa-node-esp32-<board>.bin`
   or the web flasher linked in the release).
2. With the owner's hotspot on, open the hub setup page. Expected: the node appears as
   `kind: esp32`; set its room name; it joins the venue network with the others.
3. Play a test sound. Expected: audible from the DAC output in sync with a Pi node.

## E. Venue setup rehearsal (User Story 3, SC-002)

Start a timer. Hub and all nodes unplugged; phone hotspot on with 2.4 GHz compatibility enabled.

1. Plug everything in near the hub. Expected within 2 min: setup page over the hotspot lists
   every node as `discovered`.
2. Enter the venue SSID and password once. Expected: every node turns `provisioned`, then the hub
   reconnects and the page reloads on the venue network (the page tells you to switch the phone).
3. Carry nodes to their rooms and plug them in. Expected: each room online within 30 s.
4. Press "test sound". Expected: chime in every room. Stop the timer: under 15 min for 7 rooms.
5. Enter a wrong password on purpose (fresh node). Expected: the node shows `failed` with
   `auth_failed` and is still listed, and a corrected entry succeeds.

## F. Game-session scenarios (User Stories 1 and 2, SC-001, SC-003, SC-004)

1. Hand a new person the PIN and the QR code. Expected: first message within 1 min (SC-003).
2. Send a message; with a stopwatch, measure press-send to first sound in the farthest room.
   Expected: under 5 s (SC-001).
3. Two phones press send within a second of each other. Expected: both play in full, one after
   the other, never mixed.
4. Change chime and filter; send. Expected: new combination; a message that was already queued
   keeps the old one.
5. Record 25 s. Expected: rejected with "too long"; record nothing: rejected with "empty".
6. Unplug one node mid-session; send. Expected: other rooms play; the sender sees the missed
   room name; plug it back: online again without intervention.
7. Keep a log over a 4 h session (the hub writes `messages.log` with `missed_rooms`).
   Expected: 99 % of messages heard in every online room (SC-004).

## G. Sonos and Google Cast (FR-009 SHOULD)

With a Sonos or Cast speaker on the venue network: Expected: it appears in the rooms list with
`kind: sonos|cast`, plays each message about a second off the Snapcast rooms, and can be muted
or volume-adjusted from the rooms page.
