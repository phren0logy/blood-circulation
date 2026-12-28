# How Circulation tests replication

Blood 0.0.25. The [original tests](../replica_tests.blood), [schedule harness](../schedule_tests.blood), [finite conformance test](../conformance_tests.blood) and [mutation checks](../workflow/mutations.blood) cover in-memory append-only logs. Process recovery, networking and library isolation remain future gates.

**Two replicas can agree because both lost the same edit.** We need independent evidence of what each replica should contain, when delivery must finish and what survives a restart. Start with the in-memory model before adding storage.

## Lessons from two working systems

These are source reviews at fixed commits. We have not run either external suite. Use the questions they ask and write our own scenarios in Blood.

| Evidence | What we learn | Circulation experiment |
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

Keep intentional duplicate writer IDs in separate negative tests. An ID collision is detectable only when the same writer and tick carry different contents. The normal model assumes unique writers.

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

Use these commands for exploration. The repository workflow runs fixed cases and a deterministic schedule sweep on every verification. Separate VM-only and native-only cases explicitly as the suite grows.

```sh
blood test --engine native --skip-tag schedule
blood test --engine vm --tag schedule --seeds 0:64
blood test --engine vm --tag schedule --fuzz 1000
blood test --engine vm --replay 'TOKEN'
```

Copy the complete quoted token from the compiler’s rerun command, including spaces. The first two commands run uncached in the Blood workflow. Fuzzing and replay are investigative commands. A VM run cannot validate real process interruption.

### Finite model checking

The finite test uses [Blood’s verify package](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/verify/README.md) as a test dependency. The explored case has two writers, one append each, one document and one queued batch per direction. Keep the queue contents in the state. Define `Model.check` explicitly and explore the exact state space with `Spec.explore`. Then use `Spec.conform` to replay the edges against real replicas from fresh state. Exploring the model alone cannot validate the implementation.

The test requires an exhausted search with 22 states and 38 generated edges, under a 128-state ceiling. The model projects each side to its own, observed and queued ticks. The schedule tests check full payloads and ordering. Report a state or depth cutoff as bounded, a random campaign as sampled and an unknown result as inconclusive. Never count a non-asserting `try_*` call as a pass without checking its verdict. Record the scope and state count alongside results.

## Restart evidence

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
