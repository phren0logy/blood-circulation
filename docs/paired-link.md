# Paired replication lab

Circulation is a library that brings copies of a history back into agreement.
It does not send anything itself. This lab is a small separate program,
`circulation-link`, that delivers reviewed text through a file or directly
between two computers. Each participant is called a **peer**. Use this
tool only for tests. Its labels and addresses do not prove who sent something.

Use invented data in private, disposable directories. The [link lab](../link_lab/main.blood)
offers three exercises. Start with the offline one, which needs no network.

| Exercise | What success establishes |
| --- | --- |
| [Offline handoff](#offline-handoff) | [`pending_stage`](#stage-from-an-application) stages a selected file within the application's byte limit. `stage-file` creates a new local envelope from stdin. `stage` streams the same envelope to stdout. With independent receiver approval, `accept` reads stdin or [`pending_accept`](#release-directly-to-a-picker) checks a file against an application limit. Both create or confirm one exact file. None opens a socket. |
| [Reviewed UDP export](#send-a-reviewed-export) | Two paired processes exercise replay on one approved route. Check both exits and compare the recovered bytes with the frozen review. |
| [Synthetic UDP run](#run-locally) | Two or three processes exchange fixed test entries. Never use this mode for application data. |

Follow the [selection rules](weftbook.md). Agree on the recipient, purpose,
route, run and exact bytes before sending. Without authorization keep the
draft unsent. A prior run or receipt grants no permission to repeat it.
Report application import, conflict review and access decisions separately.

## Build and check locally

After [package setup](../README.md#package-setup), use the pinned Blood release in
a private disposable checkout. These commands open no sockets.

```sh
LAB=$(mktemp -d) &&
LINK="$LAB/circulation-link" &&
blood build link_lab.main --opt 1 -o "$LINK" &&
"$LINK" --help &&
blood test link_lab/offline_tests.blood link_lab/inbox_tests.blood
```

The last line should include `passed=15 failed=0`. `LAB` is a new
private folder outside the checkout. `--opt 1` avoids Blood’s Clang 23.1.5 miscompilation warning.

In each new shell, set `LINK` to the absolute path of that host's binary.
To check usage handling, run `"$LINK" digest` without a run ID. Expect
exit 2, usage on stderr and empty stdout.

## Exit status

Check each process separately. Keep stderr private and withhold partial
stdout on failure. These codes apply to the link lab only.

| Exit | Action |
| --- | --- |
| 0 | The local step succeeded. Verify its result before continuing. |
| 1 | I/O failed or exchange incomplete. Check the destination before retrying. |
| 2 | Usage error. Correct the command or missing operands. |
| 3 | Local review refused. Check the decision, payload limits and destination. Preserve conflicting files. |

A timeout leaves the remote outcome unknown. A symbolic link at the
offline destination can cause exit 1. [Inspect before retrying](#inspect-an-interrupted-release).

## Run locally

This synthetic exercise opens UDP sockets. The hub is writer 1. Every
participant shares its first edit and keeps its second private. Run one
command per terminal with a fresh run ID and matching endpoint order.
For two processes omit the last address and skip the third command.

```sh
"$LINK" hub sample-run-01 127.0.0.1:45741 127.0.0.1:45742 127.0.0.1:45743
"$LINK" 2 sample-run-01 127.0.0.1:45741 127.0.0.1:45742 127.0.0.1:45743
"$LINK" 3 sample-run-01 127.0.0.1:45741 127.0.0.1:45742 127.0.0.1:45743
```

Use distinct endpoints, all on `127.0.0.1` or all in `100.64.0.0/10`.
For an authorized Tailscale run, independently verify the paired devices
and their current IPv4 addresses. Build the same revision on each host
and use the agreed address and port order. Addresses and run IDs filter
packets. They cannot authenticate users or establish Tailscale membership.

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

The [proof](../link_lab/protocol_tests.blood) covers bounded hub acceptance
and restart. The [observed runs](../CLAIMS.md#other-executable-evidence)
exercise a worker restart on specific routes. A machine reboot, power loss
and arbitrary packet loss remain outside that evidence. Even the final
completion datagrams can all be lost.

## Offline handoff

### Try both sides on one computer

This plays the sender and the receiver with an invented list, in the shell and
`LAB` folder from [the build](#build-and-check-locally). Nothing is sent.

```sh
cd "${LAB:?}" &&
umask 077 &&
(set -C && printf '["Bread","Milk"]' > pair.json) &&
REVIEW=$("$LINK" offline-digest offline-01 < pair.json) &&
(set -C && "$LINK" stage offline-01 source target "$REVIEW" < pair.json > pending) &&
"$LINK" accept offline-01 source target "$REVIEW" released.json < pending &&
  cmp pair.json released.json && echo "same bytes"
```

Expect `same bytes`. Now change the receiver's label.

```sh
"$LINK" accept offline-01 source other-device "$REVIEW" refused.json < pending
```

This prints `offline handoff refused`, exits 3 and creates no file. The
**digest** in `REVIEW` is a fingerprint of the exact bytes. Here one person
plays both sides, so one digest serves for both. In a real handoff, the
receiver must get it separately from the file, as described next. Return to the checkout with `cd -` before deleting the
`LAB` folder when you finish.

### Carry a Marrow or Fibril file

Use one app export per handoff. The app chooses the contents. Circulation
checks the exact bytes and releases a file. The receiving app previews
that file before anyone decides whether to apply it. In the examples,
`DESK` and `LAPTOP` are absolute paths to separate Fibril catalogues.
`B` is the absolute path to the receiving Marrow profile.

**Create a fresh Fibril export.** Older files could include the ID of the
first item tagged. Fibril `eb8a709` separates tag creation from assignment
and rejects the old 310-byte example below. Start with fresh disposable
catalogues and review a new export. Circulation preserves the bytes it gets.

In local run `radio-03` with Blood 0.0.26, Fibril `eb8a709` wrote a 292-byte
`radio/field` file. Circulation `c2b0d79` staged it with `stage-file`.
Two approved releases preserved all bytes, mode 0600 and the same inode.
Fibril previewed one new tag, saved it on separate approval and reported
`nothing new` on replay. The size describes this run only.

| Step | [Marrow](https://github.com/phren0logy/blood-marrow/blob/bb3722bc9ce27cfd18d68a967bcdc7b33b8aaf17/docs/transfer.md) | [Fibril](https://github.com/phren0logy/blood-fibril/blob/eb8a709bd5b925ece48fe2a77e10a2b10957963e/docs/cli.md#carry-tags-to-another-device) |
| --- | --- | --- |
| Review and write | Use `preview-export` and `export` for the selected Inbox IDs and receiving account. | Run `fibril --share DESK radio/field`, then `fibril --send DESK CODE tags.txt radio/field` with the reviewed code. |
| Input to Circulation | The new `.json` bundle, up to 64 notes and 4 MiB. Keep the preview private. | The new `tags.txt`, up to 1 MiB including the final LF. Standard output only reports the filename. |
| After local release | Run `marrow-transfer --profile B preview-import ABSOLUTE_RELEASED_PATH.json`. | Run `fibril --receive LAPTOP < released.txt`. |

For the middle step follow [Hand off between two people](#hand-off-between-two-people).
Substitute the app's exact file for `pair.json`. Use a fresh run and destination
in a private folder. Move the plaintext envelope privately and agree on the
digest and device labels separately. A Fibril code or Marrow account cannot
replace the transport digest. Never pass the envelope itself to an app.
The Fibril example is a file you move yourself.

**Observed locally** on Blood 0.0.26, Circulation `e8868f2`, with disposable
profiles and catalogues. These sizes describe individual runs.

- Marrow `bb3722b` exported IDs 3 and 1 in that order, withholding ID 2.
  The 382-byte bundle retained the accented text and escaped CRLF.
  The wrong account refused preview with exit 3. The intended account
  previewed the exact bundle. Both profiles returned unchanged status.
- Fibril `6cc2cc4` exported `radio/field` from `desk` to `laptop` without
  the other tag or the local file binding. Removing the final LF or
  substituting the Marrow envelope made Circulation exit 3 with no output
  file. The correct release matched all 314 bytes. Fibril previewed one
  new tag and refused the sender's code at acceptance with exit 5.
  The receiving catalogue stayed byte-identical.

Repeating each approved release preserved the file's identity and bytes.
Neither trial imported data. An application decision still requires its
own fresh review, even after a successful transport retry.

#### Stage from an application

Keep the verified absolute source path from the picker. Choose a fresh
absolute pending path in a private directory supporting hard links. Keep
both parents trusted and stable and stop other writers. Build the
[sender helper](../link_lab/pending_stage.blood) in the private
[lab directory](#build-and-check-locally).

```sh
blood --frozen build link_lab.pending_stage.main --opt 1 -o "${LAB:?}/pending_stage"
```

Invoke the trusted binary directly with arguments. Each call checks the
selected nonempty UTF-8 regular file without following a final symlink
or reading stdin. Supply the application's byte limit from 1 through 4,194,304.
Line endings count toward the limit. The envelope header is extra.

1. Run `pending_stage RUN FROM TO --digest MAX_PAYLOAD_BYTES ABSOLUTE_SOURCE`.
   Require exit 0 and exactly 64 lowercase hex digits on stdout. Show
   the selected export, digest, run, labels, limit and both paths to the
   sender. Wait for explicit approval of that exact selection.
2. Run `pending_stage RUN FROM TO DIGEST MAX_PAYLOAD_BYTES ABSOLUTE_SOURCE NEW_ABSOLUTE_PENDING`
   with the **original** approved values. The helper reopens the source
   and checks its bytes against the supplied digest. Never substitute a
   newly computed digest. The digest covers only the payload. The caller
   must retain the approved labels, paths and limit across both calls.
3. Require exit 0 and empty stdout. The new private file contains the same
   envelope as `stage-file`. Nothing has been sent. File movement, receiver
   release and application import each require a separate decision.

The helper flushes a mode 0600 sibling, links it without replacement and
syncs the directory. Exit 3 covers a refused source, a review mismatch
or a taken name, even for identical bytes. Exit 2 prints usage, including
for `--help`, relative paths and invalid limits. Discard partial output.
After an I/O failure (exit 1), timeout or lost staging result, stop writers.
A draft may already be visible. Repeating staging cannot tell you whether
it matches.

#### Inspect an interrupted draft

Run `pending_stage RUN FROM TO --compare=DIGEST MAX_PAYLOAD_BYTES ABSOLUTE_SOURCE ABSOLUTE_PENDING`.
Keep the original approved values and both absolute paths. Never take the
decision from the draft. The helper reopens the source under the same byte
limit and checks the review before looking up the draft. Changed bytes,
an oversized source or a final symlink stop the check there.

For the stdin workflow, build
`blood --frozen build link_lab.draft_inspect.main -o draft_inspect`.
Invoke `draft_inspect RUN FROM TO DIGEST ABSOLUTE_PENDING` with the
original review and chosen pending path. Recheck the source without
following a final link and enforce the application's limit before piping
the selected bytes. This reader accepts up to 4 MiB on stdin.

Both checks reconstruct the expected envelope in memory and read one
regular draft without following a final symlink. Keep parent directories
trusted and stable. Neither check writes or syncs files, retries staging
or prints the payload. Exit 0 reports only a byte match, including the
header and line endings. It establishes no ownership, successful flush,
approval or transfer.
Exit 3 means the original or review failed verification, the draft is
absent or its bytes differ. Check stderr to distinguish these cases.
Exit 2 means incorrect usage. Exit 1 means unavailable evidence or an I/O
failure, including a symlink or oversized draft. Discard partial output,
preserve both files and review any failure
before deciding what to do next.

In the [README illustration](../README.md), the sender stages `tags.txt`
as `ready.pending`. A person moves that file privately. The receiver
approves the reviewed contents and chooses `tags.txt`, where a different
file already exists. Replaying this example with Circulation `ca8b68e`
gave exit 3 from `accept` and left both originals byte-for-byte intact.
Choose a fresh destination and review it before trying again.

In a private offline desktop trial, [Marrow](https://github.com/phren0logy/blood-marrow/commit/afa3f8dbd34f235f71015df2cd698636ca0ab182)
used Circulation `ca8b68e` and [Fibril](https://github.com/phren0logy/blood-fibril/commit/7499e3de3a4814d60209ec2919c5ef2e658fa290)
to carry only the `radio` tag from an older note. Marrow required Ctrl+Enter
then Y to stage it. Circulation refused the wrong recipient and released
the exact bytes for the correct one. The recipient cancelled, then accepted
in Fibril. The sender's selection stayed intact and the recipient's Inbox
stayed empty. No note was copied.

#### Inspect a pending file before choosing a destination

The receiver can check one pending file without the sender's original,
stdin or an output path. From the checkout, build the [read-only
helper](../link_lab/pending_inspect.blood) in the private lab directory.

```sh
blood --frozen build link_lab.pending_inspect.main --opt 1 -o "${LAB:?}/pending_inspect"
```

Run `pending_inspect RUN FROM TO DIGEST MAX_PAYLOAD_BYTES ABSOLUTE_PENDING`.
Take the run, both labels and the whole payload digest from an independent
review. Never copy them from the file. Supply the receiving application's
limit in bytes, from 1 to 4,194,304. Keep the parent directories trusted
and stable. The helper reads one bounded regular file and refuses a final
symlink. It checks the exact header and the digest of the nonempty UTF-8
body. Only the body counts toward the application limit.

Exit 0 prints only the verified payload byte count. For example, an
invented `abc` followed by LF prints `Verified payload bytes: 4` at a
limit of 4. The same review at 3 fails. Exit 3 means a missing, unsuitable
or unverified file, including an oversized payload. Exit 2 prints usage
on stderr, including for `--help`. Exit 1 means an I/O failure. On any
failure, discard partial output, preserve the file and check the review
and limit before retrying.

Inspection writes no files, grants no permission and proves neither
origin nor application compatibility. It checks only the bytes read
during that invocation. Recheck the file and limit at release.

#### Release directly to a picker

Use two disposable homes with one owner each and an invented tag.
There are two ways to obtain the path of the reviewed export.

- **From a saved draft**, the command
  `fibril-picker DESK --carry DRAFT_ID` lets the sender review one tag.
  On exit 0, stdout gives the absolute path of the new file. Verify that
  path against the review and use it as `SOURCE`. Read the bytes from
  the file. Never pipe the path itself into Circulation.
- **In the [ordinary picker](https://github.com/phren0logy/blood-fibril/blob/main/docs/picker.md#carry-a-tag-to-another-device)**,
  highlight one tag, press Ctrl+S or Command+S, review and choose
  **Write file**. Use the path shown in the review as `SOURCE`.
  The separate CLI command `fibril --send` prints a status line and
  writes the file named in its arguments.

Stop on any nonzero exit, including cancellation. Agree on the exact
absolute `OUTPUT` path independently. The envelope carries no filename.
For this shell trial use a new private path for `PENDING` outside both
homes. Never use a live home or catalogue for this trial.

**Choose how the recipient will open the file.**

- For [manual browsing](https://github.com/phren0logy/blood-fibril/blob/c086200bba12e08baaed42004534ec45a243ed5f/docs/picker.md#carry-a-tag-to-another-device),
  keep the original name such as `fibril-tags-83697ffb25e8.txt` in the
  receiving home. The picker's file list looks for `fibril-tags-*.txt`.
  Browsing alone cannot check the digest retained at release.
- For an application handoff, open the approved path directly with
  `--receive PATH DIGEST`. Any basename works. Marrow's receiver design
  uses `<run>.pending` as input and `<run>.tags` in the receiving home as
  output. Its run is 16 lowercase hex digits. The shell example below
  uses `picker-01`, which works with Circulation alone. Renaming that
  pending file cannot change the run in its header.

The tag export may contain up to 1,048,576 bytes. The general envelope
reader allows 4,194,561 bytes including the header and LF. A successful
release says nothing about whether Fibril can import the contents.

Build the [sender helper](#stage-from-an-application). Keep the same
verified `SOURCE` and the picker's limit for both invocations.

```sh
"${LAB:?}/pending_stage" picker-01 desk laptop --digest 1048576 "${SOURCE:?}"
```

After the sender approves the export, digest, run, labels, limit and both
paths, set `SENDER_REVIEW` to the original 64 hex digits. Never pipe the
digest directly into staging. Run the following once. Stop on any
failure. The envelope is plaintext.

```sh
"${LAB:?}/pending_stage" picker-01 desk laptop "${SENDER_REVIEW:?}" 1048576 "${SOURCE:?}" "${PENDING:?}"
```

If staging was interrupted, stop writers and [compare the draft](#inspect-an-interrupted-draft)
with the original selection. Keep the sender's review and limit unchanged.

```sh
"${LAB:?}/pending_stage" picker-01 desk laptop "--compare=${SENDER_REVIEW:?}" 1048576 "${SOURCE:?}" "${PENDING:?}"
```

The separate [handoff check](../workflow/handoff.blood),
`blood run workflow.main -- handoff-check "$SOURCE" "${SENDER_REVIEW:?}"`,
exercises refusals, exact retry and preservation of a local edit. It uses
the general 4 MiB limit and discards its test copy. It cannot stage a file
for this handoff.

On the receiving side, independently confirm the run and both labels.
Set `RECEIVER_REVIEW` to the reviewed whole payload digest. Then
[inspect the pending file](#inspect-a-pending-file-before-choosing-a-destination)
with the picker's 1,048,576-byte limit. A correctly reviewed 1,048,577-byte
export fits the general offline limit but fails this check.

```sh
"${LAB:?}/pending_inspect" picker-01 desk laptop "${RECEIVER_REVIEW:?}" 1048576 "${PENDING:?}"
```

Build the [release command](../link_lab/pending_accept.blood) and the
[read-only comparison](../link_lab/pending_compare.blood) separately.

```sh
blood --frozen build link_lab.pending_accept.main --opt 1 -o "${LAB:?}/pending_accept"
blood --frozen build link_lab.pending_compare.main --opt 1 -o "${LAB:?}/pending_compare"
```

Keep both paths under exclusive control with trusted, stable parent
directories. Use a separate absolute path for the destination. After
inspection, obtain fresh receiver approval for the run, labels, digest,
limit and both paths. Invoking this command supplies that approval.
Never run it automatically after inspection.

```sh
"${LAB:?}/pending_accept" picker-01 desk laptop "${RECEIVER_REVIEW:?}" 1048576 "${PENDING:?}" "${OUTPUT:?}"
```

The command opens the pending file once without following a final
symlink. It repeats the regular file, canonical header, digest and byte
limit checks and publishes the verified body directly. It reads no stdin
and never launches the picker. Require a silent exit 0 before continuing.
Exit 2 prints usage, including for `--help`. Exit 3 means refusal.
Preserve both files if the destination differs.

On exit 1 (I/O failure) or interruption, stop writers. A complete file
may already be visible even if the directory sync failed. Keep both
parent directories trusted and stable. Compare the original pending file
and destination using the same seven values from the independent review.

```sh
"${LAB:?}/pending_compare" picker-01 desk laptop "${RECEIVER_REVIEW:?}" 1048576 "${PENDING:?}" "${OUTPUT:?}"
```

`pending_compare` checks the pending file and the picker's byte limit
before opening the destination. It follows neither final symlink, reads
no stdin, prints no payload and never writes, syncs or retries a release.
Exit 0 means only that the visible bytes match. It cannot establish
approval, ownership or durability. Exit 3 distinguishes a failed pending
check, an absent destination and different bytes. Recheck the original
review and limit if verification fails. Preserve both copies on conflict.
Exit 1 means evidence is unavailable, including a destination symlink.
Stop and check access and paths. Exit 2 prints usage, including for `--help`.

If the destination is absent or matches and the paths and ownership
are certain, obtain fresh receiver approval before retrying with the
original pending envelope. Repeat the same `pending_accept` command.
It checks the input again, creates the file if absent or confirms
identical bytes without replacing the file, and syncs the directory.
It cannot tell whether an operator renewed approval.

Once release succeeds, cancelling Fibril leaves the file in place.
To review again, repeat only the picker command with the same path
and approved digest.

Pass the same absolute path and **the digest retained at receiver
approval** to the [Fibril picker](https://github.com/phren0logy/blood-fibril/blob/c086200bba12e08baaed42004534ec45a243ed5f/docs/picker.md#from-another-program).
The recipient need not type the path again.

```sh
fibril-picker "${LAPTOP:?}" --receive "${OUTPUT:?}" "${RECEIVER_REVIEW:?}"
```

Fibril checks the bytes it reads before offering them for review. Never
derive the expected digest from the released path or retry without it.
A path-only preview can show a different file. Keep this handoff in the
picker. The standalone `fibril --receive` and `fibril --accept` commands
read stdin without a digest and the latter checks a short code. The
picker compares the entire reviewed text again at approval. The recipient still
chooses whether to accept the tags in Fibril. Use a fresh run ID for
each new handoff.

**Observed before first open on Blood 0.0.27.** In run `swap-001`,
Circulation `969b4e2` released a real Fibril `b0711d1` export of
`radio/field`. We wrote a second valid export of `radio/other` in place.
Both were 289 bytes and the file identity stayed the same. A manual CLI
preview showed the second tag. A release retry returned 3 and preserved
the edit. In a disposable native test, the picker with the
original digest offered no preview or acceptance for the replacement.
Restoring the first export and retrying showed `radio/field`. Replacing
it again during review blocked approval. After restoration and cancellation
the catalogue was byte-identical. This exercised picker logic without a
desktop session. The tested picker carry, picker state and catalogue
sharing sources matched Fibril `c086200` byte for byte.

**CLI observation on Blood 0.0.27.** In disposable run `radio-04`, we
rebuilt Fibril `eb8a709` with refreshed manifests and used Circulation's
unchanged link code from `5fc434f`. A wrong recipient, an appended byte
and a conflicting file each returned 3 with empty stdout. No new output
appeared and the occupied file kept its original bytes. A fresh path
received all 289 bytes. Fibril previewed `radio/field`, saved it only
with its own code and reported `nothing new` on replay.

**Historical picker trial with the old export.** In private Linux windows
we tested Blood 0.0.26, Circulation
`5e2a65a` and a Fibril candidate based on `106090d` (picker SHA-256 prefix
`2d0bcf566584`, CLI `b240c5dc1579`). The picker wrote one `radio/field`
export. The handoff check passed on that file. A wrong receiver exited 3
without creating the destination. Release and retry kept the same file
identity, name, mode 0600 and all 310 bytes. The SHA-256 after replay was
`ddbb30161e1a1e7ec0e531d6608857b7d48bec309adb24ad6d237c465949da9c`.

Fibril opened the released path. Escape exited 2 with no catalogue change.
Changing a test copy during review prevented saving. A catalogue edit
invalidated an open review. Fresh approval with Ctrl+Enter succeeded.
After a local assignment and the alias `walkie`, replay showed
`nothing new` and left the edited catalogue byte-identical. One host,
two disposable homes, no network or live profiles.

#### Accept and replay a released tag file

In a separate historical trial with the old export, Circulation `0a10ad8` released one
[Fibril](https://github.com/phren0logy/blood-fibril/tree/647245b15adfa672e5adfedf23cdef6410ad1a1a)
tag file. Both roles ran on one Linux host with disposable catalogues,
Blood 0.0.26 and the same Fibril CLI build (`647245b`, binary SHA-256
prefix `da176432ea96`). The names `desk` and `laptop` were labels.
Run `radio-02` preserved all 310 bytes, including the final newline.

1. After Circulation's file release, the receiver ran
   `fibril --receive LAPTOP < released.txt`. It showed `new tag radio/field`
   and left the catalogue unchanged. A wrong code exited 5 without a write.
2. After reviewing that change, the receiver ran
   `fibril --accept LAPTOP CODE < released.txt` using the receiver's own
   code. Fibril reported `saved`. The receiver then assigned `radio/field`
   to a local item already tagged `rations` and added the alias `walkie`.
3. Reusing the previous code exited 5 and preserved the edits. A fresh
   `--receive` reported `nothing new`. With separate approval and the
   new code, `--accept` reported `saved`. The catalogue matched its
   post-edit bytes exactly. The item retained both tags.

The released file still matched the sender's file after replay. Its SHA-256
was `2bc5aea7c99d0f7dd04f4a955293620bca38bdf7834513f75fcd46e5efd837e1`.
This identifies one observed file. New catalogues have different writer IDs.
Circulation never supplied an application approval code.

### Marrow profile caller

**Observed locally** with [Marrow](https://github.com/phren0logy/blood-marrow/blob/82ffb0f/docs/transfer.md)
at `82ffb0f` and Circulation at `09345ac`, Blood 0.0.26. We created
two disposable profiles and selected one invented Inbox note for the
second account. The sender reviewed `preview-export`, passed that exact
review to `export` and compared the resulting file with the approved
bundle. Only the bundle went through the offline commands above.

The receiving side used its own decision to release a new absolute
`.json` path. Marrow's `preview-import` returned the same bundle and
the recipient's `status` stayed byte-identical. Separate controls
refused a mismatched receiver label before publication and a bundle
for a different account at preview. Both returned 3. No import ran.

An application can keep the files in a private working directory and
pipe the staged bytes between processes. Keep the trusted review
separate. Labels identify the handoff, and Marrow checks the destination
account. Neither substitutes for verifying the origin or deciding to
import. The [two-host Iroh trial](iroh.md#reviewed-marrow-export-across-two-hosts)
used a synthetic destination and ended at file release.

### Hand off between two people

Use a fresh private directory with one owner on a filesystem that supports
hard links. Review one invented UTF-8 export of 1–4,194,304 bytes in
`pair.json`. Agree
on the run and distinct sender and receiver labels independently. Use
1–48 ASCII letters, digits, underscores or hyphens, with at least eight
characters for the run. The receiver must supply the trusted review digest
and labels independently of the pending file. Set `SENDER_REVIEW` from
the sender's approved snapshot. Treat the pending envelope as plaintext.

```sh
# Sender only. Compare the printed digest with the frozen review.
"$LINK" offline-digest offline-01 < pair.json
```

Stop on failure or a mismatch. The digest covers the payload only.
`offline-digest` checks the offline byte limit. Reserve `digest` for UDP.
The offline limit matches Marrow's maximum profile bundle. A larger
selection needs a new review. Never truncate or divide it automatically.

Recreate disposable pending files after this format change. Each contains
a canonical JSON decision header, one LF and the exact unescaped export.
The header and LF take at most 257 bytes. The receiver reconstructs the
header from its own decision and compares the complete prefix before
checking the body digest. Newlines inside the body are ordinary data.
The prior nested JSON envelope is refused.

```sh
(
  umask 077
  set -C
  "$LINK" stage offline-01 source target "${SENDER_REVIEW:?}" < pair.json > pending
)
```

Stop on any failure. Keep the original and inspect any pending file
before retrying. Staging leaves a local draft. For this local drill,
start a separate receiver shell in the private directory. Set
`RECEIVER_REVIEW` from the receiver's own approval for these exact bytes,
run and endpoints. Withhold release if any detail is missing or disputed.

```sh
"$LINK" accept offline-01 source target "${RECEIVER_REVIEW:?}" released.json < pending &&
  cmp pair.json released.json
```

Require both acceptance and byte comparison to succeed. The [offline code](../link_lab/offline.blood)
checks the canonical envelope against the receiver's decision, then links
a complete file into place or confirms identical existing bytes. After
validation, it reads an existing regular file without creating a second
copy. An exact retry can therefore succeed at full capacity if the
directory flush succeeds. A conflicting file stays untouched.
If the read or flush fails, stop and inspect
the destination. A new release still needs space. Labels cannot authenticate
a peer.

### Larger local exports

On 2026-12-29, two disposable callers supplied separate exports larger
than a UDP review. Both were staged and accepted locally. Independent
byte comparisons matched the supplied files.

* Marrow `965c359` produced a 521-byte profile bundle with three invented
  notes. Its separate `preview-import` showed IDs 1–3 at revision zero.
  The target status stayed byte-identical. No import was requested.
* Fibril `ad04e85` supplied a 5,658-byte selection. Its disposable test
  restored the received bytes, delivered 30 operations beside a local
  item and added zero on replay. It created no bindings or search grants.

In a separate local check, Marrow `d855b36` exported one reviewed
profile snapshot with Unicode, a relative link, CRLF and trailing spaces.
Circulation `d7d3d91` preserved all 218 bytes. Changing `Radio` to `Ratio`
after review made `stage` exit 3 with empty stdout. The same change in
the pending envelope made `accept` exit 3 without creating the destination.
Explicit acceptance of the original reproduced the reviewed bytes and
left the receiving profile’s status unchanged. No Marrow import ran.

The [command tests](../link_lab/offline_tests.blood) also exercise a
4 MiB body, maximum labels, one extra byte and incomplete UTF-8.
Keep the fixed two-note workflow separate from these checks.

### Retrying a release

After a lost result, [inspect the destination](#inspect-an-interrupted-release)
before repeating `accept`. Supply the receiver's current approval again,
even if the file already matches. Publication establishes neither power-loss
durability on physical hardware nor application acceptance.

**If you edited a note after importing it into Marrow**, first check
which copy changed. Circulation only checks the released file.

- **You edited the Inbox copy.** Keep your edit. If the file still matches,
  a newly approved `accept` can confirm it without touching the Inbox.
  A duplicate delivery alone is no reason to import again. If you do
  review the same snapshot in Marrow, look for **Keep local** and check
  the local ID and revision. If you edited the note during review, reopen
  the review before deciding.
- **You edited the released file.** Circulation refuses to replace it.
  Preserve the file and the original envelope. Compare the two before
  deciding whether to approve a separate release to a fresh path.
  A new path does not resolve a conflicting note in Marrow.

The [file replay test](../link_lab/offline_tests.blood) and
[Marrow’s desktop review model at 82ffb0f](https://github.com/phren0logy/blood-marrow/blob/82ffb0f718d2b966ec69aa95b9453ab426626388/marrow/visual_transfer_tests.blood)
check these decisions separately. The desktop app leaves delivery to the user.

The publisher flushes its own temporary file with `.Stable` and closes
it before linking. It flushes the parent directory before reporting
success, including when confirming matching bytes. A directory flush
error can leave a complete visible file. An independently created match
establishes byte equality only. The publisher cannot establish how
another application wrote or flushed that file.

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

After each cut, an empty or wrong receiver failed without changing the
destination. With the correct receiver, empty input and an envelope
missing its final byte also exited 3 with empty stdout. The drill checked
file identities, the original pending bytes and the abandoned sibling
after every refusal. The destination stayed absent before linking and
shared the sibling's identity after linking.
Two fresh matching accepts succeeded. A later local edit blocked replay.
Marrow and Fibril repeated their checks above on the same post-link
file at the same revisions. Both confirmed unchanged bytes. The drill
covers process death on one host. Power loss and storage reordering
remain untested on physical hardware.

### Competing publishers

The same drill runs four local schedules in private disposable directories.
One process waits with a complete temporary file after observing absence.
The other finishes with identical or different bytes, or dies immediately
before or after linking different bytes. The first successful link wins.
The waiting process confirms a match or refuses a conflict. After the
pre-link kill it can publish its own bytes. Both callers retry with their
own decisions. The drill checks file identity, contents and leftover names.
It assumes cooperative writers that never remove or edit a published file.
The test-only resume signal cannot resume either kill barrier.

The [flush tests](../link_lab/publication_crash_tests.blood) separately
exercise a simulated disk. Before explicit flushes, seeds 0–63 after a
successful release gave 33 missing files, 21 damaged files and 10 complete
files. With both flushes, all 64 retained the exact export, as did all
64 after retrying an uncertain directory flush. These samples cover
one payload on Blood 0.0.26 with a separately retained review and envelope.
Another 64 seeds cut power in SimDisk after a failed directory flush
with an 8 KiB body. Both absence and an intact release occurred. Fresh
acceptance recovered the exact file through a second simulated crash.

On Blood 0.0.27 the sender drill cut SimDisk at the same point for seeds
0–63 with an 8 KiB body. Some envelopes survived intact and others were
absent. A fresh staging attempt refused every retained envelope with exit
3 and preserved its file identity. When the name was free, the new staging
succeeded and survived a second simulated crash. Changing the sender to
confirm identical files in a disposable copy broke the flush proof after
one transition.

### Guest restart and physical power

On 2026-12-29, a disposable ext4 guest ran the Blood 0.0.26 publisher
as init under QEMU 11.1.3 with Linux 7.3.11 and a virtio disk. The
invented payload was `abc`. Killing the guest before linking left only
a temporary file. Two kills after linking but before directory sync gave
different results after journal replay. An early kill lost the link and
a later one retained it. Fresh retries recovered the same three bytes.
A completed release survived a guest kernel panic. A pre-existing
`abX` was refused unchanged. These are single observations per schedule.

The host cache stayed powered. A physical check still needs a disposable
drive with independent power control and bounded recovery. Keep the
controller and approved envelope on a separate powered host. On that
rig, cut drive power at each barrier and immediately after confirmation.
After recovery inspect the destination before retrying. Before linking
expect absence, after linking allow absence or exact bytes, and after
confirmation require exact bytes. Retain failures and never promote
a temporary sibling. Do not power-cycle a working host for this check.

### Inspect an interrupted release

Stop writers first. Confirm the private run directory and intended
destination from the independent review. Inspect regular files without
following links. A temporary-looking name, timestamp or matching content
cannot establish ownership. Stop for review if a path is unexpected,
symbolic or of uncertain ownership.

For a picker release, use [`pending_compare`](#release-directly-to-a-picker)
to retain the application limit and check the pending path directly.
The stdin command below uses the general offline limit.

With one original staged envelope and no checkpoint, the receiver can
compare the destination without running `accept`. From the checkout,
use the run, sender, receiver, payload digest and destination from the
receiver's independent review. Never derive them from either file.
For the offline example, with both files in a trusted private directory,
run

```sh
blood --frozen run link_lab.envelope_inspect.main -- \
  offline-01 source target "${RECEIVER_REVIEW:?}" /private/run/released.json \
  < /private/run/pending
```

Keep the paths stable and verify the original before redirecting stdin.
The shell follows links during redirection. The command checks the bounded
envelope before reading one regular destination without following a final
link. It writes neither file and prints no payload. Exit 0 reports only
that the destination bytes match. It establishes no ownership, prior
acceptance, completed directory flush or permission to retry.

Exit 3 distinguishes an unverified envelope, an absent destination and
different bytes on stderr. Preserve both copies on conflict. Exit 1
means unavailable evidence or an I/O failure, including a destination
symlink. Exit 2 means incorrect usage. Discard partial output and stop
if evidence is unavailable.

From the checkout, name the destination first and one known leftover
second. For example, with two independently selected names in a private
directory, run

```sh
blood --frozen run link_lab.release_identity.main -- /private/run/released /private/run/.leftover
```

Keep all parent directories trusted and both names stable throughout
the two separate metadata lookups. The tool does not follow a final
symbolic link, scan the directory, read file contents or change either
file. It compares Blood's `Stat.file_id()` for regular files and prints
`same file` or `distinct files` (exit 0). A missing path, failed lookup,
nonregular entry or missing identity gives `identity unavailable` on
stderr (exit 3). Exit 2 means wrong argument count and exit 1 means
output failed. Discard partial output on failure. No result establishes
ownership, approval or successful release.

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
  with the reviewed bytes. To confirm an exact match, repeat acceptance
  with the original envelope and fresh receiver approval.
  On disagreement preserve both versions and refer the conflict to the
  application. A different identity alone says nothing about ownership.

Leave unrelated files untouched. Retire a disposable directory only after
its owner confirms every entry belongs to the finished run and no reader
still needs it. Never sweep a directory by filename pattern. The
[sibling regression](../link_lab/offline_tests.blood) recreates both
layouts with an unrelated file present.

## Send a reviewed export

Use two [paired endpoints](#run-locally) and one disposable UTF-8 file.
The application must exclude everything outside the selection before
export. Circulation treats the entire file as opaque. Even a whitespace
change needs fresh review. Both parties independently approve the route,
run ID and BLAKE3 digest. Never derive approval from incoming bytes.

After reviewing the invented export, check it locally before starting
either socket. Use the planned run ID (8–48 bytes). Its JSON escaping
affects the packet size. The digest itself covers only the export.

```sh
"$LINK" digest reviewed-run-01 < selected.json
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
  "$LINK" hub reviewed-run-01 127.0.0.1:45861 127.0.0.1:45862 "${REVIEW:?}" > reviewed-run-01/received.partial &&
  mv reviewed-run-01/received.partial reviewed-run-01/received.json
# Sender, in a separate terminal
"$LINK" 2 reviewed-run-01 127.0.0.1:45861 127.0.0.1:45862 "${REVIEW:?}" < selected.json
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
* **Check both exits, the rename and the recovered bytes.** With hub
  stdout directed to `/dev/full` on Linux, the sender exited 0 after replay
  while the hub exited 1. Never import `received.partial`. Compare the
  final file with the independent review. Marrow records its own import
  receipts and checks draft conflicts. Fibril rechecks local grants.
* On timeout, compare the ordered endpoints, run ID and approved digest
  on both hosts. The hub silently ignores mismatched offers. Before retrying,
  recheck authorization and rerun `digest` with the new run ID. A different
  ID can push the same export over the encoded limit.
* Approval covers one invocation. Cancel the run to stop it. The digest
  cannot authenticate the sender or grant access.

### Recover a missing tail across two hosts

On 2026-12-31 a macOS sender and Linux hub ran Circulation `e1546df`
over Tailscale. Both used Blood 0.0.28 (macOS `43475fb3`, Linux
`de7e0ab5`). The Mac's offline package cache lacked a receipt and a
Git object. Following [package setup](../README.md#package-setup) with
a fresh cache fetched all six locked dependencies and left the lockfile
unchanged. Both hosts passed all eight offline tests in
[`offline_tests.blood`](../link_lab/offline_tests.blood).

First, both hosts independently checked the 12 bytes `Lake iris 17`
without a newline. A local check with `Lake iris 18` under the original
review exited 3 with empty stdout. The Mac sent the reviewed text and
the Linux hub recovered those exact 12 bytes.

Next, both hosts used an invented export of 65,536 lowercase ASCII
`a` bytes followed by `abc`. We seeded the Linux [checkpoint](chunks.md)
locally with piece 0 to model an interrupted transfer. A local attempt
to put `abd` exited 3 and left the missing list at `[1]`. On the Mac,
`parts send` emitted only piece 1. Those three bytes fit the reviewed
UDP export because they were valid UTF-8 on their own. A piece split
inside a character may fail that check.

In both runs the hub saved the offer and disconnected before replying.
A new worker reopened it. The sender rejected the stale reply and
reported no change on duplicate replay. Both processes exited 0 each
time. The three bytes describe the second payload, excluding protocol
traffic and retransmissions.

On Linux, repeating the exact tail write preserved the file's inode.
The missing list became `[]` and the joined bytes matched the original.
`parts inspect` reported an absent destination (exit 3). No release or
import followed. These runs exercised one approved route. They leave
withdrawal during a live transfer untested.

### Delivery across distinct networks

Run `wan-1229-7f31` on 2026-12-29 used a Mac sender at `58c7e60`
and the Linux receiver built with this offline change on Blood 0.0.26.
The hosts reported different local subnets, gateways and public endpoints
on a direct Tailscale path. One sender invocation delivered the three
invented bytes `abc` without a newline. The hub restarted without an
initial acknowledgement and returned exactly those bytes. Both exits
were zero. The sender rejected the stale reply, retained its private
entry and saw no change on duplicate delivery. No application import
was involved. This observation covers one path, with no claim of
independent upstream failure domains or arbitrary network reliability.

The [SimNet test](../link_lab/partition_tests.blood) independently drops
each of three replies from a scripted hub. After 400 ms the real peer
repeats the same request and completes on healing.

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

#### Repeat the fixed two-note example

Use these commands only for the invented 296-byte array above. Marrow’s
bare `export` creates that fixture in a disposable store. Its `receive`
and Fibril’s `received` check that exact example. Neither takes a profile.

For drafts you choose, follow [Marrow’s reviewed Inbox snapshots](https://github.com/phren0logy/blood-marrow/blob/d855b364ed0f424591ba3cebe32cff96cb0ed7fc/docs/transfer.md)
instead. That workflow uses `--profile` and a versioned object. The sender
reviews and approves the export. The recipient independently previews and
approves import. Do not feed that object to either fixture checker.
Delivery alone grants no access and resolves no conflicting edits.

For the fixed trial, build in a private disposable Marrow checkout on each
host. Set `MARROW="$PWD/marrow-transfer"` at that checkout's root and run
`blood build cli.transfer.main --opt 1 -o "$MARROW"`. In a fresh private
sender directory, run `"$MARROW" export "$PWD/selected.json"` with a new path.
Stop on failure. Both parties must independently approve the exact bytes,
recipient, purpose, route and fresh run ID before using the
[paired commands](#send-a-reviewed-export). The recorded digests above
are historical evidence only.

Check both exits, the rename and the final bytes against the independent
review. Stop on any discrepancy. With receiver approval for the local
checks, set `received` in the hub's working directory using the actual
run directory below. Keep that absolute path when changing directories.
Check each command’s exit separately. Never use `received.partial`.

The original
[local retrieval check](https://github.com/phren0logy/blood-fibril/tree/35ed9d645d054ee3cea1e693b228f80424004544)
used Fibril revision `35ed9d6`. The later
[Fibril revision `273be88`](https://github.com/phren0logy/blood-fibril/tree/273be880c14c22e66cdd7ebe70be1fb9701bd7d3)
used `./build/fibril` as below.

```sh
received="$PWD/${RUN:?set RUN to the approved run directory name}/received.json"
"${MARROW:?}" receive "$received"
# After success, from a disposable Fibril root in the same shell
mkdir -p build &&
blood build cli.main --opt 1 -o build/fibril &&
blood run workflow.main -- received "$received"
```

Local check with Blood 0.0.26, Marrow `d855b36` and Fibril `3528e66` on
Linux. Both commands exited 0 for the original export and 1 for a copy
with one newline appended. Marrow’s “Draft 1 needs review” is expected
on success. Replay preserved both edits. Fibril verified that revocation
survived restart and replay. This check used no paired transfer.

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

### Interrupted two-device delivery

Observed on 2026-12-29 in `cut-strix-1229-01`, using Blood 0.0.26
(`9278c48e`) on Linux. The recorded run and digest are evidence only.
Any new transfer needs a new run and explicit approval.

| Component | Tested revision |
| --- | --- |
| Circulation sender and hub | `444a66e0b72fe9e258153f76b6613b10dd7567e9` |
| Marrow export and receive | `a507205327d8747996253240dfdda8d3e6ac47c0` |
| Fibril received workflow | `0d8de63fd2d0fcbcaa41994810af4426c14b024e` |

1. Marrow exported invented drafts 1 and 3. One paired exchange used an
   existing private Tailscale route. The hub persisted the offer, dropped
   the first acknowledgement and reopened in a new worker. Both endpoints
   exited 0. The receiver staged the actual hub output. Its 296 bytes
   matched SHA-256 `8ce26c7cd58ac9f97cf0379c28cfdafa733860ccda8a30726c4a643e06f1277e`
   and BLAKE3 `d9085cb279e70c267f5a9ed6377b740698546d3d0880849228f63dc8fe584d71`.
2. A disposable Blood helper observed barrier `A` after the hard link
   and confirmed signal 9 before the publisher returned. The temporary
   sibling and release shared one inode. The wrong receiver exited 3.
   After inspection, a separate explicit acceptance exited 0.
3. Each consumer ran once on the released file and exited 0. In disposable
   journals, Marrow preserved both independent edits on replay and left
   draft 1 for review. Fibril could read `pond` only after a local grant
   and lost access on revocation. Neither `willow` nor the withheld decoy
   appeared in search. After reopening its disposable catalogue, Fibril
   added a tag. Local replay in a fresh folder preserved the tag without
   restoring grants or previews. This required no second acceptance.
   The hub output, pending envelope and both publication names retained
   their hashes and file identities through refusal, acceptance and both
   consumer checks.

This tested process interruption after network delivery. It did not test
power loss, independent networks, atomic cross-application import or a
second transfer. The [local drill](#interrupted-publication) exercises
publication separately and cannot reproduce the network observation.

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
