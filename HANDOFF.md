# Circulation handoff

## Blood 0.0.30 · 2027-01-01 Pacific

All four workspaces use `b47e811c`. Both locks track the release. See
[verification results](CLAIMS.md#blood-0030-upgrade-observations).
The offline transfer rehearsal sent nothing on a denied route, resent
no completed file and resumed only the missing piece.

## Blood 0.0.29 · 2026-12-31 Pacific

Circulation `c1a1bda` upgraded all four pins and two locks from
`39fe5b7`. Each workspace used compiler `60aab0c7`, store `0a10e4f8`
and the matching release skill. Keep the [workflow path scoped](docs/upgrading.md#blood-0029-review)
when the host default differs. Three SAM failures reproduced before
decoding simulated socket IDs. All 12 focused tests passed afterward.
No live transport, capability or data format changed.

The [full checks](CLAIMS.md#blood-0029-upgrade-observations) passed,
including 486 native tests, three seeded VM tests, nine mutations,
12 exchange interruptions, two publication cuts, lease recovery and
512 sampled recovery trials. Lint and the demo build were clean.
The interrupted transfer again sent only the second piece of T2 on
retry. [Oath](docs/oath.md) still embeds Blood 0.0.26.

At the documented revisions, diagnostics passed its replay test
including the step 1 mismatch. Cicatrix passed three tests, built
the adapter and completed the 4,096-entry flat audit and retention
runs. Sera fetched into an empty cache without lock drift and passed
both frozen checks, workspace check, probe lint and three tests.

## Blood 0.0.28 · 2026-12-30 Pacific

The [upgrade review](docs/upgrading.md#blood-0028-review) covers the
four pins and two lock changes on top of `62ed976`. All four workspaces used Blood
0.0.28 `de7e0ab5` (store `b6a0044a`) with matching pins. No API, format,
capability, film or caller change was needed. See [claims](CLAIMS.md#blood-0028-upgrade-observations)
for the root checks and [Oath](docs/oath.md) for the separate BIR 32 limit.

Two preliminary runs before pinning and the first pinned workflow
ended with signal 15 at different stages. The pinned interruption came
during the link build after the restart drills. No assertion explained
the signal. A full offline retry passed all 334 native and three VM
tests, nine mutations, restart and lease drills, lint and demo build.
Keep cold setup and verification in separate invocations,
with the same external package cache. Repeat an interrupted workflow
from the beginning with its usual limits.

At the documented revisions, diagnostics passed one replay test including
the step 1 mismatch. Cicatrix passed three tests, built the adapter and
completed the 4,096-entry flat audit and retention runs. Sera fetched
into an empty cache without lock drift, passed both frozen checks,
workspace check, probe lint and three tests.

Source-only Bandage scans flagged four discovery definitions reached
only by tests and a discarded close result in the optional Cicatrix
adapter. Keep the discovery proof subjects and review close errors
before relying on that experiment. Removing the flagged `bsqlite`
dependency in a disposable copy again exceeded the library's empty
capability ceiling. All four complexity scans were clear.

## Shutdown checkpoint · 2026-12-29 Pacific

Circulation `227bd95` passed the uncached workflow on Blood 0.0.27
(331 native tests, three VM tests, nine mutation checks, restart drills,
lint and demo build). Only documentation changed since `e950c90`.
Marrow reported its Linux desktop trial passed at `aa09650` with
Circulation `e950c90` and Fibril `c086200`. Cancellation preserved the
release and catalogue, a substituted export was refused and restoring
the original allowed review again. Keep the independent digest for both
`accept` and picker retries. See the [receiver guide](docs/paired-link.md#release-directly-to-a-picker).

No unfinished local changes or known active delegates. No linked copy
needs a push for this milestone. Physical power loss remains open by
request. No live transfer needs resuming.

After restart, check `git status -sb`, fetch origin and compare HEAD with
`origin/main`. Follow [the compiler checklist](docs/upgrading.md), then
run `blood pkg fetch --frozen` and `blood run workflow.main -- verify`
before new development. Use fresh disposable data. The shutdown checkpoint
records the preceding verification without repeating the full suite.

The repository is `phren0logy/blood-circulation`, branch `main`. Use the pinned
Blood release from the workspace root. Read [AGENTS.md](AGENTS.md) first. All project
code and automation use Blood. [package.lock](package.lock) pins Blood’s
`verify` and Fibrine as test dependencies. No security exceptions were needed.
See [the roadmap](docs/ecosystem.md#circulation-roadmap), [Recovery campaigns](docs/coag.md)
and [upgrade checklist](docs/upgrading.md). [Blood Oath 0.7.4](docs/ecosystem.md#blood-oath)
proved and replayed split progress on embedded Blood 0.0.26, BIR 32.
The earlier left-half formulation remains inconclusive.

On 2026-12-29 the default was 0.0.27 (`b574eb11`). The
release skill and license matched. The diagnostics, Cicatrix and Sera
labs passed separately. Dependency revisions remain locked.

The lease lab grants `.Random` to SQLite for automatic connection seeding.
The library still declares no capabilities. Blood 0.0.27 rejected a
borrowed string slice in Coag's `report.fit_end` during full workspace
checks. The recovery, handler and mesh tests now use Blood tapes.
They retain replay and negative controls but no longer guide sampling
with saved coverage. Keep old local corpora private and unused.

On 0.0.27 the cold fetch and offline frozen checks passed. The uncached
workflow passed 331 native tests and three VM tests at seeds 0 through 63,
caught nine mutations and completed the real restart and lease drills.
Lint was clean. The demo built with the Clang 23.1.5 warning for optimization
levels 2 and 3. [Oath](docs/oath.md) still covers only its older image.
See the [release review](docs/upgrading.md#blood-0027-review).

## Current experiments

Use a fresh [Fibril tag export](docs/paired-link.md#carry-a-marrow-or-fibril-file)
from `eb8a709` or later. Earlier exports could expose an item ID. The
310-byte picker examples are historical. Run `radio-03` verified the new
CLI export through staging, release, acceptance and replay.

For [application staging](docs/paired-link.md#stage-from-an-application),
use `stage-file RUN FROM TO DIGEST NEW_ABSOLUTE_OUTPUT` with the current
export on stdin and the digest retained at review. It shares the existing
envelope and hard-link publication code. Only receiver release can confirm
an existing file. Staging requires a fresh name and never sends anything.
After a staging error inspect the destination. The [flush proof](link_lab/publication_crash_tests.blood)
checks both sides of each sync. Seeds 0–63 exercised retained and missing
envelopes in SimDisk. Physical power loss remains open.
The [README film](README.md) shows local staging, manual movement and
receiver approval. Replaying it with `ca8b68e` returned 3 for a different
existing `tags.txt` and preserved both originals.

For [picker handoff](docs/paired-link.md#release-directly-to-a-picker),
retain the receiver's approved output path and BLAKE3 digest through
`accept` and `fibril-picker HOME --receive PATH DIGEST` (Fibril `c086200`).
Never fall back to a path alone or the standalone stdin CLI.
Run `swap-001` showed that an in-place edit can preserve
both size and file identity. The `handoff-check SOURCE DIGEST` workflow
now tests this case on a private copy. Fibril owns the separate review.

The [offline caller guide](docs/paired-link.md#carry-a-marrow-or-fibril-file)
records local checks with Circulation `e8868f2`, Marrow `bb3722b` and
Fibril `6cc2cc4`. Feed the actual export into `stage`. Fibril's `--send`
prints a status line and writes the selected tags to a new file. Releasing
either app's file twice retained its identity and left application state
alone. In a [separate local replay](docs/paired-link.md#accept-and-replay-a-released-tag-file),
Fibril `647245b` accepted the file released by Circulation `0a10ad8`, refused
the old code after a local edit and preserved that edit on fresh acceptance.
Marrow owns import and Fibril owns tag acceptance. No new API or adapter
was needed.

From `b135240`, the [Iroh sender helper](docs/iroh.md#resume-one-reviewed-file)
resumed the exact 67,691-byte Marrow export on direct loopback and through
a private relay. The first receipt was lost after saving. Both endpoints
restarted, reported only piece 2 missing and completed without resending
piece 1. Keep the reviewed
pin outside the store. Use a fresh private output and separate acceptance.
No application import, public connection or physical power cut was tested
in this run.

At base `3cda921` on Blood 0.0.26, the [Fibril regression](clock_boundary_tests.blood)
reproduced `InvalidSnapshot` after applying a batch at MAX−1 and appending.
`Replica.append` now fails with `ClockExhausted` before mutation. Propagate
the failure before changing application state. The snapshot format is
unchanged. Applications still own admission limits for imported clocks.

The [I2P outage drill](link_lab/i2p_outage.blood) interrupts the
invented 64 KiB stream after checking 4 KiB. It runs one fault per
isolated Linux lab. A SAM connect response alone cannot establish
recovery. Require a fresh stream with a complete checked body and
reply. The [admission tests](link_lab/i2p_outage_tests.blood) cover
the PID, loopback and empty-directory checks. A normal host invocation
also refused before creating files. Keep router data disposable and
private. This experiment never releases files or imports notes.
All [ten isolated runs](docs/i2p.md#router-restart-and-long-outages)
recovered. After a quick receiver restart, renewing the sender session
took 25–43 seconds versus 453–462 seconds with the original session.
The sender cannot infer delivery from a successful local write.
Public I2P recovery and independent hosts remain untested.

At `09345ac`, [Linux to Mac](docs/iroh.md#reviewed-marrow-export-across-two-hosts)
resumed a reviewed Marrow export over Iroh after sender termination
and an incidental receiver restart. Only the missing first piece was
requested. A wrong plan left the store unchanged. Explicit local release
matched all 67,691 bytes. No import or automatic courier.

Transport follow-up from `734d62e`, Blood 0.0.26. The [Iroh piece
receiver](link_lab/iroh_parts.blood) now runs in normal verification.
Direct loopback and a private relay passed the external restart check,
including an empty remote missing list before local acceptance.
[SAM](docs/i2p.md) distinguishes a refused connect from an uncertain
bulk write. Fresh loopback sockets and simulated reply loss passed.
Keep Iroh as the candidate for paired delivery and I2P as a stream
experiment. Neither grants import permission. No new public trials.

At base `2bdb1d4`, the [live Iroh drill](docs/iroh.md#withdrawal-during-a-live-write)
withdrew permission and separately killed a sender between writes after
the receiver observed 4,096 bytes. Both direct loopback and a public relay
on one host preserved the saved tail. A reply held after saving crossed
the next attempt and failed to confirm it. The Blood caller owns the gate.
Acceptance stays separate. Physical power loss remains open by request.

Starting from `7ef33a0`, the [process drill](docs/chunks.md#sender-death-during-delivery)
kills a sender after the relay forwards one byte of the tail. The parent
retains the suffix and finishes delivery after an approved replacement
starts. The old completion cannot confirm the retry. The gate is shared
with the proof and socket tests.

At base `036f7e3`, the [local withdrawal drill](docs/discovery.md#local-socket-completion-after-renewal)
reopened a sender counter during partial receipt and rejected a late
completion while a renewed write was busy. Both sockets stayed open.
The owner restarted in one process. No external endpoint or live Iroh
adapter participated. The receiver still owns the release decision.

Follow-up to `f849c94`, Blood 0.0.26. The [shared frame codec](framing/codec.blood)
now serves the workflow and reconciliation tests. [Unix socket tests](reconcile/slow_link_socket_tests.blood)
exercise fragmentation, several frames in one write and retry after EOF.
One process drives both ends of that test. The new [exchange drill](workflow/exchange_drill.blood)
runs independent workers against separate stores. An unusable repair
starts an exact audit before batch delivery. A restart reserves fresh IDs
and tries the fast path again. The workers reconcile invented histories
selected in full. Never point them at a mixed private application store.
The [20,000-entry drill](docs/slow-link.md#independent-processes) repaired
5,000 gaps in two turns. On base `c38aa88`, [grouping exact questions](docs/slow-link.md#batching-exact-questions)
reduced the oversized case from 10,168 turns to 278. All 10,013 questions
still precede delivery. [Pipelining](docs/slow-link.md#pipelining-delivery-receipts)
then reduced the total to 127 turns. From `b135240`, the peer can confirm
an entire writer interval is empty. This leaves 27 questions in 14 audit
turns and 18 turns overall. The receiver saves 154 batches independently
and replies in three groups. A torn or lost first group kept 2,048 new
entries. The workers stream a single encoded entry up to 8 MiB and
[record progress](docs/exchange-progress.md) only for the newest reservation
after it confirms the frozen log. The standalone outbox still requires a
single frame. Application export limits are unchanged.
The [receipt regression](workflow/audit_group_tests.blood) reproduced
loss of an in-memory pending parcel after a stale reply. The caller now
checks the receipt before retiring that parcel. The worker still ends
the session on invalid evidence. The [parts drill](docs/chunks.md)
distinguishes forwarded bytes, saved pieces and separately approved
file release. Refusal guidance goes to stderr. No application import runs.

Bandage flagged only `bsqlite` on the 0.0.27 source scan. Removing it
in a disposable copy made package resolution fail at the library’s
empty capability ceiling. Keep this declaration in the lease lab.
All three lab scans and all four complexity scans were clear. We removed the
unused direct `cicatrix.obs` edge, shared the audit timing loop and moved
the remaining test-only repair helpers into the test suite.

The [withdrawal model](docs/discovery.md#withdrawal-after-a-write-starts)
allows an in-flight piece to land and blocks the stale attempt’s next
write. [SAM reset tests](docs/i2p.md)
show why a sender can remain uncertain even after the receiver has replied.
The later [public I2P trial](docs/i2p.md#public-i2p-trial) failed its first
lookup. With fresh destinations and reversed roles on the same two routers,
the receiver checked 4,096 bytes before EOF and a full 64 KiB replay.
One host and one successful trial leave typical performance unknown.

Three experiments based on `2718cbe` leave the consumer contract unchanged.

- [Public Iroh discovery](docs/iroh.md#public-lookup-during-resumable-delivery)
  on one Linux host resumed two pieces after killing the sender. A durable
  counter blocked reuse and three superseded attempts stopped before writing
  the body. A fresh local decision released the export. The later
  [write drill](docs/iroh.md#withdrawal-during-a-live-write) covered
  withdrawal between writes on loopback and a public relay.
- [Private I2P](docs/i2p.md#two-hop-recovery) used 14 isolated i2pd routers.
  Four streams ended at 4 KiB. Each retry started at zero and verified all
  64 KiB. No public I2P or anonymity claim.
- [Slow-link reconciliation](docs/slow-link.md) reopened between turns and
  repaired 1,000 gaps with a header and two data frames. The receiver
  discards incomplete attempts and saves before acknowledging. Simulated
  crashes and a host codec check leave physical power loss open.

Work based on `941beba` kept the library and consumer formats unchanged.
Codex integrated [resumable offline transfers](docs/chunks.md), the
[live lookup renewal](docs/iroh.md#live-renewal-before-a-delayed-answer)
and [Oath checks](docs/oath.md). Claude Opus developed the
[25-device simulation](docs/mesh.md). Verification ran on beefmarchy.
The live receiver ran on Strix. Both endpoints stopped and temporary
keys were removed. The simulation uses local permission decisions.
The receiver application remains responsible for any import.

Use Circulation in product names and `blood-circulation` for the repository.
Build the private link helper as `circulation-link`. Keep the Blood package and namespace
`circulation`, the `circulation-demo` binary and existing replay suite IDs.
The root lockfile also covers Hemocyte and SQLite for the lease experiment.
Keep optional library checkouts disposable and replaceable. Do not archive
upstream sources. The separate labs under `lab/` have their own setup steps.

Apply [Weftbook guidance](docs/weftbook.md) at every change and release.
Historical run IDs, paths, digests and results confer no new permission.
Report the selected snapshot, confirmed local and remote outcomes, pending
decisions and unresolved conflicts separately. Keep live trials on hold
until a new route and receiver decision are explicitly authorized.

## Reproduce the checks

Complete [package setup](README.md#package-setup) first on a cold cache.

```sh
blood pkg fetch --frozen
blood check
blood test --skip-tag desktop
blood run workflow.main -- verify
./circulation-demo
```

The workflow bypasses verdict caching. It runs native cases, then the VM
schedule and range tests over seeds 0 through 63, checks nine mutations, runs the
restart and lease drills, lints and builds. The 2026-12-29 baseline is
331 tests (328 native and three VM), with zero lint findings.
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
- The [recovery campaign](workflow/recovery_campaign_tests.blood) adds longer
  histories with blocked retries, interrupted writes, delayed or stale ACKs
  and rollback. Verification runs 32 disposable trials and checks that a
  deliberately accepted stale ACK fails again on serial replay. Real
  process death is covered separately by the [ownership drill](workflow/ownership.blood).
- Run `blood run workflow.main -- recovery` for 512 seeded trials or append
  the printed `bt1_` token to replay a failure. Three historical Coag runs completed
  1,536 trials without failure and retained 138 inputs on this machine.
  The new sampler does not read or retain a corpus or ledger.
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
- [Mutation checks](workflow/mutations.blood) inject a short-mask acceptance, a missed gap, text-based
  deduplication, a clock change on rejection, serial-only ACK matching,
  missing receiver validation, omitted range ticks, unrelated writers in summaries and stale receipt retention in temporary copies.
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
  use the current standard library's memory and simulated filesystems.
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

## Experiment decisions

The [Hemocyte experiment](docs/hemocyte.md) is complete. Keep the current
outbox. Run `blood run lease_lab.main` to repeat the SQLite crash drill.
The full workflow also runs it. The lab pins Hemocyte separately from
the library and demo. Its application receipt guard reads an upstream
table directly, so review the schema before changing the dependency.

[Recovery diagnostics](docs/diagnostics.md) now include a checked five-step
fixture and structured membership failures. Follow the optional lab
setup in that guide to try Thrombin and blood-cassette. Keep only the
adapter and fixtures in this repository.

The [handler campaign](docs/coag.md) now exercises receiver and sender
yield points in MemFs. Keep the [process drill](workflow/ownership.blood)
for owner death and real file locks. Follow the [roadmap](docs/ecosystem.md#circulation-roadmap).

## Per-writer reconciliation checkpoint

The [measured audit](docs/reconciliation-costs.md) now checks 1,024 shared
entries interleaved with 1,024 receiver edits in one query and 424 bytes.
One missing entry takes 21 queries. A mixed receipt gets a whole-log check
first. Keep ordinary bisection for logs with one entry per writer.
Build the index from the frozen replica for each audit and discard it afterward.

The [framed proof](workflow/interleaved_proof_tests.blood) exhausts 4,096
states and 49,152 transitions. The process drill additionally repairs gaps
from two writers. See [claims](CLAIMS.md) for scope. The [skew measurements](docs/reconciliation-costs.md#skewed-histories) show
130 queries for 256 entries with extra peer edits. [Global bisection](docs/skew-comparison.md) took 269 with dense extras and 17 with a single extra. The [offline revision experiment](docs/revisions.md) covers edit versus deletion and competing reviews. Preserve the
query high-water mark, [fresh digests](docs/cicatrix.md) and [JSON](docs/sera.md).

Keep demo file access in [storage](storage/files.blood) and process drills in workflow.
The [paired lab](docs/paired-link.md) owns its temporary sockets, snapshot and worker.

There is no persistent demo store, production network transport, access control, production document
replacement or deletion yet. Use invented data only. Do not connect to a
live library. Process interruption tests cannot establish power-loss safety.

## Pre-release boundary review

Fibril’s prepare_export freezes its review and owned batch together.
The pipe audit applies its mask to the frozen receipt. Both need the same
full-log selection contract. Keep authorization in Fibril and identity
collision checks in the shared merge behind apply and receive. The worker
uses a direct intersection when both logs are local. The pipe planner uses
scoped summaries for remote membership. Both use the same snapshot format.
No consumer, dependency, stored format or public API change was needed.

[Competing review tests](docs/revisions.md#competing-reviews-on-disk)
reuse the replica snapshot and test-only application projection. Reacquire,
reload and revalidate after interruption. Visible replacement can precede
directory durability. Separate offline decisions remain siblings until the
application explicitly resolves them. Keep Marrow draft identity and review
policy outside replication. No runtime consumer needs a new pin for these tests.

## Restored writer identity

[Recovery procedure](docs/writer-recovery.md) and [claims](CLAIMS.md)
cover cloned profiles, sparse backups and fresh writers. Keep the existing
`Replica.new` and `receive` operations. They preserve historical keys without
adding a profile allocator or a second restore format. Fibril owns draft
bindings and operation prefixes. Marrow owns submission retry identity.
Neither can derive exclusive authorship from a valid snapshot. Global ID
allocation and recovery of already divergent branches remain outside the
library. Use disposable profiles only.

The [interrupted installation example](recovery_install_tests.blood)
shares the disk review fixture's lock probe and publication helpers.
Application provisioning supplies exclusive, durable reservation state.
Keep this test-only until a caller supplies that lifecycle. Fibril uses
selected delivery for private bindings. Marrow provisions its own profile
token. Neither needs a full-profile copy or a new Circulation API.

## Two-peer selected delivery

Run `blood test selected_exchange_tests.blood selected_disk_tests.blood --engine native`.
The [shared disk fixture](disk_fixture_tests.blood) supplies durable writes,
lock checks and fault cuts for review, installation and selected delivery.
On duplicate delivery the example flushes the directory again before
reporting success. No second rename is required. The sender retains its
original batch across receiver reopen. Without retained approval, losing the batch or changing grants
requires application review. Fibril owns tag and binding policy. Existing
selection and apply operations suffice without a new wire or storage format.

## Sender restart

The [selected restart exercise](docs/sender-retry.md) keeps the approval
and derives pending entries from reopened histories. Shared version keys
cover both review and retry. No separate payload queue or ACK state is
needed with current peer evidence. Keep the pipe ticket for asynchronous
acknowledgements. Fibril owns its approval and local binding policy.
Prefer replay of the complete approved subset when fresh membership
is unavailable. A receiver rollback can invalidate a filtered packet
between planning and delivery. The same proof checks both paths against
an unchanged receiver and a separate regression demonstrates this race.

## Pipe sessions

The [message handler](workflow/protocol.blood) now owns receiver storage
from reopen through replacement. A slow pipe no longer monopolizes the
directory. A busy worker consumes the request and emits no ACK. Retry the
whole frame. The sender and witness also release ownership before waiting.
The existing ACK proof
now runs the actual receiver commit on MemFs instead of a direct merge.
No new ticket, persistent field, public API or selection layer was needed.

[Sender sessions](workflow/session_tests.blood) reuse the last reserved
query ID to reject replies from superseded waits. Keep the outbox ticket
for delivery identity across attempts. A [witness](workflow/witness_session_tests.blood)
freezes one view after reading the first question. The pipe drill holds a
matching ACK and a genuine audit answer across other sessions. There is no
new session file or wire field. A new reservation supersedes an older one
even if the new worker dies. Retry after contention subsides. Coordinate
restores separately and never roll back the sender counter.

### First sender publication

The pipe plans without writing, reserves the wait ID and only then publishes
a new ticket. Retry can skip an unused ID. The outbox-only file benchmark
still measures ticket publication separately from session reservations.
[Counter loss](workflow/counter_loss_tests.blood) now stops both roles
when either sender progress file survives. Keep the counter intact. A valid
older counter or loss of all progress files remains indistinguishable from
a legitimate earlier state without independent evidence.

### Paired selected replication

At `763bb4a` the [two- and three-host Tailscale runs](docs/paired-link.md#observed-on-2026-12-28)
passed with invented edits. A fresh worker reopened the hub after a lost
reply. Each peer rejected a stale reply, applied the current group twice
without duplicates and retained its own private edit. The socket closed
between workers. The tailnet stayed up. The lab has no application import
API and changes no durable library format or consumer pin. Keep reviewed
selection and grants with Fibril and draft conflict decisions with Marrow.

### Disposable Inbox exchange

The [live two-host trial](docs/paired-link.md#live-inbox-result) used
Marrow `8bd5dc6`, Circulation `31f368d` and Fibril `26be6d7`. The
restarted hub returned the exact 145-byte export. Marrow replay preserved
the local edit and rejected a stale update. Fibril required separate local
approval and revoked retrieval. The lab uses the same paired worker and
retry code for both exercises. The library has no Inbox schema or application dependencies.
Recreate disposable stores for each run. No desktop or deployment change.

### Caller-reviewed exports

The [paired exchange](docs/paired-link.md#send-a-reviewed-export) replaces
the executable’s literal note with a digest supplied by each caller. One
approval covers one whole export. A second note formerly required a code
change in every transport participant. Per-note messages would additionally
require a partial import policy. Keep that decision in the application.

Success requires identical recovered bytes after restart, stale and duplicate
refusal checks, private state isolation, local conflict handling and
independent grant revocation. The [proof](link_lab/inbox_proof_tests.blood)
covers the first three within its stated bounds except for socket replies,
which have [separate tests](link_lab/reply_tests.blood). A failed hub write
must block consumption even when the peer has finished. Check both exits.
The grant is local to the application. The lab cannot recall a delivered copy.

The [two-note trial](docs/paired-link.md#two-selected-notes) passed on
Circulation `79f2896`, Marrow `f01d4bd` and Fibril `35ed9d6`. Both
consumers verified the same 296-byte received file. The approved pair
fit in one datagram. No chunking or application schema was needed.
Hub exit zero confirms recovery and output of the reviewed bytes only.
Marrow owns atomic local import and submission receipts. Its separate
[local recovery drill](https://github.com/phren0logy/blood-marrow/blob/95f350c1042ccf71184b9d868f5df317dfe5cd09/CLAIMS.md#L439-L449)
at `95f350c` recovered neither note before commit and both notes and
receipts after commit, before reply. Retry left exactly two notes in
both cases. These observations exclude interruption during commit and
power loss.

The [offline handoff](docs/paired-link.md#offline-handoff) adds explicit
receiver acceptance to the disposable lab. Marrow `77427cf` and Fibril
`b6873cf` checked the same released pair after retry. Keep the transport
opaque and decisions local. Both consumers repeated their checks on the
same post-link [SIGKILL recovery](docs/paired-link.md#interrupted-publication).
Run `blood run workflow.main -- publication` for both cuts. Follow the
[inspection procedure](docs/paired-link.md#inspect-an-interrupted-release)
before retrying. A temporary file may alias the destination or belong to
another writer. The drill now also checks that a symbolic link to the
complete pre-link leftover cannot confirm publication, even with fresh
acceptance. The [interrupted two-device trial](docs/paired-link.md#interrupted-two-device-delivery)
passed on one existing private route. Marrow preserved conflicting edits
and Fibril kept revoked access closed. Prior approval covered that run only.

An exact offline retry now checks existing bytes before allocating a
temporary copy. [SimFs tests](link_lab/offline_tests.blood) reproduce
the former out-of-space failure and check that a read error cannot confirm
delivery. Recovery still requires the original envelope and fresh approval.

The [publication drill](docs/paired-link.md#competing-publishers) also
runs two local publishers against one destination. The first link wins.
A matching retry still needs a successful directory flush, even at full
capacity. On a flush error inspect the destination before retrying.
Keep the no-replace hard link because atomic replacement would overwrite
a competing release. Blood’s AtomicFile supplies the private staging file
and its descriptor for stable sync before linking. The bounded race and
flush proofs are in [CLAIMS.md](CLAIMS.md). SimDisk retained all 128
sampled confirmations across two paths. The later device trial is recorded below.

### Larger offline exports and network recovery

Use `offline-digest RUN` for [offline delivery](docs/paired-link.md#offline-handoff).
Recreate pending files with a fresh review. The canonical decision line
and raw body keep a whole 4 MiB selection within a fixed bound without
escaping it twice. Refuse larger selections whole. Keep `digest RUN`
and the 384-byte limit for paired UDP. Marrow `965c359` previewed three
notes without importing. Fibril `ad04e85` verified 30 operations and
zero additions on replay. Neither caller needs a transport schema.

The [Mac-to-Linux trial](docs/paired-link.md#delivery-across-distinct-networks)
passed on distinct networks with three invented bytes. The [guest cuts](docs/paired-link.md#guest-restart-and-physical-power)
also recovered exact bytes. No linked machine had a designated disposable
drive with independent power control and bounded recovery. Physical power
loss remains unverified. Keep the guest, SimDisk and hardware claims separate.

### Iroh investigation

[Discovery and retry](docs/discovery.md) covers candidate filtering and
a 25-writer SimNet exercise. The [live resolver](docs/iroh.md#live-public-discovery)
ran only in the disposable external adapter with explicitly authorized
endpoint IDs. No public lookup runs by default.

The [pairing protocol](docs/bloodchat.md#package-boundaries) is now an
independent Blood package with no host capabilities. Run its tests with
`blood test pair_protocol/offer_tests.blood --engine native`. Existing CLI
arguments, framing and receipts are unchanged.

The [BloodChat review](docs/bloodchat.md) motivates an explicit adapter mode.
The local offer handler now requires the enabled mode before the appended
peer and path sample. Review the [new invocation](docs/iroh.md#receiver-controlled-pairing)
before another trial. This is a staging check only.

Circulation owns [Iroh research](docs/iroh.md). The external Iroh
endpoint is an optional comparison. Its loopback tests passed
with a 4 MiB envelope, but the sample handler returned stale bytes for
a reused job key. Keep it outside the product. The new Blood handler
binds one pending trial to the actual peer and complete request. The
optional suite passed 12 tests. The local approval writer and staging
reader now serialize [withdrawal and retry](docs/iroh.md#withdrawal-and-exact-retry). The normal workflow proves 16 staging
fixtures without Iroh. The [receiver session](docs/iroh.md#receiver-controlled-pairing)
uses a private Unix socket and separate staging and release prompts.
The joint regression passed with Marrow `038a978` and Fibril `eb9fe62`.
The local session ends after one decision to release or withdraw.
The [public relay trial](docs/iroh.md#public-relay-trial) at `d2b41c5`
passed on separate networks without a VPN. A timeout left an exact
pending copy after delayed approval. Unpairing blocked retry without
changing either session. This was relay-only with temporary identities.
The [automatic route trial](docs/iroh.md#automatic-path-selection) at
`7d134bb` observed relay-assisted NAT traversal on separate networks and
both directions of failover on isolated loopback. A short retry finished
direct on the sender even though the receiver read the body on relay.
Allow automatic routing only when both paths are approved.
The [public discovery trial](docs/iroh.md#live-public-discovery) at
`8e80ad4` resolved a paired ID across two public relays on one host.
Withdrawal and unpairing still blocked staging after successful lookup.
The [cross-network trial](docs/iroh.md#withdrawal-during-cross-network-discovery)
at `0eb9a4f` discarded a verified route after lookup consent ended.
A fresh lookup with new permission produced a staging receipt.
The service may already have seen the first query. Physical power loss
stays open by request.

The [offline renewal proof](docs/discovery.md#renewing-permission-while-an-answer-is-outstanding)
extends baseline `841499a` on beefmarchy with Blood 0.0.26. Codex ran
the proof and three negative controls. Claude Opus reviewed the caller
assumptions independently. No consumer API changed. A live adapter
still needs to associate replies with fresh IDs across restarts and
recheck permission before dialing.
