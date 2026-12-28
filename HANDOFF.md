# Circulation handoff

The private repository is `phren0logy/circulation`, branch `main`. Use Blood
0.0.26 from the workspace root. Read [AGENTS.md](AGENTS.md) first. All project
code and automation use Blood. [package.lock](package.lock) pins Blood’s
`verify`, Coag and Fibrine as test dependencies. No security exceptions were needed.
See [the roadmap](docs/ecosystem.md#circulation-roadmap), [Coag campaigns](docs/coag.md)
and [upgrade checklist](docs/upgrading.md). Blood Oath 0.7.3 embeds 0.0.25.

## Reproduce the checks

```sh
blood pkg fetch --frozen
blood check
blood test --skip-tag desktop
blood run workflow.main -- verify
./circulation-demo
```

The workflow bypasses verdict caching. It runs native cases, then the VM
schedule and range tests over seeds 0 through 63, checks seven mutations, runs the
restart drill, lints and builds.
On this host Blood warns about a Clang 23.1.5 loop-vectorization issue at
`-O2` and `-O3`. Use a corrected compiler before release benchmarking.

For a longer VM search, run the following without concurrent source edits.

```sh
blood test --engine vm --tag schedule --fuzz 1000
```

On failure use the compiler’s quoted replay command. Save the seed, commit,
trace and failing invariant. Check the reduced case reproduces the original
failure and add a named regression. Keep tokens quoted because test names
contain spaces. A superseded run needs a clean rerun.

## Concurrent recovery checkpoint

- The [combined model](workflow/recovery_model_tests.blood) exhausts 64
  receiver and receipt states and checks 1,792 transitions against the
  [storage adapter](workflow/recovery_sut_tests.blood). It covers three
  edits, two overlapping batches and a fixed successful repair sequence.
- The [Coag campaign](workflow/recovery_campaign_tests.blood) adds longer
  histories with blocked retries, interrupted writes, delayed or stale ACKs
  and rollback. Verification runs 32 disposable trials and checks that a
  deliberately accepted stale ACK fails again on serial replay. Real
  process death is covered separately by the [ownership drill](workflow/ownership.blood).
- Run `blood run workflow.main -- recovery` for 512 more trials or append
  the printed `bt1_` token to replay a failure. Three v2 runs completed
  1,536 trials without failure and retained 138 inputs on this machine.
  The ignored `.coag/circulation-recovery-v2/` corpus and ledger stay local.
  Start fresh after model or tape changes. See [replay instructions](docs/coag.md).

## What works today

- [Concurrent ownership](docs/testing.md#concurrent-storage-ownership)
  uses Blood's nonblocking file locks. Keep the sibling sentinel in place.
  A busy worker needs a retry. A stale slot requires replanning.
  [Ownership](storage/ownership_proof_tests.blood) and [delivery](conformance_tests.blood)
  now have separate temporal proofs with explicit fairness assumptions.

- [Replica](replica.blood) holds an in-memory append log ordered by logical
  tick and writer. The caller supplies unique writer IDs. Batches own their
  entries. A collision rejects that batch atomically.
- [Schedule tests](schedule_tests.blood) compare three replicas with independent
  ledgers through 32 events, then require convergence and silence. Batch sizes
  range from one to three. The ordering key assumes writers 1–3. Revisit it
  before expanding the topology.
- [Finite model](conformance_tests.blood) explores 22 states and 38 transitions
  with one append per writer and one outbound slot each. It checks tick
  propagation. The larger generated schedules sample histories, with no
  general proof of convergence.
- [Claims and proofs](CLAIMS.md) include independent merge triples, a
  deliberately non-associative merge and a Fibrine OR-Set comparison.
- [Mutation checks](workflow/mutations.blood) inject a missed gap, text-based
  deduplication, a clock change on rejection, serial-only ACK matching,
  missing receiver validation, omitted range ticks and stale receipt retention in temporary copies.
  If a refactor changes the targeted source snippets or Blood test output,
  update the checks and confirm the intended assertions still fail.
- [Restart drill](workflow/drill.blood) runs with `blood run workflow.main -- drill`.
  A disposable [worker](workflow/worker.blood) writes one atomic JSON snapshot
  per replica. The parent checks offline state and retry behavior against its
  own ledger. The [multi-batch case](workflow/gaps.blood) keeps one directory
  across kills, restores older copies of the receiver and receipt separately,
  and checks gap repair and duplicate replay through the actual outbound plan.
  The [overlap case](workflow/overlap.blood) holds three deliveries and
  three ACK handlers open together. The [order test](workflow/interleaving_tests.blood)
  checks all 90 legal orders of three commits and three corresponding ACKs
  in memory. See the [restart matrix](docs/testing.md#restart-evidence).
- [Peer isolation](workflow/peers.blood) checks separate receipts for peers
  2 and 3 sharing one immutable sender. [Storage tests](workflow/storage_tests.blood)
  use the pinned standard library's memory and simulated filesystems.
- [Pipe drill](workflow/pipe.blood) exchanges one framed delivery and reply
  per pair of local processes. Each role reads its own directory. The
  [outbox](workflow/outbox.blood) preserves the pending ticket across
  disconnects. A [membership audit](workflow/audit.blood) precedes each
  delivery attempt and silence check. The [rollback](workflow/rollback.blood)
  and [reset](workflow/reset.blood) cases cover gaps, stale replies and
  pending tickets. See the [wire limits](docs/testing.md#framed-local-messages).

## Working in parallel

Agree on shared types and function signatures first. Sibling Blood files
in the same package and namespace can use each other's private definitions.
Assign separate files, with one owner for shared types and workflow wiring.
For example, run `blood test workflow/storage_tests.blood --engine native`
while iterating on filesystem cases. Reserve the full uncached verification
for a stable checkout after integration. Rerun any superseded checks.

## Next milestone

Investigate [Hemocyte](https://github.com/Fred-grais/hemocyte) and Blood's
SQLite support in a disposable experiment. Compare saving an edit and
enqueueing its delivery in one transaction with today's log-derived outbox.
Kill the worker after commit, let another worker reclaim the job and deliver
the original ACK late. Compare confirmed edits and write costs. Keep the
current backend until the experiment demonstrates a reason to change it.

The next Coag experiment should vary scheduling inside the lock and ACK
handlers. Replay selected failures in real processes. Follow the
[roadmap](docs/ecosystem.md#circulation-roadmap) for other experiments.

For later reconciliation work, measure wire bytes and hashing cost as peer-local edits interleave.
The [planner](reconcile/plan.blood) needs one query for 64 matching entries
and thirteen for one gap in the fixture. Keep the sender query counter intact.
Keep file access in [storage](storage/files.blood) and process I/O in workflow.

There is no persistent demo store, network transport, access control, document
replacement or deletion yet. Use invented data only. Do not connect to a
live library. Process interruption tests cannot establish power-loss safety.
