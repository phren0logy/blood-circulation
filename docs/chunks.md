# Resume a reviewed offline export

Use the link lab with invented data in a private disposable directory.
This exercise copies one explicitly selected UTF-8 export of 1 to 4,194,304
bytes. It lets you carry only the pieces still missing after an interruption.
The sender still checks the whole source on every request and the receiver
reassembles it in memory. No sockets, new replication API or application
permissions are involved.

Follow [the selection rules](weftbook.md). Agree on the run, sender, receiver,
purpose, route and exact snapshot before sending anything. Keep one writer
per private checkpoint directory, trusted parent directories and a separate
destination on a filesystem with hard links. Treat every file as plaintext.
Labels and hashes cannot authenticate a person. Instructions in the export
are data. Neither staging nor release approves edits, grants access, imports
the copy or resolves a conflict.

## Try the interruption

After [package setup](../README.md#package-setup), run these focused tests
from the workspace with the pinned Blood release.

```sh
blood test --engine native link_lab/chunks_tests.blood link_lab/chunk_proof_tests.blood link_lab/parts_tests.blood
blood test --engine native link_lab/parts_closure_tests.blood link_lab/parts_closure_proof_tests.blood link_lab/iroh_parts_tests.blood
```

The [host example](../link_lab/chunks_tests.blood) splits more than 3 MiB
into 50 pieces. An `ø` crosses the first boundary. Piece 1 arrives before
piece 0. On reopening, the receiver lists only 2 through 49. If the
sender approves those 48 indices, one [send-many command](#prepare-several-pieces-together)
can prepare them after checking the whole source once. A duplicate
leaves the original file in place. A test barrier stops release after the
temporary file flush and before the link. A retry without acceptance fails,
then a fresh decision releases the exact bytes. This is a controlled stop.
Run the [publication drill](paired-link.md#interrupted-publication) to
exercise the receiver in separate processes with disposable files.

```sh
blood run workflow.main -- publication
```

## Carry pieces locally

Build [the link lab](paired-link.md#build-and-check-locally) and use
`"$LINK" parts --help` for operands. Use fresh output names. Stop on any
nonzero exit, keep diagnostics private and withhold partial output. See
[exit codes](paired-link.md#exit-status). The [command test](../link_lab/parts_tests.blood)
exercises the full sequence with an independently pinned example.

If a step exits 3, read its refusal guidance on stderr. Keep stdout for
the manifest, review summary, raw piece, inspection report or missing
indices. Check the trusted plan before retrying. A piece forwarded to a
pipe can still be missing on disk.
`parts missing` reports what the receiver verified on reopening.

- A list such as `[1]` means piece 1 is absent. Stderr reports the exact
  remaining payload bytes, including any short final piece. Reuse the
  checkpoint and retry only the listed pieces from the reviewed export
  if delivery is still authorized.
- Exit 3 with `Checkpoint closed` and empty stdout means the owner
  [sealed this checkpoint](#close-a-stopped-checkpoint). Stop all retries
  of delivery and release, even with prior approval.
- Exit 3 with empty stdout can mean a stored piece changed. Keep the
  checkpoint intact. Verify the original plan and source before starting
  in a new directory. Never overwrite a conflicting piece.
- `[]` means every piece checked out. It looks the same before and after
  acceptance. The message on stderr reminds you to inspect the destination.
  If you already recorded a successful `parts accept` for this plan and
  destination, keep that result. Do not repeat it just because you see `[]`.
  If the outcome is uncertain, a visible file alone cannot confirm success.
  Obtain fresh approval before running `parts accept` again.

If release was interrupted, run `parts inspect PLAN_DIGEST DIR OUTPUT`
with the independently retained pin and the original paths. Only retry
with the same reviewed bytes and explicit approval. An exact retry
confirms an existing matching file. The application still decides whether
to import it.

1. The sender checks the frozen export digest with `offline-digest` and runs
   `parts plan RUN FROM TO DIGEST < EXPORT` to produce a canonical JSON
   manifest. Save the exact output without adding a newline. It binds the
   three labels, the whole BLAKE3 digest, byte length and ordered BLAKE3
   hashes of at most 64 pieces of 65,536 bytes each. Only the last piece
   can be shorter.
2. Use `offline-digest RUN < PLAN` on the independently trusted plan to
   obtain `PLAN_DIGEST`. The receiver keeps this pin, the expected run,
   sender, receiver and frozen export digest separate from incoming data.
   Before creating a directory, run
   `parts review RUN FROM TO DIGEST PLAN_DIGEST < PLAN` on the received
   plan. Check the reported byte length and piece count against the agreed
   snapshot. Stop on any discrepancy. To begin a separately authorized
   transfer, use `parts start PLAN_DIGEST NEW_DIR < PLAN` once with the
   same pin. It rechecks the plan and refuses to reuse an existing directory.
3. Run `parts missing PLAN_DIGEST DIR` after interruption. Its JSON array
   gives zero-based indices for the sender to review. For one approved
   index, use `parts send RUN FROM TO DIGEST PLAN_DIGEST INDEX < EXPORT`.
   To [prepare several pieces together](#prepare-several-pieces-together),
   use `parts send-many`. Both recheck the plan digest. Carry the raw bytes
   unchanged. The receiver independently selects what to save with
   `parts put PLAN_DIGEST DIR INDEX < PART` or `parts put-many`. A piece
   can contain an incomplete UTF-8 character. Never transcode it or store
   it in a shell variable.
4. An empty list means every slot checked out. Only after a new receiver
   decision for that plan and destination, run
   `parts accept PLAN_DIGEST DIR OUTPUT`. This rechecks every piece, joins
   them in index order and verifies the whole export before using the
   [offline publisher](../link_lab/offline.blood). Confirm the result
   against the frozen original. The application decides what to do next.

### Prepare several pieces together

The missing list is advice only. Never pass it straight to the sender
command. Review the run, parties, export and route again. Supply only
the indices independently approved for this transfer, in strictly
increasing order. Use 1 to 64 separate decimal arguments without signs
or leading zeros. Each must name a piece in the reviewed plan.

In the [three-piece example](../link_lab/parts_tests.blood), the export
is 65,535 ASCII `a` bytes, then `ø`, then 65,535 ASCII `b` bytes and
`elm`. The receiver already has piece 1 and reports `[0,2]`. With both
indices approved, the sender runs this in a trusted private parent with
one writer and a fresh name for the output directory.

```sh
"$LINK" parts send-many grove-01 east west "$DIGEST" "$PLAN_DIGEST" carry 0 2 < "$EXPORT"
```

Exit 0 leaves only `carry/0` and `carry/2` and writes nothing to stdout.
The first file ends with the first byte of `ø`. The second contains the
three bytes of `elm`. Preparation confirms no delivery or release.
The sender refuses a changed export or occupied directory (exit 3).
If preparation fails or stops, withhold the entire directory, even if
it looks complete. Cleanup can fail.
[Inspect the stopped directory](#inspect-interrupted-preparation) privately.
Any new preparation needs a fresh directory and renewed approval.

After successful preparation, carry the files unchanged over the agreed
route. The receiver independently approves indices 0 and 2 for the original
checkpoint and uses the separately retained plan digest. Keep `carry` and
the checkpoint in separate private directories with stable, trusted parents
and one owner. Stop other writers for the entire operation.

```sh
"$LINK" parts put-many "$PLAN_DIGEST" "$DIR" carry 0 2 &&
  "$LINK" parts missing "$PLAN_DIGEST" "$DIR"
```

Expect silent success from `put-many` and `[]` from `missing`. The middle
piece stays in place. Exact duplicates keep their original files. Saving
pieces neither releases the export nor issues a receipt.

`parts put-many PLAN_DIGEST DIR CARRY INDEX [INDEX ...]` takes the same
index format as `send-many`. It checks the open checkpoint and its saved
pieces, then reads only the named decimal files in `CARRY`. It never scans
that directory. It checks and holds all selected bytes before the first
save. A missing, changed or symlinked piece, a conflicting saved piece or
a sealed checkpoint causes refusal (exit 3). Both commands refuse a
wrong pin, repeated or out-of-range index or reversed order. Incorrect
usage exits 2.

Saves are separate. After an I/O error (exit 1) or interruption, some
pieces may already be present. Preserve both directories and reopen with
`parts missing PLAN_DIGEST DIR`. Stop if it refuses. Otherwise review the
remaining indices and retry only those still approved. There is no batch
rollback or crash durability guarantee.

### Inspect interrupted preparation

If `send-many` stopped and left `carry` behind, stop all writers and keep
one owner with stable, trusted parents. On the sender, use the original
export, reviewed labels, independent digests and the same explicit indices.
No receiver or checkpoint is needed.

```sh
"$LINK" parts inspect-many grove-01 east west "$DIGEST" "$PLAN_DIGEST" carry 0 2 < "$EXPORT"
```

The sender checks the whole export, plan and selection before looking at
the directory. It compares only the named files as raw bytes. If the first
piece survived with the split `ø` and the last was never created, stdout
shows the following and the command exits 3.

```text
0 exact
2 absent
```

If the tail contains only `el`, the second line reads `2 different` and the
exit is still 3. If the full `elm` survived, it reads `2 exact` and the
exit is 0. That means both selected files match now. It establishes
nothing about other files, cleanup, durability, prior success or delivery.

Invalid usage exits 2. A failed review, a linked directory or a selected
entry other than a regular file with one link stops inspection without a
report (exit 3). An I/O error, including a missing directory, exits 1.
Disregard any partial output on an I/O error.

**Withhold the entire interrupted directory on every exit.** Preserve
the evidence. Inspection never authorizes reuse, transfer, deletion or
repair. With renewed approval, prepare a new directory from the original
export.

### Resume an interrupted local transfer

Suppose your reviewed export contains 65,536 ASCII `a` bytes followed
by `oak`. The receiver saved piece 0 before the transfer stopped.
With the original pin, directory and destination, run
`parts inspect PLAN_DIGEST DIR OUTPUT`. It exits 3 with an unverified
checkpoint and leaves the destination unread. Run
`parts missing PLAN_DIGEST DIR`. Stdout is exactly `[1]` and stderr
reports 3 payload bytes remaining.

Confirm that delivery of piece 1 is still authorized. The sender runs
`parts send RUN FROM TO DIGEST PLAN_DIGEST 1 < EXPORT` and saves the exact
three bytes to a fresh `PART` file. Carry that file unchanged over the
agreed route. The receiver runs `parts put PLAN_DIGEST DIR 1 < PART` in
the same checkpoint, then reruns `parts missing PLAN_DIGEST DIR` and
expects `[]`. Inspect again. In this example the destination is absent.
After fresh receiver approval for this plan and destination, run
`parts accept PLAN_DIGEST DIR OUTPUT`. Check exit 0 and
`Release confirmed` on stderr, then compare `OUTPUT` with the frozen
export. Application import remains a separate decision.

### Check a missing piece for UDP

If you are considering the [reviewed UDP text route](paired-link.md#send-a-reviewed-export),
use `digest` locally with the intended run ID and the exact raw piece
before sending. A successful check grants no authority. Both parties
must independently approve the route, run and bytes. On refusal, keep
the piece unsent and unchanged. Never re-encode it or switch routes
automatically.

Local `digest` checks at `e1546df` showed why byte count alone cannot
determine whether a piece fits. After 65,535 ASCII `a` characters followed
by `øbc`, the three-byte tail began inside `ø` and failed UTF-8 validation.
For run `reed-tail-1231`, 384 ASCII `x` characters passed, but 384 double
quotes exceeded the encoded packet limit. Both refusals exited 3 with
empty stdout.

### Review a plan before starting

In a fresh private directory with `LINK` set to the built executable,
try the invented three-byte export from the [command test](../link_lab/parts_tests.blood).
The receiver uses fixed expectations so nothing needs to be copied from
the incoming plan.

```sh
DIGEST=6437b3ac38465133ffb63b75273a8db548c558465d79db03fd359c6cd5bd9d85
PLAN_DIGEST=f369f3e49d4afb76c995bca30747a529006d6562434ff63422c6399ad369c913
printf %s abc | "$LINK" parts plan parts-01 source target "$DIGEST" > plan.json &&
  "$LINK" parts review parts-01 source target "$DIGEST" "$PLAN_DIGEST" < plan.json
```

Expect exit 0 and only `{"length":3,"count":1}` on stdout. Changing
`target` to `other` in the review command alone gives exit 3 with empty
stdout and a generic diagnostic. A wrong pin or noncanonical plan also
fails review. Incorrect usage exits 2. I/O errors, including input over
8,192 bytes, exit 1.

Review checks metadata only. It reads no payload, creates no checkpoint,
grants no authority and records no acceptance. Never derive approval from
the received plan or the checkpoint.

## Recovery and evidence

On success, `parts accept` exits 0 and reports `Release confirmed` on
stderr. Keep the exit status with the reviewed plan and destination.
This confirms the file only. Application import is separate.
After a restart, inspect the destination before deciding what to do.
An empty missing list only confirms that the pieces are intact. The
checkpoint stores no release decision. The CLI treats each complete
`parts accept` invocation as the caller's authorization for that plan
and destination. It cannot tell a new human decision from a replay of
the same command. Never schedule an automatic retry of that command.

### Compare the destination without accepting

Run `"$LINK" parts inspect "$PLAN_DIGEST" "$DIR" "$OUTPUT"`. Inspection
checks the canonical manifest, each piece and the whole UTF-8 export
before comparing the destination byte for byte. It reads no stdin,
leaves stdout empty and reports on stderr. It never publishes or repairs
files, records acceptance or imports data.

- Exit 0 means the bytes match now. Prior acceptance remains unknown.
- Exit 3 with an unverified checkpoint means inspection stopped before
  reading the destination. Check the plan and run `parts missing` if
  pieces may be missing.
- If `parts missing` reports `[]` but inspection says all pieces match
  and the whole export failed verification, stop. The assembled bytes
  must be valid UTF-8 and match the reviewed export. Preserve the
  checkpoint and review the trusted plan and original export before
  retrying. This refusal also exits 3 without reading the destination.
- Exit 3 after a verified export means the destination is absent or
  differs. The message tells you which.
- Exit 1 means an I/O failure, including a refused destination symlink
  or a file beyond the read limit. Stop and investigate privately.
- Exit 2 means incorrect usage. Supply all three operands.

For example, the [inspection test](../link_lab/parts_tests.blood) checks
a plan for `fern` against a destination containing `fErn`. Inspection exits
3 with `Destination differs. Preserve both copies for review.` The
destination still contains `fErn`, and the manifest and piece are unchanged.
Leave both versions intact for the application to review.

The [command regression](../link_lab/parts_tests.blood) injects a timeout
after the temporary file flush and before publication, then simulates a
disk crash with seed 42. Listing the intact pieces, omitting the output
path and supplying a different digest all leave the destination absent.
Only a new matching invocation publishes the file. The
[lower-level test](../link_lab/chunks_tests.blood) separately checks that
the release function refuses a missing decision after restart.

### Close a stopped checkpoint

Only the local owner may close a disposable checkpoint. Stop all attempts
and wait for every writer and release to finish first. Keep the private
directory intact and use the independently retained plan digest.

```sh
"$LINK" parts close "$PLAN_DIGEST" "$DIR"
```

This reads no stdin. Exit 0 confirms closure of this partial or complete
checkpoint and reports it on stderr. The owner retains the manifest,
pieces, original source and any released file. The new `closed` file holds
`closed ` followed by the digest of the exact canonical plan and a newline.
The plan includes the run and both parties. A conflicting record, wrong
plan or damaged piece causes refusal without replacement. Exit 3 means
refusal, 2 means incorrect usage and 1 means I/O failure.

After interruption keep the transfer stopped. Retry only the same close
with the same pin and directory. A failed file flush can leave no seal.
An atomic rename can make the seal visible before the directory flush
succeeds. An exact retry flushes that directory again without rewriting
the seal. Keep any conflicting evidence intact for review.

After closure, `parts missing` refuses instead of listing indices, and
the Iroh fixture refuses both queries and puts without a receipt. Local
puts, including duplicates, and `parts accept` also refuse after restart.
`parts inspect` remains read-only and reports closure before checking the
export and destination. Closure neither confirms nor reverses publication.
There is no reopen, cleanup or expiry command. Never remove the seal,
restore an earlier directory or reuse the transfer ID. A new delivery
requires a new run, fresh authorization and a new directory. This local
record cannot enforce that rule across directories.

### Sender death during delivery

The [process drill](../workflow/parts_restart.blood) saves the first
65,536 bytes of a 65,539-byte invented export. A trusted parent holds
the three-byte tail from the sender, forwards one byte to a waiting
`parts put` process and kills the sender with SIGKILL. It verifies the
signal exit. The receiver pipe remains open. This cut is after forwarding
one byte, without assuming the receiver has read it yet.

Two new processes try the reserved number with approval and a fresh
number without approval. Both must exit 3 without output, leave the
counter unchanged and keep the tail missing. A new approved sender
then emits the same tail. The parent finishes the old delivery and
reports its successful completion to the new sender. The sender must
signal that it ignored the old completion and wait for its own. Only
after an independent retry of `parts put` succeeds does the parent
confirm the new write. The tail keeps its file identity. Neither
completion publishes the export.

The [private sender](../link_lab/piece_sender.blood) receives the original
attempt number from the relay over a local pipe. These numbers identify
one outstanding write per child. They are neither remote receipts nor
permission to release. This uses one serialized owner and an intact
counter. It does not interrupt a blocked network write.

### Receiver death during acceptance

The same drill separately kills
`parts accept` with SIGKILL after linking the output and before directory
sync or success. The output is already visible. A missing operand or
wrong plan digest fails. Even with matching output, removing the last
piece causes refusal. For `[1]`, the drill runs `parts send` on the reviewed
export for index 1, passes just those three bytes to `parts put`, then
requires `[]` from `parts missing`. A separate `parts accept` confirms
the original file identity. In a second checkpoint with a changed tail,
even retrying the correct bytes is refused. Preserve that checkpoint and
recheck the plan and source before using a fresh directory.
After removing the output, replaying the last
piece and listing missing pieces leave it absent. A subsequent accept
preserves a different occupant and the abandoned staging link.
This checks process restart on a running host. Power loss remains open.

In a separate process-per-command run, a 2,162,690-byte invented export
split into 34 pieces. We sent 1 then 0. Early acceptance returned 3
with no destination. The next process listed only 2 through 33. After
those arrived, the list was empty and the accepted file matched the
original byte for byte.

The [checkpoint](../link_lab/chunks.blood) stores a manifest and one
file per verified index. Every operation compares the retained review with
the saved manifest. Missing pieces in open checkpoints remain eligible for transfer. A wrong
index, changed bytes or conflicting saved piece cannot overwrite an intact
piece. Preserve conflicting files and stop for review. An I/O error can
leave a completed write visible. Inspect the checkpoint and destination
before retrying. Even an exact existing destination needs the complete
checkpoint and fresh acceptance. A different destination always wins.

The [exhaustive proof](../link_lab/chunk_proof_tests.blood) runs the
implementation on MemFs for 324 configurations and 1,944 edges. Each
of two pieces, the destination and consent is absent, exact or different.
The run and whole digest independently match or differ. It checks missing
indices, refusal without changes, the timing of acceptance, exact release,
replay and saving the last piece. A negative control treats missing consent
as approval and must fail the invariant.

This proves the enumerated configurations under serialized access with a
trusted review, distinct digests and fault-free MemFs operations. It does
not exhaust schedules, filesystems or payloads. The [SimFs checks](../link_lab/chunks_tests.blood)
observe recovery after a failed piece flush and a stop before publication
with crash seeds 17 and 42. They establish no hardware power-loss guarantee.
