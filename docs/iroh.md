# Iroh transport investigation

Circulation owns this investigation. Continuum is an archived experiment.
Keep [Iroh](https://github.com/n0-computer/iroh) as a candidate for
authenticated connections across networks. Do not ship the archived
handler. Keep Circulation's offline format and explicit receiver decision.

## What the comparison established

On 2026-12-29 the nine existing loopback tests and one new
[Blood probe](../lab/iroh/circulation_tests.blood.in) passed uncached on
Linux. Circulation was at `9cf50ec`, Blood 0.0.26. The external comparison
used the unmodified Rust endpoint and locked Iroh and iroh-relay 1.7.0
from `blood-language-experiments` at
`b7b5165d94f1f06d4082f36fe88ee29b73c68f28`. Only the disposable Blood
harness pin changed from 0.0.25. Cargo was 1.100.1.

* The archived cases exercised pairing, grant refusal, changing addresses,
  relay interruption, revocation during transfer and a lost reply.
* The probe staged a 4 MiB invented payload containing quotes and newlines.
  Two separate identity pairs carried the complete envelope directly and
  through a forced private relay. Byte counters distinguished the routes.
  The receiver's saved body matched the staged bytes after stripping the
  harness job line. The sender also received an exact echo.
* Reusing the job key with a different valid envelope returned success and
  the **old response** on both paths. The archived handler stores by job
  key alone. It never compares the new request to that stored job. This
  is a fixture limitation, independent of Iroh's connection handling.
* Receipt alone created no published destination. Circulation refused the
  old envelope under the changed digest and refused a different receiver.
  Fresh matching acceptance published exactly the approved bytes. A later
  retry preserved a local edit.

These are observations with disposable identities, a private loopback
relay and no public discovery. The test supplies the association between
endpoint IDs and application labels. It does not verify that association,
prove cross-network traversal, or exercise application import. The previous
[Mac-to-Linux run](paired-link.md#delivery-across-distinct-networks) used
Tailscale and a different transport.

## Peer-bound staging

The follow-up [Blood handler](../link_lab/iroh_job.blood) runs only in
the disposable lab. The external adapter appends the authenticated peer
and route to the handler arguments. Only the peer enters the receipt.
The test prepares a private receiver directory and a local approval file
containing the expected peer ID, LF and the entire request. The request
contains a fixed `trial` line and one bounded envelope. Neither the peer
field nor approval comes from the incoming body.

Under a cooperative lock the handler checks that approval on every call.
It saves the bound bytes once. An exact retry confirms the same file
and returns `staged` followed by the digest of the bound bytes. A second
paired sender and a changed reviewed envelope were both refused without
reply bytes, even after changing local approval. The original retry
returned the same receipt and retained file identity. The optional
suite passed all 11 tests with both handlers on Blood 0.0.26.

This is staging only. The harness supplies trusted local approval and
assumes the adapter owns the invocation. Calling the test entry point
by hand cannot authenticate anyone. No receiver UI, general job registry
or automatic publication is included. Keep the directory private.

### Withdrawal and exact retry

The fixture changes approval only through a local process. Both approval
and withdrawal take the same exclusive store lock as staging. Withdrawal
durably replaces the approval with an empty file and preserves pending
bytes. A retry that acquired the lock first can still return its receipt,
even if the response arrives after withdrawal. A retry ordered after
withdrawal gets no receipt until fresh matching approval. Withdrawal
cannot recall bytes already staged.

The [disk test](../link_lab/iroh_job_tests.blood) invokes the competing
operation on a second descriptor during each directory flush. Only the
contender uses nonblocking flock, so the test observes contention without
depending on timing. Moving the writer to a separate lock in a disposable
copy failed the expected contention assertion. The loopback probe also
checks refusal after withdrawal and an identical receipt after reapproval.
Direct edits to the approval file bypass this cooperative protocol.

## Receiver-controlled pairing proposal

Start with **one sender, one receiver session, one reviewed export**.
This is a design for the next local experiment. The current harness
supplies approval from a file and has no human confirmation surface.

1. The receiving application selects its local profile and shows the
   intended sender, destination, purpose, route, run, byte count and
   digest of the independently reviewed snapshot. Compare the complete
   peer ID from the authenticated connection with the sender's ID over
   a separate trusted channel. Stop on a mismatch or missing evidence.
   A device name, address or label inside the export cannot identify a peer.
2. Offer **Allow staging for this export** and **Decline**, with no
   default approval. Keep the association in the receiver process's
   memory. Bind the observed peer, local profile and exact reviewed
   scope together. Require the same explicit decision for agent requests.
   Keep endpoint IDs out of application records and the wire envelope.
3. A staging receipt confirms pending bytes only. Show the actual peer,
   destination and verified snapshot again before **Release this copy**.
   Recheck the active decision under the same lock as withdrawal before
   release or dispatch. Report delivery only after checking the released
   file. Marrow import and Fibril access each require their own local
   decision. A late receipt cannot authorize either step.

**Withdraw** clears the association. End it on session exit, restart,
profile switch, unpairing or a change to the approved peer, route, run,
purpose or snapshot. Reject unrelated arrivals without displacing the
legitimate session. Inspect pending or released bytes after interruption.
Never rebuild consent from a receipt, pending file or old lab approval.
Require fresh confirmation before resuming. Withdrawal cannot recall a
copy, undo an import or revoke a Fibril grant. Revoking a Fibril grant
does not withdraw transport approval.

Keep this experiment reversible by discarding session state. A different
transport must supply a verifiable peer identity and the same exact bytes.
If it cannot, decline. Remembering devices across sessions would require
a separate user decision about storage, expiration and key replacement.

### Joint regression to run before adoption

Circulation owns the joint run and records each outcome separately.
Use the [296-byte invented pair](paired-link.md#two-selected-notes)
with source IDs 1 and 3 at revision zero. Withhold ID 2. The following
expectations were reviewed with both consumers. The combined session
test has not run.

* **Circulation** confirms, stages and explicitly releases one copy.
  Record its identity and exact bytes. Withdraw, then retry the identical
  job. Require refusal, no new receipt, unchanged pending and released
  files, and zero new consumer calls. Also withdraw between staging and
  release in a fresh session and require the destination to stay absent.
  An earlier receipt arriving late must not change either result.
* **Marrow** checks the first authorized file in one disposable store.
  Import creates local IDs 1 and 2 with receipts 21 and 22. Replay in
  that store adds nothing. Preserve divergent pond edits and history,
  reject stale cross-edits and retain willow metadata. Separate CLI
  invocations recreate stores and cannot establish deduplication.
* **Fibril** checks the first authorized file only. Delivery grants
  nothing. Allow pond locally, check willow and the withheld item stay
  excluded, then revoke pond. Reopen and replay the local file. Require
  no grants or preview and byte-identical catalogue state, including
  local file bindings and the receiver's reviewed tag at revision 4.
  This checks no Marrow binding or transport receipt.

## Integration decision

Blood 0.0.26's `blood pkg search iroh` found no first-party Iroh package.
`blood pkg search quic` lists early QUIC via ngtcp2 and OpenSSL with FFI.
QUIC alone does not provide Iroh's peer identity, address discovery and
relay protocol. Use the existing Blood process and bounded I/O services
for the comparison. Keep the external executable out of the workspace,
lockfile and normal verification. See [replacement criteria](../lab/REPLACEMENTS.md).

For a deployed receiver, bind a locally approved endpoint to the expected
sender and local recipient. Stage only the bounded opaque envelope.
Distinguish an exact replay from a reused request ID with different
bytes or a different sender. Reject the latter without changing state.
A response should identify the reviewed request and confirmed stage.
Never use process exit, echoed bytes or a transport peer list as import
permission. Require a separate local decision before publication.

The next live gate is a pair on distinct networks without a shared VPN.
The archived adapter permits only loopback, private and carrier-grade NAT
addresses and uses HTTP to its private relay. Do not expose it publicly.
Select an approved relay with authenticated HTTPS and explicit metadata
policy, or a reviewed direct route. Agree on disposable identities, route,
run and invented data first. Check both endpoints' path counters, refusal
after unpairing, a lost response and unchanged receiver state. A relay
can observe peer metadata even with encrypted payloads.

## Reproduce locally

Use a private disposable Linux directory and a local checkout retaining
the archived commit. No public relay or real data is needed. The external
fixture builds from its own lockfile. The optional overlay uses private
helpers from that fixture, so it is copied only into the disposable test
package. Run from the Circulation root after normal package setup.

```sh
(
  set -eu
  umask 077
  root=$PWD
  tmp=$(mktemp -d /tmp/circ-iroh.XXXXXXXX)
  trap 'rm -rf -- "$tmp"' EXIT
  git -C ../blood-language-experiments archive \
    b7b5165d94f1f06d4082f36fe88ee29b73c68f28 lab/iroh > "$tmp/fixture.tar"
  tar -xf "$tmp/fixture.tar" -C "$tmp"
  blood build link_lab.main -o "$tmp/link"
  cd "$tmp/lab/iroh"
  cargo build --locked -j 4
  cp "$tmp/link" target/debug/link
  cd check
  sed -i 's/0.0.25/0.0.26/' package.blood
  cp "$root/lab/iroh/circulation_tests.blood.in" circulation_tests.blood
  blood --version
  blood check
  blood build -o ../target/debug/iroh-check-handler
  blood lint
  BLOOD_NO_VERDICT_CACHE=1 blood test --engine native
)
```

If the archived reference is unavailable, report the comparison as
unavailable. No source mirror or permanent device keys are needed.
