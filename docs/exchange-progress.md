# Saving what an exchange confirmed

The [exchange workers](slow-link.md#independent-processes) can repair a large
gap in a few turns. The [outbox](../workflow/outbox.blood) sends one or two
entries at a time and remembers what the peer has confirmed. They now share
that memory. After a finished exchange, the outbox sends only entries added
since it started.

This covers the disposable workflow example, with sender 1 and peer 2. It is
not a `circulation` library API.

## What happens

1. **Start.** The sender takes its lock and checks the log, receipt and outbox
   against each other. It freezes the log, reserves fresh ids and unlocks. A
   mismatch stops here, before any id is spent or the peer is contacted.
2. **Exchange.** The existing [state machine](../workflow/exchange.blood) runs
   unchanged. No lock is held while waiting for the link.
3. **Finish.** Only a `Stored` ending counts. The sender takes the lock again
   and [saves the receipt](../workflow/exchange_progress.blood) for exactly
   the frozen log.

`Stored` means that the peer reported holding every frozen entry when it
replied. It says nothing about the peer afterwards.

| Situation | Result |
| --- | --- |
| Entry appended during the exchange | Stays unconfirmed. The outbox sends it next. |
| Delivery already pending | Its ticket is kept and counts as confirmed. A delayed reply to it is refused. |
| Another exchange, delivery or audit started later | This result is dropped with exit code 5. The peer keeps what it saved. |
| Link lost, bad evidence or conflict | Receipt and outbox are unchanged, even if the peer saved some entries. A retry finds them. |
| Peer rolled back | The old receipt stays until a complete exchange or audit replaces it. A complete exchange also repairs the peer. |
| Sender busy at the finish | Exit code 6 and no receipt. A retry with equal logs takes one turn. |
| Sender log older than its receipt | Refused before contacting the peer. |

## First exchange without an outbox

A receipt without an outbox is refused, because lost serial numbers could be
reused. If no ticket was ever issued, the finish step first saves serial 1 as
already confirmed, naming the first frozen entry. It then saves the receipt.
If the second write fails, the next delivery uses serial 2.

The finish step does not build a delivery, so the outbox's one-frame limit
does not apply. An entry that an exchange can carry can also be confirmed.
The outbox alone still refuses such an entry.

## Evidence

- **Proved within bounds.** The [proof](../workflow/exchange_progress_proof_tests.blood)
  runs the real start, exchange, delivery, audit and finish code on MemFs. An
  independent model predicts every file after each step. It exhausts 22,342
  states and 71,673 edges: up to three entries, three sessions with at most
  two waiting, one peer rollback, appends at any point and a process death on
  either side of each progress write. The counts were observed, not derived
  by hand. Accepting a superseded result or finishing without an answer
  breaks the proof.
- **Tested.** The [focused tests](../workflow/exchange_progress_tests.blood)
  cover a concurrent append, a pending ticket and its delayed reply, an entry
  above the frame limit, a damaged sender directory, a conflict, a broken link
  and bad evidence.
- **Observed with real processes.** The [drill](../workflow/exchange_progress_drill.blood)
  kills a delivery after it publishes its ticket and kills an exchange before
  it hears the final reply. It then restarts, appends during a wait, overlaps
  two exchanges and cuts the repair of a rolled-back peer. After each step it
  compares the logs, receipt and outbox ticket with written-out ledgers.
- **Mutations.** Seven changes in disposable copies each failed an assertion:
  dropping the order check, confirming the current log instead of the frozen
  one, omitting the first outbox record, saving it unconfirmed, saving it
  after the receipt, skipping the starting check and recording a conflict.

The proof assumes one owner at a time, atomic file replacement, an intact
query counter, a truthful peer and distinct digests.

## Remaining gaps

- An interrupted exchange saves no partial receipt.
- Frequent overlapping sessions can keep superseding each other. Nothing
  here guarantees that one eventually finishes.
- The drill does not kill a process inside a file write. Power loss and
  rollback of the query counter are not covered.
- Discovery and network links are not connected to this path.

## Reproduce

Observed on base `b135240` plus these files, Blood 0.0.26 (`9278c48e`).

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test workflow/exchange_progress_tests.blood workflow/exchange_progress_proof_tests.blood --engine native
blood run workflow.main -- drill
```
