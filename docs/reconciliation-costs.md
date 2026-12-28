# What makes an audit expensive?

The dominant problem in this fixture is unnecessary subdivision. At 1,024
sender entries, adding one peer-local edit per tick turns a 416-byte audit
into 746,550 bytes, even though every sender entry is present. The existing
range comparison includes peer-local entries between the endpoints. A
count mismatch forces the planner to split, all the way to exact probes.

**Next experiment** is to compare summaries within each writer's own
sequence. Keep exact checks for holes. First prove the selected entries
match the direct intersection, including mixed-author receipts and rollback.
Measure the extra queries when many writers have only one edit each.
No change to the current wire format or planner is included here.

## Reproduce

From the root with Blood 0.0.26 run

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

## Native fixture results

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
checks all 64 receiver masks for three ticks and two writers.

## CPU and memory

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
