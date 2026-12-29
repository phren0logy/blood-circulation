# Cicatrix investigation

**Decision on 2026-12-28: keep rebuilding range summaries. Do not adopt
Cicatrix.** It returned the right digest after every edit and rollback we
tried. With our current digest it was 1.4 to 83 times slower than a rebuild
for entries up to 1 KiB, and it kept old results in memory after every edit.
Gains appeared only with entries of 8 KiB or more, and not for every edit.

## Why the current digest gains little

[Replica.span](../ranges.blood) hashes all entries in a range as one stream.
A parent digest cannot be computed from its children, so a change to one
entry means hashing every range that contains it again. Cicatrix also has to
check or fetch each entry it recorded as a dependency. That costs more than
hashing a short entry.

We also tried a binary hash tree, which can reuse unchanged halves. It gives
different digests, so using it would change the protocol. It exists only in
the lab. A receiver with extra or missing entries would also have different
positions, so it could not reuse its own tree to answer a sender's range.

## Reproduce

Use the current Blood release from the repository root. The [lab](../lab/cicatrix/adapter/spans.blood)
is a separate workspace. The checkout and the copied library files are
ignored by Git and can be deleted afterwards.

```sh
cd lab/cicatrix
git clone https://github.com/elcoosp/cicatrix.git
git -C cicatrix checkout --detach 8010797d632e2cafff9ae2a30d1cf47bcfdb3a43
mkdir circulation
cp ../../{package,replica,ranges,selection,snapshot}.blood circulation/
blood pkg lock && blood pkg fetch
BLOOD_NO_VERDICT_CACHE=1 blood test adapter/spans_tests.blood --engine native
blood build adapter.main -o /tmp/cicatrix-spans
/tmp/cicatrix-spans 4096 32 flat audit
/tmp/cicatrix-spans 4096 32 flat retention
```

The arguments are entry count, padding bytes per entry, `flat` or `tree`,
and `root`, `audit` or `retention`. Retention always uses 32 bytes.

## Correctness

The [tests](../lab/cicatrix/adapter/spans_tests.blood) passed.

- Eight seeded histories of 60 steps mix local appends, entries inserted
  from another writer, and restores of an earlier snapshot. After each step,
  every range the planner could ask for equals a fresh rebuild. The current
  digest is compared with the real `Replica.span`. This is sampled evidence.
- Cicatrix 0.1.0 has no call to remove an input. The lab must overwrite each
  removed position with an empty marker. A control that skips this step still
  gets the digest of a range that rollback removed. An adapter that forgot
  one position would therefore serve stale evidence.

The timing program also compares each result with a rebuild and stops on
any difference.

## Cost

Median microseconds over 15 edits, optimized build, i7-13700K on Linux.
Each audit asks for every range needed to locate one missing entry in the
middle. "Rebuild" is today's code. The tree rebuild hashes the whole tree once.

| Entries, padding | Edit | Rebuild | Cicatrix, current digest | Tree rebuild | Cicatrix, tree |
| --- | --- | ---: | ---: | ---: | ---: |
| 256, 32 B | append | 53 | 410 | 80 | 628 |
| 256, 32 B | middle insert | 55 | 539 | 84 | 999 |
| 256, 32 B | rollback | 53 | 477 | 79 | 620 |
| 4096, 32 B | append | 824 | 33,955 | 1,235 | 11,304 |
| 4096, 32 B | middle insert | 815 | 39,172 | 1,219 | 18,591 |
| 4096, 32 B | rollback | 830 | 35,873 | 1,239 | 12,843 |
| 4096, 1 KiB | append | 11,176 | 51,279 | 4,367 | 16,372 |
| 4096, 1 KiB | middle insert | 11,418 | 64,132 | 4,387 | 28,572 |
| 4096, 1 KiB | rollback | 11,046 | 45,084 | 4,382 | 17,198 |
| 256, 16 KiB | append | 6,379 | 5,854 | 2,163 | 1,136 |
| 256, 16 KiB | middle insert | 6,356 | 8,342 | 2,166 | 4,070 |
| 256, 16 KiB | rollback | 6,535 | 6,009 | 2,166 | 1,188 |

- Checking only the whole log was worse for Cicatrix. At 4,096 short entries
  a rebuild took 0.27 ms after an append and Cicatrix took 21 ms.
- An insert in the middle moves every later position. Splits also move when
  the log length changes. One append re-ran a median of 526 tree nodes at
  about 4,096 entries, far more than the 13 on a single path.
- Replacing one entry 200 times and checking the whole log each time grew
  resident memory by 63 MiB for 4,096 entries with the current digest, and
  by 1.3 MiB with the tree. The number of live results stayed the same. The
  [engine](https://github.com/elcoosp/cicatrix/blob/8010797d632e2cafff9ae2a30d1cf47bcfdb3a43/engine/engine.blood)
  keeps each replaced version, including its dependency list.

These timings exclude finding the changed positions, which favors Cicatrix.
They come from one run per configuration on a shared desktop. Treat small
differences as ties. We did not measure bytes sent, parallel queries,
Cicatrix's disk store or peak memory.

## When to look again

Rebuilding the measured audit digests for 4,096 short entries took under 1 ms. Revisit
if real logs make rebuilds a measured problem. Then try these in order.

1. Cache each entry's hash next to the entry. This needs no engine, but it
   also needs a digest built from entry hashes, so it is a protocol change.
2. Split ranges by key instead of position, so one insert changes one path
   on both peers. This needs a protocol proposal and new proofs.
3. Reconsider Cicatrix if entries are usually 8 KiB or more, it can remove
   inputs and it can discard old versions.

No protocol, library or persistence guarantee changed, so
[CLAIMS.md](../CLAIMS.md) needs no new proof.
