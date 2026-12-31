# Resume an opaque file between two machines

**Design proposal.** Split the binary trial at the point where the sender
asks which pieces remain. Give the sender a request and reply interface.
Give the receiver sole access to its private checkpoint and staged file.
An approved adapter carries messages between them. Neither machine needs
a path on the other, a replica, a shared queue or a particular transport.

## What can be reused today?

- The [endpoint experiment](../link_lab/binary_endpoint_tests.blood)
  keeps the sender and receiver in different directories on one simulated
  filesystem. Each has its own plan and attempt counter. A
  [typed adapter](../link_lab/binary_endpoint_adapter_tests.blood)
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

**Next experiment.** Repeat the following checks with encoded messages
through two approved test adapters, then on separate machines for each
supported adapter. In particular, change permission during an attempt.
The in-process checks above cannot establish that a real adapter stops
using a revoked route.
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
