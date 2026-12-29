# blood-circulation

Circulation reconciles append-only histories between offline replicas and
retries delivery of selected records. The [Blood library](replica.blood)
runs in memory without a server or host capabilities. The application
chooses what may travel, checks permissions and resolves competing edits.

[Fibril](https://github.com/phren0logy/blood-fibril) helps you tag and
search files. It uses Circulation to record and exchange catalogue edits.
[Marrow](https://github.com/phren0logy/blood-marrow) is an offline note
editor. In the [two-note trial](docs/paired-link.md#two-selected-notes),
it hands a fixed export to a separate delivery process. The Circulation demo
runs independently of both applications.

The [Iroh trials](docs/iroh.md#automatic-path-selection) use an optional
external adapter. A connection between two networks started on a relay
and switched to a direct path. Allow automatic selection only when the
user approves both routes.

See [how the Blood projects fit together](docs/blood-ecosystem.md) and
[Weftbook rules for selection and delivery](docs/weftbook.md).

## Quick start

Use Blood 0.0.26 at the workspace root. With dependencies cached, run
these commands in order. On a missing package, follow [package setup](#package-setup).

```sh
blood --version
blood pkg fetch --offline --frozen
blood run demo.main
```

The [demo](demo/main.blood) uses an invented shopping list. The laptop
collects the desktop and phone entries. The phone misses the first batch
and gets the second twice. On retry the laptop finds the gap.

```text
Phone before retry  Bread, Eggs
Desktop  Milk, Bread, Eggs
Laptop  Milk, Bread, Eggs
Phone  Milk, Bread, Eggs
```

The demo shares **every document** in each replica. It opens no sockets
and discards the lists on exit.

### Package setup

Blood stores receipts outside the checkout. For a cold cache, run from
a clean checkout with network access. Stop if [package.lock](package.lock)
changes. To test setup in isolation, set `BLOOD_PKG_CACHE` to a new empty
directory outside the checkout for the entire sequence.

```sh
blood pkg fetch &&
git diff --exit-code HEAD -- package.lock &&
blood pkg fetch --frozen
```

## Choose what to replicate

Each writer owns a unique ID. Appending advances its clock past all
observed ticks. Replicas order entries by tick and then writer ID. Two
identical edits under different keys survive. An exact replay adds zero.
A different document or text under the same key rejects the whole batch.

- **Selected records.** Call [`Replica.selected`](selection.blood) on the
  reviewed snapshot. Keep the owned batch. Reusing positions after edits
  can expose a different record. Check the entire selection, including
  references and gaps in ticks that might reveal private information.
- **Entire history.** Only when every record is in scope, use
  `source.batches_for(target, limit)` and `target.apply(batch)`. Each batch
  commits independently. A positive limit caps entries per batch. Planning
  still materializes all missing entries. Replan after interruptions.

## Recover safely

| Situation | Next step |
| --- | --- |
| Sender restarted | [Rebuild the exact selection](docs/sender-retry.md) from the retained review. Require current authorization and independent receiver acceptance before replay. |
| Receipt may be stale | [Recheck receiver state](docs/testing.md#receiver-rollback-over-pipes) within the authorized scope. Past delivery cannot establish present membership. |
| Backup restored or writer cloned | [Stop before appending](docs/writer-recovery.md). If ownership or clock history is uncertain, reserve a fresh writer ID. |
| Offline release interrupted | [Inspect the destination](docs/paired-link.md#inspect-an-interrupted-release). Keep conflicting files. Retry only with the original envelope and fresh receiver approval. |

The optional [link lab](docs/paired-link.md) handles one opaque UTF-8 export
per reviewed route. [Offline delivery](docs/paired-link.md#offline-handoff) accepts up to 4 MiB with `offline-digest`.
Paired UDP uses `digest` and accepts up to 384 bytes within its packet budget.
Use invented data only. A local save, confirmed receipt
and application import are separate outcomes. Marrow checks draft history.
Fibril checks local grants. Delivery grants no access and settles no conflict.
The [pairing lab](docs/iroh.md#receiver-controlled-pairing) uses separate local
staging and release prompts for one export. It requires a trusted adapter.
The optional [pair_protocol package](docs/bloodchat.md#package-boundaries)
checks transport permissions and frames offers without opening sockets or
files. Applications using only replication need no pairing dependency.

## Verification

[Discovery and retry](docs/discovery.md) describes the optional address
checks and the reproducible 25-writer network simulation.

Check selection and refusal locally without opening sockets.

```sh
blood test selection_replay_tests.blood link_lab/publication_race_tests.blood link_lab/publication_race_proof_tests.blood link_lab/publication_crash_tests.blood link_lab/offline_tests.blood link_lab/offline_proof_tests.blood link_lab/partition_tests.blood link_lab/inbox_tests.blood --engine native
```

For full verification in a disposable development checkout, run
`blood run workflow.main -- verify`. It includes [loopback UDP tests](link_lab/socket_tests.blood),
process interruptions, lint and a build of `circulation-demo`.
See [testing](docs/testing.md) and the [handoff](HANDOFF.md) for replay.

The [claims ledger](CLAIMS.md) separates bounded proofs from sampled
schedules and observed drills. The [combined recovery proof](workflow/recovery_model_tests.blood)
assumes one route and atomic file replacement. A successful handoff or
process restart cannot establish power-loss durability.

### Proof requirements

Every new or changed replication, delivery, reconciliation or persistence
guarantee requires an [executable proof](AGENTS.md#proof-requirements)
using Blood’s pinned `verify` package. Check the implementation directly
or against an independent model. Require `Proved` and exhaustion of the
declared finite domain. Record assumptions and gaps in the claims ledger
and include the proof in the uncached workflow.

See the [roadmap](docs/ecosystem.md#blood-circulation-roadmap),
[reconciliation costs](docs/reconciliation-costs.md) and
[upgrade checklist](docs/upgrading.md).

## Credit

[Fibrine by elcoosp](https://github.com/elcoosp/fibrine/tree/66e3eeabaa8fa407a6ba36e83f3ea1d67df6c53f)
inspired the claims ledger, merge laws, differential and mutation tests,
range reconciliation and package boundaries. Only the
[comparison tests](comparison/differential_tests.blood) use its pinned OR-Set.

- [BloodChat](https://bloodchat.github.io/) inspired the [separation of
  route permissions from the path a connection actually used](docs/bloodchat.md).
- [Iroh](https://github.com/n0-computer/iroh) supplied the encrypted
  connections and signed address lookup in our [live trials](docs/iroh.md#live-public-discovery).
  Its public services help one device find another by ID. Finding a device
  gives it no permission to send or open a file.
- [Bloody Agents](https://github.com/hlix-ai/bloody-agents) inspired
  [tests for interrupted writes and retries](docs/ecosystem.md).
  [Coag](https://github.com/elcoosp/coag) lets us [replay the sequence
  of events](docs/coag.md) that exposed a failure.

## License

[MIT](LICENSE) © 2026 Andrew Nanton.
