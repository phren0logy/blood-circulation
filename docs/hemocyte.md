# Hemocyte investigation

**Decision on 2026-12-28 — retain the log-derived outbox.** Hemocyte
successfully tied an edit and a job to one SQLite commit. Our append log
already lets us reconstruct missing work after an interrupted append.
A queue adds value when the application must schedule work that cannot be
reconstructed from the log or already stores its edits in a database.
Neither condition holds for the current demo.
For [selected retry](sender-retry.md), the application must also retain
its sharing decision. The approved payloads still come from the log.

## Check a rollback in memory

The [snapshot regression](../lease_lab/snapshot_tests.blood) uses Blood
0.0.27's `sql.sqlite.OpenBytes` and `export_bytes`. After aborting a paired
edit and enqueue, it opens the same image twice. Publishing on one branch
creates one job and the expected edit. The other branch still has neither.
Two fixed random sources give distinct 16-byte SQL draws on reopen. This
checks connection seeding, without relying on unpredictable data.

Only the lease lab grants SQLite `.Random`. Jobs store ordinary SQL text.
The adapter decodes replies with `std.json` and never indexes SQLite
`JsonText` or `AggJsonText` buffers. The image check cannot exercise
filesystem flushes, owner death or lease expiry. Keep the disk drill below.

## Reproduce

From the workspace root on the current Blood release, use disposable data only.
Complete [package setup](../README.md#package-setup) first on a cold cache.

```sh
blood pkg fetch --frozen
BLOOD_NO_VERDICT_CACHE=1 blood test workflow/hemocyte_baseline_tests.blood --engine native --show-output
blood test lease_lab/lease_proof_tests.blood --engine native
blood run lease_lab.main
```

The verification workflow includes these tests and the real process drill.
[The experiment package](../lease_lab/package.blood) pins
[Hemocyte at 8628c85](https://github.com/Fred-grais/hemocyte/tree/8628c85f382adc8863b89e11bfea6d0fcd464df4)
and uses the pinned Blood SQL and SQLite packages. It has its own entry
point. The demo and library have no Hemocyte dependency. The experiment
uses a temporary directory and removes it on exit.

## Recovery experiment

1. [Create the tables](../lease_lab/jobs.blood) and deliberately fail a
   write transaction after both inserting an edit and calling
   `hemocyte.enqueue_in`. Check that neither row survives. Commit a fresh
   transaction with the same operations and reopen in another process.
2. Claim the job through `Worker.drain`. Deliver writer 1's single edit
   to replica 2. Save the receiver snapshot. The [parent](../lease_lab/main.blood)
   retains the real acknowledgement and kills the child with SIGKILL
   before the handler returns. Require the signal exit status.
3. At 999 ms on the test clock, check that the edit is present, the
   receipt absent and the job still on attempt 1. A worker drains zero
   jobs. At 1,000 ms another worker reclaims it as attempt 2. Require
   redelivery to add zero entries. Inject the saved attempt 1 reply,
   accept attempt 2 and repeat it. Only the current reply inserts a receipt.
4. After the handler returns, Hemocyte deletes its job. Reopen once more
   and require one exact edit, one matching receipt, the expected receiver
   snapshot and zero live or dead jobs.

The [upstream store](https://github.com/Fred-grais/hemocyte/blob/8628c85f382adc8863b89e11bfea6d0fcd464df4/hemocyte/store.blood)
checks both job ID and attempt on deletion. That protects the queue row.
It cannot prevent an old handler from changing application state. Our
receipt transaction reads the current attempt and checks the reply before
inserting. This relies on the private table layout at the pinned revision.
The lease expiry makes a job eligible for reclaim. The attempt changes
when another worker actually claims it.

In the [file baseline](../workflow/hemocyte_baseline_tests.blood), retry
retains the same ticket. A delayed reply remains valid, the duplicate
rewrites the same receipt and a different serial is refused. Both paths
ended with one confirmed edit. The difference in reply identity is intentional.

## Write traffic

Measured on Linux with Blood 0.0.26 for one 81-byte snapshot, one interrupted
delivery, one retry and a duplicate acknowledgement. Counts are successful
filesystem calls and bytes supplied at that interface. They do not measure
physical device traffic, latency or power-loss durability.

| Phase | SQLite positional writes | Positional bytes | Receiver replacement bytes |
| --- | ---: | ---: | ---: |
| Publish edit and job | 16 | 98,628 | 0 |
| Claim and deliver before kill | 10 | 73,908 | 81 |
| Probe before lease expiry | 8 | 41,192 | 0 |
| Reclaim, retry, receipt and deletion | 25 | 164,116 | 81 |
| Total | 59 | 377,844 | 162 |

The [meter](../lease_lab/meter.blood) declines native descriptor access so
the SQLite pager routes writes through Blood's observable `Fs.write_at`.
Using the native fast path bypassed this counter. Excluded setup and final
inspection accounted for another 295,249 and 32,904 positional bytes.
The measured phases include database open and close work, except that the
killed process never closes normally. Even the early probe costs writes.

The file baseline used six atomic replacements on MemFs, totaling 662
bytes. The source and outbox used 81 and 173 bytes, the receiver twice
81 bytes and the receipt twice 123 bytes. This excludes initial empty
files, unrelated audit traffic, and filesystem work hidden inside atomic
replacement. The SQLite run used real files, separate processes and a
lease probe. Avoid extrapolating a throughput ratio from these different
access patterns. A useful follow-up would hold database connections open
and vary log size, jobs per transaction and checkpoint frequency.

## Limits and next decision

The [finite safety proof](../lease_lab/lease_proof_tests.blood) exercises
the same [attempt predicate](../lease_lab/lease.blood) and replica merge.
It substitutes in-memory state for the queue, receipts and deletion.
See [claims](../CLAIMS.md) for bounds. The process drill tests one specific
cut. The receipt commit and queue deletion remain separate. A crash
between them, active renewal, handler failures, clock skew, PostgreSQL,
competing live handlers and arbitrary retries need separate experiments
before adoption. Do not infer exactly-once delivery or eventual completion.
