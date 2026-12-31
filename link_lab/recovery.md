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

For the original attempt 1 examples, compare these outcomes.

- After the lost reply, expect both counters at 1, next attempt 2,
  an empty missing list and a staged destination.
- After the [piece interruption](../docs/i2p.md#restart-after-a-piece-is-cut-short)
  instead, expect index 1 missing, three bytes remaining and an absent
  destination. The receiver still has the first piece.
- If no pieces are missing but the destination is absent or unmarked,
  stop. The saved pieces alone cannot confirm staging.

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
| 0 | Staging confirmed. Stop without resending. |
| 4 | Pieces are missing. Review the result before separately approving any transfer on a higher attempt. |
| 3 | Confirmation refused. Review the inputs and checkpoint evidence. |
| 2 | Check the command arguments. |
| 1 | Outcome unknown. Preserve the mailbox and both stores. Stop both peers before inspecting again. |
