# Per-writer reconciliation costs

For 1,024 shared entries from one writer interleaved with 1,024
receiver-local edits, the [planner](../reconcile/plan.blood) now sends
one query and exchanges 424 bytes. The previous global-only planner sent
2,047 queries and exchanged 746,550 bytes. With one hole the new planner
uses 21 queries. A writer-local interval excludes unrelated edits while
retaining exact leaf checks for gaps.

## Measured results on Blood 0.0.26

| Sender entries | Receiver | Queries | Sender entries hashed | Wire bytes both ways | Heap bytes allocated |
|---:|---|---:|---:|---:|---:|
| 64 | Equal | 1 | 64 | 416 | 10,960 |
| 64 | Gap | 13 | 188 | 5,195 | 47,192 |
| 64 | Interleaved | 1 | 64 | 416 | 16,104 |
| 64 | Interleaved with gap | 13 | 188 | 5,195 | 52,336 |
| 1,024 | Equal | 1 | 1,024 | 424 | 134,832 |
| 1,024 | Gap | 21 | 3,068 | 8,653 | 192,760 |
| 1,024 | Interleaved | 1 | 1,024 | 424 | 216,776 |
| 1,024 | Interleaved with gap | 21 | 3,068 | 8,653 | 274,664 |

The explicit writer scope adds eight bytes per range round trip compared
with the old global messages. The [index](../writers.blood) stores positions
and group starts for a mixed log, sorted stably by writer. It skips the
sort and position vector for a single writer. Build it once per frozen
snapshot. Rebuild after edits or rollback, even when the length is unchanged.
The API rejects changed lengths but cannot detect a different same-size log.

| 64-entry operation | Median µs | Instructions | Cycles |
|---|---:|---:|---:|
| Equal | 5.87 | 94,399 | 30,968 |
| Gap | 20.13 | 357,996 | 106,853 |
| Interleaved | 6.47 | 106,173 | 34,338 |
| Interleaved with gap | 20.37 | 369,824 | 109,739 |
| Sender span alone | 2.40 | 37,880 | 12,691 |

Peak process RSS was 2.4 MiB in this run. The compiler warning and memory
limitations below apply to both runs. Timings are descriptive. Tests gate
query counts and exact membership independently of machine speed.

## Mixed and singleton writers

The [additional fixtures](../workflow/writer_costs.blood) start each writer
at tick 1. For two writers with 512 edits each and 512 receiver-local edits,
the global check splits into two successful writer checks (3 queries,
1,254 bytes). Restoring a checkpoint missing one interior entry per writer
takes 39 queries and 16,012 bytes. The [process drill](../workflow/rollback.blood)
also verifies the resulting repair ticket and the reopened receiver state.

With 1,024 singleton writers, probing every writer after one failed global
check originally cost 1,025 queries. Ordinary bisection keeps an equal
log at one query, one extra receiver entry at 21 queries (8,410 bytes)
and a gap at 21 queries (8,493 bytes). A mixture of many singleton writers
and a few prolific writers can still cause one query per singleton after
a mismatch. That distribution remains a performance risk.

## Reproduce

From the root with the current Blood release run

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test workflow/costs_tests.blood --engine native --show-output
blood bench -k bench_audit --samples 12 --hw
blood test workflow/interleaved_proof_tests.blood --engine native
```

Omit `--hw` when hardware counters are unavailable. The [cost harness](../workflow/costs.blood)
uses the real planner, questions, frame encoding and decoding in both
directions, witness replies and evidence validation. It starts serials at
1 and includes the final selection. It excludes pipe I/O, storage, process
startup, repair deliveries and fixture construction. Each edit is “edit”
or “peer” in document “doc”. A gap removes sender tick n/2. Each writer
starts independently at tick 1. Interleaving adds one local edit at each
tick before applying the sender entries.

## Historical global-only baseline (d00f49c)

| Sender entries | Receiver | Queries | Sender entries hashed | Wire bytes both ways | Heap bytes allocated |
|---:|---|---:|---:|---:|---:|
| 64 | Equal | 1 | 64 | 408 | 10,736 |
| 64 | Gap | 13 | 188 | 5,107 | 46,968 |
| 64 | Interleaved | 127 | 384 | 45,390 | 469,320 |
| 64 | Interleaved with gap | 127 | 384 | 45,389 | 469,360 |
| 1,024 | Equal | 1 | 1,024 | 416 | 134,608 |
| 1,024 | Gap | 21 | 3,068 | 8,501 | 192,536 |
| 1,024 | Interleaved | 2,047 | 10,240 | 746,550 | 7,551,536 |
| 1,024 | Interleaved with gap | 2,047 | 10,240 | 746,549 | 7,551,576 |

Wire bytes include both four-byte prefixes per turn. Hash counts include
repeated visits to internal windows, excluding exact probes and receiver
work. Each sender entry contributes 39 digest input bytes in this fixture.
The [test](../workflow/costs_tests.blood) checks the query counts and
compares complete selected snapshots with a direct intersection. The
[bounded proof](../workflow/interleaved_proof_tests.blood) separately
checks all 4,096 sender and receiver mask pairs for three ticks and two writers.

## Historical CPU and memory

One local optimized benchmark run for 64 entries on 2026-12-28 yielded

| Operation | Median µs | Instructions | Cycles |
|---|---:|---:|---:|
| Equal | 6.01 | 91,683 | 31,748 |
| Gap | 20.25 | 355,097 | 107,240 |
| Interleaved | 167.46 | 3,306,421 | 885,392 |
| Interleaved with gap | 167.29 | 3,309,709 | 883,772 |
| Sender span alone | 2.39 | 37,361 | 12,691 |

Peak process RSS was 2.4 MiB for each run. The heap column measures
cumulative allocations with `std.perf.heap_bytes`. Neither metric isolates
retained object size. The planner carries no cache across audits. Measure
retained cache size separately for any proposed optimization. Blood warns
about a known optimization issue in local Clang 23.1.5. Treat timings as
indicative and repeat with a fixed compiler before setting thresholds.

The [Cicatrix experiment](cicatrix.md) measured summary computation separately.
Keep fresh digests for short entries. Reusing a digest would save hashing
work without eliminating any of the interleaved queries.

See the [Sera comparison](sera.md) for request size savings. Smaller
envelopes still leave the same number of round trips.

## Skewed histories

In the [skew fixture](../workflow/skew_costs.blood), writer 1 authors half
the entries. Each other source writer contributes one at tick one. Except
in the equal case, peer 2 adds an edit per tick. The [tests](../workflow/skew_costs_tests.blood)
restore a snapshot missing one edit for each rollback case, then compare
the full selected snapshot against a direct intersection.

| Receiver | 64 entries, queries / bytes | 256 entries, queries / bytes | 64 entries, median µs |
|---|---:|---:|---:|
| Equal | 1 / 408 | 1 / 412 | 6.67 |
| Extra edits | 34 / 10,524 | 130 / 39,840 | 61.66 |
| Prolific writer gap | 44 / 14,473 | 144 / 45,505 | 70.98 |
| Singleton gap | 34 / 10,523 | 130 / 39,839 | 61.42 |

Run `blood test workflow/skew_costs_tests.blood --engine native --show-output`
and `blood bench -k bench_audit_skew --samples 12 --hw`. Peak process RSS
was 2.4 MiB. The 256-entry extra-edits run allocated 658,960 cumulative
heap bytes. The timing caveats above apply.

One failed global query triggers a writer-range check and a probe per
singleton. A missing edit in the long range adds two queries per split
level. Keep the existing planner for this measurement. A future grouping
strategy must handle unrelated writers between singleton keys and preserve
the query budget. A second wire codec would leave this query count intact.

[Global bisection comparison](skew-comparison.md) measures both dense and sparse peer edits on this same sender.
