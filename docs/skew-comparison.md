# Global bisection on a skewed log

Keep the indexed planner for the [130-query case](reconciliation-costs.md#skewed-histories).
Switching to global bisection took **269 queries** and more than doubled
the framed traffic. The same sender needed only **17 global queries**
when the peer had one extra edit. Sender writer counts alone cannot tell
these two cases apart.

## Observed costs

The [fixture](../workflow/skew_costs.blood) contains 256 sender entries.
Writer 1 contributes ticks 1 through 128. Each of 128 other writers
contributes one entry at tick 1. In the three dense cases, peer 2
contributes an edit at every tick. The gaps remove either writer 1's
tick 64 or writer 67's only entry. The last row changes just the peer's
extras to a single edit at tick 1, with no gap.

| Peer | Indexed queries | Global queries | Indexed bytes | Global bytes | Indexed entries hashed | Global entries hashed |
|---|---:|---:|---:|---:|---:|---:|
| Equal | 1 | 1 | 412 | 412 | 256 | 256 |
| 128 extras | 130 | 269 | 39,840 | 97,508 | 384 | 1,532 |
| 128 extras, prolific gap | 144 | 269 | 45,505 | 97,507 | 636 | 1,532 |
| 128 extras, singleton gap | 130 | 281 | 39,839 | 102,249 | 384 | 1,656 |
| One extra | 130 | 17 | 39,840 | 6,740 | 384 | 764 |

After the initial mismatch, the indexed plan checks writer 1 separately
and probes all 128 singletons. Global bisection can accept most of the
singleton block together. But with an extra edit between successive ticks
of writer 1, it must repeatedly split the rest of the log. With just
one extra edit, only the branch spanning the first two keys keeps splitting.
That saves round trips while still hashing more sender entries than the
indexed plan.

The [tests](../workflow/skew_compare_tests.blood) check both full selected
snapshots against a direct intersection and assert query counts. The
[harness](../workflow/costs.blood) switches between `Plan.indexed` and
`Plan.new` on the same frozen pair. Both build the same indexes and use
the same framing and validation. Bytes include both directions and length
prefixes. Hash counts include repeated sender range visits and exclude
exact probes and receiver work.

## Reproduce

Observed on base `adaab391` with this comparison, Blood 0.0.26
(`9278c48e`), deterministic inputs and no random seed.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test workflow/skew_compare_tests.blood --engine native --show-output
blood bench -k bench_compare_skew --samples 12 --hw
```

In the 128-extra case without a gap, the indexed exchange took a median
242.2 µs and global bisection took 387.1 µs on the same machine. Both
reported 2.5 MiB peak process RSS. These timings exclude fixture setup,
the intersection check, pipe I/O and storage. Blood warned of a known
loop-vectorization issue in Clang 23.1.5 at `-O3`. Treat timings as
indicative. Omit `--hw` where hardware counters are unavailable.
