# Query staged status on a paired stream after a lost reply

Use these explicit status modes after an interrupted finish or lost closing
reply on a prepared transfer ([stream setup](stream.md),
[replacing a transfer implementation](../docs/architecture.md#replacing-a-transfer-implementation)).
Use invented bytes in private, disposable directories with one serialized
owner per store. Confirming staging grants no permission to release,
collect, import or apply anything.

## Inspect locally first

Stop both peers and preserve both stores and the destination. Run local
read-only preflight on each side with an attempt strictly higher than both
saved `STORE/counter` files.

```sh
/tmp/fern/binary_cli resume preflight send /tmp/fern/tx /tmp/fern/item.bin parcel1 pad1 desk1 2 "$pin"
/tmp/fern/binary_cli resume preflight receive /tmp/fern/rx /tmp/fern/out.bin parcel1 pad1 desk1 2 "$pin"
```

Stop on any local conflict. Never reset counters, repeat setup, delete
pieces or alter an occupied destination.

## Pair the status endpoints

When a trusted launcher wants to check remote staging status without
sending or accepting file payload, it must select both explicit roles on a
fresh externally authenticated, confidential, binary-clean full-duplex
stream for that new attempt.

```sh
/tmp/fern/binary_cli resume stream query /tmp/fern/tx /tmp/fern/item.bin parcel1 pad1 desk1 2 "$pin"
```

```sh
/tmp/fern/binary_cli resume stream answer /tmp/fern/rx /tmp/fern/out.bin parcel1 pad1 desk1 2 "$pin"
```

For example, with a fresh private local FIFO on the sender and an agreed
remote SSH invocation, run

```sh
mkfifo -m 600 /tmp/fern/replies-2
/tmp/fern/binary_cli resume stream query /tmp/fern/tx /tmp/fern/item.bin parcel1 pad1 desk1 2 "$pin" < /tmp/fern/replies-2 |
  ssh -T desk1 "/tmp/fern/binary_cli resume stream answer /tmp/fern/rx /tmp/fern/out.bin parcel1 pad1 desk1 2 $pin" > /tmp/fern/replies-2
printf 'query %s, ssh %s\n' "${PIPESTATUS[@]}"
```

Both commands keep the existing positional operands, peer binding (`ID`,
`FROM`, `TO` and `PIN`), `check_sender_ready` and `check_receiver_ready`
checks, fresh positive attempt requirement, and durable `STORE/counter`
reservation. Standard output carries only the length-framed binary wire
packet to the peer; human-readable summaries and refusal diagnostics go to
standard error without private pins, peer labels or paths.

## Single opening exchange and non-staging rules

The stream carries at most one existing pin-bound opening query
(`WIRE_OPEN`, 137 bytes excluding the four-byte big-endian length word) and
one pin-bound opening status answer (`WIRE_PARTS`, 137 to 777 bytes
excluding the length word).

- `query` verifies the saved sender plan, frozen source and counter,
  reserves `ATTEMPT` durably, posts one bound opening query, sends zero
  file payload bytes, performs no implicit retry, and reads one bound
  `WIRE_PARTS` reply matching the exact pin, opening state, fresh attempt
  and plan piece bounds.
- `answer` verifies the saved receiver plan, bound canonical destination,
  read-only piece and marker evidence (`binary_evidence`), and counter. It
  caps the incoming request frame at 137 bytes before reading a body,
  rejects `WIRE_PUT`, `WIRE_CLOSE`, stale, future, misbound and malformed
  frames before reserving `ATTEMPT`, and never invokes a status handler
  that assembles a destination or writes `STORE/staged`.

## Outcomes and exit codes

Require two zero exits before treating remote staging as confirmed.

- **Exit 0 (confirmed staged):** `missing` is empty and the receiver
  independently verified both the bound regular destination file and the
  matching regular `STORE/staged` marker before posting `WIRE_PARTS` with
  zero missing indices. Neither side writes staging files or claims release,
  downstream collection or application import.
- **Exit 3 (refused or partial, unconfirmed):**
  - If pieces are still missing, `answer` posts `WIRE_PARTS` with the
    ordered missing indices and both sides exit 3 after reporting partial
    progress (missing indices and remaining payload bytes, zero payload
    bytes transferred, destination not staged) on standard error. Transfer
    missing pieces only with fresh approval using ordinary `resume stream
    send` and `resume stream receive` on a higher attempt and fresh stream.
  - If all pieces are present locally (`missing` is empty) while the
    destination is `absent` or `unmarked` (`STORE/staged` missing),
    `answer` exits 3 before reserving `ATTEMPT` or posting a reply and
    creates neither the destination nor `STORE/staged`.
  - Local readiness refusals and stale, misbound, closing-tag or malformed
    requests or replies also exit 3 without claiming success.
- **Exit 2 (usage):** Invalid mode, operand path, label or attempt format;
  no files changed and no attempt reserved.
- **Exit 1 (I/O or framing):** Truncated stream, broken pipe or invalid
  packet length (including any incoming packet to `answer` exceeding 137
  bytes, rejected before reading its body). An attempt may be spent and
  staging remains unknown.

## Local evidence and limits

Run from the workspace root with `BLOOD_DB` and `BLOOD_TOOLCHAIN` unset:

```sh
BLOOD_NO_VERDICT_CACHE=1 BLOOD_JOBS=1 nice -n 19 taskset -c 19 blood --frozen test --engine native link_lab/stream_tests.blood --skip-tag desktop
BLOOD_JOBS=1 nice -n 19 taskset -c 19 blood --frozen check
BLOOD_JOBS=1 nice -n 19 taskset -c 19 blood --frozen lint link_lab/stream.blood link_lab/stream_status.blood link_lab/stream_tests.blood
```

Observed on Linux with `blood 0.0.28 (#de7e0ab5, store vintage #b6a0044a)`
from base `d328eee`. All 6 focused native tests in
[stream_tests.blood](stream_tests.blood) passed, covering ordinary
`send`/`receive` with a lost final reply followed by zero-payload `query`
and `answer` confirmation with unchanged destination and marker file
identities, partial status with zero payload bytes and refusal of incoming
`WIRE_PUT` bodies before reading them, refusal of `absent` and `unmarked`
empty-missing states without staging writes, and rejection of stale,
future, misbound and malformed requests and replies. As a negative control,
relaxing the reply attempt-number check in
[stream_status.blood](stream_status.blood) failed the intended stale-reply
assertion (`0 != 3`) at [stream_tests.blood:465](stream_tests.blood#L465);
restoring the check made all 6 tests pass.

These are `observed` in-process stream checks on `MemFs`. They introduce no
new wire tags or proofs, and establish no live network or SSH authentication,
OS process isolation, power-loss durability, retention guarantee, downstream
collection receipt or application import decision.
