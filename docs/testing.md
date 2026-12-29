# How blood-circulation tests replication

Blood 0.0.26. The [original tests](../replica_tests.blood), [schedule harness](../schedule_tests.blood), [finite conformance test](../conformance_tests.blood) and [mutation checks](../workflow/mutations.blood) cover append-only replication. The restart drills exercise disposable local files. The [paired lab](paired-link.md) exercises temporary sockets. Production networking and library isolation remain future gates.

**Two replicas can agree because both lost the same edit.** We need independent evidence of what each replica should contain, when delivery must finish and what survives a restart. Start with the in-memory model before adding storage.

## Selection and replay for Fibril

The [selected replay proof](../selection_replay_tests.blood) checks a
specific risk for an export log. A late operation can sort before an entry
the caller chose. Build the full-length mask and call `selected` against
the same frozen log. Keep the resulting owned batch for retries. The API
rejects a wrong length but cannot recognize a stale mask of the same length.
Selection copies the whole document and text. Fibril decides what enters
its dedicated export log and must keep grants, locators and search data local.

The [sender restart exercise](sender-retry.md) drops the in-memory batch.
After checking the full review and current receiver acceptance, it can
replay the entire selection. Filtering to missing entries requires fresh
evidence of what the receiver holds.

### Direct predecessor and related application designs

- **Continuum** is the direct design predecessor for scoped transfer.
  Reviewed the archived [design](https://github.com/phren0logy/blood-language-experiments/blob/b7b5165d94f1f06d4082f36fe88ee29b73c68f28/DESIGN.md),
  [journal](https://github.com/phren0logy/blood-language-experiments/blob/b7b5165d94f1f06d4082f36fe88ee29b73c68f28/journal.blood)
  and [tests](https://github.com/phren0logy/blood-language-experiments/blob/b7b5165d94f1f06d4082f36fe88ee29b73c68f28/journal_tests.blood).
  Keep the distinction between the reviewed revision and a later edit.
  Leave journal ancestry, review UI and the permission decision to the caller.
- **Heddly** precedes Fibril. Its [exchange and idle tests](https://github.com/phren0logy/heddly/blob/cf0a18234c72e40829770033c46b265235dfc3d3/src/sync.rs)
  separate durable integration from remote confirmation. Keep distinct
  writer IDs and retry after lost confirmation. Circulation can test this
  boundary without adopting Heddly’s session or discovery machinery.
- **Dashtext** precedes the draft editor. Its [merge and replay cases](https://github.com/phren0logy/dashtext/blob/032a362ab8c44fcd1c9ed3185945ba9612f884f9/crates/dashtext/src/sync/merge.rs)
  retain concurrent local edits and distinguish stale review decisions.
  Keep the local edit in the oracle. Leave draft fields and trash conflicts
  outside the replication layer.

### Comparable systems and new evidence

The pinned Automerge and Syncthing cases below are comparisons. Combine
Automerge’s in-flight edit and triangle routes with Syncthing’s independent
post-reconnect checks. Blood’s finite model varies every mask against every
already-delivered subset of three operations. It checks the relay identities,
added count and ordered receiver ledger after a snapshot round trip and
duplicate delivery. An independent example puts a collision after a novel
prefix and before a higher tick. It checks document-only and text-only
conflicts through direct apply and relay after restore. Neither failure may
change the clock or log. A new selection excluding the conflict fills the
gap once, preserving both the receiver’s version and a concurrent local edit.

A [second proof](../selection_replay_tests.blood) varies all eight masks,
two conflict types and three routes, including a restored relay. A conflict
outside the selected batch is never compared. Full-log planning still fails
when it encounters that key, even with a batch limit of one. A rejected
import leaves the log and clock intact. A successful import followed by a
crash before durable acknowledgement may still be retried. These in-memory
checks assume the saved snapshot survived and make no disk guarantee.

[Mask tests](../selection_tests.blood) reject short and long masks. The
mutation workflow deliberately accepts short masks to check this regression.

This gives Fibril a regression for replay after catalogue changes. Replaying
an operation cannot authorize a pending search. Fibril must recheck scope
and freshness before display. The proof covers neither that application
decision nor a host crash. These are source reviews, with only the local
Blood checks executed.

## Lessons from two working systems

These are source reviews at fixed commits. We have not run either external suite. Use the questions they ask and write our own scenarios in Blood.

| Evidence | What we learn | blood-circulation experiment |
| --- | --- | --- |
| [Automerge regression for issue 702 and sync helper](https://github.com/automerge/automerge/blob/bc2d09ef52672fc7b1453d249c2995e9345ea381/rust/automerge/src/sync.rs#L1420-L1497) | Both peers could go quiet with different histories. The test edits between receipt and reply, bounds the exchange and compares the final heads. | Plan both directions before delivering either. Append between deliveries. Check contents independently even when both plans are empty. We have no Bloom filters or heads to emulate. |
| [Automerge triangle](https://github.com/automerge/automerge/blob/bc2d09ef52672fc7b1453d249c2995e9345ea381/rust/automerge/src/sync.rs#L1985-L2035) | The same change can reach a peer through a relay and directly. The test also checks which changes a read-only peer accepts. | Hold A’s direct batch for C. Deliver A → B → C, then replay the direct batch. Its added count must be zero. Later test membership independently of route. |
| [Syncthing cluster](https://github.com/syncthing/syncthing/blob/3660f2d626960b46c4f299bbb63c4edcd0e4e2e1/test/sync_test.go#L225-L308) | A reported sync state triggers a separate comparison with expected directory contents across different sharing groups. | Capture expected records outside the library. Compare every document and every entry identity. When libraries exist, check excluded replicas for absence as well. |
| [Syncthing reconnect](https://github.com/syncthing/syncthing/blob/3660f2d626960b46c4f299bbb63c4edcd0e4e2e1/test/reconnect_test.go#L20-L123) and [index reset](https://github.com/syncthing/syncthing/blob/3660f2d626960b46c4f299bbb63c4edcd0e4e2e1/test/conflict_test.go#L368-L448) | Restart each side separately after measurable progress and compare actual files. Lost tracking state with edits on both sides deserves its own test. | Interrupt at explicit commit and acknowledgement boundaries. Reopen stores before comparing. Distinguish lost peer progress from lost writer identity. A controlled stop alone cannot establish crash safety. |

## A small independent model

Write a test-only model in a sibling `*_tests.blood` file. Use a small unsorted vector per replica, linear lookups and a separate logical clock. Use synthetic writer IDs and two document names. Keep an independent catalogue of every authored record. Never compute expected data with production merge, planning, comparison or rendering functions.

1. **Append.** Predict the next tick from the largest tick observed locally plus one. Record the full tuple (writer, tick, document, text). Repeated text under different identities must survive. Include empty strings, Unicode and embedded newlines. Compare vectors of strings directly.
2. **Plan.** Independently enumerate the source records absent at the target. Freeze both snapshots. Inspect batch records with test-only code in the package. Check the union exactly, disjoint IDs, nonempty batches and the requested entry bound. Zero limit must fail. A colliding ID with different contents must fail even if other records are missing.
3. **Deliver.** Keep an immutable expected copy of each planned payload after checking it. Apply that copy to the model using set union. Compare the returned count to the number of newly accepted IDs. Dropping a message changes nothing. Replaying it adds zero. A collision rejects the entire affected batch, including its clock update. Earlier committed batches remain.
4. **Observe after every event.** Compare exact IDs, payloads, local clock, writer identity and ordered document lines. Derive display order independently by tick then numeric writer. Assert unique IDs and unchanged bystanders. Tests in the same namespace can read private fields directly. Keep production fields private. Include a follow-up append to expose a clock that advanced on a failed operation.

Check the **physical order** of every stored log and each batch, including entries across different documents. Require strictly increasing (tick, writer), exact cardinality and tuple membership. A reversal across two documents can leave both displayed lists correct while breaking the next merge. Compare each batch to its frozen payload again immediately before delivery, even on replay. An empty replay can otherwise pass a zero-count assertion.

Keep intentional duplicate writer IDs in [separate negative tests](../writer_reuse_tests.blood). Compare with the [fresh writer proof](../writer_recovery_tests.blood) and [recovery procedure](writer-recovery.md). An ID collision is detectable only when the same writer and tick carry different contents. The normal model assumes unique writers.

The [two-peer proof](../selected_exchange_tests.blood) checks the frozen
packets before deduplication and both complete histories after retry. The
[disk test](../selected_disk_tests.blood) cuts each publication separately.
A second failed directory flush must still be reported on a duplicate.

## Finite schedules and progress

Begin with three replicas, two documents, batch limits 1–3 and up to 32 events. Draw append, plan, deliver, drop, duplicate and disconnect/reconnect actions. Select among legal actions so shrinking cannot produce an invalid queue index. Let old batches survive new edits. Keep a deterministic regression for every important schedule even if random exploration rarely reaches it.

Disconnect freezes traffic on that edge. Forbid planning and delivery there until reconnect. Only an explicit drop removes a held message. A duplicate gets a new message ID and the same payload. Compute the expected count immediately before each delivery, since the copy might arrive first. Exercise a reconnect that drains held traffic before replanning as well as a session that loses all queued traffic.

**During a partition**, check local safety after every event. **After healing**, stop writes and run fresh exchanges on a fixed connected bidirectional graph. At each round start, snapshot plans in both directions on every edge. Deliver all their batches within that round. Each node must then contain exactly the union of its own and its neighbors’ round-start records. Require the catalogue everywhere within the graph diameter, followed by one round with zero batches. This bound assumes complete rounds and append-only data. A permanent partition or bounded bandwidth needs a different progress contract.

Start a separate progress test with a unique record at each node. Require two rounds for a three-node chain and one for a triangle. Also compare full `receive` with reordered `apply` calls against the same model. Both production paths share merge code, so equality between them alone proves little.

### First regressions to write

1. **A gap behind a later edit.** A appends two lines to different documents. Freeze A → C with limit one. C receives only the later line, then appends a third line. B receives A’s full log and forwards to C. B must offer only the earlier line. Deliver it, then the delayed direct copy. Expect counts one and zero. Heal the chain and check all three logs against the authored tuples. A planner using only the largest received tick would miss the gap.
2. **Same words, different authors.** A and B independently append the same string to one document at tick one. C receives both and a replay of A. Expect added counts one, one and zero, two visible lines and two distinct writer IDs. A text-based deduplicator would erase a legitimate edit.
3. **Rejection with a higher clock.** Plan one batch from writer 2 with ticks one to three against an empty target. At the target, receive an unrelated tick one from writer 1, then deliberately reuse writer 2 to append a conflicting tick two. The incoming prefix is unseen, the middle conflicts and the suffix has a higher tick. Require exactly `Collision { writer: 2, tick: 2 }`, unchanged log and clock, and a next local append at tick three. Repeat with full `receive` on fresh state. Try different text and also identical text in different documents.

## Blood test workflow

Use only Blood code for the harness, models, fixtures, generators, process controls and assertions. Follow [repository conventions](../AGENTS.md) and `blood guide testing`. Keep the library capability-free. Put host-dependent drills in a separate Blood workspace member when needed.

- Use named `test` blocks and direct `assert` comparisons. Keep explicit schedules runnable on both VM and native engines. Pass typed event values to pure helpers. Inject clocks and storage with services and `provide` only at effect boundaries.
- Put schedule exploration in a test with `(seed: u64, mut t: std.Tape)` and `@tag("schedule")`. Draw choices with `t.pick`. Run in the VM for replay and shrinking. Keep process I/O outside that test. Use virtual time for retry deadlines, never wall-clock sleeps as evidence of progress.
- Convert unexpected typed failures into failed assertions with event context so the VM can shrink them. Retain compiler version, commit, seed, quoted replay token, failing invariant, event index and expected versus actual records. Log resolved actions with stable message IDs, endpoints and frozen tuples. A smaller tape can select different messages. Replay the reduction and retain the original trace if the invariant changes. Capture the schedule in a named Blood regression before fixing the bug.

The native suite below, `blood test --skip-tag desktop` and the full
verification workflow all include [loopback UDP tests](../link_lab/socket_tests.blood).
For a check without sockets, use the [focused tests](../README.md#verification).
The workflow runs fixed cases and a deterministic schedule sweep.

```sh
blood test --engine native --skip-tag schedule
blood test --engine vm --tag schedule --seeds 0:64
blood test --engine vm --tag schedule --fuzz 1000
blood test --engine vm --replay 'TOKEN'
```

Copy the complete quoted token from the compiler’s rerun command, including spaces. The first two commands run uncached in the Blood workflow. Fuzzing and replay are investigative commands. A VM run cannot validate real process interruption.

### Finite model checking

The [protocol test](../conformance_tests.blood) uses [Blood’s verify package](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/verify/README.md) as a test dependency. The explored case has two writers, one append each, one document and one queued batch per direction. The model tracks queue contents and checks the origin of observed and pending ticks. The test requires a proved verdict from `Spec.try_explore`, then uses `Spec.conform` to replay the edges against real replicas from fresh state.

The test requires an exhausted search with 22 states and 38 generated edges, under a 128-state ceiling. The model projects each side to its own, observed and queued ticks. The schedule tests check full payloads and ordering. Report a state or depth cutoff as bounded, a random campaign as sampled and an unknown result as inconclusive. Never count a non-asserting `try_*` call as a pass without checking its verdict. Record the scope and state count alongside results.

### Concurrent recovery campaigns

Run `blood run workflow.main -- recovery` to extend the local Coag corpus.
The [campaign guide](coag.md) explains coverage and strict token replay.
The [proof](../workflow/recovery_model_tests.blood) checks every modeled
transition. The campaign reaches the same states through longer histories
and compares both files after each operation. Keep real process death in
the restart drills. See the [design roadmap](ecosystem.md#blood-circulation-roadmap)
for follow-up experiments.

## Restart evidence

Run `blood run workflow.main -- drill` for the disposable restart drills.
The parent seeds two snapshots from its own typed ledger. The receiver
imports two entries across documents, including text identical to a local
entry. Blood's `std.sys.Fs.write` replaces the complete snapshot in one call.
The core only encodes and validates data. The workflow owns all host I/O.

The parent waits for one-byte pipe markers and verifies death by SIGKILL.
The receiver stops before writing (`B`), after committing (`C`) or after
writing the acknowledgement file (`A`). The parent controls when the
sender may read it. It interrupts the sender while waiting (`W`), after
reading the ACK (`R`) or after saving its receipt (`S`). Rejection has a
separate marker (`X`) so an unexpected worker failure cannot count as success.
The driver freezes the chosen batch before starting the receiver. The
sender adds only those entries to its receipt after acknowledgement.
The timeout case deliberately withholds release at `B`. The race case
signals immediately before the write (`I`) and hides the outcome. Scheduling
determines whether the kill lands before, during or after replacement.

The parent compares both reopened logs before retry, checks duplicate
delivery, and makes independent offline edits to test each next tick.
The saved-receipt case also deletes progress, reopens both files, checks
resync and separately removes the sender ID to require refusal. Each case
uses a fresh temporary directory. These checks cover process interruption
on the host filesystem. They cannot establish power-loss safety.

### Multiple batches and stale receipts

The [multi-batch drill](../workflow/gaps.blood) keeps the same disposable
files across interruptions. After each kill the parent checks the exact
sender, receiver and receipt against an independent ledger before retrying.

1. Acknowledge ticks 3–4 first. Kill the receiver before it commits 1–2.
2. Deliver tick 5 and append tick 6 on the sender before forwarding the
   acknowledgement. Interrupt receipt saving and replay the frozen delivery.
   Tick 6 must remain unconfirmed.
3. Commit 1–2 without acknowledgement. Replan and replay the gap.
4. Restore an older receiver missing 1–2 while keeping the newer receipt.
   Send tick 6 first. The saved receipt must now contain exactly 3–6.
   Repair 1–2 through the next planned batch.
5. Restore an older receipt covering only 3–4. Replay the two remaining
   batches in reverse order. Require unchanged receiver contents, a complete
   receipt and an empty outbound plan.

Planning intersects the receipt with the receiver's current log by writer,
tick and contents. Conflicting payloads fail the comparison. This requires
access to the peer snapshot.

### Overlapping deliveries

The [process drill](../workflow/overlap.blood) parks three receivers at
`B` and three sender handlers at `W` before appending a sixth entry. Each
delivery has a separate file. The ACK echoes the sender, receiving peer,
serial and exact frozen payload. The pipe bytes only control timing.
The parent controls the scheduled order in this scenario. Workers take
ownership and reopen current state before writing.

Deliveries commit in order 2, 3, 1. ACK 3 is saved before delivery 1
commits. The drill interrupts ACK 1, swaps in ACK 2, then rolls back the
receiver after a valid ACK 1 has been read. Both invalid attempts must
reach `X` without changing progress. After repair, ACK 1 succeeds, a
duplicate ACK 3 changes nothing and delayed ACK 2 completes the original
set. Only tick 6 remains to send. The parent verifies the reopened ledgers
and requires an empty plan after that final delivery.

The [in-memory test](../workflow/interleaving_tests.blood) checks all 90
orders where each of three one-entry commits precedes its own ACK. It
checks both logs at every prefix. The process drill samples one schedule
with failures. It assumes trusted local files and a single coordinator.

### Concurrent storage ownership

[Storage acquisition](../storage/ownership.blood) uses the pinned standard
library's `Fs.try_lock_path("state")`. The stable sibling `.state.lock`
survives atomic replacement of data files. Never delete or replace it during
use. Every participant must refer to the same directory and follow the
protocol. Low-level snapshot and receipt writers do not lock by themselves.

File workers take ownership after their input barriers, recheck the frozen
slots and read the latest durable state while holding the lock. The receiver
holds ownership through ACK publication. The sender holds it through receipt
publication. Pipe workers release ownership before waiting for input or
writing a reply. A delivery receiver first
reads and validates a complete frame, then takes ownership to reopen, merge
and replace the snapshot. It releases ownership before writing the ACK.
The ACK attests to that commit. A later restore can invalidate the evidence.
The two directories have separate locks. A full audit and subsequent
delivery are separate sessions. A caller must still coordinate restores
and fixture edits outside live sessions.

Busy workers exit 6 on lock contention. Callers must retry. A reassigned slot
exits 7 and requires a fresh ticket lookup. Other I/O failures propagate.
The [real process drill](../workflow/ownership.blood) parks three receivers,
commits one, checks refusal of a competitor, kills the owner before its ACK
and lets the third worker retry. It repeats contention at the receipt save
and verifies that a parked worker refuses a replaced delivery slot.
The [pipe test](../workflow/pipe.blood) starts a competing audit and sender
while an earlier sender is waiting for its ACK.

The [ownership proof](../storage/ownership_proof_tests.blood) models the
critical section with a counter and checks real locks on MemFs. Weak fairness
means a continuously enabled writer eventually advances. Failed attempts
do not count as progress. A crash is modeled as release before commit.
The actual process drill separately checks OS release after commit using
idempotent deliveries. A generic counter increment is unsafe to blindly retry
after an ambiguous commit.

The [delivery proof](../conformance_tests.blood) requires a stronger condition
for delivery. When a direction offers delivery infinitely often, a delivery
must eventually succeed. Each drop makes delivery temporarily unavailable,
so weak fairness alone would permit infinite retries. Neither model gives a
wall-clock deadline or guarantees recovery from a live, permanently stuck owner.

### Independent peers

The [two-peer drill](../workflow/peers.blood) hard-links one immutable
sender file into two fresh directories. The receivers have distinct IDs
and separate delivery, ACK and receipt files. Both initial deliveries use
the same serial and payload. Planning rejects a swapped receiver even
before progress exists. Peer 3 must explicitly reject peer 2's delivery,
exit with status 1 and leave its log unchanged without writing an ACK.
An ACK or receipt from the other peer must also be rejected.
Restoring peer 3 to an older snapshot should schedule just
its missing tail while peer 2 stays silent. Both plans must end empty.
This checks separate peer progress within one library.

### Storage failures

Run `blood test workflow/storage_tests.blood --engine native` to exercise
the [storage cases](../workflow/storage_tests.blood). Blood's memory
filesystem exercises malformed files. The simulated disk injects read
and write failures and space exhaustion. The cut sweep treats receiver
replacement and receipt replacement as two operations in that fixed order.
The overlap drill checks the actual worker's ordering. The sweep checks 16 seeds
after completion and before and after each operation, for 80 recoveries.
The receipt may lag the recovered receiver. It must never confirm an
absent entry. These results depend on the simulator's atomic write model
and do not establish physical power-loss safety.

### Framed local messages

The [pipe drill](../workflow/pipe.blood) launches a sender and receiver in
separate working directories. The parent forwards bytes between their
standard streams and closes each input at the end of one frame. Only the
parent inspects both directories after exit. Separate directories exercise
the file access convention without enforcing an OS sandbox.

A [frame](../workflow/frame.blood) has a four-byte big-endian length and
1–65,536 bytes of UTF-8 JSON. Reject malformed, incomplete or trailing
bytes. A [message](../workflow/protocol.blood) identifies a delivery or ACK
and carries the exact ticket. This fixture uses writer 1 and peer 2. The
sender persists up to two entries in its [outbox](../workflow/outbox.blood)
before transmitting. It splits pairs that exceed the encoded limit and
refuses a single oversized entry. It retains the last ticket as a serial
checkpoint after acknowledgement.

The [receiver boundary test](../workflow/receiver_session_tests.blood) probes
the lock during input, snapshot read, replacement and output. The process
drill checks that an empty disconnect exits 3 even under contention. A valid
request under contention exits 6 without an ACK. The caller must resend
the complete frame. Another request pauses one byte short while both
tickets finish. Its late duplicate must preserve the newer entries.

Cut the header, append offline, then cut the body. Neither partial delivery
may change the receiver. Drop a complete ACK and truncate another. The
receiver must retain both entries exactly once while the sender keeps the
same pending ticket. Forward the valid reply, then substitute the earlier
ACK during the next delivery. Check that progress stays put. Retry until
a fresh sender has no delivery to send.

### Overlapping pipe sessions

A sender takes the state lock to prepare its outbox ticket or freeze its
receipt and reserve query IDs. The last reserved ID identifies the local
wait. A delivery reserves one ID, as does an empty audit that sends no
queries. A nonempty audit uses the end of its existing range. A sender
with no ticket has no wait and needs no reservation.

On return, reacquire the lock. The latest reservation must still match.
A delayed ACK also needs the same unretired outbox ticket. An audit must
still match the current receipt. Superseded workers exit 4 for an ACK or
5 for audit evidence without changing progress. A later reservation that
never completes still supersedes an older wait. Retry the pending ticket
after contention subsides. Repeated starts can starve completion.

The local ID never travels in a delivery frame. A matching ACK replayed
into the newest attempt of the same ticket is still valid evidence of a
past commit. Only an audit can check current membership after rollback.
The witness reads the first question before taking its snapshot lock,
then serves every question from that immutable copy. Concurrent additions
can cause harmless retransmission. Coordinate destructive restores outside
the exchange. A busy witness has consumed the first question, so restart
the audit rather than continuing its stream.

### First publication and counter loss

Under the sender lock, plan the ticket without publishing it. Reserve its
wait ID in `queries` before saving a new `outbox`. A cut before reservation
leaves no ticket. A cut after reservation can consume an unused ID. Once
the ticket is visible, retries keep its payload even if the source grows.
The [bounded proof](../workflow/reservation_tests.blood) exercises both
sides of each replacement. The outbox-only benchmark excludes reservations.

At `b657ab3`, a direct first delivery could stop between publishing the
ticket and reserving its ID. No reply had yet been issued for that wait.
Reusing an issued ID required a separate loss of the counter. In the
[regression](../workflow/counter_loss_tests.blood), deleting `queries`
allowed a retry to reuse ID 1 and an old ACK to create a receipt.

Both delivery and audit now refuse a missing counter if either `outbox` or
`receipt` exists, even when the receipt is empty. Never reset the counter
to recover. A well-formed older value cannot be detected in general. With
all three files gone the directory looks unused. This check covers neither
a coordinated rollback nor power loss.

### Receiver rollback over pipes

Before each delivery attempt or silence check, a separate [audit](../workflow/audit.blood)
checks every acknowledged entry against one immutable receiver snapshot.
The sender reserves fresh query IDs before sending. Each framed reply must
match its query, including route, ID and range summary or exact entry. A missing
or mismatched response aborts the audit without pruning progress. Silence
means no pending delivery. An empty receipt needs no queries.

The [range summary](../ranges.blood) binds both endpoint keys and the count
to a BLAKE3 digest of ordered entries. Each entry includes little-endian
64-bit tick and writer, then document and text with 64-bit byte lengths.
Equality assumes honest local workers and collision-free digests for this run.
The [planner](../reconcile/plan.blood) uses [writer indexes](../writers.blood)
built once per frozen snapshot. Mixed receipts first try the global range.
On mismatch the planner visits each writer in ascending ID order, bisecting
within that writer. The receiver compares only that writer’s inclusive tick
interval. A same-writer extra entry can still force subdivision. If every
writer has just one entry, use global bisection throughout.

The `writer` request binds its scope with `writer_equal` or `writer_split`
replies. Global `range` requests retain `equal` and `split`. Each leaf maps
back to its original log position for an exact probe. A conflicting payload
fails the probe. The selected mask always uses the original log order.
A mismatch alone cannot authorize pruning. With k writer groups and n
entries the forest costs at most 2n − k queries, plus one whole-log check
when k > 1. Global bisection uses at most 2n − 1.

For 64 matching entries the [fixture](../reconcile/plan_tests.blood) uses one
exchange, or thirteen with one missing entry. For n positive entries the
worst case is 2n − 1 exchanges. Each range is hashed afresh, so these counts
measure neither bytes nor CPU savings. The [claims ledger](../CLAIMS.md)
separates the bounded proofs from examples and process evidence.

After a complete audit the sender checkpoints any confirmed outbox ticket
before removing lost entries from the receipt. Repairs get fresh delivery
serials. A genuinely pending ticket retains its serial and payload. Frame
sizing reserves space for the longest future serial.

The [rollback drill](../workflow/rollback.blood) loses ticks 1 and 3 while
retaining 2 and 4, drops a repair acknowledgement and separately restores
an earlier checkpoint. It also relays writer 3 through sender 1, loses
one entry from each writer and checks the exact repair batch. The [reset drill](../workflow/reset.blood) removes
all sender entries while a delivery is pending. Both preserve the
receiver's own edit and require exact offline state after each attempt.
These rollback checks assume a stable witness view during the
exchange and an intact sender query counter. They cover writer 1 to peer 2.

### Restart requirements

Keep an independent ledger in the parent Blood process. Use a fresh `std.r#test.TempDir` for each drill. First verify the driver can block a child at a named boundary, terminate it abruptly, observe its exit and clean up on timeout. Run separate sender and receiver interruptions. For each, freeze the other side and reopen the affected store **offline before any retry**. A successful reconnect could hide lost data.

| Last observed boundary | Required evidence |
| --- | --- |
| Receiver paused before commit | No part of the batch or associated progress is durable. |
| Multi-entry commit interrupted with unknown outcome | Entire old state or entire new state, including the clock. No mixed state. |
| Receiver committed before sending acknowledgement | All records survive. Repeating that batch adds zero. |
| Receiver sent acknowledgement, sender has yet to receive it | Receiver data survives. Sender cannot claim confirmed progress for this batch. |
| Sender received acknowledgement before saving progress | A restart may cause redelivery. Every original entry survives exactly once. |
| Sender saved progress | Reopened progress matches durable receiver contents. No skipped gaps. |

Check the next local tick on each recovered writer. Erase only peer progress, edit both sides offline and require lossless resync. Separately remove writer identity and require refusal or a fresh unique identity before writing. Never silently reuse an old counter. These drills establish process crash behavior only. Power-loss durability requires separate evidence.

## Gates before expanding scope

| Before | Evidence required |
| --- | --- |
| Adding persistence | Model and fixed cases pass. Deliberately introduce three disposable faults in Blood. Skip a gap, deduplicate by text, and advance the clock on rejection. Each must fail a named test. Revert faults and rerun uncached. |
| Claiming recovery after process failure | Pass the restart cases above, including loss of progress and writer identity. |
| Adding history deletion | Specify stale replica and deletion behavior before pruning any history. Test a replica returning with pre-deletion data. |
| Adding networking | First exercise two real local Blood processes with invented libraries. Bound each drill with a timeout, report the last completed step and close child processes and temporary directories on failure. Test framing, disconnects and retries separately from merge logic. |
| Claiming library isolation | Have B participate in two libraries shared separately with A and C. Check that no records from one library appear in the other’s plans, logs or visible documents, including after restart. |

These checks cover append-only replication. Before supporting document replacement, define how to preserve competing edits and how resolution refers to the versions reviewed. Equal rendered text alone cannot certify preservation of revision ancestry or conflict state.
