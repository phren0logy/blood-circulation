# Recovery campaigns

Run `blood run workflow.main -- recovery --help` for replay syntax. The CLI
uses `std.tape.decode_token` to reject malformed, overflowing or wrong-suite
tokens with exit status 2 before starting a worker. A valid token still
needs a successful replay to rule out drift.

Run from the workspace root with the current Blood release. The first command
runs 512 trials. The second replays one known passing tape with all zero draws.

```sh
blood run workflow.main -- recovery
blood run workflow.main -- recovery bt1_23_circulation-recovery-v2_42_z28
```

The [campaign](../workflow/recovery_campaign_tests.blood) uses Blood's
first-party `verify` package and `std.tape`, seed 42, and fresh MemFs state
per trial. It keeps no inputs or results between runs, so repeating the
command does not extend an earlier search. Save the printed token to keep
a failure. Use a new suite name after changing the model or tape layout.
Preserve the revision, lockfile, suite, failure ID and token together.
The CLI invokes the native Blood test with verdict caching disabled.

## What a trial checks

Two frozen batches share the middle of three edits. A prefix chooses which
arrives first, challenges ownership, presents a stale ACK, delivers the
other batch with a possible timeout, rolls back a subset and tries a
delayed ACK. Then the tape schedules twelve pairs of operations. The second
operation first attempts to run against a held lock. It must report busy
and leave both files byte-identical. The first operation then runs, and
the second retries from reopened state. Cuts can fail immediately before
a replacement or after it succeeds but before success reaches the caller.

The [adapter](../workflow/recovery_sut_tests.blood) exercises ownership,
replication, ACK acceptance, exact intersection and storage. After every
step it verifies identities and compares reopened files with the
[bitmask model](../workflow/recovery_model_tests.blood). A clean audit
and two uninterrupted delivery/ACK pairs must finish with all three edits
present and confirmed. Contention within each trial uses controlled
interleavings. The [process drill](../workflow/ownership.blood) checks
real owner death.

## Evidence and replay

The normal verification workflow runs 32 trials and a separate negative
control that accepts a stale serial. The control requires a membership
failure and a replay with identical failure ID and detail. The model checks
all 64 states and 1,792 edges separately. Passing trials are sampled
evidence, however many run. They do not report how much of the model they
reached. The stale control draws all 28 choices before touching the
fixture. Its fresh witness has campaign seed `.Some(42)`. Replaying with
a different configured seed leaves the recorded campaign seed `.None`.
The same token must pass when the stale reply is properly refused.

On a failure, use the printed recovery command with the original token.
The harness rejects tokens for other suites. A reproduced defect exits
unsuccessfully. Preserve a failing replay as a named regression, then
verify the same tape passes after the fix.

## Interruptions inside the handlers

Run the [handler experiment](../workflow/handler_schedule_tests.blood)
and its matching [process drill](../workflow/ownership.blood) from the root.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test workflow/handler_schedule_tests.blood --engine native --show-output
blood run workflow.main -- drill
```

Each trial stages two frozen batches from the same five-edit history as
the ownership drill. The first [worker](../workflow/worker.blood) yields
once during delivery and once during ACK handling. At each yield, the
second worker runs the same role on the same MemFs with its own pipes
simulated by Blood's capture layer. It must exit busy while the first
worker holds the lock and finish successfully otherwise. The tape then
lets the first worker resume or interrupts it with a timeout. The test
checks the reopened logs against the drill's independent record of edits, checks
ACK publication and retries busy and interrupted work.

The suite `circulation-handlers-v1` draws two values from 0 through 7,
receiver first. Even draws interrupt and odd draws resume.

| Draw | Receiver | ACK handler |
| --- | --- | --- |
| 0, 1 | C, snapshot saved before ACK publication | S, receipt saved |
| 2, 3 | P, immediately before snapshot replacement | P, immediately before receipt replacement |
| 4, 5 | B, ticket read before acquisition | W, waiting for ACK |
| 6, 7 | A, ACK published and lock released | R, ACK read before acquisition |

P comes from a test filesystem layer. All other markers are worker pipe
barriers. The test runs 32 disposable trials and strictly replays all 64
draw pairs. The all-zero tape `bt1_23_circulation-handlers-v1_42_z2`
matches the drill's two contention cuts. At C the receiver dies before
publishing its ACK. At S the sender dies after saving its receipt. The
drill uses SIGKILL and real files. The test unwinds the handler and also
retries the interrupted sender, exercising a duplicate ACK.

The 32 trials are sampled evidence. Replaying all 64 draw pairs covers
only these fixed interleavings. Arbitrary timing, additional contenders
and power loss remain outside the experiment.

## Earlier results with Coag

[Coag](https://github.com/elcoosp/coag) drove these campaigns through
Blood 0.0.26 and shaped their design. We thank its authors. We removed it
for Blood 0.0.27. The full check rejects `coag.report.fit_end` for returning
a borrowed slice. That function is the same in our former pin `de60d4c` and
in `588f424`, the latest revision on 2026-12-29. We reproduced the failure
on both pins. Release `v0.2.0` has the same report source as `588f424`.
Coag also kept a corpus of
inputs, a results ledger and coverage counts between runs. The current
campaigns save none of these.

The results below were observed on 2026-12-28 with Blood 0.0.26 and
[Coag `de60d4c`](https://github.com/elcoosp/coag/tree/de60d4c096b4d5224091556265917881773c158a).
They are not results of the current campaigns. Coverage slots were labels
chosen by each test, not compiler branches.

**Recovery campaign.** Two initial v2 runs completed 512 trials each without
failures. Stored inputs went from 0 to 54 to 104. The ledger reported 318
and 265 edges respectively.

**Handler schedules.** In a disposable copy, expecting the contender to
succeed at P produced exit 6 (busy). Replay reproduced the same failure ID
and detail.

**Sparse receipts.** An isolated package ran copies of the production
[planner](../reconcile/plan.blood) and [split function](../reconcile/split.blood).
Two workers ran 1,024 trials per run with seed 42. Lengths ranged from 0
through 128, with membership density chosen in eighths. An independent
Boolean vector supplied each answer. The test checked range validity, the
query budget and the finished mask.

| Run | Stored inputs before → after | Distinct slots reported | Failures |
| --- | --- | --- | --- |
| Fresh | 0 → 80 | 131 | 0 |
| Reopened | 80 → 157 | 138 | 0 |

In a separate disposable copy we replaced `p.kept[i] = true` with
`p.kept[i] = i != 7`. The first trial failed. Serial replay of the
`bt1_` token reproduced the same failure ID and the final assertion failed
as intended. The mask oracle caught that defect. The pilot did not exercise
the wire codec, digest calculation or real process timing.

The pilot's source is in [revision `5fc434f`](https://github.com/phren0logy/blood-circulation/blob/5fc434f/docs/coag.md#reproduce).
It needs Blood 0.0.26 and is not part of the current workflow.
