# Circulation handoff

The private repository is `phren0logy/circulation`, branch `main`. Use Blood
0.0.25 from the workspace root. Read [AGENTS.md](AGENTS.md) first. All project
code and automation use Blood. The only test dependency is Blood’s `verify`,
pinned by [package.lock](package.lock). No security exceptions were needed.

## Reproduce the checks

```sh
blood check
blood test --skip-tag desktop
blood run workflow.main -- verify
./circulation-demo
```

The workflow bypasses verdict caching. It runs 12 native cases, then the VM
schedule test over seeds 0 through 63, checks three mutations, lints and builds.
For a longer VM search, run the following without concurrent source edits.

```sh
blood test --engine vm --tag schedule --fuzz 1000
```

On failure use the compiler’s quoted replay command. Save the seed, commit,
trace and failing invariant. Check the reduced case reproduces the original
failure and add a named regression. Keep tokens quoted because test names
contain spaces. A superseded run needs a clean rerun.

## What works today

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
- [Mutation checks](workflow/mutations.blood) inject a missed gap, text-based
  deduplication and a clock change on rejection. They edit temporary copies.
  If a refactor changes the targeted source snippets or Blood test output,
  update the checks and confirm the intended assertions still fail.

## Next milestone

Start with a disposable Blood storage drill. Keep the core free of host
capabilities. Establish a process driver with explicit barriers, abrupt
termination, timeouts and cleanup. Then persist writer identity, clock and
entries atomically. Compare reopened state offline against an independent
parent ledger before any retry. Follow the [restart matrix](docs/testing.md#restart-evidence).

There is no durable store, network transport, access control, document
replacement or deletion yet. Use invented data only. Do not connect to a
live library. Process interruption tests cannot establish power-loss safety.
