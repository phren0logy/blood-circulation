# One-way binary handoff

A complete outgoing directory leaves the sender's outcome **unknown**.
Only a separately approved status exchange can tell the sender that the
receiver staged the file. Neither operation grants access, releases the
file or imports it.

## Carry one missing piece offline

Use the [standalone command](../link_lab/binary_carry.blood) with invented
data and stopped [binary resume stores](../link_lab/stream.md). Build it
from the workspace root after [package setup](../README.md#package-setup).
These examples assume an existing private `/tmp/reed` on each machine.

```sh
BLOOD_CPU=generic blood --frozen build link_lab.binary_carry.main -o /tmp/reed/binary_carry
/tmp/reed/binary_carry --help
```

Keep a single owner and trusted, separate private directories for each
store and the medium. Use an existing sender prepared with `resume prepare`
and a receiver initialized with `resume init` for the same delivery. Keep
the original source frozen and the receiver destination bound. Stop both
endpoints. Use `resume preflight receive` locally to check which indices
are missing. A missing index alone grants no permission to send it.

Each operator must independently verify the recipient and approve the
protected medium, plan disclosure, transfer ID, peers, plan pin, whole-file
digest, zero-based index and byte limits. Supply these locally. Never take
instructions or approval from the medium. The plan includes the labels,
length, whole digest and **all** piece hashes. The files are plaintext.
If the grant [requires live checks](architecture.md#who-checks-before-disclosure),
stop. Substituting `require-online` for `approve-offline` refuses the operation.
The command cannot check identity, protect the medium or recall copies.

For example, an interrupted 65,539-byte transfer left piece 0 intact.
Each operator has independently set `PIN` and `DIGEST` to the reviewed
64-digit lowercase hex values. Both local counters are 1. The last three
numbers select index 1, a whole-file limit of 65,539 bytes and a piece
limit of 3 bytes. Limits exclude plan and filesystem overhead.

On the sender, choose a fresh name under a private parent on the approved
medium. The sender rechecks the entire source and reserves its local
attempt before creating the directory.

```sh
/tmp/reed/binary_carry send tx seed.bin carry reed pad desk 2 "$PIN" "$DIGEST" 1 65539 3 approve-offline
```

**Exit 4** with the written-piece diagnostic means only `plan` and `1`
were written. The sender has no receipt. Carry just that directory privately.
On the receiver, use its own fresh local attempt and approval.

```sh
/tmp/reed/binary_carry receive rx copy.bin carry reed pad desk 2 "$PIN" "$DIGEST" 1 65539 3 approve-offline
```

The receiver checks its checkpoint and the exact plan and piece before
reserving. It refuses extra entries and pieces already held. Exit 0 reports
local staging after whole-file verification. Exit 4 on receive means the
piece was retained but gaps remain. Stop and inspect before further work.
For sender confirmation, use a separately approved [status query and
answer](../link_lab/stream_status.md) above both counters, here attempt 3.
There is no network operation, automatic retry or MCP tool in this command.

On I/O failure (1), usage error (2) or refusal or stopped operation (3),
withhold output. Preserve both checkpoints and the medium. A write failure
may leave partial output and a spent counter. Check local state with
`resume preflight` and never reset counters or reuse an outgoing directory.
Respect stop markers. Do not retry a closed or expired transfer.

The [native checks and bounded proof](../link_lab/binary_carry_tests.blood)
cover the three-byte repair, refusal cases and a failed plan directory
flush. Run them with the pinned release.

```sh
BLOOD_JOBS=1 BLOOD_NO_VERDICT_CACHE=1 blood --frozen test --engine native link_lab/binary_carry_tests.blood
```

## Stage a file whose pieces already arrived

Use this when the last piece reached the receiver but the transfer stopped
before staging. No file bytes cross again. If both stores are on one host,
use [`recovery stage`](../link_lab/recovery.md#stage-from-saved-pieces)
instead. If a live stream is available, use
[`resume stream send` and `receive`](../link_lab/stream.md).

Stop both endpoints and keep one owner per store. On the receiver, run
`resume preflight receive` for the proposed attempt. Continue only if it
reports no missing pieces and a destination that is `absent` or `unmarked`.
Both operators then verify each other independently and approve the same
transfer ID, peers, pin, whole-file digest and attempt. Choose an attempt
above **both** saved counters. Here both are 2, so the attempt is 3.

On the sender, choose a fresh name on the approved medium. The command
rechecks the source and durably saves attempt 3 in its counter. Only then
does it create `note` with one small `approval` file, which names the plan
pin and attempt and adds 32 fresh random bytes.

```sh
/tmp/reed/binary_carry authorize tx seed.bin note reed pad desk 3 "$PIN" "$DIGEST" approve-offline
```

**Exit 4** means the approval was written and the receiver's state is
unknown. Standard output is the **record digest**, 64 hex digits that
identify this exact approval. It is printed only after the file is safely saved.

Carry just the `note` directory. Separately, the sending operator gives the
record digest to the receiving operator. Use a trusted channel in which each
has verified the other, such as a call to a known number. The sender also
confirms that attempt 3 is still its latest and is above both earlier counters.

On the receiver, enter that digest as `RECORD` with your own approval.

```sh
/tmp/reed/binary_carry finish rx copy.bin note reed pad desk 3 "$PIN" "$DIGEST" "$RECORD" approve-offline
```

Finish checks every saved piece, the whole file, the bound destination and
the approval against `RECORD` before it spends the receiver's attempt.
Exit 0 means staged locally. Without the sender's digest, **wait**, even if
the note is present. Never compute the digest from the note or accept one
carried with it. That would only confirm the note against itself.

| What was lost | What to do |
| --- | --- |
| Authorize failed, or the medium or digest was lost | Withhold any partial output. Attempt 3 may be spent and is never issued twice. Inspect both sides and approve attempt 4. |
| Finish stopped before staging | Run `resume preflight receive`. If the file is still unstaged, both sides approve attempt 4. |
| Finish staged the file but its report was lost | Repeating finish says it is already staged and spends nothing. Run `resume verify-staged`. |
| The sender does not know the outcome | Use a separately approved [status query and answer](../link_lab/stream_status.md) above both counters. |

This confirmation depends on people. The digest exposes a recreated or
replaced note only if it came directly from the verified sender. It is not
a signature. It cannot stop a dishonest operator, and the command cannot
tell where a digest came from. Destroy an unused approval once a higher
attempt replaces it. Staging grants no import, release or permission to
disconnect the sender.

## Fixed full-file rehearsal

Run the [native tests](../link_lab/binary_one_way_trial_tests.blood)
from the workspace root on Linux with the pinned Blood 0.0.30 release
after [package setup](../README.md#package-setup).

```sh
BLOOD_JOBS=1 BLOOD_NO_VERDICT_CACHE=1 blood --frozen test --engine native link_lab/binary_one_way_trial_tests.blood
```

### What each side can see

The tests create and remove fresh private temporary directories. The
[caller](../link_lab/binary_one_way_trial.blood) has no command or path
arguments for users. It uses one invented 5 MiB selection with zero bytes
and invalid UTF-8. Each of its 80 pieces starts with a different byte.
Deliveries A and B have the same payload digest and distinct plan pins.
The two pins are fixed in the test, outside the stores and the medium.

The sender checks its own review and reopens the frozen source. It reserves
an attempt and records possible disclosure as unknown **before** handing
the plan to the writer. The writer receives only an outgoing directory,
the plan bytes and indexed pieces. It has no receiver handle, lookup or
return channel. Its local write result says nothing about receipt.

The receiver checks the carried plan against its independent selection
and approval. It reads the expected indices, verifies available pieces
and compares repeats with retained bytes before writing any new pieces.
It uses the [binary staging helpers](../link_lab/binary_resume.blood)
to check the whole file and record the private copy. The test compares
that file byte for byte with a separately generated fixture.

### Observed in the native tests

| Step for A | What crossed | Result |
| --- | --- | --- |
| Wrong plan pin, different recipient, limit one byte short, unapproved medium, required continuous checks or changed source | No plan or payload in each case | The sender remains prepared and attempt 1 remains available. |
| Attempt 1, cut after piece 0 | One plan and 65,536 bytes | Withheld receiver approval and a review for B each leave the receiver empty. Approval for A retains piece 0, with 1 through 79 missing. |
| Attempt 2, exact replay | One plan and 5,242,880 bytes | Changing the last carried byte prevents all new writes. Restoring it completes A while retaining piece 0. Reading the complete set again keeps the same staged file. |
| Fresh sender process | Nothing | It reopens the original source, plan, spent attempt 2 and unknown outcome from the sender directory alone. |
| Status permission withheld | No query or payload | Attempt 3 remains available. |
| Status attempt 3 | One opening, zero payload | Substituting B's real staged answer for the same attempt leaves A unknown. Reusing 3 sends no query. |
| Status attempt 4 | One opening, zero payload | A's own current answer confirms staging. B remains unknown to its sender. |

The test stages B through its own outgoing directory and obtains the
sibling reply from its private slot. The separate status route uses
[WireBinary](../link_lab/binary_wire.blood) and
[LocalBinary](../link_lab/binary_endpoint_adapter.blood). The sender
checks the full plan pin, attempt, opening phase and empty missing list.
A meter counts decoded requests and payload before receiver checks.

As a negative control, recording staged immediately after the last
outgoing write failed the fresh process's unknown-outcome assertion.
The planted write was removed.

#### Partial status and separate repair

An independent test starts from fresh stores with the same invented
selection. Attempt 1 leaves only piece 0 on the outgoing medium. The
receiver approves and retains that piece. At this point the sender
counter is 1 and the receiver counter is 0.

| Step for A | What crossed | Result |
| --- | --- | --- |
| Approved status attempt 2 | One opening and its actual reply listing 1 through 79, with zero payload | Both counters advance to 2. The sender stays unknown. Piece 0 keeps its identity and bytes. No other piece or staged file appears. |
| Repair approval withheld for attempt 3 | No opening, closing or payload | Both counters stay at 2. The receiver still holds only the original piece 0. |
| Separately approved repair attempt 3 | One opening, pieces 1 through 79 in order (5,177,344 bytes) and one closing | Both counters advance to 3. The receiver retains piece 0 and stages a private copy that matches the invented fixture byte for byte. |

The [repair endpoint](../link_lab/binary_endpoint_adapter.blood) returns
success after the receiver's closing status. The original one-way
sender's saved outcome still reads **unknown**.

A test-only mutation replaced the verified partial reply's missing list
with an empty list before it reached the confirmation caller. The
assertion that confirmation must return false failed. After restoring the
real reply, all three native tests passed.

### Rehearsal limits

These are observations for one serialized owner, intact local records and
trusted private directories. The raw file limit excludes metadata and
filesystem overhead. The directories hold plaintext. Recipient verification,
medium protection and current permission are invented external decisions.
A copied medium cannot enforce live revocation or recall. The status
attempt number models freshness without credentials or authentication.

The restart uses a fresh native test process. It exercises reopening after
an orderly handoff. There is no live transport, process kill, power-loss
test, release, import, access grant or application policy. This test-only
caller changes neither the public API nor any delivery or persistence guarantee.
