# Expiry during offline binary delivery

This [private caller](../link_lab/binary_expiry_trial.blood) rehearses
one receiver decision with invented data. Expiry closes a delivery ID.
It says nothing about whether the receiver still has the bytes. An
application would need separate authority for any release, import,
disposal or new delivery. See the [selection rules](weftbook.md).

## What the caller checks

The receiver supplies the approved plan pin, retention deadline and
permission independently of each request. The pin includes the delivery
ID, both endpoint labels, length, whole digest and ordered piece hashes.
The test creates private temporary directories and provisions fixed slots
locally. No request supplies a path, creates a slot or chooses a deadline.

Before forwarding an opening query, a piece or a closing query to
[LocalBinary](../link_lab/binary_endpoint_adapter.blood), the caller
checks permission and the request pin. It reopens the exact plan, the
saved pin and deadline, and any expiry record. A missing or conflicting
approval, an invalid record or an unknown virtual tick puts the delivery
on hold. A denied or misaddressed request gets no status.

At or beyond the deadline, the caller retires its active attempt before
writing an expiry record bound to that pin and deadline. A failed write
or directory flush leaves the result on hold. When the record is already
visible, the caller checks its bytes and retries the directory flush.
Only confirmed closure permits an authorized `Expired` answer tied to
the query. The caller refuses pieces and opens no new attempt. Even a
lower tick cannot reopen a sealed slot.

## Observed schedules

The [native tests](../link_lab/binary_expiry_trial_tests.blood) use
65,539 invented bytes, split into a full piece and a three-byte tail.

- At tick 9 the tail and closing query succeed for a deadline of 10.
  Moving just the closing query to tick 10 retains both pieces without
  assembling a copy.
- A has the first piece. B has identical bytes under a different pin
  and a staged copy whose closing reply was lost. At tick 10 A's queued
  tail arrives. The test interrupts the directory flush after the expiry
  record becomes visible. It recreates the caller and endpoint in the
  same process and fails the flush again. Status and the old put stay on
  hold. A successful flush allows explicit expiry. Neither the old put
  nor an attempt with a higher number advances the transfer.
- B expires separately after its deadline of 20. Its earlier staging
  answer fails the fresh query check. The test compares file names,
  metadata and bytes across closure, including both counters, the
  original, retained pieces, B's copy and its staging record. Only the
  two expiry records are added. A separate approval for C starts with
  both pieces missing.
- A changed plan, altered deadline, foreign expiry record or unknown
  tick blocks progress. The tests also check a wrong pin, denial and a
  damaged tail. Checking expiry only on opening queries made the queued
  tail test fail at `assert late is .Hold`. Restoring the check on every
  operation passed the same schedule.

Run from the workspace with the pinned compiler.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood --frozen test --engine native link_lab/binary_expiry_trial_tests.blood
blood --frozen lint link_lab/binary_expiry_trial.blood link_lab/binary_expiry_trial_tests.blood
```

These observations assume one serialized owner, intact private storage
between calls and trustworthy virtual ticks when supplied. Time advances
only between operations. The trial exercises a caller restart and an
injected I/O error. It covers no process kill, power loss, clock recovery,
concurrent access or live transport. There is no background expiry,
deletion, sender notification or change to the raw endpoint, wire format
or CLI. This rehearsal establishes no production retention guarantee.
