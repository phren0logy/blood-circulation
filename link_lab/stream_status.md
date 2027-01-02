# Query staged status after a lost reply

Use explicit status-only recovery to check whether a prepared transfer
already durably staged its bound destination after an interrupted finish
or lost closing reply ([stream.md](stream.md),
[replacing a transfer implementation](../docs/architecture.md#replacing-a-transfer-implementation),
[conformance scenario case 2](../docs/architecture.md#conformance-scenario-for-the-proposed-package)):

- `resume stream query` and `resume stream answer` over a fresh paired
  duplex stream.
- `resume query` and `resume answer` across a fresh empty private local
  mailbox directory `MAIL`.

Use invented bytes in private, disposable directories with one serialized
owner per store. Confirming staging makes no new trust decision and grants
no permission to release, collect, import or apply anything. Distinct
transfer IDs for identical file bytes keep separate stores, pins and
staging records; confirming one delivery never satisfies another.

## Pair `query` with `answer` under fresh approval

Stop both peers, preserve both stores, the destination and any earlier
mailbox directory, and run local `resume preflight send` and
`resume preflight receive` first
([inspect an uncertain finish](stream.md#inspect-an-uncertain-finish)).
Stop on any local conflict.

There is **no automatic fallback** between routes, from `send`/`receive`
to `query`/`answer`, or across timeouts. Every status check and any
carrier switch — including recovering a lost stream reply through a local
mailbox — requires **fresh approval** and an `ATTEMPT` strictly higher
than both saved `STORE/counter` files.

### Paired stream

Connect the two commands on a [fresh, authenticated, confidential
stream](stream.md#pair-the-endpoints). Run this command on the sender.

```sh
/tmp/fern/binary_cli resume stream query /tmp/fern/tx /tmp/fern/item.bin parcel1 pad1 desk1 2 "$pin"
```

Run its counterpart on the receiver.

```sh
/tmp/fern/binary_cli resume stream answer /tmp/fern/rx /tmp/fern/out.bin parcel1 pad1 desk1 2 "$pin"
```

Use matching builds at both ends. A stream query uses tag 6 (`WIRE_QUERY`)
and its answer uses tag 7 (`WIRE_ANSWER`). Transfer openings use tags 1 and 4.
A mixed pair stops before payload or staging. The receiver refuses before
reserving the attempt. The sender may spend it and see an early stream
close. Stop both peers and check both counters before a fresh attempt.

### Fresh private local mailbox

For offline recovery on one host, stop both stream endpoints first.
Both local processes must share the same directory concurrently.
Create a fresh empty
`0700` directory `MAIL` disjoint from both stores, `SOURCE` and
`DESTINATION`, and start `resume answer` before `resume query`.

```sh
mkdir -m 0700 /tmp/fern/mail-2 || exit 1
/tmp/fern/binary_cli resume answer /tmp/fern/rx /tmp/fern/out.bin /tmp/fern/mail-2 parcel1 pad1 desk1 2 "$pin" &
rx=$!; tx_rc=0; rx_rc=0
/tmp/fern/binary_cli resume query /tmp/fern/tx /tmp/fern/item.bin /tmp/fern/mail-2 parcel1 pad1 desk1 2 "$pin" || tx_rc=$?
wait "$rx" || rx_rc=$?
[ "$tx_rc" -eq 0 ] && [ "$rx_rc" -eq 0 ]
```

On `DrillMailbox`, `resume query` and `resume answer` exchange
`MAIL/status-request` and `MAIL/status-reply` instead of ordinary transfer
`MAIL/request` and `MAIL/reply` (and never read or write `MAIL/offer`).
An ordinary `resume send` or `resume receive` cannot consume or answer a
mailbox status file, and `resume query` or `resume answer` cannot consume
an ordinary transfer file. Still supply a fresh empty `MAIL` directory for
every attempt: each frame wait allows 2 seconds, and an interrupted run can
leave unconsumed status files behind. Never delete files from `STORE`,
`DESTINATION` or a failed `MAIL` directory.

### Local unauthenticated mailbox limits

Unlike an externally authenticated, confidential stream, a local mailbox
directory performs **no peer authentication** and provides **no transport
confidentiality**. `MAIL/status-request` and `MAIL/status-reply` are
plaintext files bound only by the 64-hex plan `PIN` and 64-bit big-endian
attempt number. Any local process that can read `MAIL` learns `PIN` and
missing-piece indices, and any process that can write `MAIL` during the
attempt could plant frames for that known `PIN` and attempt. Restrict
`STORE`, `SOURCE`, `DESTINATION` and `MAIL` to private local directories
under exclusive control, and rely on an authenticated stream instead
whenever untrusted actors could access the directory.

## Exchange rules, reservations and exit codes

Both routes share the same status validation in
[stream_status.blood](stream_status.blood) with the same
store layout:

- On a stream, standard output carries only the length-framed wire packet
  (one 137-byte `WIRE_QUERY` request and at most one `WIRE_ANSWER` reply of
  137 to 777 bytes, excluding the four-byte big-endian length prefix), and
  human-readable summaries go to standard error.
- On a mailbox, wire packets travel only through `MAIL/status-request` and
  `MAIL/status-reply` using `WIRE_OPEN` and `WIRE_PARTS`. An exit-0 confirmation goes to standard output and
  non-zero diagnostics go to standard error with empty standard output.
  Diagnostics omit private pins, peer labels and paths.
- `query` checks sender readiness (and disjoint `MAIL` / outside-`MAIL`
  `SOURCE` on a mailbox) before reserving `STORE/counter`, sends zero
  payload bytes, never retries implicitly, and validates outer and inner
  `PIN`, the route-specific reply tag, exact active attempt (rejecting delayed
  `WIRE_FINAL` and stale or future replies) and sorted piece
  bounds.
- `answer` checks receiver readiness (and disjoint `MAIL` / outside-`MAIL`
  bound `DESTINATION` on a mailbox), rejects `absent` or `unmarked`
  all-pieces-present states before reading a request or reserving
  `STORE/counter`, caps incoming requests at 137 bytes before reading a
  body (refusing `WIRE_PUT` and symlinks), rejects `WIRE_CLOSE`, stale,
  future, misbound or malformed frames before reserving, and never writes
  `DESTINATION` or `STORE/staged`.
- Never reset counters, repeat setup, discard pieces or alter an occupied
  destination.

Require two zero exits before treating staging as confirmed:

- **Exit 0:** Lost or unconfirmed reply recovered — confirmed staged
  (`missing []`, verified regular destination and `STORE/staged` marker,
  zero payload bytes, no staging writes). Stop without resending; grants
  no release, collection or import.
- **Exit 3:** Unfinished delivery or refusal:
  - Matching `partial` reports with missing piece indices mean delivery
    is unfinished (zero payload transferred). Re-run `resume preflight`
    (or `resume inspect-pair` on one host) and transfer missing pieces
    only with fresh approval on a higher attempt via `resume stream send`
    and `receive` on a fresh stream, `resume receive` and `send` in a
    fresh empty private mailbox, or [`resume receive-file`](parcel_receive.md)
    from an approved `stage-file` UTF-8 envelope (`1..=4,194,304` UTF-8
    bytes and `8..=48`-character transfer ID).
  - If all pieces are present locally with an `absent` or `unmarked`
    destination, delivery staging is unfinished and `answer` refuses
    before reading a request or reserving the receiver counter (while a
    paired `query` may spend the sender attempt and exit 1 on EOF or
    timeout). Stop both peers, check **both** counters with `resume
    preflight` or `inspect-pair`, and complete staging on an approved
    transfer attempt above both counters rather than repeating `query`
    and `answer`.
  - Also returned for path-isolation or local readiness refusals, and
    stale, misbound or malformed frames.
- **Exit 2:** Usage error; no files changed and no attempt reserved.
- **Exit 1:** I/O, symlink, timeout or framing error (including any request
  to `answer` over 137 bytes, rejected before reading the body); attempt
  may be spent and staging remains unknown.

## Local evidence and limits

Run from the workspace root with `BLOOD_DB` and `BLOOD_TOOLCHAIN` unset:

```sh
nice -n 19 env BLOOD_JOBS=1 BLOOD_NO_VERDICT_CACHE=1 blood --frozen test --offline --engine native link_lab/stream_tests.blood link_lab/mail_status_tests.blood --skip-tag desktop
nice -n 19 env BLOOD_JOBS=1 blood --frozen check
nice -n 19 env BLOOD_JOBS=1 blood --frozen lint
```

Observed on Linux with `blood 0.0.28 (#de7e0ab5, store vintage #b6a0044a)`.
All 6 focused native tests in [stream_tests.blood](stream_tests.blood) and
all 4 focused native tests in [mail_status_tests.blood](mail_status_tests.blood)
passed using `MemFs`, `Clock.Test`, `Stdio.Capture` and `SplitStream`,
covering paired-stream and offline-mailbox lost-reply recovery with zero
payload and unchanged destination/marker file identities, distinct transfer
IDs for identical file bytes, partial status without payload, `absent` and
`unmarked` refusal without consuming requests or writing staging markers,
full `STORE`/`MAIL`/`SOURCE`/`DESTINATION` path isolation, non-mixing
between `status-request`/`status-reply` and ordinary `request`/`reply`
files, oversized `WIRE_PUT` and symlink rejection before counter
reservation, and stale, future, misbound and malformed packet rejection.
As negative controls, changing `MAIL_STATUS_REQUEST` in
[binary_mail.blood](binary_mail.blood) to `"request"` failed the
non-mixing assertion in [mail_status_tests.blood](mail_status_tests.blood),
and relaxing the stale-reply attempt check in
[stream_status.blood](stream_status.blood) failed the intended stale-reply
assertions in [mail_status_tests.blood](mail_status_tests.blood); restoring
both passed all 10 focused native tests.

In a separate local run, two CLI processes reported both pieces missing
on attempt 1. A simulated stream delivered 65,539 bytes on attempt 2
but discarded the final reply. A fresh mailbox query and answer on
attempt 3 both exited 0 with zero payload bytes. The destination matched
the source and both destination and marker retained their file identities
and modification times.

These local observations introduce no new
wire tags, store files or proofs and establish no peer authentication on
local directories, multi-user OS ACL enforcement, live network or SSH
authentication, OS process isolation, power-loss durability, retention
guarantee, downstream collection receipt or application import decision.
