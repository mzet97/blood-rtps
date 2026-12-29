# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[SemVer](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-12-29

### Added
- Wire types of DDSI-RTPS 2.5 over the UDP PSM (§ 9.3, § 9.4): `EntityId` with the kinds of
  Table 9.1 and the predefined ids of Table 9.2, `GuidPrefix`, `Guid`, `VendorId`,
  `ProtocolVersion`, `SequenceNumber`, `SequenceNumberSet` (MSB-first bitmap, up to 256 bits),
  `Locator` (UDP/IPv4 in the last four address octets), `Time`.
- `decode`/`encode` of a whole RTPS message: header, PAD, INFO_SRC, INFO_DST, INFO_TS,
  INFO_REPLY, DATA, HEARTBEAT, ACKNACK, GAP, in either byte order. Parameter lists with the
  `PID_*` constants and the ignore/must-understand rules of Table 9.6.
- A decoder that never reads past a submessage, never loops, keeps unknown submessages and
  parameters, counts what it tolerated, and reports invalid submessages with their offset.
- Well-known port mapping (§ 9.6.2) with the default PB 7400, DG 250, PG 2, d0 0, d1 10,
  d2 1, d3 11 and the SPDP multicast address 239.255.0.1.
- Tests: the 64-byte DATA datagram of the master prompt decoded field by field and re-encoded
  byte for byte, its 64 truncations, hand-built vectors of every submessage kind in both byte
  orders, incompatible flags, inline QoS parameters, bitmaps, locators, ports, and two seeded
  properties.

[0.1.0]: https://github.com/mzet97/blood-rtps/releases/tag/v0.1.0
