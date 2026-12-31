# Query staged status on a paired stream after a lost reply

Use `resume stream query` and `resume stream answer` to check remote staging
status after an interrupted finish or lost closing reply on a prepared
transfer ([stream.md](stream.md),
[replacing a transfer implementation](../docs/architecture.md#replacing-a-transfer-implementation)).
Use invented bytes in private, disposable directories with one serialized
owner per store. Confirming staging grants no permission to release,
collect, import or apply anything.

## Pair `query` with `answer` under fresh approval

Stop both peers, preserve both stores and the destination, and run local
`resume preflight send` and `resume preflight receive` first
([inspect an uncertain finish](stream.md#inspect-an-uncertain-finish)). Stop
on any local conflict.

When a trusted launcher checks remote staging without transferring payload,
it must obtain fresh approval for a strictly higher positive attempt than
both saved `STORE/counter` files and pair the two explicit endpoints on one
fresh authenticated, confidential, binary-clean full-duplex stream (see
[pair the endpoints](stream.md#pair-the-endpoints) for stream wiring):

```sh
/tmp/fern/binary_cli resume stream query /tmp/fern/tx /tmp/fern/item.bin parcel1 pad1 desk1 2 "$pin"
/tmp/fern/binary_cli resume stream answer /tmp/fern/rx /tmp/fern/out.bin parcel1 pad1 desk1 2 "$pin"
```

**Do not mix status and transfer roles.** `query` and `answer` reuse the
same `WIRE_OPEN` and `WIRE_PARTS` wire opening as ordinary `send` and
`receive`. Pairing ordinary `send` with `answer` could cause `send` to emit
payload frames (which `answer` rejects as oversized, spending the attempt);
pairing `query` with ordinary `receive` could cause `receive` to stage or
advance transfer state.

## Exchange rules, reservations and exit codes

Standard output carries only the length-framed wire packet (one 137-byte
`WIRE_OPEN` request and at most one `WIRE_PARTS` reply of 137 to 777 bytes,
excluding the four-byte big-endian length prefix). Diagnostics go to
standard error without private pins, peer labels or paths.

- `query` checks sender readiness and reserves `STORE/counter` before
  posting `WIRE_OPEN`, sends zero payload bytes, never retries implicitly,
  and validates the reply pin, opening state, exact attempt and piece
  bounds.
- `answer` checks receiver readiness, rejects `absent` or `unmarked`
  all-pieces-present states before reserving `STORE/counter`, caps incoming
  frames at 137 bytes before reading a body, rejects `WIRE_PUT`,
  `WIRE_CLOSE`, stale, future, misbound or malformed frames before
  reserving, and never writes destination or `STORE/staged` files.
- Never reset counters, repeat setup, discard pieces or alter an occupied
  destination.

Require two zero exits before treating remote staging as confirmed:

- **Exit 0:** Confirmed staged (`missing []`, verified regular destination
  and `STORE/staged` marker, zero payload bytes, no staging writes, no
  release, collection or import).
- **Exit 3:** Refused or partial. Missing pieces are reported on stderr
  with zero payload transferred; transfer them only with fresh approval via
  ordinary `resume stream send` and `receive` on a higher attempt. Also
  returned for `absent`/`unmarked` empty-missing states, local readiness
  refusals, and stale, misbound or malformed frames.
- **Exit 2:** Usage error; no files changed and no attempt reserved.
- **Exit 1:** I/O or framing error (including any request to `answer` over
  137 bytes, rejected before reading the body); attempt may be spent and
  staging remains unknown.

## Local evidence and limits

Run from the workspace root with `BLOOD_DB` and `BLOOD_TOOLCHAIN` unset:

```sh
BLOOD_JOBS=1 BLOOD_NO_VERDICT_CACHE=1 nice -n 19 taskset -c 19 blood --frozen test --engine native link_lab/stream_tests.blood --skip-tag desktop
BLOOD_JOBS=1 nice -n 19 taskset -c 19 blood --frozen check
BLOOD_JOBS=1 nice -n 19 taskset -c 19 blood --frozen lint link_lab/stream.blood link_lab/stream_status.blood link_lab/stream_tests.blood
```

Observed on Linux with `blood 0.0.28 (#de7e0ab5, store vintage #b6a0044a)`.
All 6 focused native tests in [stream_tests.blood](stream_tests.blood)
passed using `std.sys.Stdio.Capture` and `SplitStream`, covering lost-reply
recovery with zero payload and unchanged destination/marker identities,
partial status without payload, oversized `WIRE_PUT` refusal before reading
the body, `absent`/`unmarked` refusal without staging writes, and stale,
future, misbound and malformed frame rejection. As a negative control,
relaxing the stale-reply attempt check in
[stream_status.blood](stream_status.blood) failed the intended stale-reply
assertion in [stream_tests.blood](stream_tests.blood), and restoring it
passed all 6 tests.

These are `observed` in-process `MemFs` checks only. They introduce no new
wire tags or proofs and establish no live network or SSH authentication, OS
process isolation, power-loss durability, retention guarantee, downstream
collection receipt or application import decision.
