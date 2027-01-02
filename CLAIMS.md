# Correctness claims

Run `blood run workflow.main -- verify` from the workspace root with the pinned
Blood release. To run just the in-workspace proofs, use
`blood test notifications_tests.blood link_lab/binary_carry_tests.blood link_lab/binary_resume_tests.blood clock_boundary_tests.blood link_lab/stage_file_tests.blood link_lab/pending_accept_tests.blood link_lab/iroh_send_tests.blood link_lab/iroh_parts_tests.blood workflow/exchange_progress_proof_tests.blood reconcile/frontier_tests.blood workflow/audit_group_tests.blood workflow/exchange_tests.blood workflow/exchange_proof_tests.blood link_lab/discovery_write_tests.blood link_lab/i2p_tests.blood reconcile/slow_link_delivery_proof_tests.blood reconcile/slow_link_proof_tests.blood link_lab/discovery_restart_tests.blood link_lab/parts_closure_proof_tests.blood link_lab/chunk_proof_tests.blood link_lab/mesh_proof_tests.blood discovery/lookup_tests.blood pair_protocol/offer_tests.blood link_lab/pair_session_tests.blood link_lab/iroh_job_tests.blood link_lab/publication_race_proof_tests.blood link_lab/publication_crash_tests.blood link_lab/offline_proof_tests.blood link_lab/protocol_tests.blood link_lab/inbox_proof_tests.blood workflow/reservation_tests.blood workflow/session_tests.blood sender_retry_tests.blood selected_exchange_tests.blood recovery_install_tests.blood writer_recovery_tests.blood durable_review_tests.blood revision_tests.blood selection_replay_tests.blood merge_laws_tests.blood conformance_tests.blood reconcile/split_proof_tests.blood storage/ownership_proof_tests.blood storage/recovery_proof_tests.blood workflow/interleaved_proof_tests.blood workflow/ack_proof_tests.blood workflow/recovery_model_tests.blood lease_lab/lease_proof_tests.blood --engine native`.
A change to the model, its bounds or its observation function requires
reviewing the associated claim. A partial exploration fails the proof tests.

## Blood 0.0.30 upgrade observations

On Linux, the upgrade from `dceed2c` used build `b47e811c` and store
vintage `0a10e4f8`. A fresh cache verified six dependencies offline after
fetch. All 554 native tests passed. The workflow also ran 551 native
tests and three VM schedule tests at seeds 0–63. It detected all nine
planted faults and recovered 12 exchange cuts and both publication cuts.
Recovery sampled 512 trials at seed 42. Model bounds did not change.
The three optional labs passed seven tests in total. Oath proved and
replayed three contracts and refuted both negative controls on its own
Blood 0.0.26 image only. These checks establish no live transport claim.

## Blood 0.0.29 upgrade observations

On 2026-12-31, a clean checkout of `c1a1bda` used compiler `60aab0c7`
and store vintage `0a10e4f8`. An empty external package cache fetched
six dependencies without changing the lock. Both frozen checks passed,
including offline. All 489 non-desktop tests passed.

The [pinned workflow](docs/upgrading.md#blood-0029-review) ran 486
uncached native tests and three VM tests at seeds 0–63. All nine planted
faults triggered the intended assertions. The 74 `assert_proved()` calls
in 48 files are static counts. The model bounds are unchanged. The
[Oath certificates](docs/oath.md) still cover only the older BIR 32 image.

The restart drills recovered all 12 exchange cuts and both publication
cuts. The lease drill reclaimed work, refused the stale reply and
confirmed one edit. Lint reported zero findings and the demo built
without warnings. Recovery sampled 512 passing trials at seed 42.

**Observed locally.** Seven native binary resume tests and three staging
tests passed. The [interrupted transfer](link_lab/binary_resume_tests.blood)
used disposable copies of the same 5,242,880-byte and 131,072-byte inputs
as the earlier exercise. As before, the denied route carried no query,
piece or reply. The approved retry sent no T1 pieces and only T2 piece 1.
Both final files matched their inputs, and both input checksums still
matched after the run. The exercise did not involve a live peer.

## Blood 0.0.28 upgrade observations

On 2026-12-30, clean copies of `62ed976` with the [four pins and two
updated locks](docs/upgrading.md#blood-0028-review) used compiler
`de7e0ab5` and store vintage `b6a0044a`. A fresh package cache fetched
six dependencies without changing the lock. Both frozen checks passed,
including offline. Workspace check and all 337 non-desktop tests passed.

The full offline workflow passed on retry with the usual limits.
It ran 334 uncached native tests and three VM tests at seeds 0–63.
All nine mutations triggered their intended assertions. The restart
drills recovered all 12 exchange kills and both publication cuts.
The lease drill reclaimed work, refused the stale reply and confirmed
one edit. Lint reported zero findings and the demo built without warnings.

**Proved within the existing bounds.** The sources retain 68
`assert_proved()` call sites in 44 files. These are static counts.
For example, the [progress proof](workflow/exchange_progress_proof_tests.blood)
still exhausted 22,342 states and 71,673 edges. The three separate
[Oath certificates](docs/oath.md) cover only the older embedded image.

**Sampled and observed.** Recovery passed 512 trials at seed 42. The
three uncached native [binary resume tests](#binary-transfer-example)
passed with disposable 5,242,880-byte and 131,072-byte inputs. Both
copies still matched the originals after the run. The disk example
simulates loss of volatile state. It does not establish power-loss safety.

## Blood 0.0.27 upgrade observations

With compiler `b574eb11`, [seeded recovery](workflow/recovery_campaign_tests.blood)
passed 512 trials at seed 42. A planted stale ACK reproduced the same step 2
membership failure on strict replay. The corrected handler passed that tape.
The [SQLite branch check](lease_lab/snapshot_tests.blood) observed an aborted
edit and job absent on reopen and writes isolated between two copies.
These tests supplement the finite proofs. They establish neither persistent
coverage guidance nor physical power-loss durability.

## Finite proofs

| Claim | Domain and executable evidence |
| --- | --- |
| Sender staging writes an envelope only for matching bytes, valid labels and an unused name. A repeated attempt refuses even identical existing content. | [Stage-file proof](link_lab/stage_file_tests.blood) runs the command twice per case in MemFs. It exhausts 16 states and 64 edges over one-byte drift, equal device labels, initial presence and matching or conflicting prior content. Checks literal envelope bytes, exit and empty stdout. Assumes atomic no-replace links, a stable private parent, distinct digests and no I/O fault. Allowing identical retries broke the invariant at the initial state. [Host drill](workflow/handoff.blood) compares the file with streamed output at 4 MiB. |
| The last safe append survives restore. Later appends return `ClockExhausted` without changing the snapshot. | [Clock proof and native regression](clock_boundary_tests.blood) exhaust four cases and eight edges. One entry at MAX−2 or MAX−1 arrives via whole-log receive or one batch. Reopen and refuse twice. Both a one-tick-early guard and a one-tick-late guard failed the proof. Assumes valid ordered logs. No guarantee of further writes after importing a high clock. |
| Only the newest reservation can confirm its frozen log. Cuts and superseded attempts leave the outbox retryable. | [Progress proof](workflow/exchange_progress_proof_tests.blood) exhausts 22,342 states and 71,673 edges. Up to three entries, three sessions with two waiting, one rollback, appends and cuts around progress writes. Serialized owners, atomic replacement, intact query counter, truthful peer and distinct digests. No liveness under constant overlap or physical power-loss claim. |
| The audit selects exactly the missing keys or refuses a conflict before delivery. | [Writer gaps](workflow/exchange_tests.blood) exhausts 81 states and 324 edges. Two writers share two ticks. Each peer key is missing, equal or different. Frozen views, exact empty ranges and distinct digests. |
| Only a complete ordered entry without a conflict earns a receipt. | [Stream proof](workflow/exchange_tests.blood) exhausts 85 states and 84 edges. All prefixes through three pieces from three genuine pieces and one substitution, with and without a late conflict. Trusted header, distinct digests, stop on first error and save before reply. |
| Only a complete ordered reply retires a delivery window. A refused reply leaves the whole window retryable. | [Receipt model](workflow/audit_group_tests.blood) exhausts 64 states and 384 edges for two single-entry batches. Each receipt can be current, stale, swapped, altered, absent, duplicated, misrouted or malformed. Frozen sender, fresh IDs, distinct digests and honest saves. Only a completed exchange can advance the durable receipt. |
| A late conflict preserves earlier saves and the local edit. The receiver discards the suffix and reports conflict. | [Collision model](workflow/exchange_tests.blood) exhausts four states and eight edges. One conflicting insert after a clean audit, at each of four one-entry batches. Ordered delivery and honest peers. |
| A group advances only the pending windows it answered. Refused lengths leave the plan unchanged. | [Planner conformance](reconcile/frontier_tests.blood) exhausts 32 layouts of up to 3, 3 and 1 entries from three writers (2,408 states, 11,634 edges), plus plain logs of length 4–6 (329 states, 1,282 edges). Frozen index, equal or different replies to every prefix. Serial replay, reversal and ignored extras fail. |
| A stale, swapped or malformed reply cannot partially advance the audit. | [Ordered answers](workflow/audit_group_tests.blood) exhausts 16 pairs and 64 edges for two leaves with distinct IDs and one retained entry. A valid retry must produce exactly the second entry. The 128-question limit and frame boundaries have separate tests. |
| A finished attempt stores the union or refuses a conflicting history before adding sender entries. Cuts preserve prior saves. | [Exchange proof](workflow/exchange_proof_tests.blood) exhausts 680 states and 20,176 edges. Three ticks, one writer, 208 nonempty sender histories, one entry per fallback batch and at most one peer import per attempt. Ordered frames, honest peers, distinct digests, a frozen sender and atomic saves without rollback. Acknowledging without saving breaks the invariant. Completion requires an uninterrupted attempt. |
| After withdrawal, a write already in flight may land. The stale attempt cannot send another piece, clear its successor’s slot or release the export. | [Write race](link_lab/discovery_write_tests.blood) exhausts 96 states and 668 edges for two attempts and two pieces. Four mutations caught, including a false completion result. Serialized owners, unique attempt numbers, independent receiver review, fault-free MemFs and one short arrival per piece size representing incomplete delivery. The permission check is modeled. No live Iroh cancellation guarantee. |
| Mixed stream roles refuse before payload, destination creation or staging. | [Stream proof](link_lab/stream_tests.blood) exhausts four cases and eight input flips. Both role mismatches use one pin and attempt with one piece missing or already present. Each initiator receives an opposite-role reply even if the peer would close first. Captured I/O and fresh memory stores, no prior destination or marker, no concurrent writer. Excludes authentication and shutdown timing. |
| A fresh fixed-size SAM stream returns a reply only for a complete matching body. A lost reply cannot confirm either stream. | [SAM proof](link_lab/i2p_tests.blood) exhausts 64 pairs and 384 bit flips for two ordered simulated streams, all cuts of a four-byte body and three corruptions. Each input is checked at every split between buffered and unread bytes. Eight pairs also reset the first stream after its successful reply write. Fixed framing, reliable writes, otherwise clean EOF. Excludes tunnel creation and anonymity. |
| A stale lookup or withdrawn dial cannot emit the selected job after sender restart. | [Sender model](link_lab/discovery_restart_tests.blood) exhausts 128 cases and 896 edges with delayed replies, renewed approval, peer and path mismatch and receiver occupancy. One serialized owner, intact durable counter, truthful adapter and fault-free MemFs. [Flush faults](docs/discovery.md#sender-restart-and-withdrawal-after-dialing) sampled separately. No live cancellation claim. |
| Two ordered turns suffice for exact union or unchanged refusal in the small model. | [Slow-link proofs](reconcile/slow_link_proof_tests.blood) each exhaust 1,296 states and 5,184 edges for two writers with two ticks each, widths 1 and 2, normal or always-matching hints. Frozen honest sender and distinct full digests. [Larger histories](docs/slow-link.md) are observations. |
| Acknowledgement requires the saved union. Refusal preserves the exact peer snapshot. | [Framed delivery](reconcile/slow_link_delivery_proof_tests.blood) explores 208 nonempty sender histories with one writer, three slots, 48-byte pieces, restarts and one stream fault per attempt. 1,126 states and 4,284 edges. Honest frozen endpoints, atomic saves and distinct full digests. The premature acknowledgement mutation must fail. [Simulated restart drills](reconcile/slow_link_restart_tests.blood) use seeds 17 and 42. No liveness guarantee. |
| Release needs the complete reviewed export and a fresh decision. Missing or conflicting pieces cannot replace an existing file. | [Two-piece proof](link_lab/chunk_proof_tests.blood) exhausts 324 configurations and 1,944 edges. Varies each piece, destination, approval, run and whole digest. One trusted owner, distinct hashes, fault-free MemFs. A mutation that assumes approval is caught. |
| Only a matching local close seals an open checkpoint. A seal or conflicting record blocks late queries, writes and exact release while preserving the checkpoint and destination. | [Closure proof](link_lab/parts_closure_proof_tests.blood) exhausts 48 configurations and 192 edges. One piece absent or present, three destination states, absent, exact, foreign or malformed seal and two run pins. Assumes a stopped serialized owner, intact private directory, independent pin, distinct hashes and fault-free MemFs. Allowing reconstruction after closure violates the invariant. |
| Local withdrawal blocks new staging and application for that writer without changing another writer's permission. Saved edits survive restart. | [Mesh conformance](link_lab/mesh_proof_tests.blood) checks 130 states and 730 edges, one receiver, two authenticated writers, one edit each, atomic steps and surviving storage. Six mutations caught. No automatic propagation or eventual delivery claim. |
| An exact destination cannot excuse a failed review of a pending envelope. Only a matching receiver, canonical separator, reviewed body and sufficient byte limit permit release or confirmation. | The [pending acceptance proof](link_lab/pending_accept_tests.blood) exhausts 32 fixtures and 160 edges over those four checks and an absent or exact destination. It assumes independent review, exclusive access and fault-free MemFs. Separate tests count one no-follow input open, refuse a final symlink, preserve a conflicting edit and confirm an exact retry after an injected directory sync failure. Fresh approval remains the operator's responsibility. No hardware durability or application acceptance claim. |
| Competing releases preserve the first linked bytes and file identity. Only a matching offer with a fresh decision can confirm. | [Race conformance](link_lab/publication_race_proof_tests.blood) exhausts 46 states and 348 edges for identical payloads and 40 states and 300 edges for different payloads. Two frozen offers, one pending attempt per writer, atomic links, readable files and no external changes. A replacement mutation fails both models. Excludes host faults and abandoned siblings. |
| A failed flush prevents success. Only a directory flush failure can leave a visible file in these cases. | [Flush proof](link_lab/publication_crash_tests.blood) exhausts four SimDisk fixtures and eight bit flips. Fail before or after file or directory sync. Sender staging refuses a visible envelope on retry and preserves its identity. Receiver release checks two failures, missing consent between attempts and final approved confirmation. Allowing sender confirmation fails the proof. One payload, private directory, no competing writers. Excludes hardware power loss. |
| Only a current opted-in lookup can yield one address hint. A stale reply cannot cancel its successor. | [Lookup proof](discovery/lookup_tests.blood) exhausts 1,024 cases and 10,240 edges after an earlier direct lookup. Fresh IDs, serialized withdrawal, and four times including a clock regression. No resolver authenticity or network claim. |
| After withdrawal and renewal before either answer, only the fresh direct address can lead to a receipt with separate staging approval. | [Renewal proof](link_lab/iroh_job_tests.blood) exhausts 32 cases and 160 edges in MemFs. Two reply orders, mode and path mismatches, approval and initial occupancy. Assumes distinct IDs, serialized lookup, authenticated endpoints and no I/O faults. [Offline test composition](docs/discovery.md#renewing-permission-while-an-answer-is-outstanding) only. No live cancellation, release or import claim. |
| A pairing offer preserves the opaque job only for the exact approved mode, a permitted sample and the expected peer. | [Protocol proof](pair_protocol/offer_tests.blood) exhausts 128 states and 896 edges across four approved modes, four declarations, four sample labels and two peers. Fixed job and truthful adapter. The receipt regression uses a recorded CLI transcript, independent of the proof. No I/O or identity authentication claim. |
| A one-shot receiver releases only the matching reviewed offer after both approvals and a pending-file recheck. | [Receiver proof](link_lab/pair_session_tests.blood) exhausts 1,024 fixtures and 10,240 bit flips over approved mode, declared mode, peer, sampled path, body, staging decision, release decision and pending drift. Exact mode match and permitted sample required. One truthful adapter, private directory and serial operator input on MemFs. [Joint loopback observations](docs/iroh.md#joint-regression) cover socket closure and post-session refusal separately. No ongoing device trust or live route claim. |
| A trial receipt requires exact current approval and an empty or identical pending job. | [Staging proof](link_lab/iroh_job_tests.blood) runs the handler logic in MemFs across 16 fixtures and 64 bit flips. Two peers, two opaque requests, prior occupancy and approval. Each fixture withdraws approval before retry and successful cases reapprove. One trusted receiver directory, serialized access and no I/O faults. [Optional loopback test](docs/iroh.md#peer-bound-staging) supplies actual transport identities. No publication or application grant. |
| Offline staging and acceptance agree on whole exports at the size boundaries. | [Boundary proof](link_lab/offline_proof_tests.blood) exhausts eight fixtures and 24 bit flips over short and maximum labels and bodies of 0, 1, 4,194,304 and 4,194,305 bytes. Independently constructed headers, fixed UTF-8 bodies, matching digests and no I/O. [Command tests](link_lab/offline_tests.blood) check oversize refusal before and after publication, unchanged identity, incomplete UTF-8 and replay. |
| Offline release requires an exact staged export and current receiver decision. Restart clears the decision. Replay and refusal preserve existing bytes even when the disk cannot grow. | [Conformance](link_lab/offline_proof_tests.blood) exhausts 419 states and 8,382 edges across ten envelope cases, seven decisions and three destination states. Includes both interruption points and 280 retries against existing files using the real publisher on SimFs at exactly full capacity with working directory sync. Two payloads, fixed labels, trusted decisions, collision-free digests, atomic modeled publication and readable retained files. Excludes host durability and application authorization. |
| The paired hub admits only the caller-reviewed export from peer 2. Replay adds zero. Changed offers leave the log intact and recovery requires the same digest and complete log. | [Conformance](link_lab/inbox_proof_tests.blood) exhausts 12 states and 62 edges with two independent payloads, 19 altered offers and six wrong digests per payload, wrong senders and one conflicting key. Assumes trusted digest input, no hash collision and atomic modeled saves. Excludes host I/O, endpoint authentication, permission changes and application conflict decisions. |
| The disposable link hub accepts only the paired writer’s exact invented offer. Replays add zero, refusals preserve the log and reopening restores the last saved snapshot. | [Link proof](link_lab/protocol_tests.blood) checks 68 states and 568 edges with conformance. Writers 2 and 3 each offer one reviewed entry. Includes conflicting content, altered offers, swapped senders and in-memory restart. Excludes network behavior, disk durability, authentication and application permissions. |
| First publication can retry after either replacement. With a surviving outbox, losing the counter prevents new reservations and delayed confirmation. | [First-attempt proof](workflow/reservation_tests.blood) exhausts 8 MemFs fixtures and 24 bit flips. Before or after either counter or outbox replacement, with or without a later append, then remove only the counter after retry. Assumes serialized writes and atomic replacement. [Refusal cases](workflow/counter_loss_tests.blood) also cover an empty receipt alone and measure zero data writes with both files present. Excludes valid counter rollback, loss of all evidence and power failure. |
| A superseded sender wait cannot change progress even when its successor disappears. | [Session proof](workflow/session_tests.blood) exercises MemFs preparation and completion in 16 fixtures and 64 bit flips. Two ordered waits, each delivery or audit, with optional later append and optional second completion. Two confirmed entries, one pending tail. Assumes serialized state access, intact reservation counter and trusted local files. No wire freshness, continuous-contention liveness or rollback protection for the counter. |
| Offline retry releases a batch only for matching current receiver acceptance and complete reviewed history. Full replay and missing-only retry agree for a stable peer. | [Restart proof](sender_retry_tests.blood) exhausts 512 fixtures and 4,608 bit flips. Four sender selections × four receiver selections × four prior peer subsets × four surviving sender subsets × two first-delivery outcomes. Every fixture also checks absent acceptance. Assumes trusted independent decisions and endpoints, stable encoding, collision-free digests and stable membership during filtering and delivery. [Disk cuts](sender_disk_tests.blood) check private edits and same-ID content drift. No proof of grant persistence, transport or power loss. |
| Current receiver approval is required both before publication and after losing the success reply. Refusal preserves the saved bytes. Approved replay adds zero. | [Publication review](sender_retry_tests.blood) exhausts seven states and 18 edges. One fixed two-entry selection, exact, narrowed or withdrawn receiver intent, one lost reply and a reached confirmation. Using cached approval fails at either step. Assumes a trusted serialized caller, unchanged sender approval and history, and fault-free MemFs. No transport, permission storage or host crash guarantee. |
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
Oath 0.7.4's embedded Blood 0.0.26 (BIR 32). Fresh proof and replay
passed for `right_width` at `bab2a76`. The false bound was refuted at
width 2. The historical left-half formulation remains inconclusive.
This check excludes native code generation and the caller.
The [expanded Oath checks](docs/oath.md) also proved and replayed the
last index calculation for every nonzero count and the address decision
for eight Boolean combinations. Both implementation mutations were
refuted. Timestamp arithmetic and the full midpoint remain unproved.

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

* [Sender SIGKILL](workflow/parts_restart.blood) on Linux, base `7ef33a0`
  plus the drill, Blood 0.0.26. A trusted relay forwards one of three
  bytes, retains two and survives the sender. Restart requires fresh
  approval and a new reservation. The replacement ignores the old
  completion before confirming its own. Accepting attempt 1 in a
  disposable mutation failed the expected `S` barrier. See the
  [assumptions and cut](docs/chunks.md#sender-death-during-delivery).

* [Withdrawal on Unix sockets](link_lab/discovery_stream_tests.blood) observed two local attempts on separate live sockets with identical tail bytes. A truncated old write produced no receipt. A complete old reply could neither acknowledge the renewed attempt nor free its busy slot. A separate acceptance released the exact export. [Bounds and negative control](docs/discovery.md#local-socket-completion-after-renewal) cover one process and a reopened host counter.

* [Socket repair](reconcile/slow_link_socket_tests.blood) at base `f849c94`
  uses the [shared codec](framing/codec.blood) over unnamed Unix sockets.
  Two EOFs interrupt the last frame, after three length bytes and one byte
  short of the end. A third stream restores the four-writer union.
  The delivery proof checks every proper byte prefix of each frame at its
  cut transitions. A decoder accepting short bodies failed after one step.
  The socket test uses SimFs and one host process.
* [SAM reset](link_lab/i2p_tests.blood) uses SimNet seed 0. A reset after
  the receiver queues its checked reply leaves the sender uncertain.
  Repeating the invented fixture is a separate driver decision.
  With the same seed, the [fragmented prefix](docs/i2p.md#proved-for-bounded-frames)
  earns no reply. EOF at 89,998 ms returns a short count and EOF at
  90,000 ms times out. These are two simulated observations.
  [Split SAM role tests](link_lab/i2p_tests.blood) check role consent,
  stdin peer approval, local `127.0.0.1` port confinement, LeaseSet
  publication asymmetry, stop-on-uncertainty, silent 4 KiB cut EOF and
  fresh 64 KiB recovery in SimNet. At `61dbf5b` on Blood 0.0.29 (`60aab0c7`),
  a disposable two-process Linux run also verified independent `receive` and
  `send` processes across two distinct `127.0.0.1` loopback bridges for both
  the zero-hop line check and the three-stream 64 KiB / 4 KiB cut / fresh
  64 KiB drill without live routers.
* A disposable Blood integration used the [workflow codec](workflow/frame.blood)
  for the offer, answer, repair frames and receipt. Host snapshots and the
  saved offer reopened before the repair. One writer with every fourth entry
  missing and four writers with paired gaps both recovered 1,000 entries.
  A one-byte truncation of each repair frame remained incomplete. This
  used a namespace-adjusted copy of the codec in a disposable test, without
  process termination or real network timing.
* [Live Iroh write](docs/iroh.md#withdrawal-during-a-live-write) on one
  Linux host, direct loopback and a fixed public relay. Withdrawal and
  sender death after a 4,096-byte prefix left the prior tail intact.
  A saved piece's delayed receipt could not confirm a renewed write.
  The [Blood driver](lab/iroh/write_cut_tests.blood.in) checks attempt
  identity. The adapter pause falls between writes. No claim about
  recalling bytes, power loss or an interrupted system call.
* [Public Iroh restart](docs/iroh.md#public-lookup-during-resumable-delivery)
  on one host observed a killed sender, refused counter reuse and three stale
  attempts stopped after resolution, authentication and size negotiation.
  Only the renewed piece transfer completed the checkpoint. This does not
  prove revocation after a write starts or hide discovery metadata.
* [Live renewal](docs/iroh.md#live-renewal-before-a-delayed-answer) observed
  two denied stale replies and two matching staging receipts across two
  networks and a receiver restart. The external sender delayed consumption.
  No sender restart, release or application import was tested.
* [Fleet simulation](docs/mesh.md) observed 25 simulated devices, 600
  outstanding lookups, withdrawal and a 30-day outage at seed 43. Blood tapes
  sampled 16 plans with seed 42. This is separate from the two-writer proof.
* **Proved** for the [Iroh sender](link_lab/iroh_send_tests.blood).
  The one-piece proof exhausts 32 states and 160 edges. The sender skips
  a saved piece and stops on duplicate indices or a lost or stale receipt.
  The three-piece proof exhausts 16 states and 64 bit flips. With piece 1
  retained, `send_missing` sends exactly piece 0 then the three-byte tail.
  Loss of either or both receipts stops each affected call. Each explicit
  retry queries first and skips saved pieces. Within the same four cases
  that lose both receipts, a second run substitutes piece 0's valid
  digest for the tail receipt. The sender stops before the final query.
  Only an exact `[]` completes a call. Both proofs check frame bytes
  and order with a scripted adapter,
  serialized calls and fault-free MemFs. They assume a fixed export and pin.
  Actual retention and truthful reports depend on the receiver. The
  [restart trials](docs/iroh.md#resume-one-reviewed-file) observed two
  pieces on loopback. No transport, release or application import guarantee.
* **Proved** for the [Iroh piece handler](link_lab/iroh_parts_tests.blood).
  Only a matching peer, route, plan pin and piece earn a receipt. The
  32 configurations and 160 edges vary those four checks and prior save
  for one three-byte piece. Assume trusted adapter metadata, serialized
  access, fault-free MemFs and collision-free digests. The model excludes
  network authentication, cancellation and storage failures.
* [Linux to Mac](docs/iroh.md#reviewed-marrow-export-across-two-hosts)
  recovered a reviewed Marrow export after sender termination. Observed
  over Tailscale with one incidental receiver restart. Wrong review refused,
  exact local release matched. No application import or power-loss claim.
* [Iroh loopback](docs/iroh.md#resuming-across-endpoint-restarts) carried two pieces over direct and private relay paths after endpoint restart.
* [I2P outage recovery](docs/i2p.md#router-restart-and-long-outages)
  succeeded in ten isolated runs on one host. Each interrupted stream
  stopped at 4 KiB. A fresh stream carried 64 KiB after repair. A retained
  sender session took about 7½ minutes after a quick receiver restart.
  One observation per case and direction, no recovery deadline proved.
* [Public I2P](docs/i2p.md#public-i2p-trial) had one failed lookup and one
  successful recovery on two routers on one host. The latter checked
  4,096 bytes before EOF and all 65,536 bytes on a new stream.
  Direction and warm-up changed together. No typical rate or anonymity claim.
* [Private I2P](docs/i2p.md#two-hop-recovery) detected EOF at 4,096 bytes
  on four streams and verified eight full 65,536-byte transfers across
  both directions. Fresh streams restart at zero. The isolated routers
  give no evidence of public performance, privacy or application acceptance.
* **Observed** in [closure recovery tests](link_lab/parts_closure_tests.blood)
  on SimFs. File and directory flush faults, lost success and crash seeds
  17, 42 and 29 exercise retry, retained release, partial closure and an
  independent open transfer. [Local closure](docs/chunks.md#close-a-stopped-checkpoint)
  assumes no rollback or external removal. Concurrent owners, hardware
  power loss, cross-directory reuse, expiry and reclamation remain outside
  the claim.
* **Observed** in the [batch preparation tests](link_lab/parts_tests.blood).
  For indices 0 and 2, `parts send-many` preserved the first byte of a
  split UTF-8 character and the three-byte tail. After both puts, the
  receiver reported no missing pieces, kept the middle file's identity
  and released nothing. A separate CLI run prepared indices 2 through
  49 together and reassembled the 3,211,267-byte source exactly. An
  injected partial write failed and cleanup removed the incomplete batch
  in MemFs. Cleanup is best effort under a trusted, single-owner parent.
  Withhold the entire directory after interruption or failure. Preparation
  establishes neither delivery nor crash durability.
* [Partial transfers](docs/chunks.md) exercised a 50-piece host example,
  a 34-piece command-line transfer and SimFs crash seeds 17 and 42.
  The [command regression](link_lab/parts_tests.blood) reopens a complete
  checkpoint after an interrupted accept. The caller must obtain fresh
  consent. The CLI cannot detect replay of a valid accept command.
  The [two-piece host drill](workflow/parts_restart.blood) observes a
  post-link SIGKILL, refusal on a missing tail despite visible output,
  identity-preserving confirmation after a tail-only resend, refusal to
  overwrite a changed tail in a separate checkpoint, no republication by
  delivery replay and refusal to replace an occupied path. This assumes
  private directories, a single checkpoint owner and a retained plan pin.
  No hardware power-loss or concurrent checkpoint ownership claim.

| Claim under test | Evidence and limits |
| --- | --- |
| The file handoff refuses the wrong recipient and digest, preserves a local edit and confirms an exact retry without replacing the file. | [Host check](workflow/handoff.blood) runs the real link commands in a temporary directory. [Publication drill](workflow/publication.blood) supplies exactly 4 MiB. Requires a private stable parent, hard links and observable file identities. This exercises the existing offline policy, without application approval. |
| File release left application review pending. | [Observed with both CLIs](docs/paired-link.md#carry-a-marrow-or-fibril-file) on Circulation `e8868f2`. Marrow `bb3722b` refused a different account and Fibril `6cc2cc4` refused the sender's code at the receiver. Previews preserved profile status and catalogue bytes respectively. Two local fixtures only. |
| A picker export reached the receiving picker under its original name. | [Joint desktop observation](docs/paired-link.md#release-directly-to-a-picker) with Circulation `5e2a65a` and Fibril picker `2d0bcf566584`. Cancellation and stale reviews saved nothing. Fresh approval succeeded and replay preserved local edits. One disposable Linux pair. |
| A released path can retain its identity and size while its contents change. | The [host drill](workflow/handoff.blood) observes a digest mismatch and refused retry after an in-place edit. In [swap-001](docs/paired-link.md#release-directly-to-a-picker), the picker sources matching Fibril `c086200` refused a different valid export before preview and during approval. Assumes the caller retains the original digest independently. Circulation does not control later reads. |
| A fresh Fibril approval after a local edit preserved the edited catalogue on replay. | [Observed with the released file](docs/paired-link.md#accept-and-replay-a-released-tag-file) on Circulation `0a10ad8` and Fibril `647245b`. The previous code failed. Fresh acceptance left the edited catalogue byte-identical. One local CLI trial, no network or desktop exercise. |
| Confirmation handles storage failures without replacing a release. | [SimFs regressions](link_lab/offline_tests.blood) cover matching and conflicting files under a space cap, a failed new release followed by successful retry after space returns, and an injected read error with unchanged file identity and bytes. |
| Observed recovery after publication on a second device. | [One paired run](docs/paired-link.md#interrupted-two-device-delivery) on Blood 0.0.26, Circulation `444a66e`, Marrow `a507205`, Fibril `0d8de63`. After post-link SIGKILL, wrong receiver exited 3 and fresh acceptance exited 0. Both consumers checked the same unchanged 296 bytes. One private route, disposable stores, no power-loss or independent-network claim. |
| Retry rejects a final symbolic link even when it resolves to the approved bytes. | The [publication drill](workflow/publication.blood) links the absent destination to the pre-link SIGKILL leftover. A normal read matches, but a fresh accept exits 1 (general I/O failure) with empty stdout. The link, payload and pending envelope survive. A one-time review mutation that followed links failed this check. It is outside the automated mutation suite. Observed on Linux with a private directory and no concurrent writers. Parent symlinks are outside this check. |
| A paused publisher preserves a competing link. | [Process drill](workflow/publication.blood) observes four controlled overlaps on Linux, including a rival killed before or after linking. [Injected collisions](link_lab/publication_race_tests.blood) cover same-length conflicts, matching bytes, a symbolic link and a failed read. Assumes private directories and no external replacement or edits. |
| Successful new releases and directory retries survived simulated power loss. | [SimDisk sample](link_lab/publication_crash_tests.blood) runs seeds 0–63 after each of two successful paths with one payload. No physical power-loss claim or guarantee for files written outside the publisher. |
| Link lab usage and local review refusals are distinguishable. | [Process checks](workflow/publication.blood) verify help, missing digest (2), wrong receiver and conflicting file (3), empty failure stdout and unchanged destination. [Digest tests](link_lab/inbox_tests.blood) check oversized input. No remote refusal inference. |
| A leftover cannot substitute for the staged envelope. | [Sibling regression](link_lab/offline_tests.blood) observes refusal with no destination, fresh publication with a distinct file identity, and retry preserving a hard link and unrelated file. Disposable regular files with available identities and no concurrent writers. No ownership discovery or cleanup claim. |
| Draft text stays opaque in the lab. | [Offline command](link_lab/offline_tests.blood) preserves CRLF, extra fields, comments and relative provenance. Wrong receiver, metadata drift and local edits block release or staging. [Paired offer](link_lab/inbox_tests.blood) rejects a changed status without mutating the hub. Invented fixtures only. Applications own context selection, approval and permissions. |
| Offline retry preserves a conflicting destination and requires fresh acceptance. | [Disk and captured I/O tests](link_lab/offline_tests.blood) exercise refusal, reopen and retry. [Same-host trial](docs/paired-link.md#offline-handoff) checked separate processes and both consumers on the same released file. [SIGKILL drill](workflow/publication.blood) checks both sides of publication, file identities, refusal of empty or truncated input and fresh acceptance. No power-loss or atomic application import claim. |
| Approval withdrawal and an exact staging retry exclude each other during directory flush. | [Disk contention](link_lab/iroh_job_tests.blood) observes both orders on Linux with a nonblocking contender. A separate writer lock failed the intended assertion. [Limits](docs/iroh.md#withdrawal-and-exact-retry) include delayed replies and cooperating processes. |
| A paired peer retries after a missed reply. | [SimNet](link_lab/partition_tests.blood) drops one of three replies at a time with seed zero and a scripted hub. The [live trial](docs/paired-link.md#delivery-across-distinct-networks) observed a restart and exact receipt across two networks. No guarantee for sustained loss. |
| An interrupted directory flush can leave a visible file or no file after restart. | [SimDisk](link_lab/publication_crash_tests.blood) samples seeds 0–63 with 8 KiB for both staging and release. A fresh successful publication survives a second crash. A refused staging retry makes no durability claim. [Guest observations](docs/paired-link.md#guest-restart-and-physical-power) cover ext4, one payload and two different post-link interruption times. Host cache survived. |
| A 4 MiB staged envelope survived direct and forced private relay delivery. | [Optional Iroh comparison](docs/iroh.md) ran ten native tests outside the root workflow. Loopback only. The sample handler returned a previous response for a reused job key. Fresh acceptance rejected that response under the new digest. No network traversal or application grant claim. |
| A public relay delivered an explicitly accepted copy between independent networks. Unpairing prevented an exact retry after timeout. | [Live trial](docs/iroh.md#public-relay-trial) at `d2b41c5`, two Linux hosts, three invented bytes, one delayed staging decision. Both session directories were unchanged after refusal. No automatic discovery, direct NAT traversal or application import claim. |
| After return-path loss, 24 authorized writers retained all selected edits while a 25th remained isolated. | [SimNet and Blood tapes](docs/discovery.md#evidence-and-replay) check each receiver separately and sample 32 schedules. Assumes authenticated identities and frozen first edits. Snapshot reopen only. |
| Automatic Iroh route changes preserved the same staging receipt and pending file on exact retry. | [Route observations](docs/iroh.md#automatic-path-selection) at `7d134bb`, one isolated loopback pair and one live pair on independent networks. Both paths approved. No guarantee of migration time or relay-free delivery. |
| A signed public relay lookup succeeded even when the receiver refused staging. | [Live discovery](docs/iroh.md#live-public-discovery) at `8e80ad4`, two processes on one host. Exact retry preserved the receipt. Withdrawal and unpairing returned no receipt and left pending unchanged. External Iroh harness only. No freshness or cross-network discovery claim. |
| Withdrawing lookup consent while the answer was pending stopped the sender before dialing. | [Cross-network observation](docs/iroh.md#withdrawal-during-cross-network-discovery) at `0eb9a4f`, one pair of Linux hosts. The repeated check left receiver files unchanged. Fresh consent after refusal allowed a new lookup and staging. External harness only. No claim that the public service never saw the query. |
| The UDP digest command refuses an export that cannot fit the planned exchange before involving a peer. | [Captured stdin and stdout](link_lab/inbox_tests.blood) check a 385-byte input and a 1,200-byte completion packet. One extra byte in the export or escaping a run ID quote causes refusal with empty stdout. No network or import claim. |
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
and two successful retries. The [recovery campaign](docs/coag.md) samples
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

## Binary transfer example

### Disjoint binary endpoints

**Proved on Blood 0.0.28.** The [in-process adapter](link_lab/binary_endpoint_adapter.blood)
binds a status to the entire independently retained plan, attempt and
opening or closing query. For the [endpoint proof](link_lab/binary_endpoint_tests.blood),
two IDs have identical 65,537-byte selections. Each receiver slot can
hold any subset of two intact pieces. The 16 combinations and 64 bit
flips exhaust these initial conditions. For each ID the receiver reports
the expected holes and publishes only a complete copy. The sender's
status check accepts its own second answer and refuses the first or
either answer for the other ID. Keying by payload digest alone broke
this invariant at the initial state.

**Observed on Linux.** The [pair drill](link_lab/binary_drill_tests.blood)
uses separate sender and receiver processes on one machine. A wrong run
leaves both receiver slots absent. The first round leaves the public
directory empty. After restart, the sender transmits only the second
piece of the smaller file. The receiver checks both copies before
publishing them together with the run ID. Require both successful exits
before consuming the files. Publication can precede delivery of the last
reply. See the [rehearsal](docs/binary-endpoints.md) for the trust assumptions.

**Observed on Linux.** In the [resume regression](link_lab/binary_resume_identity_tests.blood),
substituting another offer or changing one byte of the second sender file
before restart leaves all four counters at one. Neither case posts a
request or reply. The public directory stays empty. Restoring the original
input lets both peers finish attempt two. This checks a stopped pair with
stable files during each invocation. It excludes concurrent edits.

**Observed in MemFs.** The same [resume regression](link_lab/binary_resume_identity_tests.blood)
checks a changed second sender plan and four second-counter cases
(short, oversized, already spent and later than requested). With one
serialized owner, each refusal leaves both counters unchanged and sends
no requests. The intact control sends four requests on attempt two.
This preflight cannot prevent a later failure from spending an attempt.

**Proved on Blood 0.0.28 in MemFs.** The [paired retry proof](link_lab/binary_retained_preflight_tests.blood)
replays the Trial1 receiver through round 1 and queues the four retry
packets. It crosses four T1 conditions (staged, recorded but missing,
changed copy, complete pieces without a copy or marker) with intact or
corrupt T2 piece 0. T2 piece 1 is absent. Flipping each of three case
bits exhausts 8 states and 24 edges. On a recorded loss, changed copy or
corrupt piece, the receiver refuses before moving either counter,
consuming a request or posting a reply. It preserves the evidence
and leaves publication empty. Both intact cases accept only the T2 tail
as payload and publish the exact pair and run.

This assumes a fixed approved offer, one serialized owner, stable files
per invocation and successful local I/O. The model varies initial evidence
under a fixed schedule. It cannot establish sender inactivity, detect erased
history, rule out later failures or establish power-loss durability.

**Observed on Linux.** After a two-process first round, a [changed T1 copy](link_lab/binary_drill_tests.blood),
[missing recorded T1 copy or damaged T2 piece 0](link_lab/binary_partial_tests.blood)
stops the restarted receiver. Both receiver counters stay at one and the
queued T1 open stays unchanged byte for byte. There is no reply or
publication. Delaying the T2 check until after T1 broke the T1 counter
assertion and the proof with staged T1 and damaged T2.

**Observed in MemFs.** After a [lost rename result](link_lab/binary_rename_retry_tests.blood),
local inspection recognizes the published pair and run marker without
spending another attempt. A match establishes visibility only. It cannot
establish peer completion or application acceptance.

**Proved for one fixed pair in MemFs.** The [visibility proof](link_lab/binary_visibility_tests.blood)
runs [`drill_publish`](link_lab/binary_drill.blood) with one trusted owner,
intact two-byte and three-byte sources, a fixed run ID, an empty public
directory and no pending directory. Assuming atomic directory replacement,
the public directory stays empty before rename. After rename it contains
exactly both verified files and the run ID, even if the rename result is
lost. The proof exhausts 23 states and 22 edges, covering 22 interruptions
and one uninterrupted run. Exposing the first file early failed at cut 7.
Metadata checks and descriptor closes have no separate visibility effect
in this model. It excludes competing writers, other inputs, crash recovery
and power-loss durability.

**Observed in MemFs.** The [changed-copy regression](link_lab/binary_copy_change_tests.blood)
changes one byte of the second private file after verification and before
publication begins. With the same small pair as the proof, publication
refuses the changed copy. Both copies remain in `pending` without a run
marker and `public` stays empty. The intact control publishes the pair and
marker. Neither case exercises a concurrent writer.

**Observed in MemFs.** Run `BLOOD_NO_VERDICT_CACHE=1 blood test --engine native -k 'binary endpoint'`.
The sender and receiver have separate directories, plans and durable
attempt counters. After losing A's final reply and B's acknowledgement
for piece 0, a new adapter confirmed A without a put or file replacement.
B sent only its three-byte tail. In the 80-piece trial B received 1 then
0 before interruption and sent only 2–79 on retry. Substituting A's fresh
staged answer for B's partial answer blocked completion. Other checks
cover denied access, stale attempts, changed plans, invalid indices and
a damaged assembled copy. Trusting the staging record alone failed the
damaged-copy assertion.

Assume serialized ownership, intact metadata, collision-free digests,
fixed local IDs and peers, one trusted synchronous exchange at a time
and permission fixed for each adapter lifetime. Reopening drops volatile
state. The [two-machine design](docs/binary-endpoints.md) remains a
proposal. These typed calls exercise no wire encoding, network identity,
process isolation, mid-attempt permission changes or physical power loss.
The 5 MiB bound remains in force. Staging never releases or imports data.

### Carry one binary piece offline

**Proved within bounds.** With one owner per intact checkpoint, trusted
paths and successful filesystem operations, the [carry proof](link_lab/binary_carry_tests.blood)
checks when each endpoint may spend an attempt and write the selected
piece. Each case runs the command on a fresh one-piece MemFs fixture.
Only a fresh attempt with a matching digest, sufficient whole-file and
piece limits, and explicit offline approval succeeds in writing the piece.
All other cases leave the counter unchanged and produce no new output
files. The proof exhausts 64 states and 384 edges. Each edge flips one
of those five inputs or the endpoint role.

**Observed on Linux.** After a simulated stream cut, the sender wrote
only the plan and the three-byte tail of a 65,539-byte file. The receiver
kept the first piece's file identity and staged an exact copy. The sender
learned of staging only through a separate status exchange with no payload.
The tests assume independent approval of the recipient and medium. They
do not establish peer identity, medium protection, live revocation or
power-loss durability.

### Stage saved pieces offline

**Proved within bounds on Blood 0.0.30.** The [staging proofs](link_lab/binary_carry_tests.blood)
run the actual `authorize` and `finish` commands on one-piece MemFs pairs
with both counters at 2. They assume one owner per intact store,
collision-free digests and a record digest that the receiving operator got
directly from the verified sender. Random bytes are fixed in the proofs.

- **Both sides must approve.** Each role has eight requirements that can
  be broken independently. Only a role with none broken spends its attempt
  or writes. The receiver's eight include a spent counter, absent offline
  approval, a missing note, one for another attempt, a digest that does not
  match, a missing piece and another destination. The proof exhausts 512
  states and 4,608 edges.
- **The sender records first.** A run is stopped before or after each
  filesystem change, from no copy and from an unmarked copy. The note
  never exists before the sender's counter holds that attempt. The receiver
  never spends an attempt or stages unless authorize completed and printed
  its digest. A recorded attempt is never issued again. A separately
  approved attempt 4 then stages the file, or refuses without spending it
  if the file was already staged. The proof exhausts 72 states and 70 edges.

**Observed in MemFs.** With the sender's digest unchanged, finish refused a
note rebuilt from receiver state alone and a well-formed note with another
nonce. It also waited when no digest was supplied. Each refusal left the
counter and destination unchanged. After a lost report, a repeat spent nothing.
With the system's random source, two attempts drew different nonces.

**Observed on Linux.** Two cut streams left both pieces of a 65,539-byte
file saved and unstaged. The receiver held the note but waited for the
sender's digest, then staged an exact copy on attempt 3. Both pieces kept
their file identities. A zero-payload status exchange on attempt 4 told
the sender.

**Negative controls.** Ignoring the supplied digest, ignoring the note's
scope, printing the digest before the note was saved and taking a missing
digest from the medium each failed a proof. A constant nonce failed the
nonce test. At `bbb66ad`, saving the note before the counter, letting a receiver
store authorize and finishing a staged file again were also caught.

The command cannot tell where a digest came from. The checks give no
signature, peer identity or protection from a dishonest operator, and
establish no live transport, power-loss durability, release or import.

### Single-store binary trial

**Proved for one retry.** With intact saved pieces and a single owner, a
refused route or reused attempt makes no query or write. A fresh approved
attempt sends exactly the missing indices and returns a staging answer
bound to that attempt and delivery. Publication requires every piece and
a matching whole length and digest. The [proof](link_lab/binary_resume_tests.blood)
runs the actual retry on MemFs for every subset of two pieces, both
permission decisions and both counter cases. Each state covers a full
second piece and a short final piece in separate examples. The 16 states
and 64 bit flips enumerate inputs independently, not crash histories.
Assume a private store, successful stable writes, an intact counter,
unchanged caller selection, collision-free hashes and a trusted local
carrier to the same peer. The fresh attempt number doubles as the query
challenge. IDs are fixed within a fresh disposable directory.

**Proved after a lost answer.** With one serialized owner, intact private
metadata and pieces, a stable filesystem supporting hard links and the
same hash assumptions, only an exact assembled copy confirms on retry.
The [lost-answer proof](link_lab/binary_resume_tests.blood) exhausts four
SimFs fixtures and eight edges for one two-byte selection. An exact copy
keeps its identity and needs no pieces. Same-length edits and oversized
occupants remain untouched. A missing recorded copy stays missing. All
three refusals return `None`. A fresh approved query still consumes its
attempt number. On Blood 0.0.28 the original publisher at `85054a5` failed
at the initial state. Removing the recorded-loss check failed after one
transition.

**Observed with injected errors.** First publication links flushed bytes
without replacement, syncs the parent and checks the reopened copy before
saving the staging digest durably. A failed file flush permits a new first
publication. Two consecutive failed directory syncs left the same visible
copy unconfirmed. A successful retry recorded it without replacement.
This assumes only the owner publishes files and the staging record cannot
be rolled back. There is no automatic repair, application acceptance or
physical power-loss claim.

**Checked in memory.** Run `blood test --engine native -k 'binary staging'`.
With a first attempt limited to one piece, `stage_binary` preserves the
exact bytes for lengths 1, 65,535, 65,536, 65,537 and 5,242,880. Empty
and oversized inputs are refused. Rounding down the piece count made
the boundary test fail. The [two-machine protocol](docs/binary-endpoints.md)
is still a proposal. These tests use one private directory.

**Observed on disk.** Run `blood test --engine native -k 'binary resume'`
with generated data or set `CIRCULATION_LARGE` and `CIRCULATION_SMALL`
to disposable regular files of exactly 5,242,880 and 131,072 bytes.
Disable verdict caching with `BLOOD_NO_VERDICT_CACHE=1` for caller inputs.
The first route stages pieces 0–79 of the large file and loses the reply.
Only piece 0 of the small file arrives. After dropping volatile attempt
state, a denied route carries nothing. Fresh attempts on the second
approved route recover the first answer without resending data and send
only piece 1 of the small file. The test compares all reopened bytes.
Separate MemFs checks reject conflicting descriptions and damaged pieces.

The proof checks publication for each initial subset and again after
retry. Removing the completeness guard violated the invariant at the
initial state. A separate SimFs test interrupts the temporary file flush,
checks that the final name is absent and retries from the saved pieces.

**Observed across processes with Blood 0.0.28 (#de7e0ab5).** Run the
[example](link_lab/binary.blood) twice with the same two immutable inputs
in the order above. Choose a new directory under a trusted private parent.

```sh
blood run --offline link_lab.binary.main -- start DIRECTORY LARGE SMALL
blood run --offline link_lab.binary.main -- resume DIRECTORY LARGE SMALL
```

The [receiver](link_lab/binary_resume.blood) creates DIRECTORY and keeps
piece stores T1 and T2 there. After start, only T1.bin is published.
After resume, both T1.bin and T2.bin matched their respective inputs.
The second process reassembles T1 locally without resending pieces.
Each complete file uses a stable sibling temporary write, atomic rename
and parent flush. A failed parent flush may leave a visible complete
file without a successful reply. Use a fresh directory for another run.

The interruption is a planned stop. The routes and lost reply are
simulated. This establishes no process-kill or power-loss guarantee,
live authentication, retention, release or application action.

## Notification replay

The [notification proof](notifications_tests.blood) runs the actual library
on two distinct writers with one notice each and a third subscribed
receiver. Both arrival orders, optional local acknowledgment of the first
arrival and visibility immediately before or at the first writer's expiry
give eight states and 24 generated edges. Each case restores the saved
snapshot and replays both deliveries. No replay adds an entry or changes
the snapshot. The visible IDs must match the independent expected list.
The test requires an exhausted space and a proved verdict.

Assume a trusted selected feed, unique writers and a supplied clock.
[Store tests](link_lab/notifications_tests.blood) exercise file reopening
and local dismissal, including injected failures before rename and during
the directory flush. The proof covers serialized state, not power loss,
availability, remote delivery, clock correctness or popup delivery.

### One reviewed notification

The [selection proof](notifications_tests.blood) exercises two equal-text
records from one writer. It varies the selected tick, prior receipt and
dismissal of that record, and prior receipt of its sibling. All eight
states and 24 generated edges must exhaust with a proved verdict. A
two-record input must be refused without changing the snapshot, even when
the sibling is already known. Exact selected import, restart, replay and
later full-topic catch-up preserve the original IDs and local dismissal.
Allowing multiple entries when the first matches failed the proof.

This assumes independent review of topic, key and digest, a subscribed
receiver and trusted input provenance. It establishes no sender identity,
remote acknowledgment, or permission to share another record.
