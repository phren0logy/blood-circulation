# Rehearse a binary transfer handoff

These [Linux tests](../link_lab/binary_handoff_tests.blood) exercise two
interruptions from [Replacing a transfer implementation](architecture.md#replacing-a-transfer-implementation).
They use the [raw binary endpoint](../link_lab/binary_endpoint_adapter.blood)
and [wire frames](../link_lab/binary_wire.blood) offline.

After [package setup](../README.md#package-setup), run from the workspace
root as an ordinary Linux user with access to `/proc/self/exe`. The test
expects directory permissions to block reads, so a privileged account
that bypasses them will fail the isolation check.

```sh
unset BLOOD_DB BLOOD_TOOLCHAIN
export BLOOD_JOBS=1 BLOOD_NO_VERDICT_CACHE=1
blood --frozen test --engine native link_lab/binary_handoff_tests.blood
blood --frozen lint link_lab/binary_handoff.blood link_lab/binary_handoff_tests.blood
```

The driver creates private temporary directories and supplies all inputs.
Each case uses the same 65,539 invented bytes. Start with zeros and set
offsets 0, 65,535, 65,537 and 65,538 to 255, 43, 253 and 151 respectively.
The last three bytes form piece 1. The contents are opaque.

## What crosses the handoff

One child owns both endpoints for attempt 1. The driver waits for that
child to exit, checks both stores and copies just the selected records to
fresh directories. It blocks traversal into the original pair until the
replacement child exits. The child checks that reads of both original
plans fail with permission denied. The driver then reopens the originals
and compares the complete file inventory and bytes.

The [read-only check](../link_lab/binary_handoff.blood) takes the expected
ID, sender, recipient, length, whole digest, piece digests and progress
from the fixed scenario. Agreement between the two saved plans alone
cannot establish intent. Both counters must still record attempt 1.
The check reopens the frozen selection and verifies the receiver's
pieces, assembled copy and staging record against the expected state.
It runs before reserving attempt 2 because a normal query can create a
missing staging record.

## Observed with Blood 0.0.28

| Transfer | Interruption on attempt 1 | Approved attempt 2 |
| --- | --- | --- |
| A, receiver replacement | The receiver staged both pieces. The sender lost the closing reply. | One fresh opening query confirmed A. Zero payload bytes crossed. The staged file kept its identity. |
| B, sender replacement | The receiver saved piece 0. The sender lost its acknowledgment. | One opening query requested only piece 1. Three bytes crossed, followed by one closing query. Piece 0 kept its identity. |

Both runs first withheld approval and observed no queries or payload.
On success both counters reached 2, both plans kept the original ID and
the private staged bytes matched the full input exactly.

Nine refusals cover either missing counter, a reset sender counter,
a missing staging record, a missing staged file, a lost first piece,
a missing or changed selection and two matching plans for a different
recipient. Each left the supplied files unchanged, with no reservation,
query, payload or new publication. As a negative control, starting a new
delivery on missing evidence failed the missing-record test at
`assert !confirmed`. Restoring the refusal made it pass.

## Limits

This is observed behavior for two fixed transfers. Each phase runs both
roles in one process with the same adapter and separate stores. The test
assumes cooperative local processes, one owner at a time, independent
receiver consent and fresh sender approval. Permission changes prevent
accidental reuse of old paths. They provide no sandbox against a process
that can change them back.

The rehearsal does not establish interoperability with another
implementation, peer authentication, power-loss durability, retention,
closure or recovery of older acknowledgments. It stops at private staging.
The receiving application still controls release, access and import.
