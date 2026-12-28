# Coag recovery campaigns

Run from the workspace root with Blood 0.0.26. The first command adds a
512-trial run. The second replays one known passing tape with all zero draws.

```sh
blood run workflow.main -- recovery
blood run workflow.main -- recovery bt1_23_circulation-recovery-v2_42_z28
```

The [campaign](../workflow/recovery_campaign_tests.blood) uses two Coag
workers, seed 42, and fresh MemFs state per trial. The coordinator locks
the campaign directory. Only the generated corpus and JSONL ledger persist
under `.coag/circulation-recovery-v2/` in the ignored local workspace.
Use a new suite name and fresh directory after changing the model or tape
layout. Preserve the revision, lockfile, suite, failure ID and token together.
The [pinned library](https://github.com/elcoosp/coag/tree/de60d4c096b4d5224091556265917881773c158a)
and its dependencies are test-only. The CLI invokes the native Blood test
with verdict caching disabled.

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
present and confirmed. Coverage slots identify prior masks and operation.
They do not measure compiler branches. The two workers run independent
trials. Contention within each trial uses controlled interleavings.
The [process drill](../workflow/ownership.blood) checks real owner death.

## Evidence and replay

The normal verification workflow runs 32 disposable trials and a separate
negative control that accepts a stale serial. The control requires a
membership failure and serial replay with identical failure ID and detail.
The model checks all 64 states and 1,792 edges separately. A successful
Coag verdict is sampled evidence even if it reaches many distinct edges.

Two initial v2 campaigns completed 512 trials each without failures.
Stored entries went from 0 to 54 to 104. The ledger reported 318 and 265
edges respectively. These are observations, not minimum thresholds.

On a failure, use the printed recovery command with the original token.
The harness rejects tokens for other suites and checks strict draw consumption.
A reproduced defect exits unsuccessfully. Preserve a failing replay as a
named regression, then verify the same tape passes after the fix.

## Historical pilot for sparse receipts

[Coag](https://github.com/elcoosp/coag/tree/de60d4c096b4d5224091556265917881773c158a)
ran against copies of the production [planner](../reconcile/plan.blood) and
[split function](../reconcile/split.blood) with Blood 0.0.26. This earlier
experiment used an isolated package. The CLI demo targets Coag's examples.
A project-specific campaign implements the library's `Target` interface.

## Observations on 2026-12-28

Two workers ran 1,024 trials per run with seed 42. Lengths ranged from 0
through 128, with membership density chosen in eighths. For each query we
supplied the answer from an independent Boolean vector. We checked range
validity, the query budget and the finished mask. Coverage slots represent
window length and answer, not compiler branch coverage.

| Run | Stored inputs before → after | Distinct slots reported | Failures |
| --- | --- | --- | --- |
| Fresh | 0 → 80 | 131 | 0 |
| Reopened | 80 → 157 | 138 | 0 |

Both verdicts were `Sampled`. Counts are observed results, not thresholds.
In a separate disposable copy we replaced `p.kept[i] = true` with
`p.kept[i] = i != 7`. The first trial failed. Serial replay of the
`bt1_` token reproduced the same failure ID and the final assertion failed
as intended. The mask oracle caught that defect. It does not exercise the
wire codec, digest calculation or real process timing.

## Reproduce

Copy the two source files above into an empty temporary directory outside
the workspace. Save the two blocks below there. Run `blood pkg lock` and
then `BLOOD_NO_VERDICT_CACHE=1 blood test --show-output` twice in that
directory with Blood 0.0.26. Keep `corpus-data`, `ledger.jsonl`, the lock
and the exact source revision together for comparisons. Use a new directory
when changing the model. For the negative control change only the disposable
copy. The test replays the first failure before reporting it.

### package.blood

```blood
Package {
    name: "reconcile"
    caps: [.Fs, .Env, .Clock, .Scheduler]
    test_caps: [.Fs, .Env, .Clock, .Scheduler, .Stdio]
    test_deps: [
        Dep { name: "verify", source: .Blood }
        Dep { name: "coag.campaign", caps: [.Fs, .Clock, .Env, .Scheduler], source: .Git { url: "https://github.com/elcoosp/coag.git", rev: "de60d4c096b4d5224091556265917881773c158a", path: "campaign" } }
        Dep { name: "coag.corpus", caps: [.Fs], source: .Git { url: "https://github.com/elcoosp/coag.git", rev: "de60d4c096b4d5224091556265917881773c158a", path: "corpus" } }
    ]
    grants: [
        Grant { via: ["coag.campaign", "coag.fit"], caps: [.Fs] }
        Grant { via: ["coag.campaign", "coag.report"], caps: [.Fs] }
    ]
}
```

### campaign_tests.blood

```blood
namespace reconcile

@derive(Copy)
priv struct Gaps {}

priv fn failure() -> coag.campaign.Coverage {
    coag.campaign.Coverage.fail(verify.FailureId.in_suite("circulation", "plan", .Custom("membership")), "wrong membership or budget")
}

impl coag.campaign.Target for Gaps {
    fn name() -> str { "gaps" }
    fn run(mut t: std.Tape, mut _ctx: coag.campaign.Ctx) -> coag.campaign.Coverage {
        let n = t.pick(129)
        let expected: Vec<bool> = []
        let density = t.pick(9)
        for _ in 0..n { expected.push(t.pick(8) < density) }
        let plan = Plan.new(n)
        let edges: Vec<coag.corpus.EdgeBucket> = []
        let count: u64 = 0
        while plan.current() is .Some(w) {
            count += 1
            if w.end > n || w.end <= w.start || count >= 2 * n { return failure() }
            let equal = true
            for i in w.start..w.end { if !expected[i] { equal = false } }
            let slot = 2 * (w.end - w.start) + (if equal { 1 } else { 0 })
            edges.push(coag.corpus.EdgeBucket { slot: slot.to_u32(), bucket: 1 })
            plan.answer(equal) ?? { return failure() }
        }
        let mask = Plan.finish(move plan) ?? { return failure() }
        if mask != expected { return failure() }
        coag.campaign.Coverage.hit(move edges)
    }
}

test "sparse receipt campaign" {
    provide { std.sys.SystemFs, std.sys.Clock.Live, std.sys.SystemEnv, std.tasks.Tasks = std.tasks.PoolTasks } {
        let options = coag.campaign.Options {
            name: "gaps", seed: 42, workers: 2, max_execs: 1024,
            corpus: coag.corpus.Options { dir: "corpus-data" }, ledger: "ledger.jsonl"
        }
        let run = coag.campaign.run<Gaps>(options)?
        let _ = dbg("execs=${run.stats.execs} failures=${run.stats.failures} corpus=${run.stats.corpus_before}->${run.stats.corpus_after} edges=${run.stats.novel_edges}")
        if !run.failures.is_empty() {
            let w = run.failures[0]
            let replay = coag.campaign.replay<Gaps>(options, w.token)
            assert replay.failures[0].id == w.id
            let _ = dbg("replayed ${w.token}")
        }
        assert run.failures.is_empty()
        assert run.stats.execs == 1024
    }
}
```
