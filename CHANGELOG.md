# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.5] - 2026-12-08

### Changed

- Cover: the official logo of CoolAutomation (with its trademark notice)

## [0.1.4] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.3] - 2026-11-24

### Changed

- Integration SDK 0.16.1 (no change for the devices).
- Switching a unit off no longer needs "Allow the commands": a stop is never
  blocked. Switching on and the other commands still need the option.

## [0.1.2] - 2026-10-23

### Changed

- TODO: check on a real bridge that it accepts several command lines sent at
  once (the stop lane relies on it).
- A test waiting for a stray prompt is bounded and fails instead of hanging.

## [0.1.1] - 2026-10-22

### Added

- CoolMasterNet bridges (CoolAutomation) over their local ASCII command line
  (TCP 10102): one Gladys device per indoor unit, with on/off, mode, setpoint,
  fan speed, louver (optional), room temperature, filter sign and error code.
- Commands off by default ("Allow the commands"): decided on a fresh read of
  the bridge's serial number and of the unit, the option checked again right
  before the write, confirmed only by a read back, "sent, without
  confirmation" otherwise; setpoint bounded to 16-30 °C; a stop never blocked
  and possible right after a restart, all stops of a bridge through one lane
  (3 connections at most per bridge).
- The id of a bridge's devices (serial number, or the `a-<address>` fallback)
  is chosen once and kept in `/data`: it never changes afterwards.
- Reads never sooner than the interval (the last attempt kept in `/data`),
  bounded answers, 300 states per minute at most, transport badges, a "Test
  the connection" button.
- Documentation in English and French, third-party notices for
  pycoolmasternet-async (MIT).

[Unreleased]: https://github.com/LM1LC3N7/gladys-coolmasternet/compare/v0.1.5...HEAD
[0.1.5]: https://github.com/LM1LC3N7/gladys-coolmasternet/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-coolmasternet/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-coolmasternet/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-coolmasternet/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-coolmasternet/releases/tag/v0.1.1
