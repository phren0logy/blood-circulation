# Blood ecosystem decisions for Circulation

Reviewed 2026-12-28. Start with the [claims ledger](../CLAIMS.md),
[upgrade checklist](upgrading.md) and [Awesome Blood](https://github.com/hashgraph-online/awesome-blood).
Catalog entries are leads. Check the source, compiler compatibility, dependency grants
and standard library again before adopting a package. Circulation now uses
Blood 0.0.27. External results below are attributed to their projects.

## Circulation roadmap

The [Awesome Blood follow-ups](#other-projects-worth-revisiting) below
are candidates for experiments. Check native Blood support first. Keep
the replication library capability-free and isolate each comparison.

| Priority | Investigation | Decision criterion |
| --- | --- | --- |
| 1. Durable outbound work, investigated | [Hemocyte and SQLite results](hemocyte.md) cover transactional enqueue, worker death, lease reclaim, stale completion and write traffic. | Keep the file outbox. Revisit if edits move into SQLite or pending work cannot be derived from the log. |
| 2. Recovery diagnostics, investigated | [Thrombin and blood-cassette](diagnostics.md) render and compare synthetic outcomes. | Keep typed JSON and tape replay in the root workflow. Keep the adapter replaceable and fetch libraries on demand. |
| 3. Per-writer reconciliation, implemented | [Framed audits](reconciliation-costs.md) isolate unrelated writers. [Sera](sera.md) saves bytes per request. [Cicatrix](cicatrix.md) slowed short-entry rebuilds. | Keep JSON and fresh digests. [Skew measurements](reconciliation-costs.md#skewed-histories) expose the cost of singleton probes. |
| 4. Editable documents, test-only | [Offline review](revisions.md) keeps concurrent edits, deletion markers and competing decisions visible. | [Competing disk reviews](revisions.md#competing-reviews-on-disk) exercise stale retries and incomplete ancestry. Keep policy with the app. |
| 5. Operator tools, standard library retained | [Workflow help and replay](coag.md) use `std.os.args` and `std.tape.decode_token`. Three commands and one optional replay token need no configuration layer. | Revisit [Aorte](https://github.com/elcoosp/aorte) for completions or configuration provenance if persistent options grow. No performance comparison made. |
| 6. Caller-reviewed delivery, disposable lab | [Paired exchange](paired-link.md#send-a-reviewed-export) uses a single bounded export, Blood BLAKE3 and UDP. The caller owns selection. | Require unchanged recovery after retry, local conflict review and independent grant revocation. Keep note parsing outside Circulation. [Offline handoff](paired-link.md#larger-local-exports) carries whole selections up to 4 MiB. Keep the paired UDP budget separate. Revisit network framing when a caller needs larger live transfers. |
| 7. [Iroh](iroh.md), experimental | [Single-use pairing](iroh.md#receiver-controlled-pairing) passed the joint loopback trial. [Automatic selection](iroh.md#automatic-path-selection) moved a live connection from relay to direct across networks. | Keep the sample handler out of production. It returned stale bytes for a reused job key. Keep local approval independent of transport receipts and plan for relay traffic on short exchanges. |

[Oath 0.7.4](#blood-oath) checks split progress on its embedded
Blood 0.0.26 image, not the workspace compiler. The [handler campaign](coag.md#interruptions-inside-the-handlers)
drives worker yields with replayable tapes. Keep real process kills
in the ownership drill. Keep separate
knowledge, simulation and agent projects outside the replication roadmap.

## Future experiment — shared SQLite databases

Could peers use ordinary SQL locally and exchange selected changes through
Circulation? Leave this for a later trial with SQLite or a compatible
engine. Each peer would keep its own database, indexes and caches. Compare
sending logical changes with transferring a consistent snapshot for a new
peer. Keep live database files out of folder sync.

Explore a separate library that records changes, resumes replication and
applies each transaction once even after replay. Circulation would carry
opaque records over approved routes. The application would decide what
may leave the device and how to handle conflicting edits.

Try three kinds of data on a disposable OpenBoard board. One publisher
could distribute configuration to many readers. Several peers could edit
notes offline and preserve competing versions for review. Exclusive task
claims would need one authority reachable at claim time. A disconnected
peer could draft a change but could not promise the task to an agent.

First sync a note and check that both peers can query it. Then drop the
reply after the receiver commits, restart and retry over another route.
Expect one note. Have two disconnected peers request the same task and
reconnect. Only one should receive a grant, and both should keep their
drafts. These are proposed checks for the experiment.

## Bloody Agents

The most useful parts of [Bloody Agents](https://github.com/hlix-ai/bloody-agents/tree/8893b0de5cecb1c581b6eec5c31d0a33b2d65556)
are its storage contract and proofs. We can apply both without depending
on an agent runtime.

### Implemented here

- Its [testkit](https://github.com/hlix-ai/bloody-agents/blob/8893b0de5cecb1c581b6eec5c31d0a33b2d65556/packages/testkit/testkit.blood)
  runs one contract against different storage implementations and injects
  failure after a chosen number of appends. Our [storage suite](../storage/conformance_tests.blood)
  instead intercepts a named replacement on MemFs and SimFs. A timeout can
  happen before publication or after publication but before success reaches
  the caller. Reopen both files before retrying, then repeat the retry.
- [Recovery conformance](../storage/recovery_proof_tests.blood) checks
  the actual storage functions on MemFs against a finite model. A saved
  receipt may lag the snapshot at a cut. It must never lead it in this
  snapshot-first sequence. [ACK conformance](../workflow/ack_proof_tests.blood)
  separately models receiver rollback. Neither model assumes the two files
  commit together. The [restart drills](testing.md#restart-evidence) still
  matter because the models cannot establish filesystem durability.

### Ownership and progress

The [ownership drill and proofs](testing.md#concurrent-storage-ownership)
now cover exclusive read/modify/write sections, stale ticket rejection,
postcommit process death and fair progress in separate finite models.
Delivery receivers now [share a directory across sessions](testing.md#concurrent-storage-ownership)
without holding ownership during pipe I/O. [Overlapping sessions](testing.md#overlapping-pipe-sessions)
now reject superseded replies. Progress under continuous contention and
the value of a revision-based API for external callers remain open.

### Design considerations

1. **Guard stale writers.** The [storage service](https://github.com/hlix-ai/bloody-agents/blob/8893b0de5cecb1c581b6eec5c31d0a33b2d65556/packages/core/storage.blood)
   distinguishes contention, a stale expected position and an I/O failure.
   Consider a two-coordinator example. Both read revision 7. One saves
   revision 8. The other must be refused or reopen and recompute. Require
   an atomic compare-and-write or an exclusive writer covering the entire
   read and update. A separate read followed by file replacement can race.
   Use a local storage revision independent of replicated ticks and entry
   count. Scope ownership to the state being changed, including shared
   counters. Unrelated peers should still progress.
2. **Prove progress under explicit assumptions.** Their [order tests](https://github.com/hlix-ai/bloody-agents/blob/8893b0de5cecb1c581b6eec5c31d0a33b2d65556/packages/core/tests/order_tests.blood)
   use weak fairness and deliberate faults. Extend our model so that once
   crashes, rollbacks and new edits stop, continuously enabled work runs
   and successful communication resumes, pending deliveries eventually
   clear and writer ownership is released. Require counterexamples when
   retry or release is disabled. Also test a permanently unavailable peer
   for safety without promising termination.
3. **Keep retry identity separate from fresh evidence.** Their [replay rules](https://github.com/hlix-ai/bloody-agents/blob/8893b0de5cecb1c581b6eec5c31d0a33b2d65556/docs/core-concepts/runs-and-logs.md)
   address the gap between performing an effect and recording its success.
   Preserve an immutable delivery ticket across ambiguous retries. A new
   rollback audit must use fresh query IDs. A newly planned repair needs a
   new delivery serial even when its payload repeats. Never replay an old
   positive membership answer as evidence of current receiver state.
4. **Record traces before adopting a journal.** In disposable drills,
   record route, ticket, phase, revision and outcome. Replay a minimal
   trace in Blood. Keep document contents out of diagnostics by default.
   Evaluate journal plus checkpoints only if measurements justify another
   recovery format. Their [file backend](https://github.com/hlix-ai/bloody-agents/blob/8893b0de5cecb1c581b6eec5c31d0a33b2d65556/docs/storage/backends.md)
   documents manual stale-lock recovery. That is a poor fit for unattended
   peers. Test actual process death before trusting any ownership scheme.

## Blood Oath

[Blood Oath 0.7.4](https://github.com/komplexkonjugat/blood-oath/releases/tag/v0.7.4)
proved the contract on [right_width](../reconcile/split.blood) and replayed
a fresh certificate on Linux x86-64 at Circulation `bab2a76`. For every
unsigned 64-bit width greater than one, the right part has at least one
entry and is smaller than the original range. The [planner](../reconcile/plan.blood)
subtracts that width from the end, so each split makes progress.

Oath checked Blood's intermediate representation (BIR 32) with its own
Blood 0.0.26 image `ab760444`, model `oath-bir-v4` and no added axioms.
The workspace now uses Blood 0.0.27, so no Oath certificate covers code
it builds. See [current Oath scope](oath.md). This certificate covers the helper on Oath's
image. It does not establish native code generation, exact midpoint
rounding or the whole protocol. The required [planner proof](../reconcile/split_proof_tests.blood)
checks traversal and midpoint placement for widths 1 through 64. The
same test separately checks the two largest widths.

Keep Oath's bundled standard library beside its executable. From the
repository root, use an empty directory for evidence and cache.

```sh
blood-oath --version --json
work=$(mktemp -d) || exit 1
blood-oath prove reconcile/split.blood reconcile.right_width --cache "$work/cache" --out "$work/right.ocp" &&
blood-oath replay reconcile/split.blood reconcile.right_width "$work/right.ocp"
```

Require `PROVED` twice. For a negative control, copy the source to
`$work/false.blood` and change only `right < width` to `right < width - 1`.
Repeat both commands with that copy, a fresh cache and `$work/false.ocv`.
Run them separately since each should report `REFUTED` with exit 1,
`width = 2` and `ensures_violation`. Replaying the original certificate
against the changed source returned `UNKNOWN` for mismatched evidence.
That refusal alone would not establish a counterexample.

We also retried the earlier `left_width` formula, `width / 2`, with
`requires width >= 2` and `ensures { left => left > 0 && left < width }`.
Oath still reported `UNKNOWN` with an unproved fault path, even after
rewriting the lower bounds as `1 < width` and `1 <= left`. Keep the
proved right-half implementation. Treat unknown or conditional results
as open obligations for the formulation checked.

## Recovery campaigns and Coag

[Coag](https://github.com/elcoosp/coag) drove these campaigns through Blood
0.0.26. We removed it for 0.0.27 because the full check rejects its report
package. Blood's `verify` and `std.tape` now drive them with the same suite
names, tokens and trial counts. [Earlier Coag results](coag.md#earlier-results-with-coag)
remain scoped to that setup.

The [recovery campaign](coag.md) combines competing storage operations,
timeouts before and after file replacement, delayed ACKs and rollback.
It checks reopened state against an independent model. Verification runs
32 trials and a negative replay control. The recovery command runs 512.
Neither keeps inputs between runs. Promote reproducible failures to named tests.
The [handler tests](../workflow/handler_schedule_tests.blood) use tape
choices at explicit barriers in real handler code. They cannot control arbitrary
OS process scheduling. Use Blood's existing simulation services for storage
and the actual process drills for termination.

## Fibrine

[Reviewed revision](https://github.com/elcoosp/fibrine/tree/66e3eeabaa8fa407a6ba36e83f3ea1d67df6c53f).
The upstream suite passed 198 tests in our earlier review. Extra local
cases found false agreement for identical payloads at different sequence
numbers and a non-associative mixed scalar/map merge. A repeated outer
operand can hide associativity failures. We now vary all three inputs,
include exact operation identities in summaries and challenge the checks
with deliberate faults.

The [comparison package](../comparison/differential_tests.blood) pins
Fibrine's OR-Set only for shared add-only semantics. Keep document
reconciliation behind a separate boundary. Before expanding it, compare
lost and reordered operations, rollback, byte counts, peak memory and
API behavior on the same histories. The upstream [600-schedule report](https://github.com/elcoosp/fibrine/blob/66e3eeabaa8fa407a6ba36e83f3ea1d67df6c53f/docs/differential.md)
uses an earlier 0.0.23 text fixture and a JS driver. We have not reproduced
that campaign or their reported 114,000 seeded cases. Neither establishes
correctness of their document or synchronization subsystems.

## Other projects worth revisiting

[BloodChat review and experiments](bloodchat.md) covers transport permissions, discovery, simulation and slow-link reconciliation.

These are design references. We did not qualify them as dependencies.

| Project | Useful experiment |
| --- | --- |
| [Hemocyte](https://github.com/Fred-grais/hemocyte) | Save an edit and enqueue its outbound work in one SQLite transaction. Kill the worker, let another reclaim the job and reject a delayed completion from the first. Compare against deriving pending work from logs and receipts. |
| [Cicatrix](https://github.com/elcoosp/cicatrix) | [Measured](cicatrix.md). Revisit for large entries if invalidation and memory retention improve. |
| [Thrombin](https://github.com/elcoosp/thrombin) | Study typed errors with stable diagnostic codes for contention, stale state, invalid evidence and transient I/O. Keep standard Blood errors where sufficient. |
| [blood-cassette](https://github.com/lestercrafton/blood-cassette) | Study single-use replay fixtures and fault classification for synthetic pipe transcripts. Its documented toolchain is older. Prefer Blood tapes for generated choices. |
| [Sera](https://github.com/m-srk/sera) | [Measured](sera.md). Keep JSON until a binary codec justifies new framing and strict canonical checks. |
| [Aorte](https://github.com/elcoosp/aorte) | Evaluate configuration provenance and completions when the workflow CLI outgrows standard Blood CLI support. |
| [Hemodiff](https://github.com/nateships/hemodiff) | Inspect recovery differences and study a desktop conflict viewer with a matching CLI. |

## Separate experiments from the catalog review

- **Cortex and Pulse** could use Cicatrix for incremental Markdown indexes
  and reactive notebooks. Start with native Markdown, SQLite, file watching
  and UI. [Trabecule](https://github.com/elcoosp/trabecule) could later
  index embeddings supplied by a separate model.
- **Synapse** could combine durable agent decisions, provenance and
  approval history. Study [Bloodkit](https://github.com/ilyasakin/bloodkit)
  for disposable commands and [BloodyWasm](https://github.com/ilyasakin/bloodywasm)
  for extensions. Isolation guarantees need separate evaluation.
- **Hemispheres** could compare many deterministic simulations, inspired
  by [Bloodopolis](https://github.com/SuarezPM/bloodopolis) and
  [BloodMesh](https://github.com/saahiyo/BloodMesh). [BloodTorch](https://github.com/tribaxat/blood-torch)
  is a separate training experiment.
- For UI work revisit [Lancet](https://github.com/blazee5/lancet),
  [Oxy](https://github.com/mysbryce/oxy) and the catalog's native/mobile
  examples. Keep these experiments separate from replication correctness.
