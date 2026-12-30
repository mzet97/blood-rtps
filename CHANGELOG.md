# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[SemVer](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-30

### Added
- Reliability as pure transitions (RTPS 2.5 §§ 8.3.8.2–8.3.8.6, 9.4.5.3–9.4.5.7):
  `ReliableWriter` (bounded history, `write`, `on_timer`, `on_acknack`, `entry`, per-reader
  proxies with `add_reader`/`remove_reader`), `ReliableReader` (in-order delivery above a gap,
  `on_data`, `on_heartbeat`, `on_gap`, `missing`, `take`), the `Action` enum (`Data`,
  `Heartbeat`, `AckNack`, `Gap`) and `action_submessage` to put an action on the wire.
- `SequenceNumberSet.cloned`: the same members in a set of its own.
- `SequenceNumberSet.resized`: the same members in a bitmap of a given length, so that an
  `ACKNACK` can report on a whole range with clear bits.
- A pre-emptive `ACKNACK` — a reader that has nothing and asks for nothing, the form a reader
  sends on start-up — is answered with the first sample it can receive and a `HEARTBEAT`
  (`ReliableWriter.on_acknack`).
- `ReliableWriter.reader_starts_from`: a reader that joined after the history began is sent
  nothing from before the number it starts at; its `ACKNACK` is answered with a `GAP`.
- `ReliableReader.on_change`, `ReliableWriter.write_change` and `Sample.kind`: a sample carries
  the kind of its change (`CHANGE_ALIVE`, `CHANGE_DISPOSE`, `CHANGE_UNREGISTER`), kept through
  a gap, and a `DATA` says it in its inline QoS (`STATUS_INFO`) when it is not an alive sample;
  a `Data` action carries the kind.
- Tests (16): the reader that loses the first sample and gets the repair after `ACKNACK` and
  `HEARTBEAT`; out-of-order holding and in-order delivery; stale and unknown `ACKNACK`s; the
  pre-emptive `ACKNACK`; `GAP` for what left the history, one bitmap per `ACKNACK` and several
  `ACKNACK`s for a stretch wider than one; the late reader; the reader that starts after the
  history began; a withdrawal held above a gap keeping its kind; a withdrawal on the wire as a
  `DATA` with `STATUS_INFO`; the 256-sample window; a `firstSN` beyond the next expected;
  nothing before the first sample; every action encoded, decoded and driving the peer in both
  byte orders; and a seeded run of random datagram losses repaired over the wire in order,
  nothing delivered twice.

### Changed
- The README states the four-octet rule for a `DATA` payload that is not the last submessage.
- A repair is followed by a `HEARTBEAT` to the reader that asked (`ReliableWriter.on_acknack`),
  so it learns at once what else exists instead of waiting for the periodic one. A `GAP` now
  covers exactly the numbers asked for that will not be sent — `gapStart` plus the rest in one
  bitmap — where it used to cover every number below the history in messages of 257.
- The user ports are those of Tables 9.15 and 9.16 of RTPS 2.5 — user unicast
  `PB + DG × domain + d3 + PG × participant`, user multicast `PB + DG × domain + d2` — the
  mapping of 0.1.0. A commit made during the interoperability work (`6c067d2`) exchanged d2
  and d3 on a misdiagnosis, citing a "Table 9.8" that the specification does not have: the
  failures seen against CycloneDDS came from the `ACKNACK` bitmap and, on the DDS layer, from
  the encapsulation of the discovery data, a missing `INFO_DST` and the encoding of the
  reliability kind. The exchange was undone before any tag; the interop matrix of BloodDDS
  (Blood↔Blood, CycloneDDS→Blood ×3, Blood→CycloneDDS ×3, a restarted peer) passes with the
  clauses' mapping, which is also CycloneDDS's (`ddsi_portmapping.c` of the pinned source:
  `d3 + pg × index` for unicast data, `d2` for multicast data). The test of the default ports
  asserts the numbers of both tables for domain 0 and for the laboratory domain.

### Fixed
- The bitmap of an `ACKNACK` asks for the numbers the reader lacks (§ 8.3.8.1, Table 8.40;
  § 9.4.2.6): the base is the next number expected, the bitmap is as wide as the range
  reported (at most 256 numbers) and a set bit is a number to send again. The reader set the
  bits of the numbers it held and sized the bitmap to the highest of them, and the writer sent
  everything the set did not contain — consistent with each other, so Blood↔Blood worked, but
  inverted on the wire: CycloneDDS reads a set bit as a request (`ddsi_reorder_nackmap`,
  `acknack_is_nack`) and an empty bitmap as a confirmation, so it never resent the first `SEDP`
  announcement to a Blood reader that had lost it. The writer now sends exactly the numbers
  asked for, and answers the pre-emptive `ACKNACK` CycloneDDS and RTI write on start-up
  (§ 8.4.2.3 leaves the answer to the writer; a `HEARTBEAT` and the first sample are sent).

[0.2.0]: https://github.com/mzet97/blood-rtps/releases/tag/v0.2.0
[0.1.0]: https://github.com/mzet97/blood-rtps/releases/tag/v0.1.0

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

