# blood_rtps

DDSI-RTPS 2.5 wire protocol for [Blood](https://github.com/anomalyco/blood): the types,
submessages, parameter lists and port rules of the Real-Time Publish-Subscribe Protocol
(OMG DDSI-RTPS 2.5, chapters 8, 9 and 10), written in pure Blood — `std` only, no C code,
no FFI. No socket access lives here: the package encodes and decodes bytes.

## Status

The wire layer is implemented and tested (the 64-byte `DATA` datagram of the DDS
interoperability brief decoded field by field and re-encoded byte for byte), and so is the
reliability layer as pure transitions: writer history, per-reader state, `HEARTBEAT`,
`ACKNACK`, `GAP`, retransmission, in-order delivery above a gap, and large data —
`DATA_FRAG`, re-assembly, `HEARTBEAT_FRAG`, `NACK_FRAG` — 67 tests, four of them seeded, one
of which drives both peers over encoded datagrams with random losses. Pre-alpha: the API can
change until 1.0. See [CHANGELOG.md](CHANGELOG.md).

## Install

```sh
blood pkg add github:mzet97/blood-rtps@v0.3.0 --name blood_rtps
blood pkg lock
```

`--name blood_rtps` is needed because the repository name uses a dash and the package name
an underscore.

## Quick start

```blood
let stats = blood_rtps.ParseStats.new()
let msg = blood_rtps.decode(datagram, mut stats)?   // datagram: [u8], one UDP payload

for sub in msg.submessages {
    match sub {
        .Data { writer_id, writer_sn, payload, .. } => match payload {
            .Some(p) => {
                let cdr = p.data()                  // bytes after the 4-octet encapsulation
                let encapsulation = p.encapsulation() // e.g. 00 01 xx xx for CDR_LE
            },
            .None => (),
        },
        .Heartbeat { first_sn, last_sn, .. } => respond(mut ack, first_sn, last_sn),
        .Unknown { id, .. } => log("ignored submessage $id"),
        .Invalid { error, .. } => log("invalid submessage: $error"),
        _ => (),
    }
}

// The other direction: build a message and put the bytes on a socket.
let m = blood_rtps.Message.new(blood_rtps.MessageHeader {
    version: blood_rtps.PROTOCOL_VERSION,
    vendor_id: blood_rtps.VENDORID_UNKNOWN,
    guid_prefix,
})
m.push(blood_rtps.Submessage.Data {
    reader_id: blood_rtps.ENTITYID_UNKNOWN,
    writer_id,
    writer_sn: blood_rtps.SequenceNumber.from_u64(1),
    inline_qos: [],
    payload: blood_rtps.SerializedPayload.new(cdr_bytes),
    payload_is_key: false,
})
let bytes = blood_rtps.encode(m, .LittleEndian)?
```

## What it does

- **Identifiers as octets:** `EntityId` (3 key octets + kind, Table 9.1 and 9.2),
  `GuidPrefix`, `Guid`, `VendorId`, `ProtocolVersion`, `SequenceNumber` (strictly positive
  64-bit split in two halves), `SequenceNumberSet` and `FragmentNumberSet` (bitmaps with the
  base as leftmost bit, at most 256 numbers), `Locator` (kind, port, 16 address octets), `Time`.
- **Submessages:** PAD, INFO_SRC, INFO_DST, INFO_TS, INFO_REPLY, DATA, DATA_FRAG, HEARTBEAT,
  HEARTBEAT_FRAG, ACKNACK, GAP, NACK_FRAG in both byte orders.
- **Parameter lists:** `PID_*` constants, four-octet alignment, `PID_SENTINEL`, and the two
  bits of Table 9.6: a vendor-specific or unknown parameter without the must-understand bit
  is skipped and counted; one with the bit makes its submessage invalid.
- **Well-known ports** (§ 9.6.2.3 for PB 7400, DG 250, PG 2, d0 0, d1 10, d2 1, d3 11;
  Table 9.15 for the built-in endpoints, Table 9.16 for user-defined ones): SPDP multicast
  `+ d0`; metatraffic unicast — where SPDP and SEDP listen — `+ d1 + PG × participant`; user
  multicast `+ d2`; user unicast `+ d3 + PG × participant`; and the SPDP multicast locator
  239.255.0.1.
- **A decoder that cannot run away.** The cursor is bounded by the end of each submessage, so
  nothing reads into the next one; every step advances by at least the four header octets;
  lengths are checked against what the datagram holds before anything is read.
- **Honest results.** A malformed datagram (bad magic, unknown major version, a submessage
  longer than the datagram, stray octets) fails `decode` and is counted. A submessage that is
  unknown (vendor-specific, reserved, newer minor version) is kept as `Unknown` and counted. A
  known submessage whose content violates the protocol — `D` and `K` both set, non-zero
  `extraFlags`, `octetsToInlineQos` other than 16 or 20, a zero or `UNKNOWN` sequence number,
  a body shorter than its kind needs, a bad parameter list — is kept as `Invalid` with the
  `Error` and the offset, and the rest of the message is still decoded. Data is never
  delivered from an `Invalid` submessage.

A decoded `Message` borrows the datagram: payloads, parameter values and raw bodies are
slices of it. Keep the buffer alive while the message is.

## Reliability as pure transitions

A reliable writer and a reliable reader are plain state machines: a transition consumes an
event, updates the state in place and returns the `Action`s the adapter must send. No socket,
no clock and no time is read here — the adapter sends the actions, calls
`ReliableWriter.on_timer` when its heartbeat timer fires, and feeds the peer's submessages back
in. The same transitions serve a live participant, an example and a simulator.

```blood
let w = blood_rtps.ReliableWriter.new(writer_guid, 16)   // keeps the 16 newest samples
w.add_reader(reader_guid)
let (sn, actions) = w.write(cdr_bytes)                   // a DATA for all, then a HEARTBEAT

for i in 0..actions.len() {
    match actions[i] {
        .Data { sn, .. } => {
            let bytes = w.entry(sn) ?? Vec.new<u8>()      // the history entry, a copy
            m.push(blood_rtps.action_submessage(actions[i], bytes.view_of())?)
        },
        _ => m.push(blood_rtps.action_submessage(actions[i], [])?),
    }
}
let datagram = blood_rtps.encode(m, .LittleEndian)?

// The other side, per remote writer.
let r = blood_rtps.ReliableReader.new(reader_guid, writer_guid)
let held = r.on_heartbeat(first_sn, last_sn, count, final, now_ns)  // nothing at once: an answer is armed
let answers = r.on_timer(now_ns)   // the adapter calls this with its clock: at reply_due the
                                   // ACKNACK for what it lacks — or a confirmation — and a
                                   // NACK_FRAG per incomplete sample go out
let (samples, r) = r.take()        // delivered in order, once each
```

- `ReliableWriter.write` stores the sample (the oldest beyond the depth is dropped) and asks
  for a `DATA` to every reader followed by a `HEARTBEAT` with the first and last numbers the
  history holds. `on_timer` is the periodic heartbeat. `on_acknack` sends again every number the
  reader's bitmap asks for — a set bit is a number it lacks (§ 9.4.2.6) — while the history still
  has it, and declares the others irrelevant with a `GAP`: the ones the history no longer has and
  the ones before the number a late reader starts at, `gapStart` plus the rest in one bitmap. A
  `HEARTBEAT` follows a repair, so the reader learns at once what else exists. A pre-emptive
  `ACKNACK` — the reader has nothing and asks for nothing, the form a reader sends on start-up —
  is answered with the first sample it can receive, but only for a reader that was sent none
  (each proxy records the newest number it was sent: a reader that matched before a write is sent
  that write with the others), and always with a `HEARTBEAT`. An `ACKNACK` with a count lower
  than the last accepted one, or from an unknown reader, changes nothing. `greet(reader)` sends a
  reader that just matched a `HEARTBEAT` directed at it, saying what the writer holds for it —
  empty before the first sample: a CycloneDDS reader starts a VOLATILE writer at the first
  `HEARTBEAT` it sees and drops what came before it.
  `reader_starts_from` marks a reader as one that joined after the history began: what was
  written before its first number is never sent to it — the answer to its `ACKNACK` is a `GAP` —
  which is what a `VOLATILE` writer owes a late reader (§ 2.2.3.4 of the DDS specification); the
  default is the whole history.
- **Large data** (§ 8.4.14.1). `set_fragmentation(fragment_size, fragments_per_submessage)` makes
  a writer cut every sample longer than `fragment_size` into `DataFrag` actions in order — as
  many fragments a submessage as configured, the inline QoS with the first — and a sample that
  fits stays a `Data`; `fragment(sn, first, n)` copies a range of fragments out of the history
  entry alone, and `action_submessage` takes a `DataFrag` with exactly its fragment. The fragment
  size is fixed for the writer and the same for every reader. On the reader `on_data_frag` takes
  fragments in any order and any number a submessage, delivers a complete sample as a `DATA`
  would and drops repeats; it holds at most 4 incomplete samples at once, 1 MiB each, for 30 s
  (`set_reassembly_limits`; `expire` gives up on those whose time ran out and the next
  `HEARTBEAT` asks for them whole), and counts every refusal in `FragStats`. A sample of which
  some fragments are held is neither asked for nor confirmed by the `ACKNACK` — a clear bit would
  confirm it — its missing fragments go by `NACK_FRAG` (`on_heartbeat_frag`), and
  `on_nackfrag` answers with the missing fragments and a `HeartbeatFrag`, at most 64 to an
  `ACKNACK`. A `GAP` drops the half-assembled sample.
- **The answer to a `HEARTBEAT` waits for `R::heartbeatResponseDelay`** (§ 8.4.12.2, Table 8.77:
  T2 on a `HEARTBEAT`, T5 after the delay, with what is missing then; § 8.4.2.1 makes the timing
  tunable). A `HEARTBEAT` without the Final flag arms `reply_due` — `now + response_delay`, the
  norm's default of 500 ms, `set_response_delay` to change it, 0 to answer at once — and
  `on_timer(now)` sends the answer once the adapter's clock is there; a `HEARTBEAT_FRAG` arms the
  same answer, since it follows its datagram closely and asking at once is asking for fragments
  still on the way. An answer pending is not postponed; a `HEARTBEAT` with the Final flag set
  tells and asks for nothing. `on_heartbeat` treats a `firstSN` beyond the next expected number
  as "everything before it is gone".
- `ReliableReader.on_data` delivers in order and keeps up to 256 samples received above a gap;
  a new gap is asked for at once, once, and every `HEARTBEAT` asks again or confirms. The
  `ACKNACK` it asks with (`missing`) has the next number expected as its base, a bitmap as wide
  as the range reported — at most the 256 numbers a set holds — and a set bit for each number it
  lacks; a clear bit says it is held or was ruled out by a `GAP`. Empty means everything is in
  order. `on_gap` steps over what will not come. `take` hands out the samples delivered in
  order and empties the queue. Duplicates are dropped; nothing is delivered twice. `on_change`
  offers a sample of another kind of change — a dispose or an unregister, the flags of its
  `STATUS_INFO` — and the sample keeps its kind through a gap (`Sample.kind`; `on_data` is an
  alive sample). `ReliableWriter.write_change` stores a sample of another kind and sends it as a
  `DATA` with `STATUS_INFO` in its inline QoS; `write` stores an alive sample. A `Data` action
  carries the kind of its change. `SequenceNumberSet.resized` gives a set a bitmap of a given
  length, which is how the reader makes its bitmap as wide as the range it reports on.
- `action_submessage` turns an `Action` into the `Submessage` that carries it; the payload of
  a `Data` action is lent by the caller.

Every sample of a `DATA` that is not the last submessage must be a multiple of four octets:
the encoder pads a submessage to the four-octet boundary, and a receiver reads the padding as
the end of the payload. CDR samples that end on a four-octet boundary (as every sample built
with padding to four) satisfy this.

## Not yet

- Packing several fragments a `DATA_FRAG` on the wire is the adapter's choice; the DDS layer
  sends one a datagram.
- Scheduling: when to send a heartbeat, how often to ask again, and when a reader stops
  being matched are the adapter's decisions; the transitions only answer events.
- Vendor id: this implementation announces `VENDORID_UNKNOWN` (`00 00`) until the OMG assigns
  one; `PROTOCOL_VERSION` is announced as 2.3 and every 2.x minor version is accepted.

## Development

Requires Linux x86-64 (x86-64-v3), Blood 0.0.26 (pinned in `workspace.blood`) and Clang 16+.

```sh
blood check
blood lint
blood test
blood test --seeds 0:64
blood test --engine native
blood build blood_rtps_examples.main -o /tmp/rtps_example && /tmp/rtps_example
```

## License

MIT — see [LICENSE](LICENSE).
