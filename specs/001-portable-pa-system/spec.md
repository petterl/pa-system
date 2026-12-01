# Feature Specification: Portable Multi-Room PA System

**Feature Branch**: `001-portable-pa-system`

**Created**: 2026-12-01

**Status**: Draft

**Input**: User description: "A self-contained, portable public-address system for game sessions. A game master records a short voice message on a phone; the system prepends a themed chime, applies a selectable audio filter, and plays the result in all rooms at once."

## Summary

A self-contained, portable public-address system for game sessions. A game master records a short voice message on a phone; the system prepends a themed chime, applies a selectable audio filter (for example an "old ferry PA" sound), and plays the result in all rooms at once through Bluetooth speakers and, where available, networked speakers such as Sonos or Google Cast. The system is packed up and set up again at different venues.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Broadcast a recorded message (Priority: P1)

A game master records a message on their phone and sends it. Shortly after, every room hears the chime followed by the filtered message.

**Why this priority**: This is the core value of the system; nothing else matters without it.

**Independent Test**: With at least two rooms set up, record and send a message from a phone and confirm both rooms play the chime and the message.

**Acceptance Scenarios**:

1. **Given** the system is running and all room nodes are online, **When** a game master records and sends a message, **Then** every room plays the selected chime followed by the filtered message.
2. **Given** a message is playing, **When** another game master sends a new message, **Then** the new message is queued and played after the current one finishes.

---

### User Story 2 - Choose theme: chime and filter (Priority: P2)

Before or during a session, a game master selects which chime and which audio filter to use, to match the theme of the event.

**Why this priority**: The themed sound is what makes the system fun, but a default theme is enough for a first version.

**Independent Test**: Change the chime and filter, send a message, and confirm the new chime and filter are heard.

**Acceptance Scenarios**:

1. **Given** several chimes and filters are available, **When** a game master selects a chime and a filter, **Then** all subsequent messages use that combination until it is changed.
2. **Given** a fresh installation, **When** no selection has been made, **Then** a default chime and the "old ferry PA" filter are used.

---

### User Story 3 - Set up at a new venue (Priority: P2)

The owner arrives at a venue, plugs in the nodes in each room, and provides the venue's Wi-Fi name and password once, so all parts of the system can connect.

**Why this priority**: Portability is a hard requirement; setup must be quick without reflashing devices.

**Independent Test**: Move the system to a network it has never seen, provision credentials, and confirm all nodes come online and play a test message.

**Acceptance Scenarios**:

1. **Given** nodes that do not know the local network, **When** the owner provides an SSID and password through a simple setup flow, **Then** every node joins the network without reflashing or editing files.
2. **Given** a node is plugged in, **When** setup completes, **Then** the owner can see which rooms are online and play a test sound in all of them.

---

### User Story 4 - Create new filters (Priority: P3)

The owner adds new audio filters over time without rewriting the system.

**Why this priority**: Nice for future themes but not needed for first use.

**Independent Test**: Add a new filter definition, select it, and confirm messages are processed with it.

**Acceptance Scenarios**:

1. **Given** a new filter definition has been added, **When** a game master selects it and sends a message, **Then** the message is played with the new filter applied, in every room.

---

### Edge Cases

- A room node or speaker goes offline during a session: the remaining rooms still play the message, and the game master can see which room was missed.
- A Bluetooth speaker disconnects or goes to sleep: the system tries to reconnect automatically.
- Two game masters send messages at the same moment: both are played in order, not mixed together.
- The venue Wi-Fi is unavailable or credentials are wrong: the system gives a clear way to retry setup. The system does not create its own fallback network.
- A recording is empty or longer than 20 seconds: the system rejects it with a clear message to the sender.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Game masters MUST be able to record a voice message on a phone and send it to the system.
- **FR-002**: Real-time live audio is NOT required; record-then-send is sufficient. Messages MUST be at most 20 seconds long.
- **FR-003**: Every message MUST be preceded by a chime.
- **FR-004**: The system MUST offer several selectable chimes to fit different themes.
- **FR-005**: The system MUST apply a selectable audio filter to every message; an "old ferry PA" filter MUST be included.
- **FR-006**: The owner MUST be able to add new chimes and filters over time.
- **FR-007**: Every message MUST play in all rooms; per-room targeting is out of scope.
- **FR-008**: The system MUST support at least 7 rooms.
- **FR-009**: Each room MUST be able to output through a Bluetooth speaker; Sonos and Google Cast speakers SHOULD be supported where available.
- **FR-010**: Playback across rooms MUST be as tightly synchronised as possible, using established, well-known synchronisation protocols rather than a custom mechanism.
- **FR-011**: Multiple game masters MUST be able to send messages; access control MUST be simple, for example a shared PIN or password.
- **FR-012**: The system MUST be portable and fully independent of any home infrastructure (for example Home Assistant).
- **FR-013**: The system MUST provide a way to provision Wi-Fi SSID and password to all nodes at a new venue without reflashing.
- **FR-014**: Game masters MUST be able to see which rooms are online.

### Key Entities

- **Message**: a recorded voice clip, its sender, and the time it was sent.
- **Chime**: a short audio clip played before each message.
- **Filter**: an audio effect applied to a message, such as the ferry PA sound.
- **Theme**: the active combination of chime and filter.
- **Room node**: a device in a room that plays audio to one or more speakers.
- **Game master**: a person allowed to send messages and change the theme.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: From pressing send on the phone, the message starts playing in all rooms within 5 seconds.
- **SC-002**: Setting up the system at a new venue with 7 rooms takes less than 15 minutes.
- **SC-003**: A new game master can send their first message within 1 minute without instructions beyond the PIN.
- **SC-004**: During a 4-hour session, at least 99% of messages are heard in every online room.

## Assumptions

- Mains power is available in every room; battery operation is not required.
- Internet access is usually available at venues, but the local Wi-Fi network differs between venues. The system always uses the existing venue Wi-Fi; no Raspberry Pi acts as a hotspot.
- Available hardware: Raspberry Pi 1, 2, 4 and 5, and a range of ESP32 variants. The plan should decide which device plays which role.
- How the phone, Raspberry Pis and ESP32s communicate (Wi-Fi, Bluetooth, app or web page) is deliberately left open. The planning phase MUST compare the options with their pros and cons.
- No numeric synchronisation tolerance is specified for FR-010; the plan selects the synchronisation protocol and states the tolerance it achieves.
- The "owner" is the person who sets up and maintains the system; the owner is also a game master.
