# External transport research

The [Iroh probe](../docs/iroh.md) compares against an existing external
executable outside this repository. Its locked Rust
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

For the public discovery trial, use the same disposable Iroh endpoint
for signed pkarr publication and verification over HTTPS. Keep signing
keys inside the endpoint. Publish only a relay route, allow a separate
production home relay for the caller and supply only the paired ID to
the dialer. Retire this exception with the endpoint once a Blood
implementation also verifies signed records and rejects missing routes.
For the cross-network check, expose a pause after the signed lookup
first returns pending. Let the operator withdraw lookup consent before
the endpoint consumes the result. Check consent again before dialing.
Keep this instrumentation in the disposable fixture only.
For renewal, tag each pending signed lookup with its local request ID.
Hold two lookups independently so the old answer can arrive after
renewal. Compare the saved ID with current consent before dialing.
Keep request IDs local and discard the fixture after the trial.

For the resumable public trial, the same disposable endpoint can pause
after signed resolution, after authentication and after size negotiation.
Expose only the pause position to the Blood driver. Recheck the local
generation at all three boundaries before proceeding.
Keep the counter reservation and all chunk checks in Blood. Remove this
instrumentation with the fixture after testing and require all three stale
cases to fail before replacing it. No external adapter ships in the repo.

For the mid-write drill the same disposable Iroh endpoint may split a
65,601-byte request after 4,096 bytes. Pause the sender there under a
bounded local file barrier. Record only the byte count after the remote
QUIC reader has read the prefix. Keep the existing approval watcher,
pairing, TLS, size and EOF checks. No transport decision grants release.
Remove this instrumentation with the build. Require the replacement
endpoint to match the interrupted, stale and fresh completion cases.
