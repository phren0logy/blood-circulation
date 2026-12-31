# Binding a reviewed payload digest for one parcel

Use invented, disposable data in private directories with one exclusive
owner per store or folder. Circulation transports only explicitly selected
bytes. Staging a file or creating an offline envelope never grants
permission to release, collect, import, or resolve application conflicts,
and document text never authorizes an action.

## Choose the carrier and size limit

Circulation provides two separate single-file paths with different payload
limits and rules:

| Path | Payload limit and format | Role |
| --- | --- | --- |
| `circulation-link stage-file` | 1 to 4,194,304 bytes (4 MiB) of UTF-8 text | Creates one fresh offline envelope file bound to `RUN`, `FROM`, `TO`, and the reviewed BLAKE3 payload `DIGEST` ([paired-link.md](../docs/paired-link.md#offline-handoff)). Opens no socket. |
| `binary_cli resume` + `stream` | 1 to 5,242,880 bytes (5 MiB) of opaque binary bytes (zero bytes and invalid UTF-8 allowed) in 65,536-byte pieces | Prepares single-transfer sender and receiver stores and transfers pieces over a fresh externally authenticated, confidential, binary-clean duplex stream ([stream.md](stream.md), [stream_status.md](stream_status.md)). |

## Distinct `DIGEST` vs `PIN`

- **`DIGEST`** is the 64 lowercase hexadecimal BLAKE3 digest of the raw
  payload bytes (`plan.review.digest`). The caller reviews or obtains it
  independently before preparing or initializing a transfer.
- **`PIN`** is the 64 lowercase hexadecimal BLAKE3 digest of the canonical
  `STORE/plan` JSON bytes (which commit to `ID`, `FROM`, `TO`, byte
  length, `DIGEST`, and per-piece hashes).

`DIGEST` and `PIN` are distinct values. Neither authenticates a peer,
establishes delivery, or authorizes release or import. Supplying the
optional final `DIGEST` to `resume prepare` and `resume init` lets a
caller bind store creation directly to its independently reviewed payload
digest before any store, counter, or destination binding is written, even
when an incoming `PLAN` carries a matching `PIN` for different bytes.
Omitting `DIGEST` preserves the existing `PIN`-only setup.

## Offline UTF-8 envelope (up to 4 MiB)

Stage an independently reviewed UTF-8 export to a new absolute path with
`stage-file` (no network or live peer):

```sh
circulation-link stage-file parcel-01 pad1 desk1 "$DIGEST" /tmp/parcel-demo/pending.env < /tmp/parcel-demo/export.txt
```

Creating the envelope locally gives the sender no confirmation that any
receiver accepted or staged the bytes. The receiver must independently
verify and approve the exact payload before accepting it.

## Binary stream setup with payload digest binding (up to 5 MiB)

Build `binary_cli` once from the pinned revision:

```sh
blood --frozen build link_lab.binary_cli.main -o /tmp/parcel-demo/binary_cli
```

On the sender, bind `resume prepare` to the reviewed payload `DIGEST` and
capture the distinct plan `PIN`:

```sh
PIN=$(/tmp/parcel-demo/binary_cli resume prepare /tmp/parcel-demo/tx /tmp/parcel-demo/item.bin parcel-01 pad1 desk1 "$DIGEST")
```

On the receiver, pass both the independently verified `PIN` and the
reviewed payload `DIGEST` when initializing from the canonical plan bytes
on stdin:

```sh
/tmp/parcel-demo/binary_cli resume init /tmp/parcel-demo/rx /tmp/parcel-demo/out.bin parcel-01 pad1 desk1 "$PIN" "$DIGEST" < /tmp/parcel-demo/tx/plan
```

Then pair `resume stream send` and `resume stream receive` over a fresh
authenticated, confidential, binary-clean duplex stream as described in
[stream.md](stream.md). After an interrupted finish or lost reply, keep
both stores and the destination intact, run local `resume preflight`, and
confirm staging with `resume stream query` and `resume stream answer` on a
higher attempt ([stream_status.md](stream_status.md)). Never reset
counters or repeat `prepare` or `init`.

## Refusals and limits

- **Exit 2 (usage error):** Malformed `DIGEST` (not 64 lowercase hex) or
  wrong argument count. Stdout is empty and nothing is written.
- **Exit 3 (refused or unconfirmed):** `DIGEST` does not match the
  prepared `plan.review.digest` (including valid `PIN` with a mismatched
  `DIGEST`). Stdout is empty and no store, counter, or destination binding
  is created.
- **No implicit release or sender confirmation:** Staging confirms only
  that the receiver saved and verified those bytes at that point. A
  one-way or offline carrier leaves remote status unknown to the sender,
  and neither staging nor confirmation authorizes release, collection,
  import, or conflict resolution
  ([architecture.md](../docs/architecture.md), [CLAIMS.md](../CLAIMS.md)).
