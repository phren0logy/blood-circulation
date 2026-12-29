# Endpoint discovery and retry

This page is for developers connecting Circulation to a network. Circulation is
a library for exchanging records between devices and does no networking itself.
The other device is called a **peer**. **Discovery** means asking a service
for that device's current address. The
answer is only a hint. It does not prove who is there or permit sending anything.

The optional [discovery package](../discovery/lookup.blood) decides whether
a caller may use a returned socket address as a candidate. It has no host
capabilities. The current caller is the [SimNet exercise](../link_lab/mesh_tests.blood).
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
   before dialing. Authenticate the actual endpoint before sending any
   selected bytes. A hint cannot authorize a connection, stage a job or
   grant access. After a lost receipt inspect receiver state and obtain
   fresh permission before retrying.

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
after two steps. The restored implementation exhausted 512 cases and
4,608 edges.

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

The fixed pass visits every receiver with seed 42. Coag samples 32 more
receiver schedules with seed 42, varying order, cuts and delays from 300
to 1,000 ms. It also replays a fixed tape. To reproduce a failure, replace
the sample token below with the printed token for this suite. Use the same
revision, Blood 0.0.26 and lockfile. The corpus and ledger live in MemFs.

```sh
blood test discovery/lookup_tests.blood link_lab/mesh_tests.blood --engine native
CIRCULATION_MESH_REPLAY=bt1_19_circulation-mesh-v1_42_z2 BLOOD_NO_VERDICT_CACHE=1 blood test link_lab/mesh_tests.blood --engine native --show-output
```
