# Slow-link reconciliation experiment

A thousand missed events can be found, delivered and verified in **two
application round trips** in the tested in-memory histories. The shipped planner needs 2,003 to 5,999 sequential
questions to find the same gaps, before delivering anything. This is an
[experiment](../reconcile/slow_link.blood) with private functions. No
worker, wire format or public API uses it.

## Exchange

1. The sender offers one full digest of its frozen log and a 64-bit hint
   for each block of up to 128 entries from one writer. The peer lists the
   ticks it holds in unequal blocks as runs. If every hint and the full
   digest agree, it answers "done" and the exchange ends after one turn.
2. The sender ships every missing entry, plus any listed ticks it does not
   have itself. The peer merges into a trial copy, rebuilds the sender's
   log from it and checks the full digest. Only then does it commit and
   acknowledge.

Hints only choose what to send. A false match, a content conflict or a
peer edit that disturbs the check ends in a refusal with the peer
unchanged. The caller must then fall back to the [exact planner](../reconcile/plan.blood).
A high tick never closes a gap.

## Observed costs

One writer, 4,000 sender entries, 1,000 missing except in the first row.
Control bytes count both directions without the entries or the four-byte
frame prefixes.

| Missing | Turns | Control bytes | Entry bytes | Planner turns | Planner bytes | Level-batched turns |
|---|---:|---:|---:|---:|---:|---:|
| None | 1 | 1,809 | 0 | 1 | 424 | 1 |
| Last 1,000 | 2 | 2,117 | 70,033 | 2,003 | 774,374 | 13 |
| Middle 1,000 | 2 | 2,122 | 70,033 | 2,007 | 776,108 | 13 |
| Every fourth | 2 | 6,567 | 69,478 | 5,999 | 2,399,718 | 13 |
| Pairs | 2 | 4,567 | 69,480 | 4,767 | 1,914,688 | 13 |

Planner figures cover the audit only, so delivery adds at least one more
turn. Its bytes include frames and exact probes. They come from running
`measure_audit` in the [cost harness](../workflow/costs.blood) on the same
histories with peer 2, in a disposable copy. That fixture is not checked
in. The checked-in tests reproduce its turn counts and the range-query
part of its bytes. Level batching sends one tree level per turn and asks
the same number of questions, so it saves turns but almost no bytes.

4,000 interleaved peer edits leave the "every fourth" row unchanged. Four
writers with paired gaps and 1,000 peer edits take two turns and 6,150
control bytes.

## Block width

Control bytes for one writer. Sparse ticks are all odd, as when a clock
jumps past other writers' edits, so no two ticks share a run.

| Ticks | Missing | 32 entries | 128 entries | One block |
|---|---|---:|---:|---:|
| Dense | None | 6,312 | 1,809 | 304 |
| Dense | One | 6,497 | 1,994 | 492 |
| Dense | Every fourth | 12,862 | 6,567 | 4,482 |
| Sparse | None | 6,348 | 1,817 | 304 |
| Sparse | One | 6,647 | 2,500 | 16,474 |
| Sparse | Every fourth | 20,398 | 14,447 | 12,478 |

With dense ticks the runs do the work and hints add little. Blocks earn
their place on sparse ticks with few gaps. 128 is a compromise.

## Evidence

- **Proved within bounds.** The [proof](../reconcile/slow_link_proof_tests.blood)
  runs the real exchange on every combination of two writers, two ticks
  and six cases per entry, including conflicting contents. It exhausts
  1,296 states and 5,184 edges at block widths 1 and 2, once with normal
  hints and once with hints that always agree. Done means the peer holds
  the direct union. Fallback means it is unchanged. Normal hints fall
  back only on a conflict. No run takes more than two turns.
- **Tested.** The [tests](../reconcile/slow_link_tests.blood) compare the
  thousand-event cases with a direct merge. They also cover forced false
  hints, stale or misrouted messages, dropped and unoffered entries,
  malformed runs and replay.
- **Mutations.** Ignoring the full digest, allowing unoffered entries,
  committing before the check and finishing early on hints alone each
  made the intended assertions fail.

Assumptions are a frozen honest sender, reliable ordered turns and no
collision in the full BLAKE3 digest. The proof covers neither the
thousand-event size nor real I/O.

## Before adopting it

- **Frames.** The entries here exceed the workflow's 65,536-byte frame.
  They need several frames in one turn, without waiting between them.
- **Transport.** These are application turns. Connection setup, loss and
  congestion control can add network round trips. No real or simulated
  slow link was measured, and neither was CPU time.
- **Equal logs.** They cost 1,809 bytes against 424 for the planner. Asking
  the planner's first question beforehand would fix that but add a third
  turn whenever there is a gap.
- **Many writers.** Each writer needs its own block, so a log of singleton
  writers sends one hint per entry.
- **Durability and limits.** Persistence, restart between turns and
  size limits on untrusted messages are not implemented.

## Reproduce

Observed on base `ff323d6` plus these files, Blood 0.0.26 (`9278c48e`),
native engine, deterministic inputs and no random seed.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test reconcile/slow_link_tests.blood reconcile/slow_link_proof_tests.blood --engine native --show-output
```
