# Paired selected replication exercise

The [link lab](../link_lab/main.blood) runs a two- or three-process star
with disposable records. The hub is writer 1. Each peer contributes one
shared edit and keeps a second edit private. The fixture approves exactly
those first entries for every participant. Use invented data only.

## Exit status

Run `link_lab --help` using the name of your built binary. Exit 0 means
the requested local step succeeded. Read diagnostics on stderr.

| Exit | Action |
| --- | --- |
| 1 | I/O failed or exchange incomplete. Check the destination before retrying. |
| 2 | Usage error. Correct the command or missing operands. |
| 3 | Local review refused. Check the decision, payload limits and destination. Preserve conflicting files. |

A timeout cannot establish a remote refusal. Discard partial stdout on
failure. A successful send alone cannot establish application import.

## Run locally

Use Blood 0.0.26 and the [package setup](../README.md#package-setup).
Build once, then run one command per terminal with the same fresh run ID
and ordered list of endpoints. For two processes omit the last address
from both commands and skip the third process.

```sh
blood build link_lab.main -o /tmp/circulation-link
/tmp/circulation-link hub sample-run-01 127.0.0.1:45741 127.0.0.1:45742 127.0.0.1:45743
/tmp/circulation-link 2 sample-run-01 127.0.0.1:45741 127.0.0.1:45742 127.0.0.1:45743
/tmp/circulation-link 3 sample-run-01 127.0.0.1:45741 127.0.0.1:45742 127.0.0.1:45743
```

For an existing Tailscale pairing, verify each device and its current
Tailscale IPv4 address beforehand. Build the same revision on each machine.
Substitute the verified addresses and agreed ports in the same order on
every machine. Use a different run ID for each exercise. No discovery,
automatic pairing, public binding, ACL edits or background service is needed.
The lab accepts only loopback or addresses in the shared IPv4 range
100.64.0.0/10. That range alone cannot attest to Tailscale membership.
Peer addresses and the run ID filter packets. They do not authenticate
users or authorize access. Only use invented data on trusted routes.

## What runs

1. Peers send frozen selected snapshots over UDP. The hub accepts only
   the configured endpoint and the exact fixture for its writer. It closes
   the socket without acknowledging the offers, then saves the merged
   snapshot in a temporary directory.
2. A fresh worker process reopens the snapshot and binds the same endpoint.
   It compares retried offers with the committed entries. Each must add zero.
3. The worker announces restart, then deliberately answers a second-round
   request with a first-round reply. Each peer checks that rejection leaves
   its log unchanged, retries and receives the full reviewed group.
4. Each peer applies the current reply twice, checks exact shared lines and
   its own private line, and sends completion. The hub requires every
   completion and an unchanged snapshot. Discard the temporary directory
   on exit. The initial exchange and peers time out after three minutes,
   the restarted worker after one minute.

The [proof](../CLAIMS.md) covers the hub’s bounded acceptance and restart
model. The socket runs observe datagram delivery under controlled faults.
They do not establish power-loss durability, reliable completion under
arbitrary packet loss, authenticated pairing or application integration.
The final completion datagrams can all be lost. Treat a timeout as
inconclusive. The hub starts a new worker after closing its socket. This
does not simulate a machine reboot or disconnect the Tailscale service.

Circulation transports selected immutable entries. Fibril owns local
retrieval, bindings and grants. Marrow owns draft ancestry and conflict
decisions. The synthetic exercise above exchanges no application records.

## Offline handoff

Follow [the selection and handoff rules](weftbook.md). Use a fresh
private directory on a filesystem with hard links. After
building the lab, review an invented UTF-8 export in `pair.json`. Agree
on the run and distinct sender and receiver labels independently. Use
1–48 ASCII letters, digits, underscores or hyphens, with at least eight
characters for the run. The receiver must supply the trusted review digest
and labels independently of the pending file.

```sh
# Sender only. Compare the printed digest with the frozen review.
/tmp/circulation-link digest offline-01 < pair.json
(
  umask 077
  set -C
  /tmp/circulation-link stage offline-01 source target "${SENDER_REVIEW:?}" < pair.json > pending
)
```

Stop on any failure. Keep the original and inspect any pending file
before retrying. Staging leaves a local draft. For this local drill,
start a separate receiver shell in the private directory. Set
`RECEIVER_REVIEW` from the receiver's own approval for these exact bytes,
run and endpoints. Withhold release if any detail is missing or disputed.

```sh
/tmp/circulation-link accept offline-01 source target "${RECEIVER_REVIEW:?}" released.json < pending &&
  cmp pair.json released.json
```

Repeat the same accept command after a lost result. Check the exit status
before consuming the file. An exact retry succeeds. A different existing
file stays untouched. The [lab](../link_lab/offline.blood) checks the
canonical envelope against the supplied decision and payload digest,
then links a complete temporary file into place without replacing a name.
Use a trusted directory with one owner. The export is 1–384 bytes and
the encoded envelope is at most 1,200 bytes. The pending file is readable
plaintext. The digest covers only the payload. Labels do not authenticate
peers. Publication provides no power-loss guarantee or application grant.

On 2026-12-28, separate local processes staged the frozen 296-byte pair
(IDs 1 and 3, withholding 2), refused a wrong receiver with no output
file, then released and retried with the same inode and bytes. Both
consumers read that file. [Marrow](https://github.com/phren0logy/blood-marrow/commit/77427cf05faf55b4192ea0cb9253eafae3d8f322)
reconstructed the invented source, reopened both journals and refused
both stale offers. Independent edits retained their common history and
required review. [Fibril](https://github.com/phren0logy/blood-fibril/commit/b6873cf5b4dbdc74e0ab3828f0a7ed88f38e13da)
revoked the first note's grant. Reopening and replay preserved its local
tag and revision 4 without restoring access or preview. No later edits
or permissions crossed the handoff.

### Interrupted publication

Run `blood run workflow.main -- publication` to reproduce the
[process drill](../workflow/publication.blood). It also runs during
`verify`. To retain the post-link result for a consumer, append a new
directory path under a private disposable parent. The drill creates the
directory exclusively. Pass only its `released.json` to the consumer.

The child writes the complete temporary file and blocks at a pipe barrier
immediately before or after the hard link. The parent confirms SIGKILL
and checks the directory before starting another process. On Linux the
first cut left the destination absent and the second left the exact 296
bytes. Both left one complete temporary sibling. After linking, both
names referred to the same inode. A write through either name changes
both. Keep the entire directory private.
Retry creates no additional leftovers. It never promotes an abandoned
file or sweeps other writers' files.

An empty or wrong receiver failed without changing the destination.
Two fresh matching accepts succeeded. A later local edit blocked replay.
Marrow and Fibril repeated their checks above on the same post-link
file at the same revisions. Both confirmed unchanged bytes. The drill
covers process death on one host. Power loss and storage reordering
remain untested.

### Inspect an interrupted release

Stop writers first. Confirm the private run directory and intended
destination from the independent review. Inspect regular files without
following links. A temporary-looking name, timestamp or matching content
cannot establish ownership. Compare device and inode on Linux, or use
Blood's `Stat.file_id()` when both identities are available. Stop for
review if a path is unexpected, symbolic or of uncertain ownership.

The [publication drill](../workflow/publication.blood) also tests a
symbolic link from the destination to the complete pre-link leftover.
An ordinary read matches the approved bytes, but retry exits 1 and leaves
both names untouched. Treat that result as an inspection failure. Never
use a matching digest alone to confirm publication. The final-component
check assumes a trusted parent directory.

- **Destination absent.** Treat release as unconfirmed, even if a sibling
  contains the exact payload. Never rename, link or import that sibling.
  Retry only from the original staged envelope with fresh receiver approval.
  If it is missing, obtain a newly reviewed export.
- **Destination present.** Matching file identities mean two names share
  the same data. Never edit or truncate either name. Compare the destination
  with the reviewed bytes and repeat acceptance to confirm the result.
  On disagreement preserve both versions and refer the conflict to the
  application. A different identity alone says nothing about ownership.

Leave unrelated files untouched. Retire a disposable directory only after
its owner confirms every entry belongs to the finished run and no reader
still needs it. Never sweep a directory by filename pattern. The
[sibling regression](../link_lab/offline_tests.blood) recreates both
layouts with an unrelated file present.

## Send a reviewed export

Use two paired endpoints and one disposable file selected by the application.
Circulation treats the entire file as one immutable UTF-8 value. A new
selection, reordering, whitespace change or conflict resolution needs a
fresh review. The sender and receiver must independently agree on the
destination, the run ID and the BLAKE3 digest of the reviewed bytes.
Keep that decision separate from the candidate input. Computing a fresh
digest over whatever arrives would defeat this check.

After reviewing the invented export, check it locally before starting
either socket. Use the planned run ID (8–48 bytes). Its JSON escaping
affects the packet size. The digest itself covers only the export.

```sh
/tmp/circulation-link digest reviewed-run-01 < selected.json
```

Stop on a nonzero exit. Oversize input or encoded packet overflow emits
no digest. Set `REVIEW` on each host to the agreed 64 lowercase hex digits.
Use the same fresh run ID throughout and start the hub first. The hub
example creates a private directory named for the run. If it already
exists, stop. Files in that directory belong to an earlier attempt.

```sh
# Hub
umask 077
mkdir reviewed-run-01 &&
  /tmp/circulation-link hub reviewed-run-01 127.0.0.1:45861 127.0.0.1:45862 "${REVIEW:?}" > reviewed-run-01/received.partial &&
  mv reviewed-run-01/received.partial reviewed-run-01/received.json
# Sender, in a separate terminal
/tmp/circulation-link 2 reviewed-run-01 127.0.0.1:45861 127.0.0.1:45862 "${REVIEW:?}" < selected.json
```

* The digest replaces the optional third address. Selected and synthetic
  runs have disjoint wire identifiers, even for identical text.
* The sender refuses empty input, invalid UTF-8, more than 384 bytes,
  digest drift or an encoded exchange over 1,200 bytes before binding.
  Escaping quotes and backslashes can exceed the wire limit even when
  the raw input fits. The lab does not split an approval into fragments.
* The hub checks the digest and the entire one-entry offer, then rechecks
  the digest and expected log in the new worker. Only the recovered
  export goes to stdout. The other edits stay in the disposable lab.
* **Require hub exit zero before using the received file.** This confirms
  that the hub recovered the reviewed bytes and wrote them to stdout.
  It tells you nothing about application import. Marrow records its own
  submission receipts during local import.
* Check the sender’s exit separately. It confirms protocol replay only.
  In a Linux check with stdout directed to
  `/dev/full`, the peer exited zero and the hub exited one on the refused
  write. Never import `received.partial`. Discard failed output.
* On timeout, compare the ordered endpoints, run ID and approved digest
  on both hosts. The hub silently ignores mismatched offers. Before retrying,
  recheck authorization and rerun `digest` with the new run ID. A different
  ID can push the same export over the encoded limit.
* An approval is frozen for one invocation. Cancel the run to stop it.
  The digest neither authenticates a sender nor grants access to the
  received data. Applications recheck local permissions and versions.
  Only use disposable invented data on explicitly trusted routes.

### Two selected notes

Use the current Circulation checkout for the run-aware digest command.
The live `selected-two-01` run used Blood 0.0.26, Circulation `79f2896`
and [Marrow at f01d4bd](https://github.com/phren0logy/blood-marrow/tree/f01d4bdffe7721efdb132951644cdc41b6343dfe).
The sender exported saved drafts 1 and 3 (`pond` and `willow`) from a
fresh store. Draft 2, the pad and the stash stayed local. A separate
review of the same invented selection established the expected bytes
before either socket opened. Supplying the earlier single-note export
under this review failed with empty stdout.

Both Linux hosts exited zero over Tailscale. The sender rejected the
stale reply, applied the duplicate without change and retained its
private edit. The hub closed without acknowledging the first offer.
Its new worker reopened the log and emitted a byte-for-byte match for
the independent review. Sender and receiver reported 296 bytes.

| Evidence | Value |
| --- | --- |
| Reviewed BLAKE3 | `d9085cb279e70c267f5a9ed6377b740698546d3d0880849228f63dc8fe584d71` |
| Observed SHA-256 on both hosts | `8ce26c7cd58ac9f97cf0379c28cfdafa733860ccda8a30726c4a643e06f1277e` |

To reproduce, build `blood build cli.transfer.main -o /tmp/marrow-transfer`
from Marrow. In a fresh sender directory, run
`/tmp/marrow-transfer export "$PWD/selected.json"`. Review the file and
use the paired commands above with a fresh run ID. After both processes
exit zero, pass the same absolute path to the received file to both
applications. Check each application’s exit independently. Use
[Fibril at 35ed9d6](https://github.com/phren0logy/blood-fibril/tree/35ed9d645d054ee3cea1e693b228f80424004544)
for the local retrieval check.

```sh
received="$PWD/reviewed-run-01/received.json"
/tmp/marrow-transfer receive "$received"
# From the Fibril root, keeping the same received variable
blood build cli.main -o blood-fibril
blood run workflow.main -- received "$received"
```

[Marrow’s receiving evidence](https://github.com/phren0logy/blood-marrow/blob/c135f31b4d0658267534f1531fb6793ed3b7a4c5/CLAIMS.md#L454-L464)
records unchanged replay after a local edit and refusal of a competing
stale edit. The receiver used a fresh disposable profile. The two local
submissions in that revision did not establish atomic import across a crash.

In a separate [Linux process drill](https://github.com/phren0logy/blood-marrow/blob/95f350c1042ccf71184b9d868f5df317dfe5cd09/CLAIMS.md#L439-L449),
Marrow `95f350c` staged both notes and both submission receipts in one
transaction. Killing the writer before commit left the store unchanged.
Killing it after commit but before reply preserved both notes and both
receipts. Retry left exactly two notes in either case. The drill did
not interrupt the storage engine during commit or simulate power loss.

[Fibril’s receiving evidence](https://github.com/phren0logy/blood-fibril/blob/8ded0d58d8eb64b48a7d5dadcd95dd6cf804dde5/CLAIMS.md#L376-L382)
records that only `pond` became searchable after local approval. The
second delivered note and a local decoy stayed out of results. Revoking
the grant invalidated the preview. This run used lexical search only.

### Live Inbox result

The earlier fixed exercise used Circulation `31f368d`, Marrow `8bd5dc6`
and Fibril `26be6d7`. On 2026-12-28 two Linux hosts ran `pond-dec28-31f`
over Tailscale. Both exited zero. The sender exported one draft,
refused the stale reply and reported unchanged replay. The hub reopened
after the lost acknowledgement and returned the selected entry. The
export and recovered file each contained 145 bytes with SHA-256
`20e8dd096a23207e431bdb9336ed7ddb22638def149c2f3e2750d38b8c13f3f4`.
Both consumers used that same recovered file. Marrow retained one edited
draft and required review for the competing edit. Fibril returned zero,
one and zero results across the three permission states and excluded the
withheld document. The digest records this observation, without providing
sender authentication.

A separate Tailscale run, `pond-mac-strix-01`, used Blood 0.0.26,
Circulation `31f368d` and Marrow `8bd5dc6`. A macOS sender exported one
fresh disposable draft. The Linux hub closed without acknowledging it,
then a new worker reopened the log and confirmed the peer. The sender
rejected the stale reply, retained its private entry and reported unchanged
duplicate replay. Both processes exited zero. The Mac export and the
Linux worker’s original stdout each contained 145 bytes with the same
SHA-256 shown above. The run ID distinguishes these two deliveries of
identical content. The Linux host retained the received file for a
separate local retrieval check.

## Observed on 2026-12-28

Blood 0.0.26 at `763bb4a` passed two live Tailscale runs. The two Linux
hosts used run ID `pair-dec28-763b`. Adding a macOS peer for
`trio-dec28-763b` exercised the same restart with two outstanding offers.
Every process exited zero. The restarted hub received completion from
each peer. Every host reported exactly `[edit-1, edit-2]` in the first run
and `[edit-1, edit-2, edit-3]` in the second, plus only its own private
line. Each peer reported stale reply rejection and unchanged duplicate
replay. Use fresh IDs when repeating these runs.
