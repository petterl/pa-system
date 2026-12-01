# Portable PA System Constitution

These principles apply to every feature, plan and task in this project. Where a
plan conflicts with them, the constitution wins.

## Core Principles

### I. Portable and Self-Contained

The system MUST run without any dependency on home infrastructure (such as Home
Assistant) or cloud services it cannot do without. It uses the existing Wi-Fi at
the venue and never runs its own hotspot. Venue-specific settings, such as Wi-Fi
credentials, are provisioned at runtime and never hard-coded.

### II. Use What Exists

Prefer established, well-known protocols and open-source components over custom
solutions, especially for audio streaming, multi-room synchronisation, and
speaker integration (Bluetooth, Sonos, Google Cast). Custom code is written only
where no suitable existing solution fits, and the plan MUST say why.

### III. Justified Technology Choices

There is no fixed language or framework. Each plan MUST state which languages,
frameworks and devices it uses and why, weighing alternatives with their pros
and cons. Choices MUST work within the available hardware: Raspberry Pi 1, 2, 4
and 5, and various ESP32 boards.

### IV. Reproducible Nodes

Any node MUST be rebuildable from scratch without manual configuration, using
either a prebuilt disk image or a single install script. Losing an SD card or a
device during an event MUST never require hand-tuning to recover.

### V. Tested at Both Levels (NON-NEGOTIABLE)

Every feature MUST have automated tests at unit level (for example audio
filters, chime handling, message queue) and at system level (a message sent from
a phone is played in all rooms). Tests are written alongside the code, and a
feature is not done until both levels pass.

### VI. Simplicity

Build the simplest thing that meets the spec. Every message goes to every room;
no per-room routing, user accounts or roles beyond what the spec asks for.

## Security Scope

This is a hobby system for game sessions on a trusted local network. Access
control is a simple shared PIN for game masters. Encrypted traffic between
nodes, signed updates and similar hardening are explicitly out of scope and MUST
NOT be added unless the spec changes.

## Development Workflow

- Specs, plans, documentation and code are written in English.
- Work follows the Spec Kit flow: specify, plan, tasks, implement.
- Each plan includes a short check against these principles before
  implementation starts.

## Governance

This constitution overrides other practices in the project. Changes are made by
the owner, recorded with a version bump and a short note on what changed.

Versioning follows semantic versioning: MAJOR for removing or redefining a
principle, MINOR for adding a principle or section or materially expanding
guidance, PATCH for wording and clarifications. The constitution check in each
plan is the compliance review; a plan that cannot pass it is revised, or the
constitution is amended first.

**Version**: 1.0.0 | **Ratified**: 2026-12-01 | **Last Amended**: 2026-12-01
