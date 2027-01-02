# Resume one selected binary on a paired stream

Use invented bytes in private, disposable directories with one owner per
store. The sender alone has the frozen source (1 to 5,242,880 bytes).
The receiver alone chooses an absent staging path. Agree independently on
the selection, intended recipient, purpose, route, labels and plan pin.
A pin identifies a plan. It cannot authenticate a peer or grant access.
Staging gives the application no permission to import, release or resolve
anything.

## Set up once

Build the same revision in each workspace after package setup. These
examples assume an existing private /tmp/fern on each machine. The two
directories are unrelated. Keep stderr private and separate from stdout.

```sh
blood --frozen build link_lab.binary_cli.main -o /tmp/fern/binary_cli
```

On the sender, prepare the immutable selection and keep the printed pin.

```sh
pin=$(/tmp/fern/binary_cli resume prepare /tmp/fern/tx /tmp/fern/item.bin parcel1 pad1 desk1)
```

Stop on any failed command. Have the receiver verify and approve the
64 lowercase hexadecimal characters through a trusted independent channel.
Transfer only the exact bytes of `tx/plan` over an authorized setup pipe
ending at the receiver's stdin. Close it at EOF. Do not copy either store
or derive approval from the incoming bytes. With a trusted SSH alias
`desk1`, existing host authentication, a validated pin and explicit approval
to invoke the receiver command, the sender can do this in one operation.

```sh
ssh -T desk1 "/tmp/fern/binary_cli resume init /tmp/fern/rx /tmp/fern/out.bin parcel1 pad1 desk1 $pin" < /tmp/fern/tx/plan
```

## Pair the endpoints

Use one fresh authenticated, confidential, binary-clean full duplex
connection per attempt. Each command's stdout feeds the other's stdin.
A launcher must drain both directions, keep stderr separate, enforce a
deadline and close the peer's input when either side exits. Use no PTY,
banners or output filters. The two endpoint commands are

```sh
/tmp/fern/binary_cli resume stream send /tmp/fern/tx /tmp/fern/item.bin parcel1 pad1 desk1 1 "$pin"
```

```sh
/tmp/fern/binary_cli resume stream receive /tmp/fern/rx /tmp/fern/out.bin parcel1 pad1 desk1 1 "$pin"
```

For example, in a supervised Bash session on the sender, a fresh private
local FIFO can carry the return direction. It stays on the sender. Run
only with the agreed remote command and validated pin. If FIFO creation
fails, neither peer starts. The subshell lets the pipeline finish even
under `bash -e` so it can report both statuses. It returns nonzero if
either peer fails.

```bash
(
  mkfifo -m 600 /tmp/fern/replies-1 || exit 1
  set +e
  /tmp/fern/binary_cli resume stream send /tmp/fern/tx /tmp/fern/item.bin parcel1 pad1 desk1 1 "$pin" < /tmp/fern/replies-1 |
    ssh -T desk1 "/tmp/fern/binary_cli resume stream receive /tmp/fern/rx /tmp/fern/out.bin parcel1 pad1 desk1 1 $pin" > /tmp/fern/replies-1
  statuses=("${PIPESTATUS[@]}")
  printf 'sender %s, ssh %s\n' "${statuses[0]}" "${statuses[1]}"
  [ "${statuses[0]}" = 0 ] && [ "${statuses[1]}" = 0 ]
)
```

A stream carries the existing pin-bound request and reply packets, each
preceded by its unsigned four-byte big-endian byte count. Request and
reply limits are 65,681 and 777 bytes excluding the length word. Only
one request is outstanding. Lengths are checked before reading the body.
The adapter adds no networking, peer discovery, deadline, retry loop or
in-band plan negotiation. A silent peer can block until the launcher
intervenes. The launcher must supply a fresh route and fresh approval.
Keep both stores, counters, source and destination under exclusive local
control. Assume the existing durable-write and hard-link requirements.

## Inspect an uncertain finish

Require two zero exits and verify the exact staged bytes. Exit 1 indicates
I/O or framing failure, 2 usage, and 3 refusal or missing confirmation.
A broken pipe can leave an attempt spent or a destination already staged.
Stop both peers and preserve everything. Each owner must keep exclusive
access to their store and file and keep them stable through inspection
and preflight. Use the original labels and independently reviewed pin.
Run the first command on the sender and the second on the receiver.

```sh
/tmp/fern/binary_cli resume inspect-local send /tmp/fern/tx /tmp/fern/item.bin parcel1 pad1 desk1 "$pin"
/tmp/fern/binary_cli resume inspect-local receive /tmp/fern/rx /tmp/fern/out.bin parcel1 pad1 desk1 "$pin"
```

Each command checks only local evidence and prints the exact decimal
counter with source counts or receiver progress. Neither contacts a peer,
writes files, chooses an attempt or grants permission. Even a local
`staged` result gives no sender confirmation. On any failure, discard
the output and keep both peers stopped for review. A stop marker or
exhausted counter rules out a retry. Never reset a counter.

After two zero exits, compare the values over a trusted channel. For
example, if the sender reads 7 and the receiver reads 3, the owners can
choose 8 because it exceeds both. Check that choice on each side.

```sh
/tmp/fern/binary_cli resume preflight send /tmp/fern/tx /tmp/fern/item.bin parcel1 pad1 desk1 8 "$pin"
/tmp/fern/binary_cli resume preflight receive /tmp/fern/rx /tmp/fern/out.bin parcel1 pad1 desk1 8 "$pin"
```

Stop if either preflight fails. If all pieces are saved but the destination is absent
or unmarked, skip the status exchange and review unfinished staging below.
Otherwise, ask for status before deciding
whether to resend. With fresh approval, have the launcher pair these
two commands on a new stream under the [same safeguards](#pair-the-endpoints).
Run the first on the sender and the second on the receiver. Neither
command sends file bytes. The exchange spends attempt 8.

```sh
/tmp/fern/binary_cli resume stream query /tmp/fern/tx /tmp/fern/item.bin parcel1 pad1 desk1 8 "$pin"
/tmp/fern/binary_cli resume stream answer /tmp/fern/rx /tmp/fern/out.bin parcel1 pad1 desk1 8 "$pin"
```

Pair each status role with its status counterpart. Distinct request and
reply tags reject mixed roles before sending payload or staging a file.
The sender may still spend its attempt. Check both counters before retrying.

- If both exit 0, a lost reply is confirmed and staging is complete.
  Stop without resending. This gives no evidence that an application
  accepted a job or imported the file.
- If both report matching missing indices and exit 3, delivery is
  unfinished. Check both stores again. Only with separate approval on a
  higher attempt (here 9), finish transferring missing pieces on another
  fresh stream (`resume stream send` and `receive`), in a fresh empty
  private mailbox on one host (`resume receive` and `send`), or via
  [`resume receive-file`](parcel_receive.md) from an approved
  `stage-file` UTF-8 envelope (up to 4 MiB with an 8–48 character ID).
- If all pieces are saved on the receiver without a verified `staged`
  marker (`absent` or `unmarked`), delivery staging is unfinished:
  `answer` refuses with exit 3 without reserving the receiver counter
  while `query` may spend the sender counter and exit 1 on EOF. Stop
  both peers and run `inspect-local` on each side again. Compare the
  counters and preflight a higher attempt on both sides. Finish staging
  only with fresh approval for that transfer attempt.
- Exit 3 alone can also mean conflict or frame refusal. On disagreement,
  timeout or an incomplete answer, keep the outcome unknown. Stop and
  review the [status rules](stream_status.md). Never reset counters,
  repeat setup, discard pieces or replace an occupied destination.

## Switch carriers after mailbox staging

A caller can switch from the CLI mailbox (`resume receive` and
`resume send`) to a paired stream on the same prepared stores, frozen
source, bound destination and reviewed `pin`. Stop both peers, preserve
both stores, the destination and the mailbox directory, and run local
`resume preflight send` and `resume preflight receive` for an attempt
higher than both saved counters. Stop on any conflict.

To confirm staging without sending file bytes or rewriting the destination
or staging marker, pair `resume stream query` on the sender with
`resume stream answer` on the receiver over a fresh authenticated,
confidential, binary-clean stream under fresh approval
([stream_status.md](stream_status.md)). Never reset counters, repeat
`prepare` or `init`, or mix status (`query`/`answer`) with transfer
(`send`/`receive`) roles. Require two zero exits before treating staging
as confirmed. If exit 3 reports missing pieces, get fresh approval before
using `resume stream send` and `resume stream receive` on a higher attempt.
Confirming staging grants no permission to release, collect or import.

## Local evidence and limits

From the workspace root, after building the CLI above, run

```sh
BLOOD_NO_VERDICT_CACHE=1 blood --frozen test --engine native link_lab/binary*tests.blood link_lab/stream_tests.blood link_lab/local_inspection_tests.blood --skip-tag desktop
blood --frozen run link_lab.stream_trial.main -- /tmp/fern/binary_cli
```

On Linux with Blood 0.0.28 (#de7e0ab5, store #b6a0044a), the
[relay](stream_trial.blood) ran separate CLI processes in distinct
temporary directories. It checked the frames, exit codes, counters and
saved bytes independently of human-readable messages.

- After a cut inside piece 1 of a 65,539-byte file, both local checks
  passed. On attempt 2 the status reply listed only index 1. Both
  processes exited 3. Piece 0 stayed intact and no destination or
  staging marker appeared. Attempt 3 transferred the remaining three
  bytes. A separate transfer replay on attempt 4 sent no file bytes.
- After the relay withheld the final reply to a completed transfer,
  the receiver exited 0 and the sender exited 1. A fresh status exchange
  on attempt 2 returned an empty list and both processes exited 0.
  The destination and staging marker kept their contents and identities.

Each status exchange carried one request and one reply, with no file
payload or extra frames.

In a separate trial, both processes exited successfully after staging
through a private mailbox on attempt 1. On attempt 2, the paired stream
carried one query and one reply reporting no missing pieces. It carried
no payload or extra frames. Both counters advanced from 1 to 2. The
destination and `rx/staged` marker retained their contents and file
identities. The [focused tests](stream_tests.blood)
cover short reads, invalid sizes, truncation and unchanged state on
refusals.

These observations cover local pipes and a local temporary mailbox only.
The trial ignored the mailbox reports when checking staging. It did not
simulate a lost mailbox reply. These checks establish no OS isolation,
two-host SSH, power-loss recovery or new delivery proof.
The existing [staging assumptions](../CLAIMS.md#single-store-binary-trial)
still apply. Automating route approval, independent setup, supervision
and reconnection remains the caller's responsibility.
