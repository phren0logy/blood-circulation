# Iroh transport investigation

Circulation owns this investigation.
Keep [Iroh](https://github.com/n0-computer/iroh) as a candidate for
authenticated connections across networks. Do not ship the sample
handler. Keep Circulation's offline format and explicit receiver decision.

## Review direct and relay plans offline

Set `LINK` to the absolute path of the [built link lab](paired-link.md#build-and-check-locally).
Work in a fresh, private disposable directory. Both plans describe the
same invented three bytes (`abc` without a newline). The route changes
the endpoint labels, so each plan has its own pin. Use the fixed
expectations below independently of the incoming plans.

```sh
SENDER=aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
RECEIVER=bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
DIGEST=6437b3ac38465133ffb63b75273a8db548c558465d79db03fd359c6cd5bd9d85
DIRECT_PIN=dbc22a009a6dd1a9b842769fed9b5000fe0ed78682c211760c81ed317c98c032
RELAY_PIN=9e38129d9acc69d2ffcd63778e6062edbf576fe627c00aee6eaa61b801da6daf

printf %s abc | "$LINK" iroh-plan reed-run "$SENDER" "$RECEIVER" direct "$DIGEST" > direct.json &&
  "$LINK" iroh-review reed-run "$SENDER" "$RECEIVER" direct "$DIGEST" "$DIRECT_PIN" 3 < direct.json &&
  printf %s abc | "$LINK" iroh-plan reed-run "$SENDER" "$RECEIVER" relay "$DIGEST" > relay.json &&
  "$LINK" iroh-review reed-run "$SENDER" "$RECEIVER" relay "$DIGEST" "$RELAY_PIN" 3 < relay.json
```

Each review should exit 0 and print only `{"length":3,"count":1}`.
Repeat the first review changing only `direct` to `relay`. Keep
`"$DIRECT_PIN"` and `direct.json`. Expect exit 3 and empty stdout.
Review checks plan metadata only. It authenticates no peer, verifies
no payload and grants no authority to transfer or import anything.

## Resume one reviewed file

The [sender](../link_lab/iroh_send.blood) and [receiver](../link_lab/iroh_parts.blood)
are optional lab commands. Start with a trusted, paired adapter from
[the loopback setup](#resuming-across-endpoint-restarts). Use disposable
keys, a private socket and one serialized receiver. The adapter authenticates
the two endpoint IDs and enforces the route. A status check and byte counters
can detect a mismatch but cannot undo disclosure. Never take the executable,
socket, address, output name or approval from the file.

1. Review the exact selected export and recipient. Preserve all UTF-8 bytes,
   including line endings. [Marrow](https://github.com/phren0logy/blood-marrow)
   allows up to 64 notes within 4 MiB. [Fibril](https://github.com/phren0logy/blood-fibril)
   limits its tag file to 1 MiB including the final newline. Its `radio/field`
   example from `desk` to `laptop` is a file you move yourself.
   Circulation sees one nonempty file up to 4 MiB. Larger internal
   [reconciliation records](slow-link.md) do not change those limits.
2. Run `circulation-link offline-digest RUN < EXPORT` and check the BLAKE3
   value against the approved source. Choose an 8–48 character run ID using
   ASCII letters, digits, hyphens or underscores. Run
   `circulation-link iroh-plan RUN SENDER_ID RECEIVER_ID direct DIGEST < EXPORT`
   into a fresh private plan file. The labels are base64url BLAKE3 digests
   of the route, a colon and each endpoint ID. Independently confirm the
   run, both IDs, route, export digest and export length in bytes. Use
   `circulation-link offline-digest RUN < PLAN` on the trusted plan and
   retain its exact digest (`PIN`) separately from the received plan.
3. On the receiver, run
   `circulation-link iroh-review RUN SENDER_ID RECEIVER_ID direct DIGEST PIN LENGTH < PLAN`
   with those independent expectations. The command checks the canonical
   plan and its pin. Exit 0 reports only the agreed byte length and piece
   count as JSON.
   Payload verification, peer authentication and transfer approval are
   separate steps. Stop on any nonzero exit. For a separately authorized
   transfer, run `circulation-link parts start PIN NEW_DIR < PLAN` once
   with the same pin and plan. Configure the adapter to invoke
   `circulation-link iroh-receive DIR PIN SENDER_ID direct` with the
   authenticated ID and observed route appended. Keep the same receiver
   key, allowlist and store across restarts.
4. Run `circulation-link iroh-send RUN SENDER_ID RECEIVER_ID direct DIGEST PIN NODE SOCKET DIRECT_ADDR < EXPORT`.
   Use absolute paths for the adapter binary and socket. Direct accepts
   loopback 127.0.0.1 or a paired address in 100.64.0.0/10 with a nonzero
   port. For a private relay, configure relay-only endpoints, use `relay`
   throughout and omit the address. Changing routes requires a new review.
5. Exit 1 means delivery is uncertain. On the receiver, inspect
   `parts missing PIN DIR` locally. If it reports
   [`Checkpoint closed`](chunks.md#close-a-stopped-checkpoint), stop
   after local inspection. For an open checkpoint, get fresh approval
   for the lookup and route before sending even the plan pin. To check
   the receiver without uploading pieces, run
   `circulation-link iroh-query RUN SENDER_ID RECEIVER_ID direct|relay DIGEST PIN NODE SOCKET [DIRECT_ADDR] < EXPORT`
   with the same reviewed arguments and frozen export as `iroh-send`. It
   reuses the same local validation, route constraints and adapter preflight,
   then sends one 64-byte pin-only query and never puts or retries. Exit 0
   prints `[]` when no pieces are missing (a lost receipt or prior
   completion — do not rerun `iroh-send`; stop the handler, inspect the
   destination, and run `parts accept` locally only if the checkpoint is
   open and separately approved), or a strictly ascending list when
   delivery is unfinished (obtain separate authorization before running
   `iroh-send` on the **same** route and `PIN` to send only missing
   pieces; switching `direct` and `relay` changes the route-bound `PIN`
   and requires a new plan review and receiver checkpoint). Exit 1 means
   status is unknown or I/O failed; discard any partial output and do not
   rerun `iroh-send` while status is unknown. Exit 2 means bad arguments
   and exit 3 means refusal. A query reply establishes neither durable
   staging nor release. For `iroh-send`, exit 2 means bad arguments, 3
   means refusal, and 0 means the receiver reported no gaps; it cannot
   establish that anyone saved or imported the file.
6. Stop the handler. Review the destination separately. If the checkpoint
   is closed, stop after local inspection, even with prior approval.
   If it is open, get local approval before running
   `circulation-link parts accept PIN DIR NEW_OUTPUT` in a private,
   owner-only folder. Use a fresh name. Inspect any visible file
   after interruption. Identical bytes can confirm an earlier release,
   differing bytes are never overwritten. Check length and digest before
   application preview. Import, conflict decisions and grants stay with the
   receiving application.

**Observed** with Blood 0.0.26 and Iroh 1.7.0 on Linux loopback, starting
from `b135240`. Direct and private relay each dropped the first receipt
after saving piece 0. Both endpoints restarted. Changed peer IDs, plan pin
and file were refused with the missing set still `[1]`. The authorized
retry sent the tail and got `[]`. An occupied output stayed intact.
Separate acceptance reproduced both a split UTF-8 example ending in CRLF
and the [67,691-byte Marrow export](#reviewed-marrow-export-across-two-hosts).
No application import ran.

**Proved** separately with the [sender tests](../link_lab/iroh_send_tests.blood)
and Blood 0.0.29. The three-piece proof uses one fixed pin, two 65,536-byte
pieces and a three-byte tail. A scripted adapter starts with piece 1 retained
and reports `[0,2]`. It compares every query and put byte for byte against
independently built frames. `send_missing` sends piece 0 then piece 2.
Losing either receipt after a save stops that call with a failure. After
a lost receipt for piece 0, an explicit retry queries again, gets `[2]`
and sends only the tail. After a lost tail receipt, the retry only queries.

The proof exhausts 16 cases and 64 edges by varying both receipt losses
and four outcomes for the last query. Only `[]` succeeds. Silence and
`[]` with a newline both fail. The fourth outcome is a reported gap
(`[2]` on a final check) or duplicate indices (`[2,2]` on a retry).
Both fail. Calls are serialized in fault-free MemFs.

Within those 16 cases the proof repeats the four where both receipts
were lost. This time the scripted adapter returns piece 0's valid digest
while the resumed sender waits for piece 2's receipt. The sender stops
without a final query. Only a separate call can check what was saved.
Replay with `blood test link_lab/iroh_send_tests.blood --engine native -k 'Iroh sender queries again'`.
This checks a reply for a different frame. For two attempts with
identical frames, see the [attempt check](#withdrawal-during-a-live-write).
The script models saves and assumes authorization for each call. It cannot
establish receiver durability, QUIC behavior, release or import.

**Simulated** separately with the [query tests](../link_lab/iroh_query_tests.blood)
and Blood 0.0.28. Using simulated `NodeStatus` and `PieceLink` layers in
MemFs, `iroh-query` validates the frozen export, pin, route constraints and
adapter preflight before issuing at most one 64-byte pin-only query with no
file payload or retry. The tests cover empty (`[]`), partial (`[0,2]`),
unknown (dropped reply, I/O error and malformed JSON), local and preflight
refusals, usage errors, private-field non-leakage and a negative control
contrasting `iroh-query` (`SQ`) against `send_missing` (`QP`). This does not
invoke a live adapter, test network routing, or establish durable staging,
release or import.

## What the comparison established

On 2026-12-29 the nine existing loopback tests and one new
[Blood probe](../lab/iroh/circulation_tests.blood.in) passed uncached on
Linux. Circulation was at `9cf50ec`, Blood 0.0.26. The external comparison
used an external Rust endpoint with Iroh and iroh-relay locked to 1.7.0.
Only the disposable Blood harness pin changed from 0.0.25. Cargo was 1.100.1.

* The fixture cases exercised pairing, grant refusal, changing addresses,
  relay interruption, revocation during transfer and a lost reply.
* The probe staged a 4 MiB invented payload containing quotes and newlines.
  Two separate identity pairs carried the complete envelope directly and
  through a forced private relay. Byte counters distinguished the routes.
  The receiver's saved body matched the staged bytes after stripping the
  harness job line. The sender also received an exact echo.
* Reusing the job key with a different valid envelope returned success and
  the **old response** on both paths. The sample handler stores by job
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

## Receiver-controlled pairing

The [receiver](../link_lab/pair_session.blood) handles one approved
export in a fresh private directory. The purpose is a disposable
reviewed-copy trial. It has no device registry, stored consent or
automatic consumer dispatch. Both humans and automated tests supply
the same two decisions. Only the test harness scripts them.

Start from independently reviewed run, sender and receiver labels,
payload digest, complete sender endpoint ID and transport mode. Obtain the
endpoint ID through a trusted channel outside the incoming request.
The destination label and directory identify the local scope. Use a
new absolute path under a trusted private parent, short enough for
a Unix socket. With a trusted lab adapter running locally, invoke

```sh
"$LINK" pair "$RUN" "$FROM" "$TO" "$DIGEST" "$PEER" direct "$NEW_DIR"
```

Choose the adapter configuration before connecting. The last mode argument
to the handler must describe the actual enabled transports, independently
of the sample it will append. For the direct-only example above, disable
the relay and configure `--handler "$LINK" --pair-offer "$NEW_DIR" direct`.
It appends the authenticated peer and observed path to each invocation.
Use `relay` for relay-only or `direct+relay` for automatic routing in
both commands. The mode must match exactly. Unknown samples and samples
outside that mode are refused. The receiver's `offline` mode returns 3
before creating a directory or listener. Use the separate offline
handoff and leave the adapter stopped. These controls apply to the
pairing lab only. See the [BloodChat review](bloodchat.md) for scope.

The sender supplies the fixed line `trial` followed by LF and the whole
[offline envelope](paired-link.md#offline-handoff). The adapter sends
the enabled mode, sampled path, peer and job over a private Unix socket. Same-user processes
with access to the directory are trusted. This local interface cannot
authenticate a peer on its own. No external service is required.

1. Check the full ID, permitted paths, labels, run, byte count, digest and directory
   in the prompt. A mismatched offer gets no receipt. The receiver keeps
   waiting for a match. Stop the process to cancel while waiting.
2. Type `stage` and press Enter to save the matching envelope as
   `pending`. The reply covers mode, sampled path, peer and whole job.
   It confirms staging only. The receiver closes the listener before
   the second prompt. A late receipt cannot trigger a release.
3. At the second prompt, type `release` to recheck the pending bytes,
   publish `released` without replacement and verify the exact result.
   Type `withdraw` at either prompt to refuse. Empty input, EOF and
   unexpected answers refuse too. Withdrawal preserves staged bytes.
   Inspect files after any interruption or I/O error.

The session ends on either refusal or release. Closing the listener
withdraws permission for all further offers, including identical retries.
A fresh run requires a new directory and new decisions. Stop and start
over on profile, purpose, peer, route or snapshot changes. The adapter
owns transport unpairing. There is no callback for a remote trust change
while a local prompt is open. Stop the receiver if trust changes.
A released copy cannot be recalled. Local application acceptance and
Fibril grant revocation remain separate. Use this only on a trusted
disposable host. The socket waits for its local adapter and the adapter
may time out while waiting for a person.

### Joint regression

Before the mode field was added, the optional suite passed 12 native tests on Linux with
Blood 0.0.26. The new test used real Iroh loopback endpoints, scripted
receiver input and the [296-byte pair](paired-link.md#two-selected-notes)
from Marrow `038a978`. Draft 2 was withheld.

* One session withdrew after staging. It retained pending bytes and
  created no release. Another released one exact copy and ended.
  In both cases a later identical offer got no receipt. Neither retry
  invoked a consumer. The [bounded proof](../link_lab/pair_session_tests.blood)
  also checks wrong peers, wrong paths and changes before release.
* The original released file alone went to Marrow's `receive` drill.
  Both competing edits survived replay in its disposable store, with
  draft 1 still requiring review. Separate CLI calls do not share a store.
* Fibril `eb9fe62` ran its `received` workflow on the same file.
  The local edit survived restart and replay. The revoked pond grant
  and preview stayed unavailable. Willow and the withheld item stayed
  excluded. The file matched the producer before and after both checks.

To repeat the joint case, set `CIRC_PAIR` to the absolute path of a
fresh invented Marrow pair in a compatible external harness.
Export that variable and bypass cached verdicts. The test checks the
fixed digest and retains only the successful session beside the input
at `$CIRC_PAIR.session`. Compare its `released` file with the original
before running the two authorized consumer drills. Without the variable
the test uses disposable `abc` and runs no consumer. This exercise
establishes neither human usability nor independent-network pairing.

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

## Public relay trial

On 2026-12-29 two Linux hosts on separate networks used Blood 0.0.26
receiver `d2b41c5` and the locked Iroh 1.7.0 fixture above. The user
approved public infrastructure for invented data. A relay can observe
endpoint IDs, IP addresses, sizes and timing. Both sides exchanged
temporary IDs separately and used `--relay-only` with no address lookup.
The test did not need public endpoint discovery.

In disposable builds only, the relay parser accepted one additional
literal URL, `https://use1-1.relay.n0.iroh.link/`. The receiver attached
the fixture's existing traffic observer at connection acceptance and
reported counters immediately before invoking the handler. Both sides
kept TLS verification and peer checks. The sender's live TCP connection
used Ethernet without an exit node. The receiver normally uses an exit
node, so a temporary pasta namespace bound outbound traffic to Wi-Fi.
The host socket showed that interface on the connection to port 443.
Neither host changed its routing configuration.

* For `public-01`, the sender submitted the fixed trial line and a
  137-byte envelope from `source` to `target` carrying `abc`. The receiver
  counted 13,276 relay bytes before handling. The sender counted 20,712
  at completion. Both counted zero direct bytes. These counters include
  protocol traffic and cover different intervals. The sender's receipt
  matched the BLAKE3 digest of the route, peer and complete request.
  Separate staging and release decisions produced the exact envelope
  and three payload bytes respectively.
* For `public-02`, the receiver counted 13,270 relay bytes and zero
  direct bytes. The sender timed out after five seconds with exit 6,
  no receipt and no counters. The receiver then approved staging, saw
  the connection loss and verified the entire pending envelope. Withdrawing
  release returned exit 3 with no released file. A timeout leaves the
  outcome unknown even when the sender has already stopped.
* After inspecting pending bytes, the receiver atomically replaced its
  peer list with an empty file. One exact retry of `public-02` returned
  exit 3 and no receipt. The receiver never invoked the handler again.
  Names, file identities, sizes, modification times and content hashes
  matched the snapshot taken before retry in both session directories.
  Both hosts stopped their endpoints and removed the temporary keys.

This observation covers a forced public relay. It leaves automatic path
selection, direct NAT traversal and persistent pairing outside the claim.
Neither live session ran an application import.

## Automatic path selection

On 2026-12-29 Circulation `7d134bb` used Blood 0.0.26 and the same
locked Iroh 1.7.0 fixture. Both UDP and relay transports were enabled.
The sender waited 15 seconds after the authenticated size handshake
before writing the body. This gave Iroh time to change paths. The
receiver recorded the selected path at connection acceptance and again
after reading the body. Path counters include probes and protocol traffic.
The selected path at a sample does not identify every packet's route.

The test approved either path for the same invented `auto-0001` request
using the [peer-bound staging handler](#peer-bound-staging). The 143 bytes
were the trial line and a canonical envelope from `source` to `target`
carrying `abc`. This choice isolates transport behavior. A receiver
session configured for one route still requires that route at review.
No release, import or persistent grant was requested.

### Controlled path changes

Two endpoints and a private relay ran inside one disposable Linux
network namespace with only loopback. The sender knew the receiver's
UDP address and relay. A temporary output rule dropped UDP to both
endpoint ports while leaving the relay's TCP connection alone.

* Four seconds into the first send, blocking UDP caused 41 packet drops.
  The receiver observed direct at acceptance and relay before staging.
  The sender finished on relay.
* An exact retry began with the drop rule active. Removing it after
  three seconds let the connection move from relay to direct before
  handling. The sender finished on direct. The two receipts matched
  and pending bytes, inode and modification time stayed unchanged.

These timings describe two observations. They give no deadline for
failover. The private network and its rules disappeared on exit.

### Across two networks

The sender used a single Ethernet IPv4 socket. The receiver used the
Wi-Fi namespace from the public relay trial, with a single IPv4 socket
and no inbound port forwarding configured. The endpoints shared a
known HTTPS relay and exchanged fresh IDs separately. Neither supplied
a peer IP hint, used a VPN path or enabled router port mapping.

The sender observed relay at the size handshake. After the 15-second
pause it observed direct. Between that sample and completion its direct
counter rose from 19,404 to 19,688 bytes while its relay counter stayed
at 34,854. The receiver independently observed relay at acceptance and
direct before staging. The exact pending file matched local approval
and the sender received the expected digest over peer and request.

A fresh sender retried the exact request without the pause. The send
command took 0.608 seconds in this one run. The receiver still reported
relay and zero direct bytes after reading the body. The sender reported
relay before writing and direct at completion, with 8,047 direct and
23,792 relay bytes. The receipt matched the first attempt byte for byte.
Pending contents, inode and modification time were unchanged.

This demonstrates NAT traversal for this pair of networks with relay
assistance. It does not establish direct reachability from a cold start
without a rendezvous service. This trial supplied the relay in advance.

### Route policy

Enable automatic selection only when the user permits both paths.
The prompt names the permitted paths. The adapter samples the path after the bytes
arrived. A direct sample cannot guarantee that a relay saw no traffic.
If relay use is forbidden, disable relays before connecting and refuse
when no approved direct path exists. Do not add a fixed sleep to the
application or use a path change as a reason to resubmit a request.

## Live public discovery

On 2026-12-29 at `8e80ad4`, two disposable Iroh 1.7.0 processes ran
in separate network namespaces on one Linux host. Both used the physical
IPv4 interface and public services. Each had a fresh identity, a separate
pairing file and no direct transport. The sender registered on US West
and the receiver on US East. The two relays formed the allowed set.
The caller supplied only the expected peer ID as a destination.

The receiver used `PkarrPublisher::n0_dns()`. Before each dial the sender
called `PkarrResolver::n0_dns()` through Iroh's address lookup service.
Iroh verified the signed response over HTTPS. The harness required the
expected ID, pkarr provenance and exactly one allowed relay. It used the
returned route without appending its own relay or an IP hint. All four
successful lookups returned US East alone.

| Attempt | Observed result |
| --- | --- |
| Before the receiver started | Lookup failed, exit 5, no pending file. The error did not identify the HTTP status. |
| After publication | Exit 0. The sender counted 16,030 relay bytes and zero direct bytes. The staged receipt matched the independently checked digest of the approved peer and request. |
| Exact retry | Exit 0, identical receipt, 16,004 relay bytes and zero direct bytes. |
| After withdrawing staging approval | Exit 4, declined, empty reply. |
| After also removing the sender from the receiver's pairing file | Exit 3, unpaired, empty reply. |

Blood 0.0.26 staged three invented bytes (`abc`) under run `lookup-01`.
The 208-byte pending file matched the approved copy. Its contents, inode
and modification time survived the retry and both refusals unchanged.
No release, import or grant occurred. Both processes stopped and their
temporary keys were discarded. Public services could observe IDs, IPs,
timing and sizes. Stopping publication does not erase cached records.

This observation covers relay discovery on one host. The earlier
independent networks used a known relay. The external harness consumed
relay URLs, whereas the [Blood lookup proof](discovery.md) covers socket
address candidates. Neither establishes record freshness or cancellation
of an in-flight public query. Keep public lookup separately opt-in.

## Withdrawal during cross-network discovery

On 2026-12-29 we ran `cross-01` with Circulation `0eb9a4f`, Blood
0.0.26 and the disposable Iroh 1.7.0 harness. The sender used Wi-Fi
through the isolated namespace described above. The receiver used
Ethernet on another network without an exit node. The sender connected
to US West. The receiver published only its US East relay. Both disabled
direct connections. We paired the devices by exchanging their temporary
IDs separately. The sender had no destination address or relay hint.

We kept pairing and the receiver's approval in place. The sender paused
when the first poll of the public lookup returned pending. We removed
lookup permission and let the sender read the answer. It verified the
signed US East route, checked permission again and stopped before dialing
with exit 5 and an empty reply.

The first receiver process exited between status checks. Its files were
unchanged, but we could not confirm it was running during that attempt.
We restarted it with the same identity and saved approval and repeated
the withdrawal check. The same receiver process and relay connection
were live before and after the repeat. The sender again stopped before
dialing. The receiver kept its original 207-byte approval and empty lock
file, with identical hashes and no pending delivery.

After the refused lookup finished, we gave fresh permission and ran a
new lookup. The sender verified the same route and sent one request
carrying the invented text `abc`. It counted 16,065 relay bytes including
protocol traffic and zero direct bytes. The receipt matched the expected
digest of the sender ID and exact request. The pending file matched all
207 approved bytes before and after receiver shutdown. Nothing was
released. Both endpoints stopped and both temporary keys were removed.

This tests discarding a late answer. It cannot show when the service
first saw the query or undo any information already disclosed. It also
does not cover withdrawal followed by renewed consent before the old
answer arrives. The [offline renewal proof](discovery.md#renewing-permission-while-an-answer-is-outstanding)
covers that order for socket addresses under the [caller contract](discovery.md#caller-contract).

## Live renewal before a delayed answer

On 2026-12-29, run `renew-01` used the same two-network arrangement
as `cross-01`, fresh device IDs, Iroh 1.7.0 and the Blood 0.0.26 staging
handler from Circulation `941beba`. The sender used Wi-Fi and the receiver
used Ethernet. Only relay connections were enabled. The receiver approved
one invented export containing `abc` once. Staging permission stayed in
place while the sender changed its own lookup permission.

The disposable sender attached a different local number to each lookup.
It paused each lookup after the first pending poll. We withdrew permission
for lookup 1 and began lookup 2 before letting lookup 1 return. We repeated
that order with 3 and 4, restarting the receiver with the original key and
store while **both** lookups were pending. All four answers passed signed
record verification and contained the same US East relay.

| Lookup | Current permission when the answer returned | Observation |
| --- | --- | --- |
| 1 | 2 | Exit 5 before dialing, empty reply. Receiver still had no pending job. |
| 2 | 2 | Exit 0, expected staging receipt. The receiver saved exactly 207 approved bytes. |
| 3 | 4 | Exit 5 before dialing, empty reply after restart. |
| 4 | 4 | Exit 0, byte-identical receipt. No replacement of the pending job. |

The approval, lock and pending file retained their hashes, file identities
and modification times from the first successful stage through restart,
retry and shutdown. Neither endpoint released or imported content. Both
stopped and the temporary keys were removed.

This observed two deliberately delayed answer schedules. We controlled
when the sender consumed each answer, not when the public service saw a
query. The fixture checked the local number before dialing. It did not
test sender restart, number reuse, withdrawal after that check or automatic
revocation on another device. The [offline proof](discovery.md#renewing-permission-while-an-answer-is-outstanding)
checks socket address candidates separately from these relay URLs.

## Reproduce locally

Run the receiver and staging tests from the Circulation root with the
current Blood toolchain. They require no external endpoint or live peer.

```sh
blood test pair_protocol/offer_tests.blood link_lab/pair_session_tests.blood link_lab/iroh_job_tests.blood link_lab/iroh_parts_tests.blood --engine native
```

The optional [transport probe](../lab/iroh/circulation_tests.blood.in)
requires a separate compatible loopback harness with its own endpoint,
relay, process helpers and test handler. The public checkout alone cannot
repeat those transport observations. Report the comparison as unavailable
when the harness is absent. Keep its results separate from local proofs.

## Resuming across endpoint restarts

The [Blood receiver](../link_lab/iroh_parts.blood) now checks the frame
inside the normal link lab. The external fixture forwards the authenticated
peer and observed path separately. Only a locally pinned peer, path and
manifest may query or save pieces. The handler has no release command.
The [bounded proof](../link_lab/iroh_parts_tests.blood) runs without Iroh.

On Linux with Blood 0.0.26 and the locked Iroh 1.7.0 fixture, the direct
and private relay restart checks passed again with this receiver. The
last remote query returned exactly `[]` before acceptance. Local operator
guidance stayed off the wire. No public service was used for this rerun.

The [optional Blood overlay](../lab/iroh/parts.blood.in) passed on
2026-12-29 with Blood 0.0.26 and Iroh 1.7.0. Both direct and forced
private-relay trials ran on loopback with fresh identities per trial.
The two pieces split a UTF-8 character. The receiver already had the
reviewed manifest, sender ID and allowed path. A request containing
the 64-byte plan digest asks for missing indices. Appending one index
byte and raw bytes requests a checked put. The receiver returns a
digest of the frame on success. This acknowledges a piece only.

The sender sent the tail first. Repeating it retained file identity.
Early acceptance failed. Both processes restarted with their original
keys. The receiver reported only index 0 missing over Iroh. A different
plan digest was refused before and after restart without changing the
missing set. After the final piece the output stayed absent until an
explicit local accept reproduced all 65,541 bytes.

The fixture serializes requests and trusts the local adapter to supply
the authenticated peer and path. It has no network release operation.
The test controls both machines' roles and knows the expected holes.
It does not implement automated retry, revoke a running handler, test
public routing or establish freshness for public discovery. The
[sender restart proof](discovery.md#sender-restart-and-withdrawal-after-dialing)
models delayed discovery separately.

To reproduce with the external blood-language-experiments fixture at `b7b5165d94f1f06d4082f36fe88ee29b73c68f28`,
use a disposable copy of its lab/iroh directory. Remove the old toolchain
entry from check/package.blood. Build with `cargo build --locked` and
build this project's `link_lab.main` into that fixture's target/debug/circulation-link.
In check, rename node_tests.blood to node.blood so the handler can use
the process helpers. Copy [the comparison](../lab/iroh/circulation_tests.blood.in)
as circulation.blood and the parts overlay as handler.blood in place of
the sample. Run the matching tests from that directory. For the additional
Marrow replay set `CIRC_RADIO` to the absolute path of the exact invented
export below. The helper test checks its length and digest before sending.

```sh
blood build -o ../target/debug/parts-handler
BLOOD_NO_VERDICT_CACHE=1 blood test -k 'resumable Iroh' --engine native
BLOOD_NO_VERDICT_CACHE=1 blood test -k 'Iroh sender helper' --engine native
```

## Reviewed Marrow export across two hosts

**Observed on 2026-12-29**, Circulation `09345ac`, Blood 0.0.26,
[Marrow](https://github.com/phren0logy/blood-marrow) `82ffb0f` and
the locked adapter above. A disposable Linux profile submitted one
invented note (2,500 repetitions of `Radio waves over the pond. `, tag
`radio`, unflagged). We compared the preview to the submitted note and
the exported bytes to the reviewed bundle for one synthetic destination.
The 67,691-byte export had SHA-256
`f44cd2f988de24bb9b4f849c38ddc89d136ed33a027e931589eeaf3e1588b8e5`.

1. Use [parts](chunks.md) with run `radio-hop-01`, labels `source` and
   `target`, and independently check the plan on the Mac before starting
   its empty store. Pair fresh endpoint IDs in both directions. Use the
   [Blood handler](../link_lab/iroh_parts.blood) with
   today's `iroh-receive STORE PLAN_DIGEST SENDER_ID direct`. The adapter
   supplies the observed ID and route. Keep its standard input open.
2. Send the 64 ASCII bytes of the plan digest. We got `[0,1]`. Append
   one binary index byte and the raw piece to that digest for a write.
   Send piece 1 (2,155 bytes), verify the BLAKE3 receipt over the entire
   frame, then kill the sender process. Restart with the same key and
   a fresh local socket. The next query returned `[0]`. Only piece 0
   (65,536 bytes) was sent after restart. Its receipt matched and the
   final query returned `[]`.
3. Stop the receiver and inspect the destination. It was absent. A
   one-digit change to the plan digest made local acceptance exit 3,
   leaving the store byte-identical and output absent. One separate
   approved acceptance reproduced the length and SHA-256 above. No
   application import ran.

The Mac terminal also exited unexpectedly. The tail was present before
restarting the receiver with its original key and store. The precise
receiver cut and internal retries are unknown. All five calls reported
direct Iroh paths and zero Iroh relay bytes over Tailscale. That does
not identify the underlying network path or test public discovery.

## Public lookup during resumable delivery

**Observed on 2026-12-29.** The [public trial](../lab/iroh/public_parts_tests.blood.in)
ran with Blood 0.0.26, base `2718cbe` and the external Iroh 1.7.0
fixture described above. Two processes on one Linux host used public
services. The receiver published a signed relay record on n0's pkarr
service. The sender used US West as its home relay, resolved the receiver
by ID and required exactly one signed US East relay address. Neither
endpoint enabled direct transport. The trial used fresh keys, a disposable
checkpoint and invented bytes only.

The receiver started with an independently retained plan digest and
paired sender. The [counter reservation](../link_lab/lookup_counter.blood)
is the same Blood function used in the [restart proof](discovery.md#sender-restart-and-withdrawal-after-dialing).
The experimental sender records its current number before starting each
lookup. The serialized driver advances it to invalidate a previous attempt.
Numbers alone convey no permission.

| Local number | Observed result |
| --- | --- |
| 1, 2 | Receiver reported both pieces missing. The sender delivered the five-byte tail first. |
| 3 | After signed resolution, the driver killed the sender with SIGKILL before dialing. The local client returned 6 with no reply. |
| 4 | The restarted sender retained its key, refused to reserve 3 again and found only piece 0 missing. The tail retained its file identity. |
| 5, 7, 9 | The driver superseded each attempt at a different pause. Each returned 5 with no reply and left piece 0 absent. |
| 11 | A fresh attempt delivered piece 0. Only the separate local accept released all 65,541 bytes, including the split UTF-8 character. |

The three pauses were after signed resolution, after authentication and
after the receiver accepted the size but before the body write. In the
last two cases the peer may have observed a connection. The last case
also disclosed the length. The successful piece requests reported
15,930 and 87,915 relay bytes respectively, including overhead, and zero
direct bytes. A query already issued cannot be recalled. This exercise
does not cover withdrawal racing the write itself, rollback of the
counter, simultaneous senders or a public network outage. The separate
[write race model](discovery.md#withdrawal-after-a-write-starts) checks
what a sender can still prevent once a piece is in flight.

### Fixture requirements

This is a separate opt-in observation. The base adapter alone cannot run
it. Use the [disposable fixture rules](../lab/REPLACEMENTS.md) and the
parts handler from the previous section. The receiver uses
`PkarrPublisher::n0_dns()` and the sender uses `PkarrResolver::n0_dns()`.
Require the expected endpoint ID and pkarr provenance. Build the dial
target from the verified answer only.

The adapter snapshots the eight bytes of `a.counter` at lookup start.
At each pause, if the corresponding file `a.lookup`, `a.dial` or
`a.body` exists, it writes that label to `a.paused` and waits at most
ten seconds for the driver to remove the stop file. Recheck pairing
and the saved number at each boundary. Stop on mismatch or timeout and
report the failed boundary. The overlay uses a copy of the counter helper’s
Blood source with only its namespace changed to `iroh_check`. It requires
`CIRC_PUBLIC_PARTS=approved` in addition to operator authorization for
public discovery and relay use. Remove fixture builds and keys afterward.

## Withdrawal during a live write

**Observed** on Linux with Blood 0.0.26 (`9278c48e`), Circulation base
`2bdb1d4`, and the locked 1.7.0 endpoint from the
[resumable fixture](#resuming-across-endpoint-restarts).
The [Blood driver](../lab/iroh/write_cut_tests.blood.in) passed on direct
loopback and through the public US East relay with direct transport
disabled. Separate processes on one host used fresh paired keys for each
run. The relay address was fixed. These runs did not exercise public
discovery or two independent networks.

The sender first delivered the five-byte tail of an invented 65,541-byte
export. The test controlled the other piece at a specific boundary.
Its request contained a 64-byte plan digest, one index byte and 65,536
data bytes. The receiver had to read the first 4,096 request bytes from
QUIC before the driver took any action. The sender was paused before
submitting the rest.

1. The driver withdrew the pairing. The running endpoint reported
   approval removed, with an uncertain result (6) and no receipt.
   A subsequent request was refused locally (3). Piece zero was absent.
2. After explicit reapproval, the driver killed the sending endpoint
   with SIGKILL at the same boundary. The client again returned 6.
   The restarted endpoint kept its key. The Blood caller reopened its
   counter, refused reuse of 2 and refused 3 without fresh permission.
   The receiver reported exactly piece zero missing.
3. A newly approved request completed the checkpoint. The receiver
   held its real reply **after saving**. The driver withdrew attempt 3
   and approved attempt 4 with identical bytes.
4. Once the receiver saw attempt 4’s prefix, the driver let the delayed
   reply through. Its digest matched. The [sender gate](../link_lab/piece_sender.blood)
   rejected its old attempt number and kept the new write busy.
   Only attempt 4's own reply confirmed it. Piece zero kept its file
   identity and the output remained absent until a separate local
   `parts accept` produced the exact original bytes.

The final retry reported 90,301 direct bytes on loopback and 87,818
relay bytes on the public route, including overhead. Both had zero
bytes on the other path. A disposable direct-run mutation that accepted
attempt 3 failed the stale-completion assertion. The previous direct
and private relay restart test remains separate.

**Limits.** The observer forces a pause between two writes. These
results say nothing about recalling submitted bytes, interrupting one
blocked system call, or a receiver losing power. Attempt numbers and
approval are kept by the Blood caller. The endpoint itself cannot infer
which equally valid receipt belongs to that caller's current decision.

### Repeat the live write trial

Use the disposable checkout and build steps above. No keys, binaries
or third-party source are retained. Before building the locked adapter,
apply the [test-only instrumentation contract](../lab/REPLACEMENTS.md).
For a request of exactly 65,601 bytes the reader takes 4,096 bytes,
writes `4096` into `b.prefix` beside the peer list and reads the remainder
with the original length and EOF checks. The sender checks for `a.stop`
beside its peer list. When present it writes the prefix, waits in 10 ms
intervals for removal under the existing request timeout and pairing
watcher, then writes the suffix. The Blood handler waits up to ten
seconds on the separate receipt barrier. The only additional relay
URL allowed is `https://use1-1.relay.n0.iroh.link/`.

Copy the write-cut overlay as `cut_tests.blood` in the fixture's check
package. Copy the counter helper and the definitions preceding the
private process drill in `piece_sender.blood`, changing only their
namespace to `iroh_check`. Run the direct check first. The second
command contacts the public relay and requires permission to disclose
temporary endpoint IDs, addresses, timing and transfer sizes.

```sh
CIRC_WRITE_TRIAL=direct BLOOD_NO_VERDICT_CACHE=1 blood test --engine native -k 'Iroh mid-write' --show-output
CIRC_WRITE_TRIAL=public-relay BLOOD_NO_VERDICT_CACHE=1 blood test --engine native -k 'Iroh mid-write' --show-output
```

## A fixed calculation over paired Iroh

**Observed on 2026-12-31**, Circulation base `440f1ef` with the
[fig driver](../link_lab/fig_trial.blood), Blood 0.0.29 (`60aab0c7`)
and the [locked Iroh 1.7.0 adapter](#resuming-across-endpoint-restarts).
Two Linux processes first used loopback. A fresh pair on two Linux hosts
then used explicit Tailscale addresses. Both hosts routed the other
host's LAN address through Tailscale even with an explicit LAN source.
The adapter can bind an address but cannot select a physical interface.
We left routing unchanged. Neither run demonstrates an independent
two-host LAN path or tells us how Tailscale carried traffic.

Build with `blood build link_lab.fig_trial.main -o "$FIG"` using a
private disposable output location for `FIG`. Run the binary
with `emit` to produce exactly 65,536 bytes. Each record contains the
twelve ASCII bytes `invented fig` followed by its four-byte big-endian
ID, in order from 0 through 4095. The fixture SHA-256 was
`7e43dd1e556ec32a6dbf09f889c691af0507b81b4ad8fef3ee58245a21716c4d`.

Use fresh keys and reciprocal single-peer lists in private directories.
Bind each node only to its selected address, with no relay or discovery.
With explicit local approval for this fixture, configure the receiver
with `--handler "$FIG" approve-direct-fig "$SENDER"` using the absolute
binary path and independently checked sender ID. The trusted adapter
appends the authenticated sender and sampled path. The handler checks
both, then [validates the entire fixture](../link_lab/fig.blood) and
returns the sum of received IDs divisible by seven as decimal text plus LF.
Calling the handler directly cannot authenticate anyone.

For each pair, the sender supplied the first 65,535 bytes to the adapter's
`send` command, then the complete fixture in a separate call. Both short
requests were declined with exit 4 and empty output. For each complete
request, the bytes and reply traveled over Iroh. The sender compared the
reply byte for byte with the independent arithmetic result, 586 terms
times 4095 divided by two, giving `1199835` plus LF.

| Complete call | Direct bytes including overhead | Iroh relay bytes |
| --- | ---: | ---: |
| Loopback | 90,181 | 0 |
| Two hosts over Tailscale | 85,636 | 0 |

Separately, a Tailscale SSH control piped the identical bytes to the
remote driver's `approve-ssh-fig` invocation and returned the same result
through SSH. This control exercised neither Iroh nor Circulation UDP.
The driver reads only bounded stdin. No checkpoint, release, application
import or general job execution was involved. We stopped the nodes and
removed the disposable keys and builds.
