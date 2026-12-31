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

Use the [stream setup](stream.md#set-up-once) to build the CLI. These
examples use separate private directories named `/tmp/parcel-demo` on
each machine. Stop on any failed command. Set `DIGEST` independently at
both ends to the 64 lowercase hex digits for the original file.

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

For an [offline envelope](../docs/paired-link.md#offline-handoff), verify
the recipient and approve protection for the plaintext medium first.
Keep the same ID, labels and reviewed digest. Use a fresh absolute path.

```sh
circulation-link stage-file parcel-01 pad1 desk1 "$DIGEST" /tmp/parcel-demo/pending.env < /tmp/parcel-demo/item.bin
```

Carry only the approved envelope to the initialized receiver. Use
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
blood --frozen build --offline link_lab.main -o "$work/link"
```

With the invented labels and bytes from that exercise, follow the
[interrupted piece drill](../docs/i2p.md#restart-after-a-piece-is-cut-short)
through the local checks for attempt 2. Stop there, before restarting
the stream. Expect only index 1 missing and no destination. Keep both
stores, the original file and the reviewed pin and digest.

Switch only with separate approval for the recipient, route and
exposure of the **entire plaintext file**. The envelope carries all
65,539 payload bytes, even though the receiver needs just three.
If that disclosure is unacceptable, stop. Never switch automatically.

```sh
./link stage-file cedar724 pad desk "$digest" "$PWD/pending.env" <pad/item
./cli resume receive-file desk/rx desk/out cedar724 pad desk 2 "$pin" "$digest" <pending.env
cmp pad/item desk/out
```

Stop on any failure. The receiver should report one piece and three
payload bytes written. The verified first piece stays in place. Only
the receiver spent attempt 2. The sender still lacks confirmation.

For a separate status check, inspect both stores with a higher attempt.

```sh
./cli resume preflight send pad/tx pad/item cedar724 pad desk 3 "$pin"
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
