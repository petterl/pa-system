# Implementation Plan: Portable Multi-Room PA System

**Branch**: `001-portable-pa-system` | **Date**: 2026-12-01 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/001-portable-pa-system/spec.md`

## Summary

A game master records a message of at most 20 seconds in a web app served by a Raspberry Pi hub.
The hub validates the upload, renders chime plus filtered message with ffmpeg, and streams the
result through a Snapcast server to Snapcast clients on Raspberry Pi and ESP32 room nodes, which
play it simultaneously through Bluetooth or wired speakers; Sonos and Google Cast speakers are
triggered by URL as best-effort extra rooms. Room status comes from the Snapcast control API.
Venue Wi-Fi is provisioned once from the hub's setup page, using the owner's phone hotspot as a
bootstrap network. All technology choices and their alternatives are in [research.md](research.md).

## Technical Context

**Language/Version**: Python 3.13 (hub service, Pi node agent) managed by `uv`; C with ESP-IDF
v5.x (ESP32 node, thin layer over the existing ESP32 Snapcast client); JavaScript ES2020 without a
build step (phone web app); Bash (install scripts)

**Primary Dependencies**: Snapcast (snapserver on the hub, snapclient on Pi nodes, ESP32 port on
ESP32 nodes), ffmpeg/ffprobe, FastAPI + uvicorn, python-snapcast, SoCo, pychromecast, PyYAML,
NetworkManager (`nmcli`), BlueZ + PipeWire (`bluetoothctl`, pipewire-pulse), Caddy or acme.sh for
the certificate (research D4)

**Storage**: Files on the hub: `state.json` (theme, room names, latency offsets, volumes),
`assets/chimes/*.wav`, `assets/filters/*.yaml`, last 50 messages on disk. No database.

**Testing**: pytest (unit, and system tests that run snapserver plus `snapclient --player file`
in CI), ESP-IDF Unity host tests for the ESP32 provisioning layer, Docker run of the node install
script for idempotency, hardware checklist in [quickstart.md](quickstart.md)

**Target Platform**: Hub: Raspberry Pi 4 or 5, Raspberry Pi OS Lite 64-bit. Pi nodes: Raspberry
Pi 1, 2, 4, 5 on Raspberry Pi OS Lite (32-bit for Pi 1 and 2; USB Wi-Fi and Bluetooth dongles on
Pi 1 and 2). ESP32 nodes: ESP32, ESP32-S2 or ESP32-S3 with an I2S DAC or amplifier. Phones: current
mobile Safari and Chrome for Android.

**Project Type**: Multi-component embedded system: one hub service with a static web client, one
Pi node image/install script, one ESP32 firmware project, shared audio assets

**Performance Goals**: Message starts in all rooms within 5 s of pressing send (SC-001; budget:
upload ≤ 1 s, render ≤ 2 s on a Pi 4, Snapcast end-to-end buffer 1 s). Room-to-room offset ≤ 50 ms
between Snapcast nodes after calibration; Sonos and Cast within about 1 s. Venue setup for 7 rooms
under 15 min (SC-002). First message by a new game master within 1 min (SC-003). 99 % of messages
heard in every online room over 4 h (SC-004).

**Constraints**: Venue Wi-Fi only, the system creates no network (Constitution I); venue network
must allow device-to-device traffic and multicast (Snapcast discovery, mDNS, Sonos and Cast
discovery); 2.4 GHz for ESP32 and USB dongles; mains power; no cloud dependency at runtime except
public DNS resolution for the hub hostname, with a self-signed fallback; messages at most 20 s;
single shared PIN, no encryption between nodes (constitution Security Scope)

**Scale/Scope**: At least 7 rooms, up to about 10 game masters, sessions of 4 h with hundreds of
messages, one hub, one audio stream

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Pre-research | Post-design |
|-----------|------|--------------|-------------|
| I. Portable and Self-Contained | No home infrastructure, no cloud the system cannot do without, no own hotspot, venue settings provisioned at runtime | PASS. Bootstrap network is the owner's phone hotspot, not a system device (research D6, open question Q3). DNS-01 certificate is optional with a documented offline fallback (D4). | PASS |
| II. Use What Exists | Established components for streaming, sync and speaker integration; custom code only where nothing fits, with justification | PASS. Snapcast (sync, status), ffmpeg (audio), SoCo and pychromecast (speakers), NetworkManager and BlueZ (networking, Bluetooth), existing ESP32 firmware. Custom code is limited to: paced pipe writer and FIFO queue (no component feeds a pipe from a queue), node provisioning endpoint and Wi-Fi switch (no Pi and ESP32 common provisioning exists without BLE or an app, D6), Bluetooth reconnect supervisor (BlueZ does not reconnect on its own), web app, API. | PASS |
| III. Justified Technology Choices | Languages, frameworks and devices stated with alternatives, within the available hardware | PASS. research.md D1 to D10 each list alternatives. Pi 1/2 need dongles; ESP32 output is wired (D2). | PASS |
| IV. Reproducible Nodes | Any node rebuildable without manual configuration via image or single script | PASS. `deploy/install-hub.sh`, `nodes/pi/install-node.sh` (idempotent, tested in Docker), prebuilt ESP32 binaries per board with web flashing. Per-node config is one YAML file (room name, speaker MAC) generated at install. | PASS |
| V. Tested at Both Levels (NON-NEGOTIABLE) | Unit tests and system tests for every feature | PASS. research D10: pytest unit suites; CI system test with real snapserver and `file` players covering US1, queuing, and offline-room reporting; hardware checklist for Bluetooth, ESP32, Sonos, Cast and provisioning. | PASS |
| VI. Simplicity | Simplest thing that meets the spec; every message to every room; no accounts or roles | PASS. One stream, one FIFO queue, no database, one PIN, no roles (the setup page is behind the same PIN; see assumption below). | PASS |
| Security Scope | PIN only; no hardening between nodes | PASS. HTTPS exists only because browsers require it for the microphone, not as hardening; node endpoints are plain HTTP without auth on the LAN. | PASS |
| Development Workflow | English; Spec Kit flow; constitution check in the plan | PASS | PASS |

No violations, so Complexity Tracking is empty.

**Assumption added during planning**: the owner's setup page uses the same PIN as game masters
(Constitution VI); if the owner later wants a separate owner PIN, it is a one-line change in the
session handling.

## Project Structure

### Documentation (this feature)

```text
specs/001-portable-pa-system/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
│   ├── hub-api.md       # Phone web app and setup page HTTP API
│   ├── node-contract.md # What every room node must implement, incl. provisioning
│   └── filter-definition.md  # Filter YAML and chime asset conventions
├── checklists/
│   └── requirements.md
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
hub/                            # Python service + static web client (runs on the hub Pi)
├── pyproject.toml
├── src/pa_hub/
│   ├── main.py                 # FastAPI app factory, startup (asset scan, snapserver connect)
│   ├── api/                    # routes: session, messages, theme, rooms, setup, media
│   ├── audio/                  # validate.py (ffprobe), render.py (ffmpeg), filters.py (YAML), chimes.py
│   ├── playback/               # queue.py (FIFO + state machine), pipe_writer.py (paced writer)
│   ├── outputs/                # snapcast.py (control API, rooms), sonos.py, cast.py
│   ├── provisioning/           # discovery.py (mDNS + snapcast), wifi.py (push creds, nmcli on hub)
│   ├── state.py                # state.json load/save
│   └── config.py
├── web/                        # index.html, app.js, styles.css, manifest.webmanifest
└── tests/
    ├── unit/
    ├── system/                 # snapserver + snapclient file players + hub
    └── fixtures/               # short audio clips, filter YAMLs

nodes/
├── pi/
│   ├── install-node.sh         # idempotent: packages, snapclient, pipewire, node agent, units
│   ├── pa_node_agent.py        # provisioning endpoint, mDNS advert, Bluetooth supervisor
│   ├── systemd/                # pa-node-agent.service, snapclient drop-in
│   ├── node.yaml.example       # room name, speaker MAC, bootstrap network
│   └── tests/                  # unit tests for the agent (pytest)
└── esp32/
    ├── CMakeLists.txt, main/   # provisioning endpoint + NVS room name, over the snapclient submodule
    ├── components/snapclient   # git submodule, pinned
    ├── sdkconfig.defaults.<board>
    └── test/                   # Unity host tests

assets/
├── chimes/                     # *.wav
└── filters/                    # *.yaml (old-ferry-pa.yaml, clean.yaml)

deploy/
├── install-hub.sh              # idempotent: snapserver, ffmpeg, uv, pa-hub, Caddy, units
├── snapserver.conf
└── Caddyfile.example

docs/                           # owner handbook: setup at a venue, pairing speakers, flashing
.github/workflows/ci.yml        # unit + system tests, ESP32 build, install-script Docker run
```

**Structure Decision**: One repository with three deployable parts (`hub/`, `nodes/pi/`,
`nodes/esp32/`) plus shared `assets/`. The hub is a single Python package with the web client as
static files beside it, so the API and client ship together. Node code is kept deliberately small
and separate because it runs on different hardware with different toolchains. The structure is
expanded by `/speckit-tasks`; empty directories above are not created until a task needs them.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

None.
