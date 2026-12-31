# Rehearsing cleanup after checkpoint closure

This offline Linux [test](../link_lab/closed_cleanup_trial_tests.blood)
asks what happens if a stopped checkpoint loses its numbered pieces.
[Closing a checkpoint](chunks.md#close-a-stopped-checkpoint) still retains
every file. Circulation has no cleanup command or expiry policy.

The parent creates a fresh private temporary directory with two separate
deliveries of the same invented 65,539 bytes. Each has its own run and plan.
Before closing the first delivery, the test releases a copy. The original,
released copy, second delivery, manifest, seal and three extra files
(`01`, `2`, `note`) must keep their names, identities and contents.
Only the test harness removes the whole temporary tree at teardown.

## Conditions for the trial

The [rehearsal](../link_lab/closed_cleanup_trial.blood) has a fixed target.
The test owner must stop all attempts, have exclusive control, designate
the checkpoint disposable and explicitly approve cleanup for its plan pin.
Each worker reconstructs the expected pin from the invented sender review.
File contents and earlier release approval grant no permission.

1. Compare the manifest with the pin. Require `checkpoint_state` to return
   `Closed` for the canonical manifest and exact seal. Calling `close_chunks`
   first could seal an open transfer.
2. Check **all** planned slots before unlinking any. Keep only the indices
   and lengths of intact pieces. Skip holes. A conflict or read error stops
   the attempt. Under the same exclusive ownership, `close_chunks` rechecks
   the slots and flushes the directory containing the existing seal.
3. After confirmation, unlink each verified numbered entry and flush its
   directory. Stop on either error. Retry with fresh intent and reinspection.

The tests compare files before and after each refusal. They exercise an
open checkpoint, missing authorization or ownership conditions, the other
run's pin, noncanonical encoding, a mismatched seal, a corrupted last piece
and a last slot pointing to the other delivery through a symbolic link.
An injected failure confirming the seal must also leave piece zero in place.

## Observed logical bytes per attempt

| Attempt | Confirmed removal | Retained pieces | Uncertain | Already absent |
| --- | ---: | ---: | ---: | ---: |
| Successful run after a refused flush | 65,539 | 0 | 0 | 0 |
| First unlink followed by a failed directory flush | 0 | 3 | 65,536 | 0 |
| Fresh process after interruption | 3 | 0 | 0 | 65,536 |
| Repeat after completion | 0 | 0 | 0 | 65,539 |

The interruption is a separate run. The parent waits for the first unlink,
kills the blocked worker before its directory flush, checks for SIGKILL and
compares the remaining files. The killed worker returns no count. A fresh
process sees the gap and confirms only the three-byte tail. A missing entry
earns no credit. The seal continues to block late and duplicate puts and
release using the earlier approval, even to a fresh destination.

Counts cover planned pieces only. The trial assumes one trusted owner and
no competing access or shared storage. It measures neither freed disk
blocks nor erasure. Process termination and injected errors cannot establish
power-loss durability. These observations introduce no production guarantee,
application permission, or change to retention policy.

## Reproduce

Use the pinned toolchain after [package setup](../README.md#package-setup).
The native test re-executes itself through Linux procfs. It accepts no
checkpoint paths and needs no network or service.

```sh
BLOOD_JOBS=1 BLOOD_NO_VERDICT_CACHE=1 blood --frozen test --engine native link_lab/closed_cleanup_trial_tests.blood
blood --frozen lint link_lab/closed_cleanup_trial.blood link_lab/closed_cleanup_trial_tests.blood
```
