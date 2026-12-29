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
