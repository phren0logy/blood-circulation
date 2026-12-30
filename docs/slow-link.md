# Slow-link reconciliation experiment

A thousand missed events can be found, delivered and verified in **two
application round trips** in the tested in-memory histories. The original
serial planner needs 2,003 to 5,999 sequential
questions to find the same gaps, before delivering anything. This is an
[experiment](../reconcile/slow_link.blood). Two disposable workflow
processes exchange it over [real pipes](#independent-processes) and switch
to the exact planner by themselves when it refuses. The `circulation`
library does not expose it.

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
unchanged. The [workers](../workflow/exchange.blood) then fall back to the
[exact planner](../reconcile/plan.blood) in the same session.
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
replay changes nothing. The [simulated caller](../reconcile/slow_link_restart_tests.blood)
works this way. The process workers start a fresh exchange on restart.

## Independent processes

`exchange-sender` and `exchange-receiver` are separate
[worker processes](../workflow/exchange_worker.blood) with their own
directories. They share only a pair of pipes and the frame codec.

- The sender loads its log and reserves fresh ids in one locked step.
  A restart begins again with a new offer. Only a complete exchange can
  [confirm the frozen log for the outbox](exchange-progress.md).
- The receiver answers from one view of its log. Each commit takes the lock,
  reopens the latest replica, merges, saves and unlocks before replying.
  The lock is never held while waiting for the link.
- On any refusal, or when the log cannot be offered in one frame, the sender
  sends an `exact` marker and runs the planner. It finishes the whole audit
  before delivering, so a conflict found there leaves the peer unchanged.
- Ordinary batches hold up to 256 entries in one frame. The sender
  pipelines up to 64 batches per turn. The receiver saves each separately
  and returns their receipts together. An entry too large for one frame
  gets [a turn of its own](#streaming-one-entry). A restart keeps every
  saved batch, and the smaller gap may fit a two-turn repair.
- A conflict ends the session with exit code 8. A broken link gives 3 and a
  planner reply that does not match its question gives 5.

The [drill](../workflow/exchange_drill.blood) relays the real bytes between
the processes, compares both files with an independently written ledger
after every attempt and runs inside `verify`:

| History | Observed result |
|---|---|
| 20,000 entries, every fourth missing, 10 peer edits | 2 turns, 9 frames, 340,812 bytes |
| Same, 12 cuts at offer, answer, header, first and last piece and acknowledgement | Old file, or the union once saved. A restart takes 2 turns, or 1 after the save |
| 6,000 entries of about 1,000 bytes, last 5,000 missing, over the 4 MiB limit | 18 turns, 154 batches, 188 frames and 5,391,252 bytes |
| Same, last byte of batch 42 lost before any delivery reply | 1,312 new entries kept. The rest took one two-turn repair |
| Same, first window's reply torn or lost entirely | 2,048 new entries kept in both runs. The rest took one two-turn repair |
| One entry with 4,200,002 bytes of UTF-8 text | 3 turns, 72 frames and 4,201,369 bytes |
| Same, middle piece torn or final receipt lost | Torn piece left the old file and retry took 3 turns. Lost receipt left the union and retry took 1 turn |
| Same key with different contents at the peer | Conflict before delivery, peer file unchanged |
| 400 entries, peer imports a key the sender lacks after its answer | Repair refused, planner finished in 15 turns |
| Same import, last byte of the first grouped answer lost | Peer kept the import, no delivery began and restart took two turns |
| 400 entries, one with different text | Conflict, no batch sent, peer file unchanged |

Each cut kills one process with SIGKILL. A torn frame loses its last byte
and its writer. A lost frame never arrives and its reader is killed. The
other process sees its pipes close and exits. Bytes include frame lengths.

## Batching exact questions

The [planner](../reconcile/plan.blood) exposes independent pending ranges.
The full-log check goes alone. After a mismatch the sender takes up to
128 ranges that fit a request and its largest reply in 65,536 bytes each.
It reserves six extra bytes for each writer range reply. The existing
canonical JSON messages share a frame with one LF between messages.
JSON escapes embedded line breaks. An array of JSON strings also worked
but double escaping added 741,966 bytes over the serial baseline.

For a writer range the peer looks up the first key at or after the lower
bound in its [frozen index](../reconcile/slow_link.blood). If that key is
outside the inclusive range or belongs to a later writer, or there is no
such key, the entire interval is empty. A high tick alone says nothing
about earlier gaps. A nonempty range with a different digest still splits.
At one entry the request carries the writer, tick and full digest. The
same key with a different digest is a conflict. Neither question nor
answer carries the entry text.

The [sender](../workflow/audit_group.blood) checks every answer against
its position and fresh ID before advancing. It removes all answered
windows before adding any children. Replaying answers one by one would
let a split redirect the next answer to a child. Delivery starts only
after the entire audit succeeds.

## Pipelining delivery receipts

Each window contains at most 4 MiB of frame bodies. The [sender](../workflow/exchange.blood)
marks every batch except the last with `more` and ends the window with
`batch`. The receiver reads and saves one batch at a time. It returns one
frame containing the individual receipts in order, separated by LF. The
receiver waits until the sender has finished writing the window to reply.

The sender checks the whole list, including each route, fresh ID and full
BLAKE3 digest of the payload, before removing any pending batch. A missing,
repeated, stale or reordered receipt leaves the whole window outstanding.
The worker exits on bad evidence. A fresh attempt audits the saved history
with new IDs. An older receipt for identical bytes cannot confirm a retry.

A local edit can still introduce a conflict between the audit and a save.
The receiver keeps earlier saves, reads the remaining frames without
applying them and replies with the saved prefix's receipts followed by
the conflicting ID. The sender verifies the prefix and reports conflict.
A failed save ends the process without sending the buffered receipts.

The drill checks 27 questions and 154 batches on the oversized history.
Only ranges crossing the gap boundary need further questions in this
history. Totals include the initial offer. The three delivery windows
hold 64, 64 and 26 batches.

| Worker version | Audit turns | Delivery turns | Total turns | Framed bytes |
|---|---:|---:|---:|---:|
| Serial (`c38aa88`) | 10,013 | 154 | 10,168 | 19,135,174 |
| Grouped audit (`09345ac`) | 123 | 154 | 278 | 19,075,834 |
| Grouped audit and pipelined delivery (`b135240`) | 123 | 3 | 127 | 19,075,230 |
| Skip empty writer ranges, compare single-entry digests | 14 | 3 | 18 | 5,391,252 |

The [local benchmark](../workflow/exchange_costs.blood) forces exact mode
on 600 entries with a 100-entry prefix and the same 1,000-byte padding.
It measures framing and in-memory commits with setup outside the timer.
Before delivery pipelining, Blood 0.0.26 on Linux reported 17.19 versus
14.69 ms median per iteration,
78,311,845 versus 76,661,362 cumulative heap bytes and 6,385,664 versus
6,443,008 bytes peak process RSS, serial then grouped. A separate
`blood profile --alloc --release` including setup showed the opposite
timing order. Load varied and Clang 23.1.5 warned about optimization.
No local speedup is established. Retained data was not measured.

## Streaming one entry

When the escaped delivery would exceed one frame, the sender finishes any
preceding window first. A separate `entry` header carries the route, fresh
ID, snapshot byte count and full BLAKE3 digest. The canonical one-entry
snapshot follows in raw UTF-8 pieces using the [same size and character
checks](../framing/codec.blood) as the fast repair. Its limit is 8 MiB
including JSON overhead, at most 129 pieces plus the header. The sender
checks all missing batches before sending any. A larger missing entry
stops the attempt before delivery.

The receiver keeps incomplete bytes in memory. It verifies the digest and
requires exactly one canonical sender entry before merging into the latest
replica. Only a successful save earns the ordinary batch receipt. A cut
before the last piece loses the partial stream. A cut after the save leaves
the whole entry available to the next audit. An earlier batch can persist
even if a later entry fails. The limit bounds one snapshot on the wire.
Both processes also hold logs and working copies in memory.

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
- **Fallback and restart proved within bounds.** A
  [third proof](../workflow/exchange_proof_tests.blood) drives the same state
  machines as the processes, with one entry per batch. It covers 208 sender
  histories of one writer with three ticks and six cases per entry. An
  attempt may start with the offer or the planner, lose the link before any
  message or on either side of a save, and see the peer import one key the
  sender lacks. It exhausts 680 states and 20,176 edges. Ending empty
  intervals early removed 79 cut and import edges from the previous
  20,255. Each save still has its own cuts.
  The state count was also derived by hand. Every uncut attempt without a
  conflict ends with the saved union. A conflict present at the audit
  prevents all delivery. A cut keeps earlier
  deliveries and adds only whole sender entries. A control that acknowledges
  before saving is caught.
- **Writer gaps proved within bounds.** The [writer proof](../workflow/exchange_tests.blood)
  exhausts 81 states and 324 edges for two writers sharing two ticks.
  Each key is missing, equal or has a different document at the peer.
  The sender prepares exactly the missing entries in log order or refuses
  before any delivery on conflict. Excluding the upper tick from the
  empty-range check broke the proof in one step.
- **Single-entry streams proved within bounds.** The [stream proof](../workflow/exchange_tests.blood)
  exhausts 85 states and 84 edges. It tries every sequence of zero through
  three pieces drawn from three real pieces and a same-size substitution.
  Each sequence runs with and without a late conflict. Only the intact
  ordered entry without a conflict can save and earn a receipt. This
  assumes a trusted header and a caller stopping at the first error.
  Skipping the digest check broke the proof in three steps. Separate tests
  exercise the 8 MiB boundary, invalid headers, multiple entries in a
  stream and normal delivery windows on either side.
- **Receipt validation proved within bounds.** The [receipt proof](../workflow/audit_group_tests.blood)
  exhausts 64 states and 384 edges. Each of two single-entry batches gets
  a current, stale, swapped, altered, missing, repeated, misrouted or
  malformed receipt. Only the complete current pair retires the window.
  After rejection, that pair still succeeds. A separate 65-batch test
  checks the window limit and a delayed first reply at the next window.
- **Late conflicts proved within bounds.** The [collision proof](../workflow/exchange_tests.blood)
  exhausts four states and eight edges. An independent insert conflicts
  at each possible position in a four-batch window after the audit.
  Only the prefix before the conflict is saved. In disposable copies,
  checking only the first receipt broke the receipt proof and continuing
  to commit after a collision broke the collision proof.
- **Worker mutations.** In a disposable copy, treating a refused repair as
  stored, reporting a conflict as absent and dropping the last batch each
  failed the proof. A worker that skipped the save and one that committed
  onto its old view each failed the drill.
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
saves and a caller that ends the turn at the first refusal. The fallback
proof assumes one live pair of processes at a time and saved logs that never
lose entries. The proofs cover neither the thousand-event size nor real I/O.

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

- **Integration.** The workers are fixed to sender 1 and peer 2 and
  disposable files. They share sender progress with the outbox. Discovery
  and network links remain separate.
- **Fallback speed.** The audit still accounts for 14 of 18 turns in the
  oversized case. Interleaved gaps can still require a question for every
  individual key. Pipelining leaves the number of saves unchanged.
- **Large entries.** A missing one-entry snapshot above 8 MiB stops the
  exchange. The standalone outbox and its serial audit keep their own
  one-frame limits.
- **Transport.** These are application turns. Connection setup, loss and
  congestion control can add network round trips. No real or simulated
  slow link was measured, and neither was CPU time.
- **Equal logs.** They cost 1,809 bytes against 424 for the planner. Asking
  the planner's first question beforehand would fix that but add a third
  turn whenever there is a gap.
- **Many writers.** Each writer needs its own block, so a log of singleton
  writers sends one hint per entry.
- **Durability.** The process drill cuts frames and kills workers outside
  file saves. The [sender drill](exchange-progress.md) overlaps sessions.
  Neither drill establishes power-loss durability.
- **Interrupted deliveries.** A retry can resend a 4 MiB repair or an
  8 MiB entry. The workers discard partial streams on restart. The
  [chunk checkpoint](chunks.md) is a separate way to keep pieces.
- **Larger gaps.** Beyond the limits the caller needs the planner. One
  uninterrupted session never splits a repair to return to two turns.

## Reproduce

Observed on base `2718cbe` plus these files, Blood 0.0.26 (`9278c48e`),
native engine, deterministic inputs and the SimFs seeds above. The process
drill and its proof were extended on base `c38aa88` for grouped audits
and on `09345ac` for pipelined delivery. Empty ranges, streamed entries
and durable sender progress were checked on base `b135240` with Blood
0.0.26 (`9278c48e`). All process fixtures are deterministic.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test reconcile/slow_link_socket_tests.blood reconcile/slow_link_tests.blood reconcile/slow_link_proof_tests.blood reconcile/slow_link_delivery_proof_tests.blood reconcile/slow_link_restart_tests.blood workflow/exchange_tests.blood workflow/exchange_proof_tests.blood --engine native --show-output
blood run workflow.main -- drill
blood test reconcile/frontier_tests.blood workflow/audit_group_tests.blood --engine native
blood bench -k bench_exchange --samples 11 --warmup-ms 150 --min-ms 100 --json
```
