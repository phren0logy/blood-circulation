# One-way binary handoff

A complete outgoing directory leaves the sender's outcome **unknown**.
In this [offline delivery](architecture.md#who-checks-before-disclosure)
rehearsal the receiver privately stages the file. The sender learns that
only through a separately approved status exchange.

Run the [native tests](../link_lab/binary_one_way_trial_tests.blood)
from the workspace root on Linux with the pinned Blood 0.0.28 release
after [package setup](../README.md#package-setup).

```sh
BLOOD_JOBS=1 BLOOD_NO_VERDICT_CACHE=1 blood --frozen test --engine native link_lab/binary_one_way_trial_tests.blood
```

## What each side can see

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

## Observed in the native tests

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
The planted write was removed and both tests passed again.

## Limits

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
