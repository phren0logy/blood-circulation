# blood-circulation

A local-first replication experiment written in Blood. The first prototype
replicates append-only lists between in-memory replicas without a server.
The Blood package and namespace remain `circulation`.

See [How the phren0logy Blood projects fit together](docs/blood-ecosystem.md) for Circulation’s role and planned integrations.

Read [Weftbook guidance](docs/weftbook.md) before exchanging records or
integrating an agent. The examples use disposable invented data.

## Run

Use Blood 0.0.26 from the repository root.
See the [upgrade checklist](docs/upgrading.md) for future releases.

### Package setup

Blood stores package receipts outside the checkout. A fresh clone can reuse
a warm cache. For a cold cache, run these commands from a clean checkout
with network access. Stop and investigate if the lockfile changes.

```sh
blood pkg fetch &&
git diff --exit-code HEAD -- package.lock &&
blood pkg fetch --frozen
```

With a populated cache, use `blood pkg fetch --offline --frozen`. To test
cold setup independently, point `BLOOD_PKG_CACHE` at a new empty directory
outside the checkout for the whole sequence.

### Commands

```sh
blood run demo.main
blood run workflow.main -- drill
blood run workflow.main -- recovery
blood run workflow.main -- verify
```

The [demo](demo/main.blood) gives three offline devices one shopping item
each. The laptop collects both other devices’ entries and carries the combined
list back to them. Desktop and phone never exchange data directly.

```text
Phone before retry  Bread, Eggs
Desktop  Milk, Bread, Eggs
Laptop  Milk, Bread, Eggs
Phone  Milk, Bread, Eggs
```

## How it works

Each writer has a unique numeric ID and a logical clock. An append moves the
clock past every tick the writer has already observed. The [library](replica.blood)
orders concurrent entries deterministically by tick and then writer ID.
Receiving the same entry twice has no effect. Two independent appends of
identical text under distinct keys both survive. Reusing an entry ID for
different data rejects the whole incoming batch.

The caller must assign a distinct ID to each writer. A restored copy can
repeat an old key and silently lose an identical edit. Follow the
[writer recovery procedure](docs/writer-recovery.md) before authoring.

The demo shares **all** documents in a replica with each
peer. Use invented data only. The demo compares full logs in memory and
loses its data on exit. Tests and drills use disposable snapshots. The demo
has no networking, access control, text replacement or deletion.

## Paired replication lab

The optional [two- and three-host exercise](docs/paired-link.md) uses
Blood UDP sockets on loopback or explicitly paired Tailscale endpoints.
It tests a lost acknowledgement, worker restart, stale reply and duplicate
delivery using invented records. The replication library retains zero host
capabilities. No application profiles or grants are exchanged.
The [reviewed exchange](docs/paired-link.md#send-a-reviewed-export)
sends one caller-approved UTF-8 export to a single destination. It can
contain multiple selected notes. Marrow checks conflicts and Fibril
requires its own local grants. The lab treats the export as opaque bytes.

For a disconnected handoff, [stage the reviewed export](docs/paired-link.md#offline-handoff)
and supply the receiver's decision again at release. A retry confirms an
identical file and refuses to replace a local edit.
The [publication drill](docs/paired-link.md#interrupted-publication)
kills the receiver on either side of the hard link and tests fresh acceptance.

## Interrupted delivery

`source.batches_for(target, limit)` returns an owned snapshot of missing
entries grouped into batches of at most `limit` entries. The limit must be
positive. Call `target.apply(batch)` in any order. It returns the number
of new entries. Each batch commits independently in memory.

The demo drops the first batch and delivers the second twice. On reconnect,
plan again against the current target. This finds gaps even below the highest
tick seen and includes any changes made since the previous snapshot.
Planning still reads both logs and materializes all missing entries in memory.
The limit bounds entry count per batch, not total memory or byte size.

## Selected exchange

Freeze the reviewed entries with `Replica.selected` while the source still
matches the review. Retain that batch for retry. New entries can shift
positions, so reusing the mask against a later snapshot can disclose a
different edit. A full-log repair would also include unselected entries.

The [two-peer exercise](selected_disk_tests.blood) interrupts both writes,
reopens both stores, adds local edits and retries the frozen batches. The
[proof](selected_exchange_tests.blood) checks packet contents and each
peer’s exact history. Applications own authorization, local bindings and
retention of reviewed batches. The example keeps both batches in memory.
Selection excludes records. Gaps in ticks or references in selected payloads
can still reveal that other edits exist.

For [sender restart](docs/sender-retry.md), the application can retain the
reviewed identities and content checks, then replay the approved subset
without reading the peer’s history. Fresh peer evidence allows a smaller
retry. Logs alone cannot reconstruct a sharing decision.

## Receiver rollback

In the pipe drill, a sender checks what the receiver still holds before
trusting a saved receipt. It compares each writer’s edits independently,
so unrelated peer edits no longer force individual probes. Mixed receipts
start with a whole-log check. When every writer contributed just one entry,
the planner bisects the log directly. Only a
complete audit can remove entries from a receipt. A matching digest assumes
trusted peers and no hash collision. See [the protocol and cost](docs/testing.md#receiver-rollback-over-pipes).

## Concurrent storage ownership

Local workers sharing a state directory compete for an exclusive advisory
lock. The owner rereads current state before writing. A busy worker exits
with code 6 so the caller can retry. A reassigned delivery or acknowledgement
slot gives code 7 and requires fresh work. Independent peer directories
can proceed concurrently. The [ownership drill](workflow/ownership.blood)
kills owners after a receiver commit and after a receipt save.

A pipe receiver reads the full request before taking ownership and
releases the lock before sending its acknowledgement. A stalled delivery
can no longer block another receiver while waiting for input. On exit 6,
retry the entire frame. Senders release ownership while waiting for replies.
Only the newest reserved session may commit its result. A witness answers
from one frozen view while other workers can commit new deliveries.
Keep the sender counter intact. If it disappears while an outbox or receipt
survives, [the workflow stops](docs/testing.md#first-publication-and-counter-loss)
before reusing session IDs.

The [liveness proofs](CLAIMS.md#finite-proofs) check when two writers
finish and when two replicas eventually drain their queues. They assume
fair scheduling and bounded work. A peer that drops every retry can
prevent convergence. See [the test assumptions](docs/testing.md#concurrent-storage-ownership).

## Proof requirements

Changes to replication, delivery, reconciliation or persistence guarantees
require an executable proof using Blood’s `verify` test package. Add or
extend a proof for each affected invariant and run it as part of
`blood run workflow.main -- verify`. Exercise the implementation directly
or check that it conforms to the model.

Record the claim, assumptions, bounds and executable evidence in the
[claims ledger](CLAIMS.md). A finite proof must return `Proved` and exhaust
its declared domain. Report sampled tests and process drills separately.
For example, a proof about recovery transitions still needs a restart drill
to check what actually reaches disk.

## Verification coverage

The verification workflow runs native examples, exhaustive two-writer
conformance, 64 VM schedules, all 90 legal commit and acknowledgement
orders for three deliveries, nine deliberate faults in disposable copies,
simulated storage failures and [restart drills](docs/testing.md#restart-evidence)
with independent receipts for two peers.
Blood's `verify` checks the real merge on all 512 ordered triples of logs
formed from three fixed entries. The [claims ledger](CLAIMS.md) links each
claim to its evidence and explains the limits of these finite proofs.
See [the handoff](HANDOFF.md) for replay and the [ecosystem notes](docs/ecosystem.md)
for the Blood Oath experiment, storage tests and [Coag campaign](docs/coag.md).

## Credit

[Fibrine by elcoosp](https://github.com/elcoosp/fibrine/tree/66e3eeabaa8fa407a6ba36e83f3ea1d67df6c53f)
inspired the claims ledger, merge-law checks, differential and mutation
tests, range reconciliation and package boundaries. The [comparison
package](comparison/differential_tests.blood) uses its pinned OR-Set as a
test-only peer for add-only membership. The demo and library have no
Fibrine dependency.

[Recovery diagnostics and dependency lifetime](docs/diagnostics.md) explains how to replay a membership mismatch and run the optional Thrombin and blood-cassette lab.

The [audit measurements](docs/reconciliation-costs.md) include CPU, allocation,
framed traffic and a [bounded intersection proof](workflow/interleaved_proof_tests.blood).
Keep [fresh range summaries](docs/cicatrix.md) for short entries.
The [handler campaign](docs/coag.md#interruptions-inside-the-handlers) exercises interruptions before and after
saving receiver state and acknowledgements.

## Next experiments

The [Hemocyte investigation](docs/hemocyte.md) confirmed transactional
enqueue and lease recovery with SQLite. We retained the log-derived
outbox. Run `blood run lease_lab.main` to reproduce the disposable drill.

See the [roadmap](docs/ecosystem.md#blood-circulation-roadmap) and
[testing design](docs/testing.md) for priorities and acceptance criteria.

1. Reduce singleton probes in [skewed histories](docs/reconciliation-costs.md#skewed-histories) while keeping the query budget.
2. Coordinate draft identity and review policy with Marrow before exposing editing. [Competing disk reviews](docs/revisions.md#competing-reviews-on-disk) remain test-only.
3. Test two local processes before adding Tailscale discovery and a Keeper.

## License

[MIT](LICENSE) © 2026 Andrew Nanton.
