# blood_rtps

DDSI-RTPS 2.5 wire protocol for [Blood](https://github.com/anomalyco/blood): the types,
submessages, parameter lists and port rules of the Real-Time Publish-Subscribe Protocol
(OMG DDSI-RTPS 2.5, chapters 8 and 9), written in pure Blood — `std` only, no C code, no FFI.
No socket access lives here: the package encodes and decodes bytes.

## Status

Pre-alpha, under construction. The package currently holds the scaffold; submessage codecs
land with the first tagged release, tested against a hand-built 64-byte `DATA` datagram.
Until then the API will change without notice. See [CHANGELOG.md](CHANGELOG.md).

## Install

```sh
blood pkg add github:mzet97/blood-rtps@v0.1.0 --name blood_rtps
blood pkg lock
```

`--name blood_rtps` is needed because the repository name uses a dash and the package name
an underscore.

## Scope

- Identifiers as octet sequences: `GuidPrefix`, `EntityId` (3 key octets + kind), `GUID`,
  `Locator`, `SequenceNumber`, `SequenceNumberSet`, `Duration`, `Time`, `ProtocolVersion`,
  `VendorId`.
- Submessages: `INFO_SRC`, `INFO_DST`, `INFO_TS`, `PAD`, `DATA`, `ACKNACK`, `HEARTBEAT`,
  `GAP`, `INFO_REPLY` (and `DATA_FRAG`, `HEARTBEAT_FRAG`, `NACK_FRAG` in a later release).
- Parameter lists with alignment and `PID_SENTINEL`; default port arithmetic
  (`7400 + 250 × domain`); built-in endpoint identifiers.
- A parser that always advances, never reads past the buffer and rejects impossible input.

## Development

Requires Blood 0.0.26 (pinned in `workspace.blood`) and Clang 16+.

```sh
blood check
blood test
blood build blood_rtps_examples.main -o /tmp/rtps_example && /tmp/rtps_example
```

## License

MIT — see [LICENSE](LICENSE).
