# Check a stopped transfer on one host

Use this when you control both private stores and need to know what
survived an interruption. Stop both peers and keep one exclusive owner
per store throughout inspection and confirmation. Preserve the frozen
source, original destination, stores and any earlier mailbox. Never
reset a counter or infer approval from saved files.

The first step reads local evidence. The optional second step asks for
status through a fresh private mailbox. Neither step resends file bytes
or authorizes import, release or job acceptance.

## Inspect without spending an attempt

For a disposable example, follow the [offline parcel setup](../docs/i2p.md#offline-parcel-and-status-exercise).
Before leaving the repository root, build the recovery command alongside
the CLI from the same revision.

```sh
blood --frozen build --offline link_lab.recovery.main -o "$work/recovery"
```

Use the lost-reply drill on attempt 1. After the expected unknown
outcome, stop before the stream query. In the private working directory,
use the original reviewed ID, labels and pin. Save the exact report to
a new file outside both stores. Stop if inspection fails.

```sh
(set -C; ./cli resume inspect-pair pad/tx pad/item desk/rx desk/out cedar724 pad desk "$pin" >review.json) || exit 1
cat review.json
```

Compare the sender and receiver counters. A timeout can spend an
attempt on just one side. The proposed next attempt is one above the
larger counter. It is neither reserved nor approved. If a counter is
unreadable or exhausted, stop and preserve both stores for review.

For example, a sender that timed out on attempt 7 before the receiver
started can report the following. Attempt 8 is the first usable number
even though the receiver has spent none.

```json
{"version":1,"sender_counter":7,"receiver_counter":0,"next_attempt":8,"missing":[0,1],"remaining_bytes":65539,"destination":"absent"}
```

Inspection exits 0 for a valid local report, 1 for an I/O failure, 2 for
incorrect usage and 3 for a refusal. Discard output on any failure.
Keep the exact decimal counters when reviewing JSON. Do not round or
reformat the numbers.

A `closed` or `expired` entry in either binary store is a stop marker.
Inspection refuses with exit 3 and empty stdout. It leaves closure, expiry
and staging unverified, even if the marker looks like a closure record.
Damaged checkpoint evidence also blocks inspection and has its own refusal.
Keep both peers stopped and preserve the markers, stores and destination
for review. Do not retry a transfer with a stop marker. The separate
[`parts close` command](../docs/chunks.md#close-a-stopped-checkpoint)
verifies its own plan-bound seal for a parts checkpoint.

For the original attempt 1 examples, compare these outcomes.

- **Lost reply** (`missing` empty, `remaining_bytes` 0, `destination`
  `"staged"`): after the lost reply on attempt 1, expect both counters at
  1 and `next_attempt` 2. Staging is already complete; stop without
  resending, or confirm status on attempt 2 with zero payload bytes via
  `recovery confirm` or a fresh paired stream (`resume stream query` and
  `resume stream answer`).
- **Unfinished pieces** (non-empty `missing`, `destination` `"absent"`):
  after the [piece interruption](../docs/i2p.md#restart-after-a-piece-is-cut-short),
  expect `[1]` missing, three bytes remaining and an absent destination
  while piece 0 stays saved. Obtain fresh approval to transfer missing
  pieces on `next_attempt` via `resume receive` and `resume send` in a
  new empty private mailbox, `resume stream send` and `resume stream
  receive` on a fresh stream, or [`resume receive-file`](parcel_receive.md)
  from an approved `circulation-link stage-file` envelope when the source
  is valid UTF-8 up to 4 MiB and the transfer ID has 8–48 characters.
- **Unfinished staging with all pieces present** (`missing` empty,
  `remaining_bytes` 0, `destination` `"absent"` or `"unmarked"`): saved
  pieces alone cannot confirm staging, and status-only `recovery confirm`
  or `query`/`answer` refuses without writing `DESTINATION` or
  `STORE/staged`. Review the receiver store and destination, then obtain
  fresh approval to complete staging on `next_attempt` (zero missing
  piece bytes) via mailbox `resume receive` and `resume send`, stream
  `resume stream send` and `resume stream receive`, or an eligible
  `stage-file` envelope with `resume receive-file`.

## Confirm only with fresh approval

The report describes progress. Different transfers can have identical
progress. Independently verify the selection, peers, paths, pin and
attempt again. Approve the [local mailbox](stream_status.md#local-unauthenticated-mailbox-limits)
only if both processes can share an exclusive private directory.
The mailbox exposes the pin and missing indices in plaintext and
does not authenticate either peer.

For the example, proceed only if the reviewed next attempt is 2.
Choose a new, absent mailbox path under a directory with mode `0700`.
Use a trusted absolute CLI path. Keep both executables on the same
revision because confirmation checks the exact reports from both roles.

```sh
./recovery confirm "$PWD/cli" pad/tx pad/item desk/rx desk/out mail-2 cedar724 pad desk "$pin" 2 <review.json
```

Confirmation checks the report again before starting the status pair.
If anything has changed, stop and inspect again. Do not edit the report.
An exchange can spend an attempt even when the answer is lost.
The command writes a staged confirmation to stdout. Partial results
and failures go to stderr. Check the exit code before using the result.

| Exit | What to do |
| --- | --- |
| 0 | Lost or unconfirmed reply recovered: staging is confirmed with zero payload bytes. Stop without resending. |
| 4 | Unfinished delivery: pieces are missing and zero payload bytes crossed. Re-run `inspect-pair` and obtain fresh approval to finish on a higher attempt via a new empty mailbox, a fresh paired stream, or an eligible `stage-file` UTF-8 envelope with `resume receive-file`. |
| 3 | Confirmation refused before exchange. Review the inputs and checkpoint evidence; if all pieces are present with an `absent` or `unmarked` destination, finish staging on an approved transfer attempt rather than retrying `recovery confirm`. |
| 2 | Check the command arguments. |
| 1 | Outcome unknown. Preserve the mailbox and both stores, stop both peers, and re-run `inspect-pair` before any higher approved status check; do not resend payload while status is unknown. |
