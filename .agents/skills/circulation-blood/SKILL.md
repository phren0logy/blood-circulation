---
name: circulation-blood
description: Local Blood workflow for Circulation. Preflight, check selection by change type, and links to verification, upgrade, and release checklists.
---

# Working on Circulation

Follow [AGENTS.md](../../../AGENTS.md) first for startup, compiler/skill
verification, privacy, and Weftbook rules. On a new POSIX host, install the
pinned compiler with `blood toolchain install X.Y.Z` (or
`BLOOD_TOOLCHAIN_AUTO=1 blood --version` only in a trusted checkout) before
offline checks.

## Before writing Blood code

Applies to every implementation task (fixes, tests, small helpers) before
the first code edit:

1. Check the pinned release skill, `blood guide list`, and relevant guide
   or command help for built-in tooling.
2. Consult `blood guide std`, search typed signatures with
   `blood map --sig 'std.*keyword*'`, and check official packages with
   `blood pkg search keyword` (substitute task terms). Inspect matches with
   `blood show --docs` or the matching package guidance.
3. Prefer a suitable existing capability. Record in the handoff (one line):
   searches run, what you reused, or why local code was needed. Repeat for
   a new need or compiler change. A search never authorizes adding a
   dependency or changing the toolchain.

## By change type

- **Prose or skill instructions alone:** Skip builds and tests. Inspect the
  staged diff, check whitespace, and verify changed commands, paths, links,
  and claims against their sources. Walk a design change through one
  success and one interrupted operation, and label proposals clearly. A
  documentation check establishes no runtime behavior.
- **Contained code edit:** Run `blood check`, `blood lint`, and the
  smallest existing check for the affected behavior
  (`blood test TARGET --skip-tag desktop`). Add a focused assertion only
  for a distinct uncovered risk. Preserve required proofs, critical failure
  checks, and all other applicable gates.
- **High-risk behavior, shared interfaces, broad/uncertain impact,
  verification edits, or release:** One integrator runs
  `blood run workflow.main -- verify` once on the combined revision with
  `BLOOD_DB` unset so the mutation step's disposable checkout gets its own
  store.
- **Compiler upgrade or dependency change:** Follow
  [docs/upgrading.md](../../../docs/upgrading.md) (all four pins and locks
  together) or
  [docs/diagnostics.md#before-relying-on-a-package](../../../docs/diagnostics.md#before-relying-on-a-package).
  Keep pins and locked dependencies intact during unrelated work.

## Linked guides

- Testing, proofs, parallel work, evidence hygiene, refusals, and timeouts:
  [docs/verification-guide.md](../../../docs/verification-guide.md)
- Design review, breaking changes, exceptions, shared milestones, overview
  parity, README film, and `bandage` scans:
  [docs/release-and-design.md](../../../docs/release-and-design.md)
- Weftbook rules: [docs/weftbook.md](../../../docs/weftbook.md)
