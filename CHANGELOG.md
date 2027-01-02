# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[SemVer](https://semver.org/spec/v2.0.0.html).

## [0.4.0] - 2027-01-02

Keys, source timestamps and the liveliness assertion, as transitions (`blood-dds` 0.3.0 builds
on this).

[0.4.0]: https://github.com/mzet97/blood-rtps/releases/tag/v0.4.0

### Added
- Key hashes as transitions (RTPS 2.5 §§ 8.7.4, 8.7.10, 9.6.4.8): `ReliableWriter.write_keyed(payload,
  kind, key_hash)` stores a change that belongs to the instance of a KeyHash; the DATA — or the
  first fragment of it — carries PID_KEY_HASH with the sixteen octets of the KeyHash_t, and so
  does a repair. `ReliableReader.on_keyed_change` and `ReliableReader.on_keyed_frag` take the hash
  the inline QoS carried and the delivered `Sample` keeps it (`Sample.key_hash`).
- `ReliableWriter.assert_liveliness()`: a final HEARTBEAT with the liveliness flag, the form
  § 8.7.2.2 asks of a MANUAL_BY_TOPIC writer that asserts itself.
- `ReliableWriter.remove_up_to(sn)`: drops the history entries below a number, for a sample whose
  lifespan ended; a reader that asks for them gets a GAP.
- `MAX_INSTANCES`: how many instances a history keeps apart.
- `EntityId.is_keyed()`: true for the two user kinds that have a key — a writer with kind 0x02
  and a reader with kind 0x07 (Table 9.1). A keyed endpoint and a keyless one do not match.
- Source timestamps (§ 8.3.8.9, § 8.2.2): `ReliableWriter.write_keyed_at(payload, kind, key_hash,
  timestamp)` stores a change with the time the writer gives it, which the adapter sends as
  INFO_TS; `ReliableWriter.timestamp_of(sn)` gives a repair's; `ReliableReader.on_keyed_change_at`
  and `ReliableReader.on_keyed_frag_at` take the timestamp an INFO_TS gave, and the delivered
  `Sample` keeps it across a gap and through re-assembly.
- `PID_LIVELINESS` (0x001b), `PID_DEADLINE` (0x0023), `PID_LIFESPAN` (0x002b) and
  `PID_BUILTIN_ENDPOINT_QOS` (0x0077), known to `parameter_known`.

### Fixed
- `PID_STATUS_INFO` travelled with a one-octet value; the norm's StatusInfo_t is a `u32`
  (§ 9.6.4.9), and a peer that reads it as one — CycloneDDS does — saw no flags at all: a
  dispose or an unregister arrived as a plain write and was dropped as a write without a proper
  payload. The value now carries the flags in the octet a little-endian parameter list reads
  first, and three zero octets. Found by case L of the M4 matrix, in CycloneDDS's own trace.

### Changed
- **Breaking:** `Action.Data` and `Action.DataFrag` carry `key_hash`, and `Action.Heartbeat`
  carries `liveliness`. A change that is not alive and has a key hash is sent as a key value (the
  K flag).
- **Breaking:** `Sample` carries `timestamp: Option<Time>`.
- **Breaking:** the history depth holds per instance (`KEEP_LAST`, DDS 1.4 § 2.2.3.18): the oldest
  sample of an instance that holds more than the depth goes, and a writer without keys has one
  instance, as before.

## [0.3.0] - 2026-12-30

### Added
- The three fragment kinds on the wire (RTPS 2.5 §§ 9.4.5.5, 9.4.5.8, 9.4.5.14; §§ 8.3.8.3,
  8.3.8.7, 8.3.8.12): `DATA_FRAG` (0x16) with `fragment_starting_num`,
  `fragments_in_submessage`, `fragment_size` and `sample_size`, the Q flag an inline QoS list and
  the K flag a key value; `HEARTBEAT_FRAG` (0x13); `NACK_FRAG` (0x12); `FragmentNumberSet`
  (§ 8.3.5.7, § 9.4.2.8). The validity each table states — zero numbers, a fragment beyond the
  sample, a payload longer than its fragments, a misplaced parameter list, a range beyond 256
  bits — makes the submessage `Invalid` and delivers nothing.
- Fragmentation as transitions (§ 8.4.14.1): `ReliableWriter.set_fragmentation(fragment_size,
  fragments_per_submessage)` and `ReliableWriter.fragment(sn, first, n)`; a sample above the
  fragment size is written as `DataFrag` actions in order — the inline QoS with the first
  fragment — and a sample that fits stays a `Data`; `fragment_count`, `fragment_offset`,
  `fragment_len`. `ReliableReader.on_data_frag` re-assembles fragments whatever their order and
  their number a submessage, delivers a complete sample as a `DATA` would and drops repeats;
  `ReliableReader.on_heartbeat_frag` asks for the fragments still lacking with a `NackFrag`
  action, and `ReliableWriter.on_nackfrag` answers with the missing fragments and a
  `HeartbeatFrag` action, at most `MAX_REXMIT_FRAGMENTS` (64) to an ACKNACK. A sample of which
  some fragments are held is neither asked for nor confirmed by the ACKNACK — a clear bit
  confirms it, and CycloneDDS then repairs nothing; its missing fragments go by NACK_FRAG, at
  most `MAX_NACKFRAGS_PER_HEARTBEAT` (4) samples a HEARTBEAT. A `GAP` drops the half-assembled
  sample.
- Bounded re-assembly: at most `MAX_REASSEMBLY` (4) samples at once, `MAX_SAMPLE_SIZE` (1 MiB)
  each, for `REASSEMBLY_TIMEOUT_NS` (30 s); `ReliableReader.set_reassembly_limits`,
  `ReliableReader.expire` (the next HEARTBEAT asks a sample given up for whole), and `FragStats`
  on the reader — `received`, `completed`, `duplicates`, `refused_size`, `refused_full`,
  `inconsistent`, `expired`.
- `ReliableWriter.greet(reader)`: a HEARTBEAT directed at a reader that just matched, saying what
  the writer holds for it — empty before the first sample. A CycloneDDS reader starts a VOLATILE
  writer at the first HEARTBEAT it sees and drops what came before it (`ddsi_receive.c` of the
  pinned 0.11: `gap_end_seq = lastseq + 1` on the first heartbeat); greeted first, it takes the
  next HEARTBEAT as the ordinary one.
- The answer to a HEARTBEAT after `R::heartbeatResponseDelay` (§ 8.4.12.2, Table 8.77 — T2 on a
  HEARTBEAT, T5 after the delay, with what is missing then; § 8.4.2.1 makes the timing tunable):
  a HEARTBEAT without the Final flag arms `reply_due`, and `ReliableReader.on_timer(now)` sends
  the answer once the adapter's clock is there — the ACKNACK up to the newest number told of
  and the NACK_FRAGs for the fragments still lacking. `HEARTBEAT_RESPONSE_DELAY_NS` is the
  norm's default (500 ms); `ReliableReader.set_response_delay` changes it, 0 answering at once.
  A HEARTBEAT with the Final flag set tells and asks for nothing. The delay exists because a
  small HEARTBEAT overtakes the last datagrams of a large sample: answered at once, the reader
  asked for fragments still on the way and CycloneDDS re-sent every one.
- Tests (26 more, 67 in all): the three fragment kinds decoded field by field and re-encoded,
  their validity, both byte orders, `FragmentNumberSet`; the fragment count and offsets; a
  sample written as DATA_FRAGs in order; re-assembly in any order; a lost fragment asked for by
  NACK_FRAG on the HEARTBEAT; the writer's answer to a NACK_FRAG and its bound; a HEARTBEAT
  that overtakes fragments; the answer after the delay, not postponed, with what is missing
  then, and at once without a delay; a HEARTBEAT_FRAG answered the same way; expiry and the
  bounds of re-assembly; a GAP through a half-assembled sample; the inline QoS with the first
  fragment; the greeting, empty before the first sample; the pre-emptive ACKNACK for a reader
  that was sent the sample; a seeded run of random fragment losses repaired over the wire.

### Changed
- **Breaking:** `ReliableReader.on_heartbeat` takes two more arguments — `final: bool` (the
  HEARTBEAT's Final flag) and `now: u64` (the adapter's monotonic nanoseconds) — and returns
  nothing at once when a response delay is set; `ReliableReader.on_heartbeat_frag` takes
  `now: u64` and arms the same answer. An adapter calls `ReliableReader.on_timer(now)` with its
  clock and waits no longer than `reply_due` (0 when no answer is pending). `ReliableReader.take`
  carries the new fields over.
- A pre-emptive ACKNACK is answered with the first sample only for a reader that was sent none:
  each reader proxy records the newest number it was sent (`ReaderProxy.sent`). A reader that
  matched before a write is sent that write with the others, and sending the first sample again
  to it was a retransmission every time (16 and 120 DATA_FRAGs instead of 12 and 90 for three
  samples of 5000 and 40000 octets). What exists is told either way, with a HEARTBEAT.
- The README describes the fragmentation API, the greeting and the response delay, and states
  67 tests.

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

[0.3.0]: https://github.com/mzet97/blood-rtps/releases/tag/v0.3.0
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

