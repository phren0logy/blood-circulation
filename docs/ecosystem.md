# Blood ecosystem decisions for Circulation

Reviewed 2026-12-28. Start with the [claims ledger](../CLAIMS.md),
[upgrade checklist](upgrading.md) and [Awesome Blood](https://github.com/hashgraph-online/awesome-blood).
Catalog entries are leads. Check the source, compiler pin, dependency grants
and standard library again before adopting a package. Circulation now uses
Blood 0.0.26. External results below are attributed to their projects.

## Circulation roadmap

The [Awesome Blood follow-ups](#other-projects-worth-revisiting) below
are candidates for experiments. Check native Blood support first. Keep
the replication library capability-free and isolate each comparison.

| Priority | Investigation | Decision criterion |
| --- | --- | --- |
| 1. Durable outbound work | Compare Hemocyte's transactional enqueue and lease recovery with today's log-derived outbox. Use Blood's SQLite support on disposable stores. | Kill a worker after commit, reclaim the job, delay the original ACK and reject stale completion. Require the same confirmed edits and measure extra writes. |
| 2. Recovery diagnostics | Study Thrombin's stable errors and blood-cassette's replay fixtures. Compare with typed Blood errors and Coag tapes. | A synthetic failing tape should identify the phase and failure across replay without recording document text. Retain only capabilities missing from Blood. |
| 3. Reconciliation costs | Measure bytes, CPU and retained memory with interleaved local edits. Evaluate Cicatrix for incremental range summaries and Sera for compact encodings separately. | Compare against a fresh rebuild after every edit and rollback. Require identical operation membership and strict frame limits before considering performance. |
| 4. Editable documents | Revisit Fibrine's register and text semantics and Hemodiff's conflict display. | Preserve concurrent edits and ancestry through offline merge and restart. Prove resolution refers to the versions actually reviewed. |
| 5. Operator tools | Compare Aorte with standard Blood CLI support when persistent campaign options grow. | Require reproducible configuration, useful help and a smaller maintenance burden. |

In parallel, rerun Oath when its compiler matches our pin. The next Coag
experiment should schedule explicit yield points inside ownership and ACK
handlers, then replay selected histories in process drills. Keep separate
knowledge, simulation and agent projects outside the replication roadmap.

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
The remaining work includes coordinated recovery across sessions and
measuring whether a revision-based API would help external callers.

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

[Oath 0.7.3](https://github.com/komplexkonjugat/blood-oath/releases/tag/v0.7.3)
proved the contract on [right_width](../reconcile/split.blood) and replayed
its certificate on Linux x86-64. For every u64 width greater than one,
the right child has width at least one and strictly less than its parent.
The planner subtracts that width from the end. This preserves the prior
floor midpoint for odd and even lengths. Oath returned UNKNOWN for our
first formulation using the left half. The equivalent right-half form
uses a supported midpoint rule and avoids incrementing a maximal width.

The [verifier](https://github.com/komplexkonjugat/blood-oath/blob/v0.7.3/docs/SUPPORT.md)
checks compiled intermediate representation. Its embedded compiler is
Blood 0.0.25, BIR 31. The proof covers this function on that image. It
does not cover 0.0.26 code generation, the caller, the digest or the
whole protocol. Keep it supplemental until a matching release is checked.
The required [planner proof](../reconcile/split_proof_tests.blood) runs on
the workspace compiler. To regenerate disposable evidence with the pinned
Oath release on PATH, keep its bundled standard library beside the binary.

```sh
blood-oath --version --json
blood-oath prove reconcile/split.blood reconcile.right_width --out /tmp/circulation-split.ocp
blood-oath replay reconcile/split.blood reconcile.right_width /tmp/circulation-split.ocp
```

Require PROVED for both commands. Use a fresh output path for each run.
A refusal, unknown or conditional result leaves an open proof obligation.

## Coag

The [recovery campaign](coag.md) combines competing storage operations,
timeouts before and after file replacement, delayed ACKs and rollback.
It checks reopened state against an independent model. Verification runs
a disposable sample and a negative replay control. Longer runs retain a
corpus and ledger locally. Promote reproducible failures to named tests.
Use [Coag's scheduler](https://github.com/elcoosp/coag/tree/de60d4c096b4d5224091556265917881773c158a/sched)
for modeled workers at explicit yield points. It cannot control arbitrary
OS process scheduling. Use Blood's existing simulation services for storage
and the actual process drills for termination. Add a coverage threshold
only after checking repeatability on a fixed target, toolchain and corpus.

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

These are design references. We did not qualify them as dependencies.

| Project | Useful experiment |
| --- | --- |
| [Hemocyte](https://github.com/Fred-grais/hemocyte) | Save an edit and enqueue its outbound work in one SQLite transaction. Kill the worker, let another reclaim the job and reject a delayed completion from the first. Compare against deriving pending work from logs and receipts. |
| [Cicatrix](https://github.com/elcoosp/cicatrix) | Incrementally maintain document indexes or range summaries. Compare every update with a fresh rebuild, including invalidation after rollback. Measure first. |
| [Thrombin](https://github.com/elcoosp/thrombin) | Study typed errors with stable diagnostic codes for contention, stale state, invalid evidence and transient I/O. Keep standard Blood errors where sufficient. |
| [blood-cassette](https://github.com/lestercrafton/blood-cassette) | Study single-use replay fixtures and fault classification for synthetic pipe transcripts. Its documented toolchain is older. Prefer Blood tapes for generated choices. |
| [Sera](https://github.com/m-srk/sera) | Compare compact wire formats only after measuring JSON bytes. Require canonical identities, strict decoding and a fixed frame budget. |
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
