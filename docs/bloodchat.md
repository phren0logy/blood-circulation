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

## Experiments in priority order

1. **Discovery.** Keep lookup opt-in and separate from transport choice.
   Start with a known endpoint ID and a disposable profile. A discovery
   result supplies a candidate address only. Test stale results, a wrong
   peer, withdrawal during lookup and restart without consent. Require no
   staging or receipt on rejection. BloodChat's public room directory
   solves a different problem from finding an already approved peer.
2. **Network simulation.** Extend the [existing SimNet test](../link_lab/partition_tests.blood)
   using Blood's simulated clock and network faults. Start with a bounded
   proof of permission changes during retry, then sample 25 peers with
   delayed acknowledgements, partitions, rejoin and receiver restarts.
   Use Coag replay tokens. Check convergence only for still-authorized
   deliveries after healing. Preserve conflicts and local-only records.
3. **Slow-link reconciliation.** [Task T013](https://github.com/bloodchat/core/blob/aa8fcf3/specs/004-rooms-directory-files/tasks.md)
   targets a thousand missed events in two round trips. Compare batched
   range queries first against our [per-writer baseline](reconciliation-costs.md).
   Measure sequential rounds separately from query count, bytes, CPU and
   allocation. Evaluate Merkle prefixes and Bloom hints only if needed.
   Force false positives and require an exact check before declaring
   completion. A high sequence number alone cannot close a gap.
4. **Resumable transfers.** Wait for a caller whose reviewed exports exceed
   the whole-transfer budget. Freeze one manifest and checkpoint verified
   chunks. Resume only the same transfer. Check the whole export and
   obtain fresh acceptance before publishing. Test missing, reordered
   and conflicting chunks and a crash just before publication.
5. **Other transports.** Consider I2P separately if a caller needs it.
   Measure setup, latency and operating costs. Do not infer anonymity
   from relay selection. Keep Iroh experimental.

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
adoption only with runnable source, a checked toolchain pin, independent
tests and a replacement plan. No BloodChat dependency is required.
