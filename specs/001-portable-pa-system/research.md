# Research: Portable Multi-Room PA System

**Feature**: `specs/001-portable-pa-system/spec.md` | **Date**: 2026-12-01

Phase 0 output. Every open choice from the Technical Context is resolved here as a decision with
rationale and alternatives, per Constitution III (Justified Technology Choices) and II (Use What
Exists). Facts marked **verified** were read from the linked project documentation during
planning; facts marked **unverified** come from prior knowledge or could not be fetched and are
covered by a spike (see "Spikes" at the end).

## Decisions

### D1. Multi-room synchronised playback: Snapcast

**Decision**: One Snapcast server on the hub; every Pi and ESP32 room node runs a Snapcast client.
The hub feeds rendered audio into a named-pipe stream (`pipe:///run/pa-hub/snapfifo`, 48 kHz,
16-bit, stereo, PCM codec). Per-room speaker latency is compensated with Snapcast's per-client
latency setting.

**Rationale** (FR-010, Constitution II): Snapcast is a widely used open-source multi-room audio
system whose sole purpose is sample-accurate synchronous playback over a LAN. Verified from its
documentation: clients stay in sync by inserting or dropping single samples, with typical deviation
"below 0.2 ms"; the control API (`Server.GetStatus`, JSON-RPC over TCP 1705 or HTTP/WebSocket 1780)
reports every client with a `connected` flag, `host`, `id` and `lastSeen`, which gives FR-014
("which rooms are online") for free; `Client.SetLatency` sets a per-client offset; a `file` player
(`--player file:filename=...`) exists, which makes hardware-free system tests possible. Packages
exist in Debian and Raspberry Pi OS. A community ESP32 port exists (D5).

**Alternatives considered**:
- *Scheduled local playback* (hub distributes the rendered clip, nodes play at an agreed NTP time).
  Robust against Wi-Fi hiccups and trivial on ESP32, but it is a custom synchronisation mechanism,
  which FR-010 and Constitution II reject when an established solution fits.
- *PulseAudio/PipeWire RTP network streaming*: no clock recovery, drifts over Wi-Fi.
- *AirPlay 2 (shairport-sync) / Sonos groups / Cast groups*: each covers only its own ecosystem and
  none drives Bluetooth speakers from a Pi.
- *Bluetooth broadcast (LE Audio Auracast)*: no consumer speaker support in the available hardware.

**Open point covered by spike S1**: the documentation describes idle handling (`send_silence`,
`idle_threshold`) for ALSA and JACK sources only, not for the pipe source, and does not say what
clients do while a stream is idle. The hub therefore keeps the pipe continuously fed with
silence between messages (D7), which also stops Bluetooth speakers from sleeping.

### D2. Device roles

**Decision**:

| Role | Hardware | Software |
|------|----------|----------|
| Hub | Raspberry Pi 4 or 5 (64-bit Raspberry Pi OS Lite) | snapserver, pa-hub (Python), ffmpeg, phone web app. The hub also runs a snapclient so its own room needs no extra node. |
| Pi room node | Raspberry Pi 1, 2, 4, 5 (Pi 1 and 2 need a USB Wi-Fi dongle and a USB Bluetooth dongle; 32-bit OS on Pi 1 and 2) | snapclient with the `pulse` player over pipewire-pulse, BlueZ for the Bluetooth speaker, a small node agent for provisioning and reconnect. |
| ESP32 room node | ESP32 or ESP32-S2/S3 module with an I2S DAC or amplifier board (MAX98357A, PCM5102A or an ESP32 audio board) | ESP32 Snapcast client firmware, wired output to a speaker or to the AUX input of a Bluetooth speaker. |
| Networked speaker | Sonos or Google Cast device already at the venue | Driven from the hub, no node software (D8). |

**Rationale**: The hub needs the most CPU (ffmpeg rendering, snapserver, web app) so it takes the
newest Pi. Snapcast clients are light enough for a Pi 1. ESP32 nodes are cheap, silent and boot in
seconds, which helps the 15-minute setup target (SC-002).

**Consequence for FR-009** (each room MUST be able to use a Bluetooth speaker): verified from the
ESP32 Snapcast client README, that firmware outputs only to I2S DACs; it has no Bluetooth A2DP
output. Bluetooth-speaker rooms therefore need a Pi node. ESP32 nodes serve rooms where a wired
speaker, or the AUX input of a Bluetooth speaker, is acceptable. With one Pi as hub plus its own
room, the listed hardware gives four Bluetooth-capable rooms; reaching seven Bluetooth rooms needs
three more Pis (a Pi Zero 2 W has built-in Wi-Fi and Bluetooth) or wired output in those rooms.
This is raised as open question Q1 for the owner.

**Alternatives considered**:
- *ESP32 as Bluetooth A2DP source*: only the original ESP32 has Bluetooth Classic; streaming over
  Wi-Fi while transmitting A2DP shares one radio and is known for dropouts, and no existing
  Snapcast firmware offers it. Writing it would be custom audio plumbing on a microcontroller:
  rejected.
- *All rooms on Pis*: simplest software-wise, but the owner has more ESP32s than Pis.

### D3. Phone to hub: web app served by the hub over the venue Wi-Fi

**Decision**: A single-page web app (plain HTML, CSS and JavaScript, no build step) served by the
hub. The browser records with `MediaRecorder`, uploads the clip with `fetch`, and polls a status
endpoint. Game masters reach it by scanning a QR code shown on the hub's setup page or by typing
the hub address. A PIN unlocks sending and theme changes (FR-011).

**Rationale**: No app store, no installation, works on any phone, and the whole client is a few
hundred lines next to the hub (Constitution VI). Record-then-send (FR-002) maps directly to
`MediaRecorder` plus one upload.

**Alternatives considered**:
- *Native iOS and Android apps*: two codebases, signing and distribution for every game master's
  phone; nothing in the spec needs native capabilities.
- *Chat-bot voice messages (Telegram, Signal)*: excellent UX, but the system would not work without
  the vendor's cloud, which Constitution I forbids as a hard dependency.
- *Bluetooth from phone to hub*: no browser API on iOS, and range limits it to the hub's room.

**Constraint and mitigation (unverified, spike S2)**: browsers require a secure context (HTTPS or
`localhost`) for microphone access, and a plain `http://` LAN address does not qualify. Mobile
Safari supports `MediaRecorder` (producing `audio/mp4`) and Chrome on Android produces
`audio/webm` with Opus; the hub decodes both with ffmpeg. Serving HTTPS on a LAN without per-phone
certificate warnings needs a real certificate, which leads to D4.

### D4. HTTPS for the hub: real certificate for a fixed hostname, DNS-01 issuance

**Decision**: The hub serves the web app at a fixed hostname under a domain the owner controls
(for example `pa.<owner-domain>`). A certificate is obtained with the ACME DNS-01 challenge through
the DNS provider's API (Caddy or acme.sh, both open source, both support common providers) and
renewed whenever the hub has internet access; certificates are valid for 90 days so an offline
venue is not a problem. During venue setup the hub updates the hostname's A record to its venue
LAN address, so phones on the venue Wi-Fi resolve the name through public DNS and get a trusted
HTTPS connection. The hub also advertises `pa-hub.local` over mDNS for direct access.

**Rationale**: The only path that satisfies SC-003 (a new game master sends within one minute with
nothing but the PIN) on iPhones, which cannot install a browser flag or a Web Bluetooth client.
Internet access at venues is "usually available" (spec assumption); the dependency is on DNS
resolution at the venue, not on any service of ours.

**Alternatives considered**:
- *Self-signed certificate trusted once per phone*: works offline, but installing and trusting a
  profile on iOS takes several steps per game master; kept as the documented fallback for venues
  without internet.
- *Plain HTTP with `<input type="file" capture>`*: avoids the secure-context rule but iOS offers no
  direct recording from a file input.
- *Native app*: see D3.

**Open question Q2** for the owner: a domain and a DNS provider with an API are required.

### D5. ESP32 node firmware: existing Snapcast client, forked for provisioning

**Decision**: Use the ESP32 Snapcast client (CarlosDerSeher/snapclient, ESP-IDF v5.x, verified to
support ESP32 and ESP32-S2 with an S3 configuration present, buffering up to 758 ms on WROOM
modules, I2S DACs including MAX98357, PCM5102A, PCM51xx, TAS5805M and the Espressif audio boards).
Build it as a pinned Git submodule with a thin project layer adding the node provisioning endpoint
from D6 and a room name in NVS. Prebuilt binaries per board are published with each release so a
node can be reflashed from a browser without a toolchain (Constitution IV).

**Rationale**: Nothing else gives ESP32 synchronous playback against the same server as the Pi
nodes. The firmware's own Wi-Fi setup is `menuconfig` or Improv over serial, which needs a laptop
and a cable per node at every venue, so the provisioning layer in D6 is added.

**Alternatives considered**: ESPHome media player (no Snapcast, no sync); custom ESP-IDF audio
player with scheduled playback (custom sync, rejected in D1).

### D6. Venue Wi-Fi provisioning: the owner's phone hotspot as bootstrap network

**Decision**: Every device (hub, Pi nodes, ESP32 nodes) stores one *bootstrap* network at install
time: the owner's phone hotspot. It is not venue-specific, so storing it does not violate
Constitution I. At a new venue:

1. The owner enables the phone hotspot. Hub and nodes, knowing no venue network, join it.
2. The owner opens the hub's setup page over the hotspot and enters the venue SSID and password once.
3. The hub discovers nodes on the hotspot (mDNS `_pa-node._tcp`, plus the Snapcast client list),
   pushes the credentials to each node over a small HTTP endpoint, waits for each to confirm,
   then joins the venue network itself.
4. The owner switches the phone to the venue Wi-Fi. The setup page shows every room coming online
   and offers a test sound (User Story 3, scenario 2).

Nodes store the venue network with higher priority than the bootstrap network and keep both, so a
revisited venue needs no setup and the hotspot is only ever a fallback. Wrong credentials leave the
node on the hotspot and visible in the setup page with an error, which gives the "clear way to
retry" the edge case asks for. Nothing in the system creates a network.

**Rationale**: Zero Bluetooth code, no app, works from any phone, and the "enter once, everything
connects" flow of User Story 3 falls out naturally. Pi side is NetworkManager (`nmcli`) which
Raspberry Pi OS uses since Bookworm (unverified here, spike S6); ESP32 side is the standard
Wi-Fi station API with NVS storage.

**Alternatives considered**:
- *Improv Wi-Fi over BLE*: an open standard with a C++ device SDK (verified, used by ESPHome), but
  the only client is Web Bluetooth, which the SDK states does not work on iOS; and no Linux or
  Python device-side implementation exists, so the Pi nodes would need a custom GATT server on
  bluezero, which describes itself as early-stage. Hub-as-BLE-central with bleak was also
  considered; it still needs the Pi-side peripheral. Kept as the fallback design if the hotspot
  approach fails spike S6.
- *Espressif's BLE provisioning with the official apps*: first-party for ESP32 only; the Pi nodes
  would need a protocomm implementation.
- *USB stick with credentials*: works for Pis, impossible for ESP32 without USB host.
- *Ethernet to the venue router*: fine for the hub where a port exists, useless for nodes in other
  rooms. Supported as an optional path for the hub only.
- *Editing files on the SD card*: explicitly excluded by User Story 3.

**Known risks (spike S6)**: iPhone hotspots default to 5 GHz unless "Maximise Compatibility" is on,
and ESP32 and USB dongles are 2.4 GHz only; phone hotspots cap the number of clients, so nodes
disconnect from the hotspot as soon as they have venue credentials, and the setup page provisions
in waves if needed.

### D7. Audio pipeline: ffmpeg filter graphs defined as data

**Decision**: The hub renders each message with one ffmpeg invocation: decode the upload, apply the
active filter's `filter_complex` graph, concatenate the chime in front, resample to 48 kHz 16-bit
stereo, write a WAV. A filter is a YAML file holding a name, description and an ffmpeg filter
graph (`contracts/filter-definition.md`); a chime is an audio file in `assets/chimes/`. Adding a
filter or chime is adding a file (FR-006), with a dry-run render at hub start to catch mistakes.
The "old ferry PA" filter is a band-pass around the telephone band, heavy compression, light slap
echo and a pink-noise bed, tuned by ear during implementation.

A paced writer thread feeds the Snapcast pipe at wall-clock speed: the rendered clip when a
message plays, silence otherwise (see D1). Messages are strictly FIFO, one at a time.

**Rationale**: ffmpeg is the most established audio toolbox available, its filter graphs are plain
strings, and every current browser upload format decodes with it. No DSP code is written.

**Alternatives considered**: SoX (similar, less maintained, fewer decoders); Spotify pedalboard
(Python DSP, would make each filter code rather than data); GStreamer (heavier, no gain).

### D8. Sonos and Google Cast: hub-triggered URL playback, best-effort timing

**Decision**: The hub serves the rendered clip at `/media/<id>.wav`. For each Sonos zone it calls
SoCo `play_uri` (verified: LAN discovery via `discover()`, `play_uri(url)`); for each Cast device
it calls pychromecast `media_controller.play_media` (verified: discovery via `CastBrowser`,
`play_media(url, mime)`). These outputs are triggered a configurable lead time (default 500 ms)
before the Snapcast stream starts, because they buffer on their own and cannot join the Snapcast
clock. They count as rooms for status and "missed room" reporting.

**Rationale**: FR-009 makes these a SHOULD; a loosely synchronised message in a Sonos room is far
better than none, and both libraries are mature.

**Alternatives considered**: Running a Snapcast client on those speakers is impossible; making
Snapcast output to AirPlay/Cast would be custom and no better timed.

**Note**: the pychromecast README currently states Python 3.14+. The hub pins a release that
supports its Python (D9) or runs on 3.14 through `uv`; decided at implementation.

### D9. Hub language and stack: Python 3.13 with FastAPI

**Decision**: Python 3.13 managed by `uv` (works on arm64 Raspberry Pi OS regardless of the system
Python), FastAPI plus uvicorn for the API and static files, `python-snapcast` for the Snapcast
control API (verified: async client exposing clients, volume and callbacks), SoCo, pychromecast,
PyYAML, and `ffmpeg`/`ffprobe` as subprocesses. Pi node agent: a small Python program using the
standard library's `http.server` and `subprocess` (`nmcli`, `bluetoothctl`), so a node needs no
extra packages. Install scripts in Bash.

**Rationale**: Every integration library we need is Python-first (Snapcast control, Sonos, Cast),
Raspberry Pi OS ships Python, and the test tooling (pytest) is mature. The web client has no
framework because it is one page.

**Alternatives considered**: Node.js (fine, but no Sonos/Cast/Snapcast libraries of the same
maturity); Go (single binary is attractive on a Pi, but would mean reimplementing those
integrations); Rust (same, with higher cost).

### D10. Testing strategy (Constitution V)

**Decision**:
- *Unit* (pytest, runs anywhere with ffmpeg installed): upload validation, filter YAML loading and
  dry-run rendering on fixture audio, FIFO queue behaviour, theme persistence, Snapcast status
  mapping to rooms, provisioning state machine, API routes via the FastAPI test client. ESP32
  project layer: ESP-IDF Unity tests for the provisioning endpoint parsing, run on the host.
- *System* (pytest, CI on Ubuntu with `snapserver`, `snapclient`, `ffmpeg` from apt): start
  snapserver with the pipe stream, start two `snapclient --player file` instances, start the hub,
  post a recording through the real API, assert both output files contain the chime followed by
  audio within 5 s (SC-001), assert queuing order for two concurrent posts, assert a node that is
  stopped is reported offline and listed as missed (FR-014, edge case).
- *Hardware checklist* (`quickstart.md`): executed on real nodes before an event; not automated.

**Rationale**: Snapcast's `file` player is what makes the end-to-end flow testable in CI without
hardware.

## Verified facts used above

| Fact | Source |
|------|--------|
| Snapcast stream sources include `pipe`, `file`, `tcp`, `alsa`, `meta`; `send_silence`/`idle_threshold` documented for ALSA and JACK only | badaix/snapcast `doc/configuration.md` |
| snapclient players: `alsa`, `pulse`, `file` (`filename=`, `mode=w|a`), others per platform; `--player <name>:?` lists options | badaix/snapcast README |
| JSON-RPC: `Server.GetStatus`, `Client.SetLatency`, `Client.SetVolume`, `Client.SetName`, `Client.OnConnect`/`OnDisconnect`; client fields `connected`, `host`, `id`, `lastSeen`; TCP 1705, HTTP/WS 1780 | badaix/snapcast `doc/json_rpc_api/control.md` |
| Sync deviation "typically below 0.2 ms"; alsa player `buffer_time` default 80 ms, pulse 100 ms | badaix/snapcast README |
| ESP32 snapclient: ESP32 or ESP32-S2 plus I2S DAC, S3 config present, ESP-IDF v5.x, I2S DAC list, Improv over serial or menuconfig for Wi-Fi, no Bluetooth output | CarlosDerSeher/snapclient README |
| Improv Wi-Fi C++ SDK (Apache-2.0) used by ESPHome; JS SDK needs Web Bluetooth, "No iOS devices are supported" | improv-wifi/sdk-cpp, improv-wifi/sdk-ble-js |
| python-snapcast: async control client with clients, volume, callbacks | happyleavesaoc/python-snapcast |
| SoCo: `discover()`, `play_uri(url)`, Python 3.8+ | SoCo/SoCo |
| pychromecast: `CastBrowser`, `media_controller.play_media(url, mime)`, mDNS on the same subnet, README states Python 3.14+ | home-assistant-libs/pychromecast |
| bleak: BLE central on BlueZ 5.55+; bluezero: GATT peripheral on BlueZ, self-described early stage | hbldh/bleak, ukBaz/python-bluezero |

## Unverified assumptions (prior knowledge, not fetched during planning)

- Mobile Safari supports `MediaRecorder` (since iOS 14.5) and produces `audio/mp4`; Chrome on
  Android produces `audio/webm;codecs=opus`. Microphone access needs a secure context.
- Raspberry Pi OS Bookworm and later use NetworkManager; `nmcli` adds and prioritises networks.
- Debian and Raspberry Pi OS ship `snapclient` and `snapserver` for armhf and arm64, including the
  armv6 build used on Pi 1.
- Snapcast's `latency` is in milliseconds.
- Sonos and Cast devices play a WAV URL served from the LAN.

## Spikes (first tasks of the implementation, each a day or less)

| Id | Question | Exit criterion |
|----|----------|----------------|
| S1 | Does the pipe stream stay "playing" when fed silence, and do `pulse`-player clients keep the Bluetooth speaker awake? | Two Pi nodes play a message in sync after 10 minutes of silence |
| S2 | Does recording and upload work from mobile Safari and Android Chrome against the hub over HTTPS with a DNS-01 certificate? Does the self-signed fallback work? | A message recorded on each phone type plays in a room |
| S3 | Does the ESP32 snapclient build and play on the owner's actual ESP32 boards and DAC? | One ESP32 node plays in sync with one Pi node |
| S4 | Is a Pi 1 with USB Wi-Fi and Bluetooth dongles a viable node? | Pi 1 plays a 20 s message without dropouts; otherwise Pi 1 is demoted to hub-room duty |
| S5 | What latency offsets do the owner's Bluetooth speakers need, and are they stable across reconnects? | Offsets recorded in `state.json`, drift under 50 ms across three reconnects |
| S6 | Does the hotspot bootstrap flow work with the owner's phone (2.4 GHz, client limit, auto-visibility) for the hub plus six nodes? | Seven devices provisioned to a fresh network in under 15 minutes (SC-002) |

If S6 fails, D6 falls back to Improv Wi-Fi over BLE with the hub as central and a Python GATT
peripheral on the Pi nodes; the node contract is written so that only the transport changes.

## Open questions for the owner (answers do not block tasks)

- **Q1** (FR-009 vs hardware): Are wired or AUX-connected speakers acceptable in ESP32 rooms, or
  should more Pis (for example Pi Zero 2 W) be bought so every room can use Bluetooth?
- **Q2** (D4): Is there a domain and a DNS provider with an API (Cloudflare, deSEC, Route 53, ...)
  that the hub may use for its hostname and certificate? If not, the self-signed fallback becomes
  the primary path and SC-003 will not hold for first-time iPhone users.
- **Q3** (D6): Is the owner's phone hotspot acceptable as the bootstrap network? The plan reads
  the "no own hotspot" rule as applying to the system's devices, not to the owner's phone.
