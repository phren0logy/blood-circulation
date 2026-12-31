# Stage a carried UTF-8 envelope into an initialized binary receiver store

Use `resume receive-file` on the receiver to stage missing 64 KiB pieces from
an existing `circulation-link stage-file` UTF-8 envelope into a private store
previously initialized with `resume init`
([offline delivery](../docs/architecture.md#who-checks-before-disclosure),
[recovery and disposal](../docs/architecture.md#recovery-and-disposal),
[weftbook.md](../docs/weftbook.md)). Use invented bytes in private, disposable
directories with one serialized owner per store. Local staging grants no
permission to release, collect, import or resolve conflicts, and leaves the
sender unconfirmed until a separate fresh status exchange.

## Stage missing pieces locally

Both sides agree independently on the selection, transfer `ID` (8 to 48 ASCII
letters, digits, `-` or `_`), distinct `FROM` and `TO` labels (1 to 48 ASCII
letters, digits, `-` or `_`), 64-hex plan `PIN` and 64-hex whole-payload
`DIGEST`. After preparing the sender store (`resume prepare`), writing the
carried envelope (`circulation-link stage-file`) and initializing the receiver
store and bound `DESTINATION` (`resume init`), inspect local receiver readiness
with `resume preflight receive` before supplying an `ATTEMPT` strictly higher
than `STORE/counter`:

```sh
/tmp/parcel-demo/binary_cli resume receive-file /tmp/parcel-demo/rx /tmp/parcel-demo/out.bin parcel-01 pad1 desk1 2 "$PIN" "$DIGEST" < /tmp/parcel-demo/pending.env
```

## Verification order, reservations and exit codes

Before reserving `STORE/counter` or writing any piece, destination or marker,
`resume receive-file`:

1. Runs `check_receiver_ready` on `STORE`, bound `DESTINATION`, labels, `PIN`,
   open checkpoint status, retained pieces, `STORE/staged` and `ATTEMPT`.
2. Checks the independently supplied `DIGEST` against `STORE/plan`, requires
   an 8 to 48 byte transfer `ID`, and requires a payload size of 1 to
   4,194,304 bytes (`OFFLINE_LIMIT`).
3. Bounds standard input to the exact expected `stage-file` envelope byte
   length (`<= 4,194,561` bytes), decodes UTF-8, verifies the canonical header
   and payload digest with `accepted_bytes`, and compares the rebuilt
   `binary_plan` against the exact saved manifest including every piece hash.

After those checks pass, it reserves `ATTEMPT` via `local_binary_status`,
writes only missing piece indices via `local_binary_put`, and links the bound
`DESTINATION` plus `STORE/staged` without replacing existing files. Repeating
on a higher `ATTEMPT` when already staged reserves the new attempt, writes
zero pieces, and creates no duplicate copy. Never reset counters, edit `STORE`
or overwrite an occupied destination.

- **Exit 0:** Verified local staging at bound `DESTINATION` with
  `STORE/staged` recorded; stdout reports supplied piece and payload byte
  counts and notes that the sender remains unconfirmed.
- **Exit 3:** Refused. Readiness, counter, digest, bounded stdin, UTF-8,
  header or manifest piece-hash mismatches stop before reservation with zero
  writes; a post-reservation staging refusal preserves saved pieces and the
  spent counter.
- **Exit 2:** Usage error; standard input is unread and no files change.
- **Exit 1:** I/O error; the attempt may be spent and local staging is
  unknown. Preserve `STORE`, `DESTINATION` and the envelope, and run
  `resume preflight receive` before any approved higher attempt.

## Confirm status to the sender later

Because `receive-file` is local and one-way, `tx/counter` does not advance and
the sender's outcome stays unknown. When an authenticated route is available
under fresh approval, run `resume preflight send` and
`resume preflight receive` for an `ATTEMPT` strictly higher than **both**
saved counters, then pair `resume stream query` with `resume stream answer`
([stream_status.md](stream_status.md)) to check staging with zero payload
bytes. Ordinary send and receive commands may transfer missing pieces.

## Local evidence and limits

Run from the workspace root with `BLOOD_DB` and `BLOOD_TOOLCHAIN` unset:

```sh
BLOOD_JOBS=1 nice -n 19 blood --frozen check
BLOOD_JOBS=1 nice -n 19 blood --frozen lint link_lab/parcel_receive.blood link_lab/parcel_receive_tests.blood link_lab/binary_drill.blood
BLOOD_JOBS=1 BLOOD_NO_VERDICT_CACHE=1 nice -n 19 blood --frozen test --engine native link_lab/parcel_receive_tests.blood --skip-tag desktop
```

Observed on Linux at base `d2a3827` with
`blood 0.0.28 (#de7e0ab5, store vintage #b6a0044a)`. All 3 focused native
tests in [parcel_receive_tests.blood](parcel_receive_tests.blood) passed on
`MemFs` with `Stdio.Capture` and `SplitStream`, covering fresh and sparse
partial recovery across multi-byte UTF-8 piece boundaries, higher-attempt
idempotence with preserved file identities, bounded stdin and unchanged state
across malformed/conflicting/stale/closed inputs, preserved uncertain outcome
after injected mid-staging directory-sync failure (`unmarked` destination
recovered on the next attempt), and zero-payload sender status confirmation on
a higher paired stream attempt. As a negative control, omitting the
pre-reservation rebuilt piece-hash manifest check in
[parcel_receive.blood](parcel_receive.blood) failed the intended
counter-unchanged assertion at `parcel_receive_tests.blood:388`, and restoring
it passed check, zero-finding scoped lint and all 3 focused native tests.

Limits:

- `observed` in-process `MemFs` checks only; establishes no OS process
  isolation, hardware power-loss durability, carrier confidentiality, peer
  authentication or new formal proof.
- Restricted to `circulation-link stage-file` UTF-8 envelopes (`1..=4,194,304`
  payload bytes and `8..=48`-character transfer IDs); non-UTF-8 binaries,
  shorter transfer IDs and payloads above 4 MiB are refused.
- Buffers the bounded envelope in memory before reservation, cannot recall or
  revoke copies on carried media, does not notify the sender, and grants no
  release, collection or application import permission.
