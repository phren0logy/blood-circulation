# BloodChat review and Circulation decisions

Reviewed 2026-12-29. The [BloodChat site](https://bloodchat.github.io/)
describes a modular peer-to-peer communications engine. At
[core revision aa8fcf3](https://github.com/bloodchat/core/tree/aa8fcf3a316d786ff0193015757985a9b48a0bf7)
the public tree contained specifications and plans, with no Blood source,
workspace manifest or executable tests. The [roadmap](https://github.com/bloodchat/core/blob/aa8fcf3/ROADMAP.md)
starts with creating that workspace. Treat the examples, performance
targets, privacy properties and verification plans as proposals. There
was no library to build against Blood 0.0.26 or independently benchmark.

## First change: separate permitted paths from the last path sample

BloodChat's [whitepaper](https://github.com/bloodchat/core/blob/aa8fcf3/WHITEPAPER.md)
distinguishes direct, fallback and relay-only operation. Our own
[short Iroh transfer](iroh.md#across-two-networks) explains why the
distinction matters. The receiver had read the body on relay while
the sender finished direct. A single route label loses that history.

The [receiver lab](iroh.md#receiver-controlled-pairing) now checks two
facts before staging. The trusted adapter must declare exactly the set
of transports approved for this session. Its observed path must belong
to that set. Offline consent opens no pairing socket. A change of mode
requires a fresh session, even if it narrows the set. The staging receipt
binds both fields. Neither the envelope nor the application API changed.

The [proof](../link_lab/pair_session_tests.blood) covers this decision
under truthful local declarations. The check happens after ingress.
An adapter must independently disable forbidden paths before lookup or
connection and keep them disabled through retries. A local declaration
cannot demonstrate what went over the network.

## Package boundaries

Circulation uses Blood workspace dependencies to select modules at build
time. A replication caller can use the root library alone. An adapter can
use the [pair_protocol package](../pair_protocol/package.blood) without
linking replication, a database or an Iroh endpoint. Both packages declare
empty capability lists. Only the link lab depends on both.

| Owner | Responsibility |
| --- | --- |
| [Replication library](../replica.blood) | Apply selected operations and reconcile histories. |
| [Route policy](../pair_protocol/route.blood) | Parse and format the four modes, reject disallowed samples. |
| [Offer framing](../pair_protocol/offer.blood) | Bind the mode, sample and peer to an opaque job, check the frame and compute the expected receipt. |
| [Link lab](../link_lab/pair_session.blood) | Bound reads, verify the reviewed envelope, prompt locally, save pending bytes and release the copy. |
| External adapter | Enforce the allowed paths before network activity and authenticate the peer. |

The adapter supplies a complete job to `encode`. The receiver supplies
its independently approved mode and peer to `review`. A returned job
still needs the application-specific checks. Compute `receipt` from the
original packet and send it only after staging succeeds. The receipt is
deterministic and does not authenticate its sender.

New adapters should share this protocol. Keep discovery optional and
outside the pure packages. A resolver can propose an address but cannot
change the approved peer or route. Simulations can use the same packet
functions as live adapters. No runtime registry is needed.

## Experiments in priority order

The [discovery and retry implementation](discovery.md) covers the local
lookup decision and simulated network cases in the first two items.
The [live public lookup](iroh.md#live-public-discovery) found a paired
peer by ID on one host. The [cross-network trial](iroh.md#withdrawal-during-cross-network-discovery)
then checked that withdrawing permission during lookup stopped the
sender before it connected to the other device.

1. **Discovery.** Keep lookup opt-in and separate from transport choice.
   Start with a known endpoint ID and a disposable profile. A discovery
   result supplies a candidate address only. Test stale results, a wrong
   peer, withdrawal during lookup and restart without consent. Require no
   staging or receipt on rejection. BloodChat's public room directory
   solves a different problem from finding an already approved peer.
2. **Network simulation.** The [fleet exercise](mesh.md) combines a bounded
   proof of permission changes with 25 simulated peers, delayed replies,
   changing partitions and restart after a 30-day outage.
   Use Coag replay tokens. Check convergence only for still-authorized
   deliveries after healing. Preserve conflicts and local-only records.
3. **Slow-link reconciliation.** [Task T013](https://github.com/bloodchat/core/blob/aa8fcf3/specs/004-rooms-directory-files/tasks.md)
   targets a thousand missed events in two round trips. The [experiment](slow-link.md)
   met that target in memory. [Independent workers](slow-link.md#independent-processes)
   also repaired 5,000 missing entries in two turns. Over the size limit,
   [grouping exact questions](slow-link.md#batching-exact-questions)
   reduced the oversized trial from 10,168 turns to 278.
   [Pipelining delivery](slow-link.md#pipelining-delivery-receipts)
   reduced it further to 127. Checking for empty writer ranges cut that
   to 18 on the same history with a contiguous gap.
   Measure sequential rounds separately from query count, bytes, CPU and
   allocation. Evaluate Merkle prefixes and Bloom hints only if needed.
   Force false positives and require an exact check before declaring
   completion. A high sequence number alone cannot close a gap.
4. **Resumable transfers.** The [offline lab](chunks.md) now freezes
   a manifest and requests only missing pieces within the existing
   4 MiB limit. [Iroh](iroh.md#withdrawal-during-a-live-write) kept a
   completed tail across sender death on loopback and through a public
   relay. Separate acceptance still controls release.
5. **Other transports.** [Public I2P](i2p.md#public-i2p-trial) recovered
   by replaying a complete stream after a cut. One earlier lookup failed.
   Keep both transports experimental. Neither result establishes anonymity.

## Boundaries to keep

Keep replication capability-free. Marrow owns edits and conflicts.
Fibril owns search eligibility and grants. Circulation handles opaque
selected operations. Keep identity verification, pairing, staging,
publication and application acceptance separate. Defer extension
registries, native bindings, group messaging, media and custom crypto
until a concrete caller justifies them.

Borrow the [task format](https://github.com/bloodchat/core/blob/aa8fcf3/specs/004-rooms-directory-files/tasks.md)
for parallel work. Agree on an interface, dependencies, files each
contributor owns and observable completion criteria. Revisit package
adoption only with runnable source, verified compiler compatibility, independent
tests and a replacement plan. No BloodChat dependency is required.
