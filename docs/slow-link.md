# Slow-link reconciliation experiment

A thousand missed events can be found, delivered and verified in **two
application round trips** in the tested in-memory histories. The shipped
planner needs 2,003 to 5,999 sequential
questions to find the same gaps, before delivering anything. This is an
[experiment](../reconcile/slow_link.blood) with private functions. No
worker, wire format or public API uses it.

## Exchange

1. The sender offers one full digest of its frozen log and a 64-bit hint
   for each block of up to 128 entries from one writer. The peer lists the
   ticks it holds in unequal blocks as runs. If every hint and the full
   digest agree, it answers "done" and the exchange ends after one turn.
2. The sender ships every missing entry, plus any listed ticks it does not
   have itself, in as many frames as needed without waiting between them.
   The peer merges into a trial copy, rebuilds the sender's log from it and
   checks the full digest. Only then does it commit, save and acknowledge.

Hints only choose what to send. A false match, a content conflict or a
peer edit that disturbs the check ends in a refusal with the peer
unchanged. The caller must then fall back to the [exact planner](../reconcile/plan.blood).
A high tick never closes a gap.

## Frames and limits

Every message is the text of one [frame](../framing/codec.blood),
1 to 65,536 bytes of UTF-8 behind a four-byte length. The workflow and
the experiment share one codec. It needs no host capabilities. The
workflow still owns stdin and translates codec errors for its callers.

The second turn is a header, then the entries cut into pieces. The header
names the route, the offer id, the listed ticks and the total entry bytes.
Pieces are raw text in order. Each fills its frame, up to three bytes short
to keep a character whole. Only the last may be shorter. The receiver
checks each frame before keeping it and holds the pieces in memory.

These limits end in a refusal, never a partial import:

- The offer, answer and header must each fit one frame.
- Entries total at most 4,194,304 bytes per exchange, so at most 65 pieces.
- One message may list at most 262,144 peer ticks.

## Restart between turns

The sender saves its frozen log and the encoded offer. The peer saves its
replica and the offer text. After a restart the sender must rebuild the
exact saved offer, and the peer opens the saved offer again and sends a new
answer. Pieces already received are lost, and the whole second turn is sent
again. A retry adds turns. The two-turn figure is for an uninterrupted run.

The peer must save its replica before it sends the acknowledgement. If the
acknowledgement is lost, the reopened peer already holds the union and a
replay changes nothing. The [caller](../reconcile/slow_link_restart_tests.blood)
that does this with files exists only in the tests.

## Observed costs

One writer, 4,000 sender entries, 1,000 missing except in the first row.
Control bytes count both directions without the entries or the four-byte
frame prefixes.

| Missing | Turns | Control bytes | Entry bytes | Planner turns | Planner bytes | Level-batched turns |
|---|---:|---:|---:|---:|---:|---:|
| None | 1 | 1,809 | 0 | 1 | 424 | 1 |
| Last 1,000 | 2 | 2,130 | 70,033 | 2,003 | 774,374 | 13 |
| Middle 1,000 | 2 | 2,135 | 70,033 | 2,007 | 776,108 | 13 |
| Every fourth | 2 | 6,580 | 69,478 | 5,999 | 2,399,718 | 13 |
| Pairs | 2 | 4,580 | 69,480 | 4,767 | 1,914,688 | 13 |

Planner figures cover the audit only, so delivery adds at least one more
turn. Its bytes include frames and exact probes. They come from running
`measure_audit` in the [cost harness](../workflow/costs.blood) on the same
histories with peer 2, in a disposable copy. That fixture is not checked
in. The checked-in tests reproduce its turn counts and the range-query
part of its bytes. Level batching sends one tree level per turn and asks
the same number of questions, so it saves turns but almost no bytes.

4,000 interleaved peer edits leave the "every fourth" row unchanged. Four
writers with paired gaps and 1,000 peer edits take two turns and 6,163
control bytes.

The entries in these rows take two frames. A separate run sent 1,000 events
of about 1,000 bytes, 1,055,188 bytes in all, as 17 frames in the second turn.

## Block width

Control bytes for one writer. Sparse ticks are all odd, as when a clock
jumps past other writers' edits, so no two ticks share a run.

| Ticks | Missing | 32 entries | 128 entries | One block |
|---|---|---:|---:|---:|
| Dense | None | 6,312 | 1,809 | 304 |
| Dense | One | 6,507 | 2,004 | 502 |
| Dense | Every fourth | 12,875 | 6,580 | 4,495 |
| Sparse | None | 6,348 | 1,817 | 304 |
| Sparse | One | 6,657 | 2,510 | 16,484 |
| Sparse | Every fourth | 20,411 | 14,460 | 12,491 |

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
- **Delivery proved within bounds.** A [second proof](../reconcile/slow_link_delivery_proof_tests.blood)
  walks the second turn one 48-byte piece at a time for every sender
  history of one writer with three ticks. It allows any number of restarts
  and one damaged stream per attempt. Faults include a dropped, repeated, swapped, cut or
  stale frame, a continued old attempt or a hidden tick list. It exhausts
  1,126 states and 4,284 edges. Saved and acknowledged mean the union.
  Refused means the exact replica from before. Only a conflict refuses an
  undamaged stream. A control that acknowledges before saving is caught.
- **Tested.** The [tests](../reconcile/slow_link_tests.blood) compare the
  thousand-event cases with a direct merge. They also cover forced false
  hints, stale or misrouted messages, dropped and unoffered entries,
  malformed runs, malformed streams, exact frame and size limits and replay.
  One peer answers in a single run but forces 19,999 separate runs in the
  repair header. The sender refuses it. Removing the header limit in a
  disposable copy failed the assertion that planning must refuse.
- **Simulated restarts.** The [restart tests](../reconcile/slow_link_restart_tests.blood)
  crash SimFs with seeds 17 and 42 between turns, between pieces and before
  the acknowledgement, for four thousand-event gap patterns. An injected
  write error and a full disk send no acknowledgement and keep the old file.
- **Mutations.** Merging before the check, ignoring the digest, allowing
  unoffered entries, skipping the size check, accepting short middle pieces,
  dropping the delivery limit, resuming a changed offer and losing a byte
  between pieces each made the intended assertions fail. Finishing early on
  hints alone was checked on the earlier single-frame version only.

Assumptions are a frozen honest sender, reliable ordered turns and no
collision in the full BLAKE3 digest. The delivery proof also assumes atomic
saves and a caller that ends the turn at the first refusal. The proofs cover
neither the thousand-event size nor real I/O.

## Local stream check

On base `f849c94` the [socket test](../reconcile/slow_link_socket_tests.blood)
used Blood’s unnamed Unix socket pairs. One process drives both ends,
writing the length one byte at a time and reading at most 997 bytes at
once. The first two attempts lose the end of the last frame, once inside
its length prefix and once inside the body. Neither sends a receipt or
changes the peer. A fresh connection restores all 1,000 missing entries
across four writers, saves to SimFs and returns the expected receipt.
A second check sends a whole repair in a single socket write. The reader
uses each length prefix to separate adjacent frames. Losing the last
byte leaves the old replica intact. Repeating the full write succeeds.

The delivery proof passes repair frames through this same codec. At every
cut it checks that each proper byte prefix is incomplete. Returning a
complete result for a short body broke the invariant in one
step in a disposable mutation.

## Before adopting it

- **Integration.** No independent workers exchange these repairs yet.
  The socket tests do not drive fallback to the planner.
- **Transport.** These are application turns. Connection setup, loss and
  congestion control can add network round trips. No real or simulated
  slow link was measured, and neither was CPU time.
- **Equal logs.** They cost 1,809 bytes against 424 for the planner. Asking
  the planner's first question beforehand would fix that but add a third
  turn whenever there is a gap.
- **Many writers.** Each writer needs its own block, so a log of singleton
  writers sends one hint per entry.
- **Durability.** Restarts were simulated. No process was killed, no lock
  was taken and power loss was not tested.
- **Interrupted deliveries.** Received pieces are not kept, so a link that
  drops often resends up to 4 MiB each time. The [chunk checkpoint](chunks.md)
  is an existing way to keep them.
- **Larger gaps.** Beyond the limits the caller needs the planner. Splitting
  one repair over several exchanges is not implemented.

## Reproduce

Observed on base `2718cbe` plus these files, Blood 0.0.26 (`9278c48e`),
native engine, deterministic inputs and the SimFs seeds above.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test reconcile/slow_link_socket_tests.blood reconcile/slow_link_tests.blood reconcile/slow_link_proof_tests.blood reconcile/slow_link_delivery_proof_tests.blood reconcile/slow_link_restart_tests.blood --engine native --show-output
```
