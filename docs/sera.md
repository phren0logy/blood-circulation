# Sera reconciliation encoding experiment

Keep `std.json` for reconciliation. MessagePack saved 36 bytes on a
200-byte range request, but only 33 bytes on a 4,236-byte exact probe.
The latter still carries the full snapshot. Neither format fits the
current UTF-8 frame reader. These measurements alone do not justify a
second wire protocol.

## Measured request bodies

The [Blood tests](../lab/sera/probe/wire_tests.blood) encode and decode
each fixture with all three codecs, compare every field and assert byte
lengths. Add four bytes for the big-endian length prefix. The
[frame limit](../workflow/frame.blood) applies to the body alone.

| Fixture | std.json | Sera CBOR | Sera MessagePack |
| --- | ---: | ---: | ---: |
| Range, query 1 | 200 | 166 | 164 |
| Range, query u64 maximum | 219 | 174 | 172 |
| Exact, 1 text byte | 141 | 107 | 107 |
| Exact, 4,096 text bytes | 4,236 | 4,203 | 4,203 |
| Exact, 65,396 text bytes | 65,536 | 65,503 | 65,503 |
| Exact, 65,397 text bytes | 65,537 | 65,504 | 65,504 |
| Exact, 65,429 text bytes | 65,569 | 65,536 | 65,536 |
| Exact, 65,430 text bytes | 65,570 | 65,537 | 65,537 |

The isolated fixtures mirror [Summary](../reconcile/summary.blood),
[Span](../ranges.blood) and [Probe](../workflow/probe.blood). Route 1 to 2
uses a 64-entry range with a synthetic 64-character hex digest, or query
1 with a single-entry JSON snapshot containing repeated ASCII x. Field names
and nested text stay fixed. Escapes, integer widths and different bodies
can change the savings. These are request samples only. They measure
neither planner traffic nor CPU, memory, replies or operation membership.

## Limits and decision

The tests deliberately round-trip oversized bodies outside the transport.
Both binary decoders reject a truncated probe and an appended zero. Both
also accept a wider encoding of integer 1 (CBOR `18 01`, MessagePack
`cc 01`) and emit a single byte when re-encoding. Denying unknown fields
does not establish canonical identity.

Any future trial needs byte-oriented framing with the same 1–65,536 byte
gate before decoding, exact consumption and canonical re-encoding checks,
plus the existing route, query and reply checks. Bound decoder resources
separately because Sera builds an intermediate token list. Exercise duplicate
keys, nesting, declared lengths and the actual planner before adoption.
No reconciliation or persistence guarantee changes here.

## Reproduce

From the repository root, use a disposable workspace. The
[MIT upstream revision](https://github.com/m-srk/sera/tree/17468086afddec3f8773b970d2172773130ef0de)
declares Blood 0.0.25. The lab uses the current default with only the three
capability-free Sera packages. Its [lockfile](../lab/sera/package.lock)
pins Blood’s first-party cbor and msgpack packages. The detached checkout
pins Sera separately.

```sh
work=$(mktemp -d)
cp -R lab/sera/. "$work/"
cp "$work/package.lock" "$work/expected.lock"
cd "$work"
git clone https://github.com/m-srk/sera upstream
git -C upstream checkout --detach 17468086afddec3f8773b970d2172773130ef0de
blood pkg fetch && cmp expected.lock package.lock || exit 1
blood pkg fetch --frozen
blood pkg fetch --offline --frozen
blood check
blood lint probe
blood test probe --skip-tag desktop
```

To repeat with another codec, keep the fixture values and JSON assertions,
replace the Sera derives and codec calls in the probe, and update only the
lab dependencies. Discard the temporary workspace after use. No upstream
source or format becomes part of blood-circulation’s durable data.
