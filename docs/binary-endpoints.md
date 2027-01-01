# Resume an opaque file between two machines

This page covers a local check of a single staged file, the fixed two-file
offline drill (`T1`, `T2`, and its public `run` marker) and the
separate-machine design notes.

If you lost the closing reply for a single file on a [paired stream](../link_lab/stream.md),
stop both peers, preserve both stores, and
[check both sides locally](../link_lab/stream.md#inspect-an-uncertain-finish).
With fresh approval and a higher attempt number, have the trusted
launcher [pair `query` with `answer`](../link_lab/stream_status.md#pair-query-with-answer-under-fresh-approval)
to check remote staging. Confirming staging grants no permission to
release, collect, or import.

## Verify a staged file with only the receiver

For a single `resume init` transfer, stop the receiver and keep exclusive
access to its private store and bound destination throughout the check.
Use the original transfer ID, sender and receiver labels, approved plan
pin and an independently reviewed BLAKE3 digest of the intended file.
Both hashes must be 64 lowercase hex digits. Never take the expected
digest from the checkpoint, staging record or file under inspection.

```text
binary_cli resume verify-staged RX DESTINATION ID FROM TO PIN DIGEST
```

Exit 0 reports that the receiver holds the staged bytes at this check.
The command verifies the pinned plan and labels, exact destination binding,
eight-byte counter, every retained piece, whole file and matching durable
`RX/staged` record. It needs no sender store, source, mailbox, network
or proposed attempt. It writes nothing and spends no attempt. An exhausted
counter still allows this observation. **Do not retry an exhausted transfer
or reset its counter.**

Exit 3 with empty stdout means the check refused, including partial pieces,
an absent or unmarked copy, a damaged counter, a binding or digest mismatch,
or a `closed` or `expired` entry. Exit 2 means invalid usage and exit 1
means an I/O failure. Discard any partial output, keep the receiver stopped
and preserve the store and destination for review. Never remove a stop
marker to proceed.

This local check says nothing about sender knowledge, peer identity,
backup or future retention. It grants no release, import, application
acceptance or permission to delete the original.

## Run the offline two-process drill

Use invented bytes only. The [drill](../link_lab/binary_drill.blood)
runs two local processes with distinct private working directories. Only
the disposable mailbox is shared for communication. Use trusted, disjoint
directories without links, one owner per role and one outstanding request.
Working directories provide separation by convention, without OS isolation.
The mailbox carries plaintext and has no peer authentication.

From the workspace root on Linux, use a fresh directory for each trial.
Start a separate shell with `sh` and run the blocks below in it. An
`exit 1` stops the trial and returns you to your original shell.
After the setup block succeeds, record the value of `$d` privately
before starting either peer. The directory survives a shell exit.
The shell variables do not.
The fixture creates T1 (80 pieces) and T2 (two pieces), each with 65,536
bytes per piece. Piece i contains zeros with first byte 255 − i.
Only the sender reads the sources. For another invented pair, place files
named T1.bin and T2.bin of exactly 5,242,880 and 131,072 bytes in the
sender directory in place of the fixture command.

```sh
umask 077 || exit 1
d=$(mktemp -d) || exit 1
blood --frozen build link_lab.binary_cli.main -o "$d/drill" || exit 1
mkdir -p "$d/sender" "$d/receiver/public" "$d/mail" || exit 1
(cd "$d/sender" && ../drill fixture) || exit 1
(cd "$d/sender" && ../drill prepare Trial1 "$d/mail") || exit 1
```

Choose a run of 1–64 ASCII letters or digits. Confirm the run, intended
pair and printed BLAKE3 pin through a trusted channel before starting
the receiver. The pin below is independently fixed for Trial1 and the
fixture above. Stop on mismatch. For other invented selections, supply
the reviewed pin explicitly. Never derive consent from mailbox contents.
The pin covers the run and both ordered plans. Each request and reply
includes the pin and transfer label around the [wire frame](../link_lab/binary_wire.blood).

### Review the offer before creating receiver slots

Use the independently agreed run and expected pin. Pass only the exact
offer on stdin (at most 8,192 bytes). The [review command](../link_lab/binary_offer_review.blood)
accepts no paths and never opens the originals or provisions a receiver.

```sh
pin=261ec08c1bbf70d452bd5e84c9c14cde443f74ce8729d23bb98128ad5e08b383
blood --frozen run link_lab.binary_offer_review.main -- Trial1 "$pin" < "$d/mail/offer" || exit 1
```

Compare both rows, in order, with byte counts and whole-file BLAKE3
digests obtained independently from the intended originals. For the
invented fixture expect

```text
T1 5242880 de86a74b6856782401fc8800e1c954e7029b223ad4ebd4194aa5f38a9558db72
T2 131072 92434215d1d4d7b7d96113ff208eb89ebdee9d037507b2cab8ed8ef732b9f73b
```

To check both rows automatically, append all four values after the pin
in the order `T1_BYTES T1_DIGEST T2_BYTES T2_DIGEST`. Use decimal counts
without leading zeros and lowercase whole-file BLAKE3 digests from the
originals. Never copy expectations from the offer or its review output.
With the fixture pin set above, run this instead of the manual review.

```sh
blood --frozen run link_lab.binary_offer_review.main -- Trial1 "$pin" \
  5242880 de86a74b6856782401fc8800e1c954e7029b223ad4ebd4194aa5f38a9558db72 \
  131072 92434215d1d4d7b7d96113ff208eb89ebdee9d037507b2cab8ed8ef732b9f73b \
  < "$d/mail/offer" || exit 1
```

The command checks all four values before printing either row. A mismatch
refuses the offer (exit 3). A partial list or extra argument is a usage
error (exit 2). Both forms print the same two rows on success.

Exit 0 reports what the pinned plans claim. It cannot verify the source
bytes, authenticate the sender or grant approval. Stop if either comparison
fails or cannot be made. Exit 1 means I/O failure, 2 means usage error and
3 means refusal with no output. Discard any partial result on failure.
The receiver runs separately and does not enforce either form of review.

### Start the receiver and sender

Run each block in that same disposable shell. Always wait for the receiver
even if the sender fails, and stop if either peer or a directory check fails.
Each mailbox wait allows two seconds. The outer timeout caps each process
at 30 seconds. A wrong run with the correct pin must exit 3 before either
receiver slot exists.

```sh
if (cd "$d/receiver" && ../drill receive Other "$d/mail" 1 "$pin"); then
  exit 1
else
  test "$?" -eq 3 || exit 1
fi
test ! -e "$d/receiver/T1" && test ! -e "$d/receiver/T2" || exit 1
```

```sh
(cd "$d/receiver" && timeout 30 ../drill receive Trial1 "$d/mail" 1 "$pin") &
receiver=$!
sender_exit=0
(cd "$d/sender" && timeout 30 ../drill send Trial1 "$d/mail" 1 "$pin") || sender_exit=$?
receiver_exit=0
wait "$receiver" || receiver_exit=$?
test "$receiver_exit" -eq 0 && test "$sender_exit" -eq 0 || exit 1
public_entries=$(ls -A "$d/receiver/public") || exit 1
test -z "$public_entries" || exit 1
```

Round 1 stages T1 privately and drops its closing status. T2 stops after
piece 0 when its acknowledgement is dropped. An empty bound reply models
each lost answer. Exit 0 here means the planned interruption occurred.
If round 1 stops early, preserve `$d` and inspect the receiver with
`pieces` below and `inspect` under [Inspect an uncertain finish](#inspect-an-uncertain-finish).

With both processes stopped, check the private receiver pieces against
the independently reviewed run and pin. The mailbox can be offline.

```sh
(cd "$d/receiver" && ../drill pieces Trial1 "$pin") || exit 1
```

After round 1 expect these zero-based missing indices and private copy
states. Stop if either differs.

```text
T1 missing [] private copy staged
T2 missing [1] private copy absent
```

Exit 0 means both local checks finished. An empty list means all retained
pieces verified against the plan. Read the private copy state separately.

- `absent` means neither the whole file nor its staging marker was found.
  With `missing []`, all pieces are present but unstaged.
- `unmarked` means the whole file matches the plan but lacks a staging
  marker. Treat staging as unconfirmed.
- `staged` means both the whole file and its marker match the plan.

After checking the supplied run, saved pin and both canonical plans,
`pieces` reports a matching marker with a missing whole file on stderr
(for example, `T2 private staged copy missing.`) and exits 3. A wrong run
or pin, mismatched marker, corrupt whole file or damaged piece gives a
generic conflict (exit 3). An unavailable plan gives exit 1 (unknown).
These failures withhold both lines. Exit 2 means incorrect usage.

Use a private directory with no concurrent writers. This check never
contacts the mailbox, reserves an attempt, writes, repairs, stages or
retries. It cannot establish durability, retry eligibility, public visibility
(use `inspect` below), peer receipt or application acceptance. A public
pair can still verify after a private staged copy goes missing.

If `pieces` reports a conflict or cannot finish, stop and preserve both
directories. An empty `public` directory does not mean round 2 is available.

On round 2 the receiver checks both private stores before taking the
first request. A [damaged T2 piece 0](../link_lab/binary_partial_tests.blood)
or a missing recorded T1 copy stops the retry with exit 3. The diagnostic
names the first conflicting slot. Both receiver counters stay at 1, the
queued T1 request stays in the mailbox and the receiver sends no reply
and publishes nothing. The sender may already have spent its own attempt
and posted that request. Do not assume either side can simply retry.

After both processes stop, run `pieces RUN PIN` and `inspect RUN PIN`
in the receiver directory with the independently reviewed values. Check
each result separately. Preserve the files, mailbox and counters. Use a
fresh disposable trial to repeat the exercise.

### Check each stopped role before round 2

Keep both processes stopped and take the mailbox offline. Use the same
independently reviewed run and pin in each private directory.

```sh
mv "$d/mail" "$d/offline" || exit 1
(cd "$d/sender" && ../drill preflight send Trial1 "$pin") || exit 1
(cd "$d/receiver" && ../drill preflight receive Trial1 "$pin") || exit 1
```

Each preflight checks the saved pin, reconstructs the ordered pair from
both canonical plans and checks that both local counters are below 2.
The sender also checks both originals against the frozen selection.
The receiver checks retained pieces and private copies for conflicts,
requires an empty `public` directory and, for this fixed drill's round 2
schedule only, requires `T1` missing `[]` and `T2` missing `[1]`. Other
missing-piece patterns (such as an absent `T2/0`) refuse with exit 3 so
the operator can inspect evidence before retrying. Use `pieces` above to
see the exact missing indices and private copy states.

Publication needs to create a fresh `pending` directory. Receiver preflight
lists the receiver directory and refuses any entry named `pending` (exit 3),
including an empty directory or a dangling link, without opening the entry.
Keep both processes stopped, preserve the entry and run `inspect` on the
receiver. Do not delete or rename evidence to force a retry.

Exit 0 reports only local evidence at that instant. Preflight never
opens the mailbox, writes files or reserves an attempt. It cannot establish
peer readiness, guarantee a retry, authorize transfer or confirm acceptance.
The live exchange rechecks the plans and counters. If `pending` appears
after preflight, publication can still fail after both peers spend their
attempts.

Exit 3 refusals withhold stdout and give a distinct stderr action without
echoing untrusted input:

- Reviewed identity mismatch: keep both processes stopped, preserve both
  directories and recheck the reviewed run, pin and saved plans.
- Sender originals disagree with the frozen selection: keep both processes
  stopped, preserve both directories and compare `T1.bin` and `T2.bin`
  against the reviewed selection.
- Receiver `pending` entry or retained data/`public` directory conflict:
  keep both processes stopped, preserve both directories and run `pieces`
  and `inspect` in the receiver directory.
- Attempt 2 counter unavailable or invalid: keep both processes stopped,
  preserve both directories and never reset counters. Do not assume the
  attempt was spent if a counter file is malformed.

On exit 1 (I/O failure) or exit 2 (usage), keep both roles stopped and
preserve both directories and the mailbox.

With the mailbox still offline, try a denied route. Check both the exit
code and the diagnostic. A mismatched pin also returns 3, but it cannot
demonstrate that the route was refused.

```sh
if result=$(cd "$d/sender" && ../drill deny Trial1 "$d/mail" 2 "$pin" 2>&1); then
  exit 1
else
  test "$?" -eq 3 || exit 1
fi
test "$result" = "Route denied for T1 and T2. No lookup or payload sent. Attempt 2 remains available." || exit 1
test ! -e "$d/mail" || exit 1
mv "$d/offline" "$d/mail" || exit 1
```

Restart both processes with the original directories and confirmed pin.

```sh
(cd "$d/receiver" && timeout 30 ../drill receive Trial1 "$d/mail" 2 "$pin") &
receiver=$!
sender_exit=0
(cd "$d/sender" && timeout 30 ../drill send Trial1 "$d/mail" 2 "$pin") || sender_exit=$?
receiver_exit=0
wait "$receiver" || receiver_exit=$?
test "$receiver_exit" -eq 0 && test "$sender_exit" -eq 0 || exit 1
printf Trial1 | cmp - "$d/receiver/public/run" || exit 1
```

Both roles check that T1 sends zero payload and T2 sends only index 1.
The receiver rechecks the two copies and renames a prepared directory over
the empty public directory. After both successful exits, open
`receiver/public` by path for `T1.bin`, `T2.bin` and `run` (exact ASCII,
no newline). This exercise makes no claim about power loss, import,
authorization or responsibility. Exit 1 indicates I/O or timeout, 2 usage
and 3 refusal or incomplete exchange. On unexpected failure withhold output,
preserve `$d` and run `inspect` below.

### Inspect an uncertain finish

After both processes stop, use the original receiver directory and the
separately approved run and pin. The mailbox can be offline. If the trial
shell exited, set `d` to the recorded directory and `pin` to the independently
reviewed pin in a new shell. Skip setup and preparation.

```sh
(cd "$d/receiver" && ../drill inspect Trial1 "$pin")
```

Inspection reopens the saved pin and both local plans, checks the ordered
offer against your approval and reads `public`. It writes nothing to disk,
reserves no attempt and sends no messages.

| Exit | Observation |
| --- | --- |
| 0 | Only the matching run marker and both files with the expected lengths and digests are visible. |
| 3 | The diagnostic distinguishes an empty `public` directory (absent) from conflicting evidence, including a partial pair or foreign run. |
| 1 | I/O failure leaves the outcome unknown. |
| 2 | Check the arguments. |

A rename can succeed even if the receiver loses its filesystem return.
A lost peer reply instead leaves the sender unsure what the peer handled.
Local visibility cannot establish peer receipt, application acceptance or
permission to release. Keep the evidence intact. A repeated receive
refuses an occupied `public`. Use a fresh disposable trial to repeat the drill.

## Design proposal for separate machines

Split the binary trial at the point where the sender
asks which pieces remain. Give the sender a request and reply interface.
Give the receiver sole access to its private checkpoint and staged file.
An approved adapter carries messages between them. Neither machine needs
a path on the other, a replica, a shared queue or a particular transport.

## What can be reused today?

- The [endpoint experiment](../link_lab/binary_endpoint_tests.blood)
  keeps the sender and receiver in different directories on one simulated
  filesystem. Each has its own plan and attempt counter. A
  [typed adapter](../link_lab/binary_endpoint_adapter.blood)
  carries status requests, pieces and replies in one process. It assumes
  a trusted peer and fixed permission for the life of the adapter.
- The [binary trial](../link_lab/binary_resume.blood) uses raw bytes.
  Its `cross` function reserves an attempt, reads missing indices, writes
  pieces and calls `binary_status` again to publish. All of that happens
  under one root, including the sender counter. The two invocations
  represent successive runs with the same inputs. Routes are simulated.
  The fixed example uses two exact multiples of 65,536 bytes.
  The local `stage_binary` entry point also handles a short last piece
  for selections from 1 through 5,242,880 bytes. It still shares one root.
- The [piece store](../link_lab/chunks.blood) already checks lengths,
  including a short last piece, and BLAKE3 hashes. `read_chunk` separates
  absence from conflict. `save_chunk` preserves exact duplicates. Extract
  those checks from the UTF-8 plan and 4 MiB limit before sharing them.
  The [offline commands](chunks.md) can carry raw pieces separately,
  but an empty list alone says nothing about a published file.
- The [Iroh sender](../link_lab/iroh_send.blood) already drives
  `send_missing` through `PieceLink.exchange`. The [receiver](../link_lab/iroh_parts.blood)
  handles a query or one piece against an independently prepared store.
  Reuse that division and the ordered index checks. The text plan binds
  endpoint labels to a route. The one-byte index, bounded JSON reply
  and frame hash do not provide a fresh cross-route staging answer.
- The [sender guard](../link_lab/piece_sender.blood) and
  [durable counter](../link_lab/lookup_counter.blood) separate reservation
  from permission and reject stale completions. A completed write says
  nothing about what the other machine still holds.

On one disk, `binary_status` checks the assembled file on retry. It
preserves an exact copy, refuses to replace changed bytes and reports
failure if a previously recorded copy has disappeared. The
[local proof](../CLAIMS.md#binary-transfer-example) assumes one owner
and an intact staging record. A sender on another machine still needs
a fresh answer tied to its own request.

## Smallest proposed interface

Start with one independently approved plan at each end, one serialized
owner per delivery and one outstanding request per attempt. The names
below describe proposed operations. Keep the [route and identity rules](architecture.md)
outside the piece format.

1. **Application — select and authorize.** Retain the frozen input and
   source revision. Persist a fresh random transfer ID before first use,
   even for simultaneous deliveries of identical bytes. Bind it to sender
   and receiver device IDs, purpose, length, whole digest, piece size and
   ordered piece digests. The receiver independently approves this exact
   binding and opens a private slot. Refuse a changed binding under the
   same ID. Never use a digest as a delivery key or a supplied ID as a
   path. An unsolicited query or piece cannot open a slot.
2. **Sender — resume.** Recheck the frozen bytes and current authority.
   Reserve a fresh increasing attempt number in sender-local storage.
   Ask for status first. Accept only a bounded, strictly increasing list
   of in-range missing indices. Send just those slices, checking authority
   before each write. After the last acknowledgement ask again for status.
   Discard the list on interruption. Never infer progress from a local
   send count.
3. **Adapter — exchange.** Carry a bounded `Status` or `Put(index, bytes)`
   request and its reply. Authenticate both directions and bind each
   exchange to the devices, transfer ID, plan digest, attempt, operation
   and fresh request challenge. Bind a piece acknowledgement to its index
   and digest too. Supply verified peer and path evidence independently
   of message fields. Keep credentials and framing inside the adapter.
   Enforce the approved path and confidentiality throughout the exchange.
4. **Receiver — handle.** Check local consent, authenticated binding and
   limits before revealing status or writing. Persist the highest accepted
   attempt per transfer before answering a new attempt's status request.
   Reject older attempts and writes outside the active attempt. On restart
   require a fresh attempt. Validate index, exact length and digest before
   saving a missing piece durably. Acknowledge an exact repeat without
   rewriting it. Preserve conflicts and stop. Only this endpoint reads
   the staging directory or assembles bytes.

Keep 65,536-byte pieces for the first implementation. Validate a positive
bounded length and exactly one hash per piece including a short tail.
Support at least the 80-piece trial. Check both endpoints' size and frame
limits before disclosure. A smaller adapter may decline the attempt.
Never change piece boundaries to fit a new route under the same ID.

## What can a fresh status reply establish?

On each query reopen the approved plan and inspect local storage under
the receiver's serialized ownership. Check any existing whole copy and
prior staging record before treating missing pieces as partial progress.
Distinguish these outcomes.

- **Partial** reports only absent indices after checking every retained
  piece. A corrupt piece is a conflict. An unreadable store is uncertain.
  Neither authorizes replacement.
- **Staged** requires a verified durable whole copy. If all pieces are
  present and no copy has yet been published, assemble in order, check
  whole length and digest, publish privately without replacing another
  file and confirm the directory flush. Reopen and check the actual copy
  before answering. An exact existing copy needs no rewrite. After an
  interrupted flush, repeat durability confirmation before success.
  Save the staging record durably before the first staged reply.
- **Conflict or unknown** blocks confirmation. Preserve a different
  occupant. If a previously staged copy disappears, report the loss.
  Rebuild only under
  explicit recovery authority after checking the pieces. A record alone
  cannot prove current possession. Closed or expired slots reject late
  writes and remain closed across restarts.

After a lost reply the sender records **unknown**. Retire the attempt
and ignore delayed answers. Before lookup on another route, recheck
permission, adapter capabilities and current credential bindings to the
same devices. Start a new attempt under the original transfer ID. A fresh
staged answer ends the retry with zero payload bytes. Without a return
path, leave the outcome unknown until a verified answer comes back.
Staging describes possession at the check. It promises no future retention,
release, import or permission to delete the source. Follow the
[selection and release rules](weftbook.md) separately.

## Reproduce and extend the evidence

For the current [binary tests](../link_lab/binary_resume_tests.blood),
leave `CIRCULATION_LARGE` and `CIRCULATION_SMALL` unset to use generated
bytes. Run `BLOOD_NO_VERDICT_CACHE=1 blood test --engine native -k 'binary resume'`
from the workspace. The large retry sends no pieces and the small retry
sends index 1. This exercises local recovery only.

For the disjoint stores, run
`BLOOD_NO_VERDICT_CACHE=1 blood test --engine native -k 'binary endpoint'`.
After reopening, the receiver refuses a write and status query under the
old attempt. The sender refuses a reused number and can still use the
next number after a denied start. The tests also deny receiver access.
The [bounded proof](../CLAIMS.md#disjoint-binary-endpoints) checks status
isolation for two transfers with identical bytes. In the larger example,
one transfer resumes without sending a piece and the other sends indices
2 through 79. A separate test sends just the three-byte final piece.

Six offline checks narrow what remains to be tested.

- The [wire tests](../link_lab/binary_wire_tests.blood) reject oversized
  requests and replies for another delivery or attempt.
- The [disk restart test](../link_lab/binary_restart_tests.blood) withdraws
  permission in the sender's test adapter after opening a transfer. The
  sender withholds both the last piece and the closing query. A fresh
  approved attempt sends just the three missing bytes.
- The [native restart test](../link_lab/binary_process_tests.blood) exits
  and reopens the stores on Linux. It covers an orderly exit with a lost
  reply. Power loss remains untested.
- The [peer test](../link_lab/binary_peer_tests.blood) runs the two roles
  in separate processes on one host. The drill above uses the same
  mailbox approach for a pair of files.
- The [paired replay](../link_lab/binary_endpoint_adapter_tests.blood)
  switches both endpoints from the CLI mailbox on attempt 1 to an
  in-memory route on attempt 2. Each endpoint keeps its own in-memory
  filesystem across attempts. The test copies the original offer to the
  second route and supplies the same approved run and pin throughout.
  A scripted peer feeds and drains the mailbox one packet at a time.
  The receiver runs both attempts first. The sender then replays the
  receiver’s actual replies and must reproduce every request byte for
  byte, 84 through the mailbox and four through memory. Between attempts
  the sender checks a denial with zero route calls. The approved retry
  sends no T1 payload and only T2 piece 1. Replaying its replies under
  another run with identical plans stops at the T1 open and leaves T2’s
  attempt unused. This deterministic test covers offline substitution.
  The CLI still uses only the mailbox. Concurrent delivery is untested here.
- The [withdrawal drill](../link_lab/binary_withdrawal_tests.blood) keeps
  the real T2 acknowledgement before the CLI would simulate loss. When
  the receiver’s stable write of piece 0 returns in memory, T1 is staged,
  T2 lacks piece 1 and the public directory is empty. The test withdraws
  the old route’s permission before forwarding the acknowledgement. It
  then dispatches a T2 piece 1 request queued while permission still held.
  The permitted control posts both packets (199 and 65,683 bytes). The
  receiver does not consume that extra request.

In the withdrawal case, the route below the test guard records the offer,
84 requests and 83 replies, including T1’s 66-byte empty reply. Neither
direction adds a frame or byte after withdrawal, even when the queued
request runs again after a separate route gets approval. Replaying the
actual replies leaves the sender waiting for the missing T2 answer until
a simulated timeout. The outcome remains unknown. With the original offer
and both retained stores, attempt 2 sends no T1 payload and only T2 piece 1.
The test checks both published files and the run marker. This is a single
offline schedule with simulated permission. It establishes no live
enforcement, recall of packets already sent or power-loss durability.

Only the offer and bound packets travel through the route. Both endpoints
keep their approved pin, plans and attempt counters locally. The sender
keeps the originals. The receiver keeps its pieces and controls publication.

On both the first send and retry, the sender rebuilds the offer from both
originals and compares it with the pinned offer before posting any request.
Each endpoint checks both local plans against the offer and requires the
round number to exceed both saved counters before reserving T1. The receiver
does this before reading the first request. A [plan or counter refusal](../link_lab/binary_resume_identity_tests.blood)
on resume leaves the request queued, sends no reply and spends no receiver
attempt. It cannot undo the remote sender’s reservation or traffic already in flight.

The [receiver retry check](../link_lab/binary_retained_preflight_tests.blood)
uses read-only status for each slot. It checks the plan, staging record,
whole copy and retained pieces, up to 80 pieces for T1 and two for T2.
It never writes or assembles a file on disk. Ordinary gaps such as T2
piece 1 stay resumable. The fixed drill still expects the round 1 schedule
shown above. Each operation rechecks its own evidence. With one owner per
endpoint and stable files, damage present at preflight stops the pair
before either reservation. There is no pair lock or rollback. Later I/O
failures or changes can still leave an attempt spent.

Each offline route supplies local byte limits for both endpoints. Preparation
and each round check the smaller limit for each packet type before posting,
creating slots or reserving an attempt. The offer must fit as encoded, up to
8,192 bytes. The route must also carry a 65,683-byte request and a 779-byte
reply, including the 64-byte offer pin and two-byte transfer ID in each.
These are the mailbox defaults. Even a shorter retry must support the full
pair. The drill never resizes pieces or negotiates limits with a peer.

The [capacity checks](../link_lab/binary_capacity_tests.blood) shorten each
limit by one byte at either endpoint. The paired replay checks that refusal
leaves both counters unchanged and posts nothing, then completes the same
retry with exactly enough room. Route approval remains a separate decision.

The [size checks](../link_lab/binary_route_limit_tests.blood) use a route
that ignores requested read limits. Even with a matching pin, an 8,193-byte
offer leaves both slots absent. A request one byte over the packet limit
leaves the receiver counter unchanged. The sender discards an oversized
reply before interpreting its contents.

**Next experiment.** Run the checks below through two approved adapters,
then repeat on separate machines for each supported adapter. Withdraw
permission during an attempt and observe what crosses the route. The
offline tests cannot establish when a live adapter stops sending.

Generate 80 blocks of 65,536 zero bytes, setting the first byte of block
`i` to `255 - i` for indices 0 through 79. Compare reopened bytes directly
with this fixture and record the payload indices crossing each route.

1. Open A and B concurrently for the same bytes, devices and purpose.
   Interleave A's complete transfer with B's pieces 1 then 0. Drop A's
   staged reply and B's acknowledgement for 0. Restart both endpoints.
   Refuse a third route before lookup. Switch to the second approved
   adapter. Expect A to confirm with zero pieces and unchanged file
   identity. Expect B to send exactly 2 through 79, then confirm its own
   copy. Neither an old A reply nor a fresh A reply addressed to B may
   complete B. Expect zero releases and imports.
2. In separate runs change one byte of A's assembled copy, remove it
   after confirmed staging, or damage B's saved piece 1 before resume.
   Expect no staged answer for the affected transfer, no automatic
   overwrite and no change to the other delivery. Interrupt after the
   final link but before directory confirmation. An exact retry must
   verify that file and finish the flush without a second publication.
3. Append bytes `00 ff 80` to the fixture. Drop the last piece before
   saving it. Expect only index 80 and exactly three payload bytes on
   retry. Reject a changed plan, duplicate or out-of-range missing index,
   wrong peer, retired attempt or revoked permission before the affected
   operation. Compare stores before and after each refusal.
4. For a bounded Blood proof enumerate all subsets of two pieces for
   each of two IDs, with fresh and stale replies. Require exhaustion and
   a proved verdict against the endpoint implementation. Plant two faults
   separately. Keying by digest must fail delivery isolation. Trusting a
   saved receipt without reopening the file must fail the damaged-copy
   test. Keep restart and filesystem fault drills separate from that proof.
