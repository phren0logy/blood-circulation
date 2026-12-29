# External transport research

The [Iroh probe](../docs/iroh.md) compares against an existing external
executable from the archived experiment at `b7b5165`. Its locked Rust
endpoint authenticates peers and handles QUIC encryption. Reimplementing
that cryptography here would be inappropriate. No Rust code, library,
build step or runtime dependency enters the Circulation workspace.
The optional test overlay and all Circulation logic use Blood.

Retire this external comparison when a maintained Blood endpoint can
interoperate with an independent Iroh peer. Require matching identities,
explicit pairing, revocation, direct and relay paths, lost replies,
bounded whole exports and unchanged receiver refusal. Remove the
overlay with its fixture contract if the reference becomes unavailable.

For the public route checks only, allow the disposable external fixture
to parse the single Iroh 1.7 production US East HTTPS relay URL and
report inbound path counters using its existing traffic observer. Keep
TLS verification and peer checks. Use relay-only mode for the baseline.
For automatic selection, enable the fixture's IPv4 transport on an
isolated physical route, sample path counters and delay the test body
to allow migration. Keep port mapping disabled. This exception uses
the same locked QUIC and TLS implementation and retirement checks.
Discard the modified build and ephemeral keys after the check.
