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
only with the agreed remote command and validated pin. Check both statuses
immediately, in sender then SSH order.

```sh
mkfifo -m 600 /tmp/fern/replies-1
/tmp/fern/binary_cli resume stream send /tmp/fern/tx /tmp/fern/item.bin parcel1 pad1 desk1 1 "$pin" < /tmp/fern/replies-1 |
  ssh -T desk1 "/tmp/fern/binary_cli resume stream receive /tmp/fern/rx /tmp/fern/out.bin parcel1 pad1 desk1 1 $pin" > /tmp/fern/replies-1
printf 'sender %s, ssh %s\n' "${PIPESTATUS[@]}"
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
Stop both peers, preserve everything and inspect both sides locally.
Use an attempt higher than both saved counters. For example, after 1 run
the first command on the sender and the second on the receiver.

```sh
/tmp/fern/binary_cli resume preflight send /tmp/fern/tx /tmp/fern/item.bin parcel1 pad1 desk1 2 "$pin"
/tmp/fern/binary_cli resume preflight receive /tmp/fern/rx /tmp/fern/out.bin parcel1 pad1 desk1 2 "$pin"
```

Stop on a conflict. After approval, repeat the paired commands with
attempt 2 and a fresh connection (and fresh FIFO if used). Never reset
counters, repeat setup, discard pieces or replace an occupied destination.
The receiver reports missing indices. A matching staged copy can confirm
again without sending payload.

## Switch carriers after mailbox staging

A caller can switch from the CLI mailbox (`resume receive` and
`resume send`) to a paired stream on the same prepared stores, frozen
source, bound destination and reviewed `pin`. Stop both peers, preserve
both stores, the destination and the mailbox directory, and run local
`resume preflight send` and `resume preflight receive` for an attempt
higher than both saved counters. Stop on any conflict.

To confirm staging without sending file bytes or touching the destination
or staging marker, pair `resume stream query` on the sender with
`resume stream answer` on the receiver over a fresh authenticated,
confidential, binary-clean stream under fresh approval
([stream_status.md](stream_status.md)). Never reset counters, repeat
`prepare` or `init`, or mix status (`query`/`answer`) with transfer
(`send`/`receive`) roles. Require two zero exits before treating staging
as confirmed; exit 3 with missing pieces requires fresh approval and a
higher attempt with `resume stream send` and `resume stream receive`.
Confirming staging grants no permission to release, collect or import.

## Local evidence and limits

From the workspace root, after building the CLI above, run

```sh
BLOOD_NO_VERDICT_CACHE=1 blood --frozen test --engine native link_lab/binary*tests.blood link_lab/stream_tests.blood --skip-tag desktop
blood --frozen run link_lab.stream_trial.main -- /tmp/fern/binary_cli
```

Observed on Linux with Blood 0.0.28 (#de7e0ab5, store #b6a0044a) on
the change based on 2a65419.
The [relay](stream_trial.blood) ran separate CLI processes in distinct
temporary directories, checking wire-reported missing piece indices,
payload counts, closing replies, no extra frames, exit codes with
drained stderr, retained piece and destination files, unchanged file
identity, and exact bytes without gating on terminal status text. It
exercised a 65,539-byte transfer, a cut inside piece 1 after
acknowledging piece 0, local receive preflight, a three-byte retry, a
lost final answer after staging, zero-payload confirmation with
unchanged file identity, and a carrier switch from a local private
mailbox (`resume receive` then `resume send`, attempt 1, disregarding
mailbox reports for the status decision) to a fresh paired stream
(`resume stream query` and `resume stream answer`, attempt 2) with one
opening, one empty-missing reply, zero payload, no extra frames,
unchanged destination and `rx/staged` marker identities and exact bytes,
and both counters advanced from 1 to 2. The [focused tests](stream_tests.blood)
cover short reads, invalid sizes, truncation and unchanged state on
refusals.

These observations cover local pipes and a local temporary mailbox only.
The carrier-switch trial disregards mailbox reports rather than injecting
mailbox reply loss, so it does not claim actual mailbox reply loss. They
provide no OS isolation, two-host SSH, power-loss or new delivery proof.
The existing [staging assumptions](../CLAIMS.md#single-store-binary-trial)
still apply. Automating route approval, independent setup, supervision
and reconnection remains the caller's responsibility.
