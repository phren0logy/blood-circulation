# Carry one reviewed parcel by file or stream

Keep the exporting application's immutable file and its independently
reviewed BLAKE3 digest. Use the exact bytes, including line endings.
Give each intentional delivery a fresh ID, even for identical content.
Use one trusted owner per private store and disposable invented inputs.

For either route to work, choose nonempty UTF-8 up to 4 MiB, an ID of
8–48 characters and distinct sender and receiver labels of 1–48 characters.
Use ASCII letters, digits, hyphens or underscores. A stream alone can
carry arbitrary bytes up to 5 MiB. Stop before disclosure if the chosen
route cannot carry the file or enforce the approved path and privacy rules.
Never split or re-encode an application export to make it fit.

## Bind the same bytes at both ends

Use separate private directories named `/tmp/parcel-demo` on each machine.
From the repository root, build the CLI at both ends. The sender also
needs `pending_stage` for offline delivery. Stop on any failed command.

```sh
blood --frozen build --offline link_lab.binary_cli.main -o /tmp/parcel-demo/binary_cli
```

On the sender, build the [staging helper](../docs/paired-link.md#stage-from-an-application).

```sh
blood --frozen build --offline link_lab.pending_stage.main -o /tmp/parcel-demo/pending_stage
```

Set `DIGEST` independently at both ends to the 64 lowercase hex digits
for the original file.

On the sender, prepare the selected file once.

```sh
PIN=$(/tmp/parcel-demo/binary_cli resume prepare /tmp/parcel-demo/tx /tmp/parcel-demo/item.bin parcel-01 pad1 desk1 "$DIGEST")
```

The printed `PIN` covers the canonical plan, including the transfer ID,
peer labels, file digest, length and piece hashes. Confirm it separately
through a trusted channel. Neither digest authenticates the peer. Carry
only the authorized plan bytes from `tx/plan` to the receiver as
`incoming.plan`. Keep the private stores local.

```sh
/tmp/parcel-demo/binary_cli resume init /tmp/parcel-demo/rx /tmp/parcel-demo/out.bin parcel-01 pad1 desk1 "$PIN" "$DIGEST" < /tmp/parcel-demo/incoming.plan
```

Both commands reject a malformed digest with exit 2 or a mismatch with
exit 3 before creating a store. The receiver checks the digest declared
by the plan at setup. Actual payload verification comes during staging.

## Choose a route

For a [paired stream](stream.md#pair-the-endpoints), use the same ID,
labels, pin and local paths above. After a lost reply, stop both peers,
preserve the stores and destination, and [check status](stream_status.md)
with fresh approval and a higher attempt. Do not repeat setup.

For an [offline envelope](../docs/paired-link.md#offline-handoff), first
check the stopped sender with exclusive access to its store and frozen
source. Set `MAX_PAYLOAD_BYTES` to the independently approved disclosure
limit in decimal bytes (1 through 4194304). An envelope exposes the
entire file, even if the receiver already has most of it. Allow separately
for the header and storage overhead. This example uses attempt 1 on fresh
stores.

```sh
/tmp/parcel-demo/binary_cli resume preflight envelope /tmp/parcel-demo/tx /tmp/parcel-demo/item.bin parcel-01 pad1 desk1 1 "$PIN" "$DIGEST" "$MAX_PAYLOAD_BYTES"
```

The check needs no receiver. It reads the sender's plan, counter and
source, verifies the reviewed digest and reports the full payload size
on success. It creates no envelope, reserves no attempt and grants no
permission. On failure keep the file unsent and preserve the store.
Exit 2 means invalid arguments, 3 means refusal and 1 means an I/O failure.

Before staging, check both counters and the receiver's progress. Verify
the recipient and obtain explicit approval for the route, protection of
the plaintext medium, labels, original digest, limit and both absolute
paths. Keep the source frozen and the parent directories private and
stable. Choose a fresh pending path. Run both commands together so
`pending_stage` rechecks the limit and digest only if preflight succeeds.

```sh
/tmp/parcel-demo/binary_cli resume preflight envelope /tmp/parcel-demo/tx /tmp/parcel-demo/item.bin parcel-01 pad1 desk1 1 "$PIN" "$DIGEST" "$MAX_PAYLOAD_BYTES" &&
/tmp/parcel-demo/pending_stage parcel-01 pad1 desk1 "$DIGEST" "$MAX_PAYLOAD_BYTES" /tmp/parcel-demo/item.bin /tmp/parcel-demo/pending.env
```

Require both commands to succeed. If staging fails or its outcome is
unknown, leave any draft in place and [inspect it](../docs/paired-link.md#inspect-an-interrupted-draft).
Do not carry or receive it. Carry only a newly staged, approved envelope
to the initialized receiver. Use
[`resume receive-file`](parcel_receive.md) with the same reviewed digest
and plan pin to fill missing pieces in the stream checkpoint.
Creating the envelope leaves remote staging unknown. Never infer release,
collection or import from staging. The receiving application must verify
the original file digest and decide whether to accept the exact file.

## Finish an interrupted stream by file

Use the [offline simulated stream](../docs/i2p.md#offline-parcel-and-status-exercise)
on one host. During setup, before leaving the repository root, also build
the envelope tool into the same private directory.

```sh
blood --frozen build --offline link_lab.pending_stage.main -o "$work/pending_stage"
```

With the invented labels and bytes from that exercise, follow the
[interrupted piece drill](../docs/i2p.md#restart-after-a-piece-is-cut-short)
through the local checks for attempt 2. Stop there, before restarting
the stream. Expect only index 1 missing and no destination. Keep both
stores, the original file and the reviewed pin and digest.

At the sender, try the three-byte limit in this drill. Expect exit 3,
empty stdout and no envelope. The receiver needs only three bytes,
while the envelope would expose 65,539. Stop if that exceeds the actual
limit. Never raise the limit just to pass the check.

```sh
./cli resume preflight envelope pad/tx "$PWD/pad/item" cedar724 pad desk 2 "$pin" "$digest" 3
```

Never switch routes automatically. Continue only with explicit approval
to carry the **entire plaintext file** offline. Verify the recipient,
protected medium, labels, original digest, 65,539-byte limit and both
absolute paths. Confirm the pending path is fresh and obtain independent
receiver approval for attempt 2.
Run the block together so a refusal stops the next step.

```sh
./cli resume preflight envelope pad/tx "$PWD/pad/item" cedar724 pad desk 2 "$pin" "$digest" 65539 &&
./pending_stage cedar724 pad desk "$digest" 65539 "$PWD/pad/item" "$PWD/pending.env" &&
./cli resume receive-file desk/rx desk/out cedar724 pad desk 2 "$pin" "$digest" <"$PWD/pending.env" &&
cmp pad/item desk/out
```

Stop on any failure. Never feed an existing draft to the receiver after
failed staging. Expect preflight to report 65,539 payload bytes and the
receiver to report one piece and three payload bytes written. The verified
first piece stays in place. Only the receiver spent attempt 2. The sender
still lacks confirmation.

For a separate status check, inspect both stores with a higher attempt.

```sh
./cli resume preflight send pad/tx pad/item cedar724 pad desk 3 "$pin" &&
./cli resume preflight receive-json desk/rx desk/out cedar724 pad desk 3 "$pin"
```

Expect a staged destination and no missing pieces. Confirm the return
route and both simulated endpoints independently again. Stop on a
changed binding or missing approval. Without a trusted return path,
leave the outcome unknown at the sender.

```sh
./carrier "$PWD/cli" query pad/tx pad/item desk/rx desk/out cedar724 pad desk 3 "$pin" "$approved" "$observed"
```

Expect exit 0 with zero payload bytes sent. This confirms staging only.
It says nothing about application acceptance or retention.

## Where a route change stops

[Iroh](../docs/iroh.md) derives labels from endpoint IDs and the route.
Direct and relay plans for identical bytes have different pins. Review a
new binding separately. A path sample cannot enforce a direct-only policy
throughout transfer. A piece report does not prove a released file exists.

The offline simulation runs local processes over pipes. Invented labels
cannot authenticate devices. The separate [SAM probe](../docs/i2p.md#fixed-frame-sam-probe)
checks only its fixed 64 KiB fixture. Live I2P remains unavailable for
caller parcels. A short read with EOF shows an interruption. A lost
reply after writing leaves the outcome unknown. Neither is a durable receipt.
