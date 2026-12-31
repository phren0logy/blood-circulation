# One object with three holders

The [offline trial](../link_lab/shared_reference_trial.blood) asks whether a
second delivery and a queue can still read the same nine invented bytes
after the first delivery closes. Only the [native tests](../link_lab/shared_reference_trial_tests.blood)
call it. Each run creates its own private temporary directory under
`/tmp`. No command, network service or caller-selected path is involved.

## What the owner knows

The fixture supplies a complete inventory on each attempt. Two independent
plan pins bind different runs to the same single piece. A separate queue
entry holds that object even when neither delivery needs it. The owner
must have exclusive control, stop attempts, designate the fixture disposable
and approve the requested action. Releasing the queue also requires explicit
approval for that queue entry, including on retry. File contents, prior
release decisions and checkpoint closure confer no authority.

Each checkpoint has a real manifest and an empty numbered slot. The trial
keeps one backing file outside the checkpoints. It uses the existing
[checkpoint rules](../link_lab/chunks.blood) to validate and seal each
delivery. The test readers follow their own entries to the backing file.
Normal checkpoint reads have no shared storage support.

One record binds the original inventory to the current holders and removal
progress. Missing or contradictory evidence stops the attempt. The test
checks that refusals leave file identities, metadata and contents unchanged.
The owner never discovers references by scanning files or matching digests.

## Observed sequence

| Completed call | Remaining holders | Retained bytes | Reclaimed this call | Already absent |
| --- | --- | ---: | ---: | ---: |
| Close A and retry after a lost result | B and queue | 9 | 0 | 0 |
| Close B | Queue | 9 | 0 | 0 |
| Approve queue release and finish | None | 0 | 9 | 0 |
| Repeat the approved release | None | 0 | 0 | 9 |

A close confirms the seal before recording detachment. If the seal alone
is visible, retrying that close confirms it again. After A detaches, B and
the queue each read the original bytes. A late put and release fail. The
queue still reads the bytes after B closes. A temporary fault that removed
the object on A's first close failed the sibling read in `queue_alone`.

The last transition durably records zero holders and removal in progress.
A retry flushes that record's directory before attempting removal. The
owner unlinks only the backing file, flushes the directory and records
completion. The tests interrupt each of those three directory flushes
before execution and after success. All six histories reopen the files and
retry. Each observes one unlink across attempts. A failed call returns no
byte count. A retry finding the object absent reports nine already absent
and zero reclaimed, even if it finishes the record.

The source, unrelated file, both released copies, manifests and existing
seals survive. The tests capture empty stdout and stderr. Only fixture
teardown removes the temporary tree.

## Limits and reproduction

These are observations from synchronous filesystem faults on Linux.
The trial assumes one honest owner, a complete supplied inventory and no
other writers, aliases or rollback. It exercises neither process death
nor power loss. Logical byte counts say nothing about freed blocks or
erasure. This adds no production cleanup, retention policy, public API,
transport behavior or delivery guarantee.

After [package setup](../README.md#package-setup), run the focused checks
from the workspace root with the pinned Blood release.

```sh
BLOOD_JOBS=1 BLOOD_NO_VERDICT_CACHE=1 blood --frozen test --engine native link_lab/shared_reference_trial_tests.blood
blood --frozen lint link_lab/shared_reference_trial.blood link_lab/shared_reference_trial_tests.blood
```
