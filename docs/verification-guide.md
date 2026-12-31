# Verification, testing, and proofs

This guide holds the detailed verification rules linked from
[AGENTS.md](../AGENTS.md) and
[the local skill](../.agents/skills/circulation-blood/SKILL.md).

## Before changing code

Applies to every implementation and parallel-work task:

- Read the assignment, check the branch and current changes, and identify
  the contract and observable result.
- Give each writer a separate checkout and Blood store, and separate files.
- Agree on one owner for a shared interface and a small example before
  changing both sides.
- Record the base revision, writable files, and how to reproduce the
  failure. An agent may question an assumption without editing another
  agent's files.

## Testing rules

Applies to all code, test, fixture, and dependency changes:

- Run focused native tests while editing, along with `blood check` and
  `blood lint` (`blood test TARGET --skip-tag desktop` for a contained
  change). Add a focused assertion only for a distinct uncovered risk.
  Preserve required proofs, critical failure checks, and all other
  applicable gates.
- Test observable behavior against independently derived expectations.
  Cover boundaries, invalid inputs, and unchanged state after rejected
  writes. Avoid copying production logic into the test oracle.
- Commit `package.lock` with dependency changes. Follow
  [package setup](../README.md#package-setup) with an empty
  `BLOOD_PKG_CACHE` for a cold check. A fresh clone can reuse receipts.
- Treat executable examples, dependency changes, generated inputs, and
  edits that affect what a check runs as implementation work. For mixed
  edits, apply implementation rules to the affected code.
- One integrator runs `blood run workflow.main -- verify` once on the
  combined revision for high-risk behavior, shared interfaces, broad or
  uncertain impact, changes to verification behavior, and before release.
  Run it with `BLOOD_DB` unset so the mutation step's disposable checkout
  gets its own Blood store. It includes lint, uncached tests, and the CLI
  build.

## Choose tools and engines by risk

Name the failure first, then pick the smallest tool that answers it:

- **Schedules and consent rules:** Use the VM (`blood test`) for generated
  histories and Blood tapes for longer campaigns or replayable schedules. A
  replay checks a specific history.
- **Publication, locking, and recovery:** Use native checks. Use `MemFs` or
  `SimFs` for deterministic fault injection. Exercise real locks, process
  termination, and restarts with disposable files. A process kill cannot
  establish power-loss durability.
- **Frame or reply changes:** Include indirect callers on both sides of the
  link.
- **Selection and scope:** Use the pinned release skill and
  `blood guide testing` for current syntax. Inspect callers and preview
  selection with `blood test TARGET --list` when scope is unclear. Widen to
  `--all-reaching` for indirect callers. Check how many tests executed.
  Replay a failing seed or token before expanding the run.
- **Negative controls and mutations:** Check important invariants by
  requiring the intended assertion to fail. Build errors and timeouts do
  not count.
- **Performance:** Use `blood bench` and `blood profile`. Hold the
  workload, compiler, and machine constant. Report cumulative allocation,
  peak process memory, and retained data separately when measured. When a
  required run is slow, use `--slowest` or phase profiling on that run.

## Proof requirements

Applies to every new or changed replication, delivery, reconciliation, or
persistence guarantee:

- Add or extend an executable proof using Blood's locked `verify` test
  package. State the invariant and its assumptions before choosing model
  bounds.
- Exercise the actual implementation in the proof or check it against an
  independent model with `Spec.conform`. For host I/O, prove the modeled
  transitions and keep fault-injection and restart drills for real effects.
- Require a `Proved` verdict with `assert_proved()` and check exhaustion
  for finite explorations. Assert expected state and edge counts when
  known, and review changes to those counts. A cutoff, inconclusive
  verdict, or sampled run cannot satisfy a proof requirement.
- Record proof bounds and whether the case was reached. Update
  [CLAIMS.md](../CLAIMS.md) with the invariant, bounds, assumptions, test
  link, and remaining gaps.
- Keep proofs in the uncached `blood run workflow.main -- verify` workflow.
  Report any missing or failed proof as an open requirement.

## Evidence and handoff hygiene

- Label evidence as `proved`, `sampled`, `observed`, or `inconclusive`.
- Record the tested revision, effective compiler/toolchain, exact command,
  verdict, seed or replay token, failing invariant, and one useful next
  action. Separate observed behavior from a suspected cause.
- Reproduce and minimize failures, then keep each failing seed that reveals
  a defect as a named regression.
- Reuse results only when the tested inputs, compiler, dependencies, and
  assumptions match. Repeat checks invalidated by a relevant change. Give
  the required combined checks one owner.

## Explain a refusal or timeout

- **Refusal before execution:** Compare `blood --version`, the installed
  skill's `.version`, and the dependency revisions in `package.lock`. A
  package rejected before execution means no test ran; report the
  incompatible versions. An isolated check using an already installed
  matching compiler establishes behavior for that version only — keep its
  store separate, and never silently refresh the lock, change the default,
  or label it a pass on a newer release.
- **Timeout:** Preserve the exact case, engine, seed or replay token,
  limit, and concurrent load. Retry that case in isolation with the
  suggested command; if it needs more time, record both outcomes. A timeout
  proves neither an invariant violation nor a successful mutation check. A
  longer run cannot turn an interrupted workflow into a completed one;
  report which steps remain, and restore normal limits for the integration
  run.
