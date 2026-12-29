# blood_rtps

DDSI-RTPS 2.5 wire protocol for [Blood](https://github.com/anomalyco/blood): the types,
submessages, parameter lists and port rules of the Real-Time Publish-Subscribe Protocol
(OMG DDSI-RTPS 2.5, chapters 8, 9 and 10), written in pure Blood — `std` only, no C code,
no FFI. No socket access lives here: the package encodes and decodes bytes.

## Status

The wire layer is implemented and tested (24 tests, including the 64-byte `DATA` datagram of
the DDS interoperability brief decoded field by field and re-encoded byte for byte). The
reliability state machine (history, repair, fragmentation) is planned. Pre-alpha: the API can
change until 1.0. See [CHANGELOG.md](CHANGELOG.md).

## Install

```sh
blood pkg add github:mzet97/blood-rtps@v0.1.0 --name blood_rtps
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
  64-bit split in two halves), `SequenceNumberSet` (bitmap with the base as leftmost bit,
  at most 256 numbers), `Locator` (kind, port, 16 address octets), `Time`.
- **Submessages:** PAD, INFO_SRC, INFO_DST, INFO_TS, INFO_REPLY, DATA, HEARTBEAT, ACKNACK,
  GAP in both byte orders. DATA_FRAG, HEARTBEAT_FRAG and NACK_FRAG arrive with fragmentation.
- **Parameter lists:** `PID_*` constants, four-octet alignment, `PID_SENTINEL`, and the two
  bits of Table 9.6: a vendor-specific or unknown parameter without the must-understand bit
  is skipped and counted; one with the bit makes its submessage invalid.
- **Well-known ports** (§ 9.6.2): `PB + DG × domain + d0..d3 + PG × participant` with the
  defaults 7400, 250, 2, 0, 10, 1, 11, and the SPDP multicast locator 239.255.0.1.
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

## Not yet

- `DATA_FRAG`, `HEARTBEAT_FRAG`, `NACK_FRAG` and the reassembly they belong to.
- The behavior layer: writer history, reader proxies, heartbeat and acknack scheduling.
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
