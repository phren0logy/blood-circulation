# Check a stopped transfer on one host

Use this when you control both private stores and need to know what
survived an interruption. Stop both peers and keep one exclusive owner
per store throughout inspection, confirmation and transfer. Preserve the frozen
source, original destination, stores and any earlier mailbox. Never
reset a counter or infer approval from saved files.

Inspection and [review](#review-before-requesting-approval) read local evidence.
`recovery confirm` asks for status
through a fresh private mailbox and sends no file bytes. It stops even
if pieces are missing. With separate approval, [`recovery finish`](#finish-a-partial-transfer)
can send missing pieces and stage the file. When all pieces are already
saved, [`recovery stage`](#stage-from-saved-pieces) can complete staging
with zero payload bytes.
None of these steps authorizes import, release or job acceptance.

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

## Review before requesting approval

Keep both peers stopped. Independently check the selected record and
revision, frozen bytes, original paths, ID, peers and plan pin. A report
describes progress only. For example, `missing` of `[0]` and 65,536 bytes
remaining can describe a one-piece file or a longer file with its tail
already saved. Even an exact match cannot identify the selection or
establish what either peer knows.

Use the saved line unchanged, including its final newline. From the same
private working directory as the inspection, run

```sh
./recovery review pad/tx pad/item desk/rx desk/out cedar724 pad desk "$pin" <review.json
```

Review compares the line with a fresh local inspection and checks the
sender's piece and byte counts. Exit 0 prints the proposed next attempt
in exact decimal, saved and missing piece counts, remaining bytes and
destination state. It starts no child, creates no mailbox, changes no
files and reserves no attempt. It grants no approval. Never feed its
text to another command or start an exchange automatically.

On exit 3, stop and preserve the evidence. A stale or malformed report,
changed source, conflicting evidence, stop marker or exhausted counter
blocks review. Exit 2 means incorrect usage and exit 1 means an I/O
failure. Discard output on failure. Never edit the report or reset a
counter. If only progress changed, inspect again with both peers stopped.

Compare the findings before asking either side for approval.

- **Every piece missing** (zero saved): stop for a separate full transfer
  review. In the attempt 7 example above, both pieces are missing and
  65,539 bytes remain. `recovery finish` is inapplicable.
- **Staged locally** (`missing` empty, `remaining_bytes` 0, `destination`
  `"staged"`): after the lost reply on attempt 1, expect both counters at
  1 and `next_attempt` 2. Staging is already complete; stop without
  resending, or separately approve status confirmation on attempt 2 with zero payload bytes via
  `recovery confirm` or a fresh paired stream (`resume stream query` and
  `resume stream answer`).
- **Some pieces saved** (non-empty `missing`, `destination` `"absent"`):
  after the [piece interruption](../docs/i2p.md#restart-after-a-piece-is-cut-short),
  expect `[1]` missing, three bytes remaining and an absent destination
  while piece 0 stays saved. If the outcome is uncertain, seek approval
  to [confirm status](#confirm-only-with-fresh-approval) first. That
  check can spend an attempt. Inspect and review again afterward.
  With separate approval from both sides, use
  [`recovery finish`](#finish-a-partial-transfer) on `next_attempt`.
  Other options include `resume receive` and `resume send` in a
  new empty private mailbox, `resume stream send` and `resume stream
  receive` on a fresh stream, or [`resume receive-file`](parcel_receive.md)
  from an approved `circulation-link stage-file` envelope when the source
  is valid UTF-8 up to 4 MiB and the transfer ID has 8–48 characters.
- **Unfinished staging with all pieces present** (`missing` empty,
  `remaining_bytes` 0, `destination` `"absent"` or `"unmarked"`): saved
  pieces alone cannot confirm staging, and status-only `recovery confirm`
  or `query`/`answer` refuses without writing `DESTINATION` or
  `STORE/staged`. Both `confirm` and `finish` refuse this state. Review
  the receiver store and destination, then obtain fresh approval for
  [`recovery stage`](#stage-from-saved-pieces) on `next_attempt`.
  Other options include mailbox `resume receive` and `resume send`, stream
  `resume stream send` and `resume stream receive`, or an eligible
  `stage-file` envelope with `resume receive-file`.

## Stage from saved pieces

Use `stage` only if an interruption left every piece intact but no
staging marker. Stop both peers and keep exclusive control of the stores,
source and destination throughout. The command cannot exclude other
writers. If you cannot ensure this, stop and preserve the evidence.

For example, suppose attempt 1 stopped after the last piece. Save and
review the exact `inspect-pair` line as shown above. If the receiver
had already published the file, the line might read

```json
{"version":1,"sender_counter":1,"receiver_counter":1,"next_attempt":2,"missing":[],"remaining_bytes":0,"destination":"unmarked"}
```

An `absent` destination also qualifies. Never edit the report, remove a
marker or pipe inspection into `stage`. Independently verify the selected
file, original paths, ID, peers and pin. Obtain approval from both sides
to stage on attempt 2 through a fresh private local mailbox. The mailbox
exposes the pin in plaintext and cannot authenticate a peer. Choose an
absent path under a private directory with mode `0700`. Use trusted
executables built from the same revision.

```sh
./recovery stage "$PWD/cli" pad/tx pad/item desk/rx desk/out mail-2 cedar724 pad desk "$pin" 2 <review.json
```

The command repeats inspection and checks the report, attempt and stores
before creating the mailbox. It runs `resume receive` and `resume send`
once. The receiver publishes an absent file or keeps an exact copy in
place, then records staging. Exit 0 requires both roles to report zero
pieces and zero payload bytes, both counters at the approved attempt,
an empty mailbox, unchanged saved file identities, a verified whole
file and its marker. Compare `cmp pad/item desk/out` and stop.

Exit 3 means refusal before exchange. Preserve the evidence and inspect
again. Exit 2 means invalid arguments. On exit 1, the attempt may be
spent and the file may already be staged. Stop both peers, keep the
mailbox, stores and destination, and run `inspect-pair` again before any
separately approved action. Never retry automatically.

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
| 4 | Pieces are missing and zero payload bytes crossed. Re-run `inspect-pair` and [review](#review-before-requesting-approval) before requesting fresh approval on a higher attempt. If nothing was saved, review the full transfer separately. |
| 3 | Confirmation refused before exchange. Review the inputs and checkpoint evidence; if all pieces are present with an `absent` or `unmarked` destination, finish staging on an approved transfer attempt rather than retrying `recovery confirm`. |
| 2 | Check the command arguments. |
| 1 | Outcome unknown. Preserve the mailbox and both stores, stop both peers, and re-run `inspect-pair` before any higher approved status check; do not resend payload while status is unknown. |

## Finish a partial transfer

Use `finish` only when some verified pieces are saved, others are
missing and the bound destination is absent. If every piece is missing,
review the full transfer separately. If every piece is present, follow
the [inspection guidance](#inspect-without-spending-an-attempt) for
staged or unfinished copies. Never remove a marker to force a retry.

For example, suppose attempt 1 stopped during the second piece of the
65,539-byte example. After reviewing the partial report, you approved
`confirm` on attempt 2 and it exited 4. That check spent attempt 2.
Keep its mailbox and take a new report with both peers stopped.

```sh
(set -C; ./cli resume inspect-pair pad/tx pad/item desk/rx desk/out cedar724 pad desk "$pin" >review-3.json) || exit 1
cat review-3.json
```

```json
{"version":1,"sender_counter":2,"receiver_counter":2,"next_attempt":3,"missing":[1],"remaining_bytes":3,"destination":"absent"}
```

Stop if the report differs. Verify the original selection, frozen source,
destination, stores, ID, peers and plan pin independently. Obtain explicit
approval from both sides to transfer piece 1 and stage this file on
attempt 3. The local mailbox exposes the missing bytes, indices and pin
in plaintext. Use a new, absent path under a private directory with mode
`0700`, with both executables trusted and built from the same revision.
Do not pipe inspection directly into `finish`.

```sh
./recovery finish "$PWD/cli" pad/tx pad/item desk/rx desk/out mail-3 cedar724 pad desk "$pin" 3 <review-3.json
```

The command compares a new inspection with the exact reviewed line and
checks both stores before creating the mailbox. It runs `resume receive`
and `resume send` once. Exit 0 requires both reports to agree with the
reviewed transfer, both counters to match the attempt, an empty mailbox
and verified staging. Expect one piece and three payload bytes. Piece 0
stays in place. After success, compare the complete file with
`cmp pad/item desk/out` and stop.

Exit 3 means refusal before exchange. Keep the evidence and inspect
again. Exit 2 means invalid arguments. On exit 1, bytes may already
have crossed and the destination may be staged. Keep both stores, the
mailbox and destination, stop both peers and inspect again. Check status
before considering another transfer. Never retry automatically.
