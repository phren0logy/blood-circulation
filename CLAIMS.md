# Correctness claims

Run `blood run workflow.main -- verify` from the workspace root with Blood
0.0.26. To run just the in-workspace proofs, use
`blood test link_lab/offline_proof_tests.blood link_lab/protocol_tests.blood link_lab/inbox_proof_tests.blood workflow/reservation_tests.blood workflow/session_tests.blood sender_retry_tests.blood selected_exchange_tests.blood recovery_install_tests.blood writer_recovery_tests.blood durable_review_tests.blood revision_tests.blood selection_replay_tests.blood merge_laws_tests.blood conformance_tests.blood reconcile/split_proof_tests.blood storage/ownership_proof_tests.blood storage/recovery_proof_tests.blood workflow/interleaved_proof_tests.blood workflow/ack_proof_tests.blood workflow/recovery_model_tests.blood lease_lab/lease_proof_tests.blood --engine native`.
A change to the model, its bounds or its observation function requires
reviewing the associated claim. A partial exploration fails the proof tests.

## Finite proofs

| Claim | Domain and executable evidence |
| --- | --- |
| Offline release requires an exact staged export and current receiver decision. Restart clears the decision. Replay and refusal preserve existing bytes even when the disk cannot grow. | [Conformance](link_lab/offline_proof_tests.blood) exhausts 419 states and 8,382 edges across ten envelope cases, seven decisions and three destination states. Includes both interruption points and 280 retries against existing files using the real publisher on SimFs with growth disabled. Two payloads, fixed labels, trusted decisions, collision-free digests, atomic modeled publication and readable retained files. Excludes host durability and application authorization. |
| The paired hub admits only the caller-reviewed export from peer 2. Replay adds zero. Changed offers leave the log intact and recovery requires the same digest and complete log. | [Conformance](link_lab/inbox_proof_tests.blood) exhausts 12 states and 62 edges with two independent payloads, 19 altered offers and six wrong digests per payload, wrong senders and one conflicting key. Assumes trusted digest input, no hash collision and atomic modeled saves. Excludes host I/O, endpoint authentication, permission changes and application conflict decisions. |
| The disposable link hub accepts only the paired writer’s exact invented offer. Replays add zero, refusals preserve the log and reopening restores the last saved snapshot. | [Link proof](link_lab/protocol_tests.blood) checks 68 states and 568 edges with conformance. Writers 2 and 3 each offer one reviewed entry. Includes conflicting content, altered offers, swapped senders and in-memory restart. Excludes network behavior, disk durability, authentication and application permissions. |
| First publication can retry after either replacement. With a surviving outbox, losing the counter prevents new reservations and delayed confirmation. | [First-attempt proof](workflow/reservation_tests.blood) exhausts 8 MemFs fixtures and 24 bit flips. Before or after either counter or outbox replacement, with or without a later append, then remove only the counter after retry. Assumes serialized writes and atomic replacement. [Refusal cases](workflow/counter_loss_tests.blood) also cover an empty receipt alone and measure zero data writes with both files present. Excludes valid counter rollback, loss of all evidence and power failure. |
| A superseded sender wait cannot change progress even when its successor disappears. | [Session proof](workflow/session_tests.blood) exercises MemFs preparation and completion in 16 fixtures and 64 bit flips. Two ordered waits, each delivery or audit, with optional later append and optional second completion. Two confirmed entries, one pending tail. Assumes serialized state access, intact reservation counter and trusted local files. No wire freshness, continuous-contention liveness or rollback protection for the counter. |
| Offline retry releases a batch only for matching current receiver acceptance and complete reviewed history. Full replay and missing-only retry agree for a stable peer. | [Restart proof](sender_retry_tests.blood) exhausts 512 fixtures and 4,608 bit flips. Four sender selections × four receiver selections × four prior peer subsets × four surviving sender subsets × two first-delivery outcomes. Every fixture also checks absent acceptance. Assumes trusted independent decisions and endpoints, stable encoding, collision-free digests and stable membership during filtering and delivery. [Disk cuts](sender_disk_tests.blood) check private edits and same-ID content drift. No proof of grant persistence, transport or power loss. |
| After interrupted two-way exchange, each peer retains all local edits and exactly the other frozen selection. Duplicate delivery adds zero. | [MemFs proof](selected_exchange_tests.blood) exhausts 128 fixtures and 896 bit flips. Each writer selects any subset of two equal edits surrounding a private entry. Four pairs of atomic publication outcomes × two retry orders × 16 selection pairs. Checks packets, reopened ledgers, later private appends and retry counts. Assumes distinct writers, serialized owners and retained batches. No grant enforcement, arbitrary schedules or power-loss claim. |
| An interrupted import can resume from absent or exact bytes. A stale retry preserves later edits and an activated reservation cannot recreate a missing target. | [Installation proof](recovery_install_tests.blood) exercises the helper on MemFs in 8 states and 24 fixture toggles. Two atomic rename outcomes × exact retry, later edit with stale or activated reservation, or lost activated target. Assumes a frozen backup, serialized provisioning, truthful activation after loss and no path aliases. Disk tests inject both cuts. [Refusal examples](recovery_refusal_tests.blood) cover contention, visible reuse and occupied files. No proof of reservation storage, host crash or power loss. |
| A fresh writer preserves imported keys and converges with an intact peer after both append identical text offline. | [Recovery proof](writer_recovery_tests.blood) exhausts 32 fixtures and 160 bit flips. Eight subsets of three entries from two writers × fresh ID 1 or 5 × two delivery orders. Checks import, reopen, exact union, retry and next append. Assumes unused ID, compatible history and clock space. Edges vary fixtures, not crash schedules. |
| At most one owner writes. No pending read becomes stale. Both writers eventually finish, leaving two increments and a free lock. | [Ownership proof](storage/ownership_proof_tests.blood) exhausts 64 states and 104 edges with MemFs conformance. Two writers increment once each, with at most one precommit crash per writer. Assume atomic replacement, release on crash and weak fairness for each writer's progress. The model excludes death between commit and release. Negative controls remove exclusion, rereading, progress or fairness. |
| Both edits eventually arrive and both queues remain empty. | [Delivery liveness](conformance_tests.blood) uses the same 22 states and 38 edges as protocol conformance. Each direction requires weak fairness for writes and sends and strong fairness for delivery. Weak delivery fairness admits an infinite send/drop cycle, which the test requires the verifier to find. |
| Selecting a conflicting key rejects the full batch without changing entries or clock. Excluding that key permits the other selected edits. | [Conflict proof](selection_replay_tests.blood) exhausts 49 states including the root and 48 edges. Eight masks × document-only or text-only change at tick 2 × direct, relay or restored relay. Three source edits, a fixed two-entry receiver, one source append after selection and in-memory restore. Successful retries add zero. No claim about a process crash or global detection of writer reuse. |
| Once a competing review is published, stale retries preserve the first decision and append nothing. | [Review retry proof](durable_review_tests.blood) exhausts eight schedules and 24 edges toggling first reviewer, publication outcome and retry order. Uses actual review and snapshot logic with two fixed decisions, exclusive ownership and atomic old-or-new visibility. The edges vary scenarios, not OS operations. No claim about filesystem persistence. |
| Test-only revision review appends exactly the reviewed current parents or leaves the restored log unchanged. | [Review proof](revision_tests.blood) exhausts 256 states and 2,048 edges over all subsets of a base and three children crossed with all review subsets in fixed order. Assumes immutable identities, complete checks of earlier parents, stable JSON, collision-free digests and one local owner. No host I/O or arbitrary graphs. |
| A frozen selection adds only missing selected identities through a relay. Direct replay after snapshot restore adds zero and leaves the snapshot unchanged. | [Selection proof](selection_replay_tests.blood) exhausts 64 states and 384 edges varying three selection bits and three prior-delivery bits. One immutable source history, one later insertion, empty relay, one local receiver edit and a fixed delivery order. Restore is in memory. [Mask examples](selection_tests.blood) check wrong lengths. No claim about grants, stale same-length masks or disk durability. |
| Merge preserves both inputs, equals their union and is commutative, associative and idempotent. | [Merge laws](merge_laws_tests.blood) runs real `Replica.receive` on all 512 ordered triples of subsets of three fixed entries. It compares ordered entries and clock, ignoring the receiving device's ID. The fixture includes two writers at one tick, repeated text and a gap. Blood must report `Proved` and exhaust 513 states including the root. |
| The two-writer protocol satisfies its model invariants and the implementation agrees on every reachable transition. | [Conformance](conformance_tests.blood) allows one append per writer, one document and one outbound slot per direction. It requires `Proved`, 22 states and 38 edges, then replays the transitions on real replicas with `Spec.conform`. |
| The file worker’s `accept_ack` covers exactly the matching delivery and surviving earlier claims. Rejection preserves the receipt. | [ACK conformance](workflow/ack_proof_tests.blood) checks 104 states and 777 transitions. Each delivery exercises a busy refusal with unchanged snapshot, then retries the real message handler on MemFs and checks the exact ACK. Two overlapping deliveries, a fourth unsent entry, indefinitely replayable ACKs, swapped tickets and arbitrary receiver subsets. Fixed sender, one route, valid payloads and atomic steps. Pipe `record_ack` cannot see receiver rollback and relies on the next complete audit. Its acceptance rule is outside this proof. |
| In a snapshot-first publication the receipt never advances beyond the snapshot. | [Recovery conformance](storage/recovery_proof_tests.blood) checks six durable prefix pairs and 45 transitions, including retries, advancing versions and timeouts on either side of either write. Each edge reopens the real storage formats on MemFs. One writer, prefixes 0–2, atomic file replacements and no independent rollback. |
| A framed audit returns exactly the shared entries in sender order. It uses zero queries for an empty sender and at most 2n − 1 for n > 0, with one query for equal nonempty logs or a single-writer sender matching the receiver’s projection. | [Interleaving proof](workflow/interleaved_proof_tests.blood) checks actual framed exchanges for independent sender and receiver subsets of three edits per writer across two writers. Each edge toggles one entry on either side between audits, covering receiver rollback and peer-local edits. Exhausts 4,096 states and 49,152 edges. Assumes frozen honest peers, distinct immutable keys and no hash collision. Excludes larger histories, concurrent mutation during an audit and host I/O. |
| Full subdivision visits every entry in order and finishes in 2n − 1 queries. | [Split proof](reconcile/split_proof_tests.blood) exercises the real planner with every answer negative for widths 1–64. It checks floor midpoints, final mask, 65 states and 64 edges. Two additional examples check arithmetic near the maximum width. |

The [combined recovery proof](workflow/recovery_model_tests.blood) checks
all 64 receiver/receipt pairs and 1,792 transitions against the
[MemFs adapter](workflow/recovery_sut_tests.blood). Only rollback may
remove a receiver entry or introduce an unsupported receipt claim. Audit
removes unsupported claims. A fixed clean audit and two delivery/ACK pairs
heal every state. Bounds are three edits, two overlapping slots, one route
and atomic file replacement. Contention is one refused attempt. This proof
does not establish progress under arbitrary retry schedules.

The [lease policy](lease_lab/lease_proof_tests.blood) exhausts 240 states
and 1,595 transitions for one immutable job and up to two claims. A
reclaimed job rejects the prior attempt's ACK. Repeated delivery preserves
one edit, and deletion requires the current attempt's receipt. Five
negative controls challenge job, attempt and deletion checks. Conformance
uses the actual attempt predicate and replica merge with modeled atomic
queue and receipt operations. The [Hemocyte drill](docs/hemocyte.md)
exercises SQLite separately. Renewal, third claims, dead jobs, liveness
and database crash safety remain outside this proof.

The [Blood Oath experiment](docs/ecosystem.md#blood-oath) separately proved
strict progress of the split calculation for every valid 64-bit width on
Oath's embedded Blood 0.0.25. That certificate does not cover 0.0.26.

For compatible logs, the intended merge is union of maps keyed by
`(tick, writer)`. At each key the value is absent or uniquely determined,
so membership after merging is Boolean OR. Grouping, order and replay
therefore leave the result unchanged. Sorting by that same key and taking
the maximum tick (zero for an empty log) give a canonical observation.
This argument describes the specification. The executable proofs cover the
finite domains above. Conflicting values require rejection and fall outside
the union argument.

The [negative control](merge_laws_tests.blood) makes two different singleton
logs cancel. It passes all 64 checks with the third operand fixed to the
first. With three independent operands the verifier must return an
associativity violation and a trace showing distinct outer operands.

## Other executable evidence

| Claim under test | Evidence and limits |
| --- | --- |
| Confirmation handles storage failures without replacing a release. | [SimFs regressions](link_lab/offline_tests.blood) cover matching and conflicting files under a space cap, a failed new release followed by successful retry after space returns, and an injected read error with unchanged file identity and bytes. |
| Observed recovery after publication on a second device. | [One paired run](docs/paired-link.md#interrupted-two-device-delivery) on Blood 0.0.26, Circulation `444a66e`, Marrow `a507205`, Fibril `0d8de63`. After post-link SIGKILL, wrong receiver exited 3 and fresh acceptance exited 0. Both consumers checked the same unchanged 296 bytes. One private route, disposable stores, no power-loss or independent-network claim. |
| Retry rejects a final symbolic link even when it resolves to the approved bytes. | The [publication drill](workflow/publication.blood) links the absent destination to the pre-link SIGKILL leftover. A normal read matches, but a fresh accept exits 1 (general I/O failure) with empty stdout. The link, payload and pending envelope survive. A one-time review mutation that followed links failed this check. It is outside the automated mutation suite. Observed on Linux with a private directory and no concurrent writers. Parent symlinks are outside this check. |
| Link lab usage and local review refusals are distinguishable. | [Process checks](workflow/publication.blood) verify help, missing digest (2), wrong receiver and conflicting file (3), empty failure stdout and unchanged destination. [Digest tests](link_lab/inbox_tests.blood) check oversized input. No remote refusal inference. |
| A leftover cannot substitute for the staged envelope. | [Sibling regression](link_lab/offline_tests.blood) observes refusal with no destination, fresh publication with a distinct file identity, and retry preserving a hard link and unrelated file. Disposable regular files with available identities and no concurrent writers. No ownership discovery or cleanup claim. |
| Draft text stays opaque in the lab. | [Offline command](link_lab/offline_tests.blood) preserves CRLF, extra fields, comments and relative provenance. Wrong receiver, metadata drift and local edits block release or staging. [Paired offer](link_lab/inbox_tests.blood) rejects a changed status without mutating the hub. Invented fixtures only. Applications own context selection, approval and permissions. |
| Offline retry preserves a conflicting destination and requires fresh acceptance. | [Disk and captured I/O tests](link_lab/offline_tests.blood) exercise refusal, reopen and retry. [Same-host trial](docs/paired-link.md#offline-handoff) checked separate processes and both consumers on the same released file. [SIGKILL drill](workflow/publication.blood) checks both sides of publication, file identities, refusal of empty or truncated input and fresh acceptance. No power-loss or atomic application import claim. |
| The local digest command refuses an export that cannot fit the planned exchange before involving a peer. | [Captured stdin and stdout](link_lab/inbox_tests.blood) check a 385-byte input and a 1,200-byte completion packet. One extra byte in the export or escaping a run ID quote causes refusal with empty stdout. No network or import claim. |
| Two selected drafts cross the paired link together while application decisions remain local. | [Live two-note exchange](docs/paired-link.md#two-selected-notes) matched all 296 bytes after restart. Marrow preserved edits on replay and refused a stale update. Fibril revoked one grant without exposing the second draft. One disposable trial, no atomic import or ongoing authorization guarantee. |
| A synthetic reply cannot confirm an identical caller-selected export. | [Same text regression](link_lab/reply_tests.blood) reproduced the false acceptance for `edit-2` under a shared run ID. Distinct run prefixes separate the modes. [Boundary cases](link_lab/inbox_tests.blood) check digest syntax, changed bytes, private state and encoded size. |
| An explicitly selected Inbox export survives the paired worker restart. | [Live two-host result](docs/paired-link.md#live-inbox-result) matched the sender and receiver bytes. Marrow and Fibril exercised local conflict and permission checks on the recovered file. One fixed fixture only. |
| Selected edits survive a lost reply and hub worker restart across hosts. | [Two live runs](docs/paired-link.md#observed-on-2026-12-28) observed stale refusal and unchanged replay with two and three hosts. Fixed invented selections only. No guarantee of eventual delivery or application authorization. |
| Writer reuse can escape detection. Changing writer cannot resolve an existing conflict. | [Clone examples](writer_reuse_tests.blood) cover equal edits, disjoint ticks and atomic rejection on delayed replay. [Disk example](writer_recovery_tests.blood) reopens a separate profile and rejects a prior fork. No proof of global uniqueness or crash durability. |
| Both stores can reopen after a lost reply and shifted positions without persisting a payload queue. | [Disk example](sender_disk_tests.blood) injects two publication cuts after saving a trusted approval. [Refusals](sender_refusal_tests.blood) cover endpoint, history, syntax and key conflicts. [Limits](docs/sender-retry.md) include stale peer evidence. |
| Retrying selected batches preserves local writes across publication errors. | [Two-disk exercise](selected_disk_tests.blood) covers four combinations of faults before rename and during directory flush. [Duplicate flush example](selected_exchange_tests.blood) requires a second flush failure to stay visible without another rename. Injected errors only. |
| Review ownership spans replacement and the reopened state governs retry. | [Disk tests](durable_review_tests.blood) exercise eight interrupted schedules, contention at rename, omitted and substituted parents, separate offline resolutions and a late sibling. Faults are injected before rename or directory flush. [Limits](docs/revisions.md#competing-reviews-on-disk) include the power-loss window and serialized exchange. |
| Review can reopen after a late sibling or competing offline resolutions. | [Revision examples](revision_tests.blood) check edit versus deletion, equal text, replay, concurrent decisions and missing or substituted parents. [Design limits](docs/revisions.md) apply. |
| Identical payloads under different keys survive replay and merge. | [Differential test](comparison/differential_tests.blood) compares complete event tuples in Circulation, Fibrine's add-only OR-Set and an independent Blood set for all 256 ordered pairs of four-event subsets. Ordering, deletion and Fibrine's sync protocol are outside this comparison. |
| Conflicting keys reject a batch atomically. Gaps survive replanning. | [Replica examples](replica_tests.blood) and the handwritten rejection case in [schedule tests](schedule_tests.blood) exercise collisions. Generated schedules use distinct writers and check gaps against independent histories. The workflow samples 64 seeds and heals the links explicitly. |
| A completed audit retains exactly the confirmed entries still present. | [Range tests](ranges_tests.blood) compare spans against a linear scan. [Planner tests](reconcile/plan_tests.blood) check all 256 pairs of four-entry subsets, incomplete plans, response binding and query counts. Matching summaries assume trusted workers and no digest collision. |
| Reordering and replay cannot confirm an unrelated delivery in the tested histories. | [ACK cases](workflow/ack_tests.blood) and [all 90 legal orders](workflow/interleaving_tests.blood) cover three deliveries with each ACK following its commit. [Process overlap](workflow/overlap.blood) exercises one controlled concurrent schedule. |
| A failed audit leaves progress intact. A complete audit enables repair after receiver rollback. | [Rollback](workflow/rollback.blood) and [reset](workflow/reset.blood) reopen files offline, check exact state and require eventual silence after retries. [Peer isolation](workflow/peers.blood) checks two destinations independently. |
| Storage distinguishes missing files from invalid state and preserves prior progress in the tested failure cases. | [Receipt tests](storage/files_tests.blood), [simulated faults](workflow/storage_tests.blood) and [restart drills](docs/testing.md#restart-evidence) cover specified cuts and file errors. Process termination cannot establish power-loss safety. |
| The suite detects nine specific implementation faults. | [Mutation checks](workflow/mutations.blood) require a named assertion failure for each disposable source change, including acceptance of short selection masks, omitted range ticks and accidental inclusion of unrelated writers in a writer summary. Compilation errors and timeouts fail the workflow. |

The [shared storage contract](storage/conformance_tests.blood) also runs
the four timeout boundaries on MemFs and SimFs with exact file checks
and two successful retries. The [Coag campaign](docs/coag.md) samples
longer histories, including blocked retries and stale ACKs. Its negative
control requires the same failure on serial replay.

The [handler campaign](workflow/handler_schedule_tests.blood) runs 32 sampled
trials and replays 64 fixed pairs of yield and resume choices. It checks
contention, ACK publication, state on interruption and retry in MemFs.
The workers cooperate on two fixed slots and frozen batches with clean retries.
These controlled schedules do not prove arbitrary concurrent behavior.

[Ownership examples](storage/ownership_tests.blood) check independent paths
and contention on MemFs and SimFs. The [process drill](workflow/ownership.blood)
checks postcommit owner death, replay, competing ACKs and slot reassignment.
The [pipe drill](workflow/pipe.blood) delays an ACK across another attempt
and an audit answer across a receipt advance. Both old workers refuse the
reply. [Witness probes](workflow/witness_session_tests.blood) commit during
the first answer and compare the frozen and fresh views. A receiver waiting for its last byte allows
two deliveries to complete before its late duplicate. [Boundary probes](workflow/receiver_session_tests.blood)
observe unlocked input and output, locked snapshot read and replacement,
and a consumed busy request with no reply. These are controlled schedules.

These claims assume unique writer IDs, clocks with room to advance,
cooperating workers sharing a stable sentinel, a stable snapshot per audit
and an intact sender query counter. The models do not establish end-to-end
liveness across arbitrary crashes, starvation freedom under unlimited
contention, authentication or protection from writers bypassing the lock.
