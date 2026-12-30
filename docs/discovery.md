# Endpoint discovery and retry

This page is for developers connecting Circulation to a network. Circulation is
a library for exchanging records between devices and does no networking itself.
The other device is called a **peer**. **Discovery** means asking a service
for that device's current address. The
answer is only a hint. It does not prove who is there or permit sending anything.

The optional [discovery package](../discovery/lookup.blood) decides whether
a caller may use a returned socket address as a candidate. It has no host
capabilities. Callers include the [SimNet exercise](../link_lab/mesh_tests.blood)
and the [private sender fixture](#sender-restart-and-withdrawal-after-dialing).
SimNet contacts no public service. A separate [live Iroh trial](iroh.md#live-public-discovery)
resolved a known ID to a signed relay route. That external endpoint
consumed a relay URL outside this socket address API.
In a [second trial across two networks](iroh.md#withdrawal-during-cross-network-discovery),
the sender discarded a valid answer after permission ended. A new
lookup with fresh consent led to a staging receipt.

## Caller contract

1. Obtain the expected endpoint ID independently. Select a transport mode
   and ask separately for lookup permission. Allocate a nonzero request ID
   that will never repeat for this caller, including across restarts.
2. Call `discovery.begin` with that scope and a monotonic start and deadline.
   If it returns no slot, perform no lookup. Keep the slot private to one
   serialized owner. Discard it on withdrawal, context change or restart.
3. Pass the reply and current monotonic time to `discovery.resolve`.
   An unrelated ID leaves the active lookup alone. A matching ID consumes
   it even on refusal. The interval includes the start and excludes the
   deadline. The peer, declared mode and sampled path must agree with the
   approved scope. A zero port is refused.
4. Apply the caller's address restrictions and recheck authorization
   before dialing. Keep the request ID with the dial. After connecting,
   check the authenticated peer, path and current permission for that
   exact attempt and frozen job immediately before sending any bytes.
   Discard the dial on withdrawal, even if the next attempt uses the same
   address. A hint cannot authorize a connection, stage a job or grant
   access. After a lost receipt inspect receiver state and obtain fresh
   permission before retrying.

The module cannot establish uniqueness of caller IDs, the provenance
of a reply, routability or freshness of data held by a resolver. A live
adapter still needs a separate policy for lookup metadata, including
which public service can observe a query. Do not enable lookup implicitly
when choosing a relay.

## Evidence and replay

The [bounded proof](../discovery/lookup_tests.blood) starts with a successful
direct lookup and models a retry. It varies consent, withdrawal, two
peers, declared and selected modes, two paths and the expiry boundary.
It injects an old reply before the current reply and a duplicate after.
Changing the stale-ID branch to clear the slot violated the invariant
after two steps. The [expanded proof](oath.md#bounded-caller-proofs)
also checks both sides of the start boundary and all retained fields.
It exhausted 1,024 cases and 10,240 edges.

### Renewing permission while an answer is outstanding

The [offline renewal proof](../link_lab/iroh_job_tests.blood) starts a
direct lookup, withdraws permission and starts another for the same device
before either answer arrives. Both deadlines are still open. The old answer
names a different address. We check both arrival orders and then send a
valid reply for the second ID again. A wrong connection mode or path uses
up that ID, so correcting the reply cannot revive it.

Only the new direct address may reach the staging step. Even then, the
receiver must separately approve the exact sender and request. After
each reply the test checks the address, receipt, remaining lookup and
contents of the approval and pending files. The pending file starts
absent or already holding the same job. The test never releases a file.

Blood 0.0.26 exhausted 32 cases and 160 edges. Three separate changes
broke the intended invariant in a disposable copy. They ignored request
IDs, cleared the new lookup on an old reply, or skipped the path check.
The model calls the real lookup and staging functions with an in-memory
filesystem. It assumes authenticated devices, a serialized caller, fresh
IDs and no storage faults. The test connects those functions itself.
The [public trial](iroh.md#withdrawal-during-cross-network-discovery)
renewed permission only after refusal. A [later trial](iroh.md#live-renewal-before-a-delayed-answer)
renewed it before the previous answer and repeated the test across
a receiver restart. Both live trials used relay URLs.

```sh
blood test link_lab/iroh_job_tests.blood --engine native -k 'renewed consent'
```

### Sender restart and withdrawal after dialing

The [private sender](../link_lab/discovery_restart_tests.blood) saves
the highest request number in a preprovisioned eight-byte file before
returning a lookup to its caller. It rejects equal or lower numbers.
Only a new disposable sender starts at zero. Missing or short files,
exhaustion and failed writes stop the lookup. Restart discards permission,
the job and any pending dial.

The proof drops sender memory with lookup 1 outstanding. It tries to
reuse 1, then starts 2 with fresh permission. The old address arrives
before or after the current one. Once 2 dials, the sender keeps permission,
withdraws it, restarts, or withdraws and restarts with a new dial 3 to
the same address. A delayed completion for 2 must leave 3 usable.

Blood 0.0.26 exhausted 128 cases and 896 bit flips in MemFs. The proof
varies the authenticated peer, sampled path, receiver approval and prior
occupancy. It checks the bytes offered for sending separately from the
staging receipt and receiver files. Only a current direct dial can emit
the frozen job once. The receiver still decides whether to stage it.
No file is released. Three changes in disposable copies each broke the
proof. They allowed reuse of the last number, kept a withdrawn attempt
active, or accepted a dial by address alone after renewal.

The [public parts trial](iroh.md#public-lookup-during-resumable-delivery)
used the same counter reservation. It killed a sender after resolution
and observed three superseded attempts over real relays. That trial
checked signed relay records separately from this direct-address model.

The proof assumes one serialized owner, a private counter without rollback
or corruption, truthful transport observations and fault-free storage.
The test calls Blood's lookup and staging functions. It models the dial
and restart locally. It does not cover a running Iroh endpoint. The
[next section](#withdrawal-after-a-write-starts) models withdrawal during a write.

Separate tests reopen a disposable host file and inject file and directory
flush failures in SimFs. With crash seeds 0 through 63, the last issued
number stayed reserved. An unsuccessful directory flush can leave the
new number visible even though no lookup was returned. These samples
provide no physical power-loss guarantee.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test link_lab/discovery_restart_tests.blood --engine native
```

### Withdrawal after a write starts

Bytes already handed to the transport cannot be recalled. After withdrawal
they may still arrive whole, short or not at all. The receiver does not
learn of the withdrawal, so it can still save a whole piece that matches
its reviewed plan. The model checks four consequences of withdrawal.

* The stale attempt cannot send another piece.
* Its late completion cannot free the write slot of a newer attempt.
* Nothing it sent can release the export. Release needs a separate
  decision by the receiver, even when every piece is present.
* Sending again needs fresh permission and a new attempt number.

The [write race proof](../link_lab/discovery_write_tests.blood) explores
two attempts and a two-piece export of 65,540 bytes. Withdrawal and renewal
can fall before, during or after each write. Both attempts can have bytes
in flight together, for the same piece or different ones. Each write runs
the actual `parts send` command and each arrival runs `parts put` against
a checkpoint in MemFs. An arrival missing its last byte must be refused
and leave the checkpoint unchanged. In every state the proof tries to
release without a decision, then with one.

Blood 0.0.26 exhausted 96 states and 668 edges. Four mutations each broke
the intended invariant. They let the first attempt rely on its original
permission, let any completion free the slot, reported a stale completion
as current without freeing the slot, or treated complete pieces
as consent. A named regression follows one withdrawn write that lands,
the refused next piece and the renewed attempt that finishes.

The proof, Unix socket test and [child process drill](chunks.md#sender-death-during-delivery)
share the same [sender gate](../link_lab/piece_sender.blood). In the
[live Iroh trial](iroh.md#withdrawal-during-a-live-write) the Blood caller
owns that gate and the adapter transports bytes. The proof assumes one
serialized owner on each side, attempt
numbers that never repeat, a withdrawal recorded before the next check,
an independently retained review and fault-free storage. One short length
stands for every partial or lost arrival. Closing the current write slot
does not by itself confirm delivery. The sender also needs a matching receipt.

### Local socket completion after renewal

The [host drill](../link_lab/discovery_stream_tests.blood) at base
`036f7e3` uses two unnamed Unix socket pairs and disposable host files.
The first 65,536 bytes are already saved. After the receiver reads the
manifest digest, piece index and first two bytes of the four-byte tail,
the sender withdraws. The remaining bytes are already in the kernel.
One run omits the last byte. The other queues the whole tail.

The driver discards the sender state, reopens the durable counter and
checks that neither a reused number nor missing approval allows a retry.
It starts a separately approved write of the same bytes on a new socket
before the old transfer finishes. A short tail earns no receipt. A whole
tail can still complete the checkpoint. Its receipt is identical to the
expected new receipt. The old callback cannot confirm the new attempt or
free its slot. Only the new socket's matching reply confirms the retry.
The receiver still needs an independent decision to release the file.

The socket owners remain open until both callbacks finish. The driver
restarts the sender state inside one process. This does not test descriptor
reuse, process death, cancelling a blocked syscall or a live Iroh race.
Removing the current-attempt check in a disposable copy failed the stale
receipt assertion.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test link_lab/discovery_write_tests.blood link_lab/discovery_stream_tests.blood --engine native
```

### Simulated delivery

The [25-device exercise](mesh.md) opens all sockets together and
withdraws permission during delivery. The earlier test below isolates
one receiver at a time.

The network test runs one receiving replica at a time. It reconstructs
the same 25 initial writers for each receiver. Each writer selects only
its first edit. Writer 25 withdraws from both directions. For the other
24, one-way partitions drop selected acknowledgements. The receiver
reopens a snapshot after each lost acknowledgement. Even-numbered senders
then withdraw retry permission. Other senders retry the same packet
after a fresh lookup and a stale reply. Already applied edits survive
withdrawal. The test checks exact membership, local-only edits, duplicate
counts and refusal of a conflicting first tick without changing the log.

SimNet supplies the sockets, clock and delay. The test supplies authenticated
identities and explicit application acceptance for the frozen jobs.
Receipts here are simulated confirmations of in-memory integration.
This exercise covers neither disk durability nor concurrent live processes.
It does not prove eventual convergence for arbitrary histories.

The fixed pass visits every receiver with seed 42. A tape campaign
samples 32 more receiver schedules with seed 42, varying order, cuts and
delays from 300 to 1,000 ms. It also replays a fixed tape. To reproduce a failure, replace
the sample token below with the printed token for this suite. Use the same
revision, compiler and lockfile. The campaign keeps no inputs between runs.

```sh
blood test discovery/lookup_tests.blood link_lab/mesh_tests.blood --engine native
CIRCULATION_MESH_REPLAY=bt1_19_circulation-mesh-v1_42_z2 BLOOD_NO_VERDICT_CACHE=1 blood test link_lab/mesh_tests.blood --engine native --show-output
```
