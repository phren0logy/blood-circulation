---
name: circulation-blood
description: Local Blood workflow for Circulation. Choose checks, diagnose compiler and lock drift, divide parallel work and report evidence.
---

# Working on Circulation

Use this guide for Circulation's handoffs and checks. Follow the compiler
lookup in [AGENTS.md](../../../AGENTS.md) for Blood itself.

Check the root and three lab workspace pins against `blood --version`
in each directory. Use the matching installed release skill after checking
its `.version`. On remote POSIX hosts install the pinned version with
`blood toolchain install X.Y.Z` or, only in a trusted checkout, run
`BLOOD_TOOLCHAIN_AUTO=1 blood --version` before offline checks. Leave
`BLOOD_TOOLCHAIN` unset and never change the machine default.

## Before changing anything

Read the assignment, check the branch and changes, and identify the
contract and observable result. Give each writer a separate checkout and
Blood store. Agree on one owner for a shared interface and a small example
before changing both sides. Record the base revision, writable files and
how to reproduce the failure. An agent may question an assumption without
editing another agent's files.

## Choose the smallest check that answers the question

* For prose alone, inspect the staged diff, check whitespace and resolve
  changed links and examples against their sources. Walk a design change
  through one success and one interrupted operation. Say which claims
  are proposals. A documentation check establishes no runtime behavior.
* Treat executable examples, dependency changes, generated inputs and
  edits that affect what a check runs as implementation work. Start with
  a focused test. Run the checks in [AGENTS.md](../../../AGENTS.md).
  One integrator runs the full uncached workflow on the combined revision.
  A result for one branch cannot certify a different combined tree.
* For a compiler change or release, follow [upgrading](../../../docs/upgrading.md).
  Update all four pins and affected locks together in a dedicated change.
  Keep pins and locked dependencies intact during unrelated work.

## Explain a refusal or timeout

Compare `blood --version`, the installed skill's `.version` and the
dependency revisions in `package.lock`. A package rejected before
execution means no test ran. Report the incompatible versions. An
isolated check using an already installed matching compiler can establish
behavior for that version only. Keep its store separate. Never silently
refresh the lock, change the default or label it a pass on a newer release.

For a timeout, preserve the exact case, engine, seed or replay token,
limit and concurrent load. Retry that case in isolation with the suggested
command. If it needs more time, record both outcomes. A timeout proves
neither an invariant violation nor a successful mutation check. A longer
run cannot turn an interrupted workflow into a completed one. Report
which steps remain. Restore the normal limits for the integration run.

Return the tested revision, exact command, verdict and one useful next
action. Keep a failing seed when it reveals a defect. Separate observed
behavior from a suspected cause.
