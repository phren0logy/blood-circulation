At task start and after a handoff, run `blood --version` in the target
workspace. Read the matching release's `share/skill/SKILL.md` first.
For managed installs use `~/.blood/toolchains/v<version>/share/skill/`.
For standalone installs use the release directory. Check the skill's
`.version` before relying on it, including under `~/.blood/default`.
If missing or mismatched, report the gap and consult the active compiler's
`blood guide` and `blood guide std`. Keep only project guidance here.

Record the effective compiler with verification results. One coordinator
per host handles upgrades. Parallel agents leave the default alone.
If the build changes during a task, reload its skill and repeat affected
checks before handing off. Never copy release files into a project skill.
For this workspace read [the project guidance](.agents/skills/circulation-blood/SKILL.md).

Keep the same explicit `toolchain` pin in the root and all three lab
`workspace.blood` files. Change them together only during an explicit
[compiler upgrade](docs/upgrading.md). Leave the machine default alone
and `BLOOD_TOOLCHAIN` unset, including in CI. On a new host follow
[package setup](README.md#package-setup) before offline checks. Verify
the installed skill matches the pin before using it.

Follow [Before writing Blood code](#before-writing-blood-code) for every
implementation. See `blood guide packages` for package guidance.
Follow [the upgrade checklist](docs/upgrading.md)
with each official release and look for local implementations
the new release can replace.

When adopting or upgrading a third-party package, follow the
[dependency checklist](docs/diagnostics.md#before-relying-on-a-package).
Pin the source, isolate its API and document how to replace it without archiving its source.
Keep durable formats and regression fixtures under Circulation’s control.

Use Circulation for the project and lowercase commands such as
`circulation-demo`. Reserve the `blood-` prefix for repository names and URLs.

This Circulation workspace contains the `circulation` library, demo and verification workflow.
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
After implementation edits, run `blood check`, `blood lint` and the smallest
existing check that exercises the affected behavior. Use
`blood test TARGET --skip-tag desktop` for a contained change. Add a focused
assertion only for a distinct uncovered risk. Preserve required proofs,
critical failure checks and all other applicable gates.

One integrator runs `blood run workflow.main -- verify` once on the combined
revision for high-risk behavior, shared interfaces, broad or uncertain impact,
changes to verification behavior and before release. It includes lint,
uncached tests and the CLI build. For prose or skill instructions alone use
the local skill's documentation checks. Use disposable data. Start fresh
after model changes. Do not add schema migration or compatibility code.

## Testing and verification

- Commit `package.lock` with dependency changes.
  Follow [package setup](README.md#package-setup) with an empty
  `BLOOD_PKG_CACHE` for a cold check. A fresh clone can reuse receipts.
- Test observable behavior against independently derived expectations.
  Cover boundaries, invalid inputs and unchanged state after rejected writes.
  Avoid copying production logic into the test oracle.
- Run focused native tests while editing. Give parallel contributors
  separate files and agree on shared interfaces first. Reuse results only
  when the tested inputs, compiler, dependencies and assumptions match.
  Repeat checks invalidated by a relevant change.
- Label evidence as proved, sampled, observed or inconclusive. Record the
  revision, toolchain, seed or replay token and failing invariant. Reproduce
  and minimize failures, then keep each as a named regression.

### Choose tools by risk

- Use seeded VM tests for generated histories and Blood tapes for longer campaigns
  or replayable schedules. A replay checks a specific history.
- Use MemFs or SimFs for deterministic fault injection. Exercise real locks,
  process termination and restarts with disposable files. A process kill
  cannot establish power-loss durability.
- Use negative controls or mutations to check important invariants. Require
  the intended assertion to fail. Build errors and timeouts do not count.
- Use `blood bench` and `blood profile` for performance decisions. Hold the
  workload, compiler and machine constant. Report cumulative allocation,
  peak process memory and retained data separately when measured.

## Proof requirements

- For every new or changed replication, delivery, reconciliation or
  persistence guarantee, add or extend an executable proof using Blood’s
  locked `verify` test package. State the invariant and its assumptions
  before choosing the model bounds.
- Exercise the actual implementation in the proof or check it against an
  independent model with `Spec.conform`. For host I/O, prove the modeled
  transitions and keep fault-injection and restart drills for real effects.
- Require a `Proved` verdict with `assert_proved()` and check exhaustion
  for finite explorations. Assert expected state and edge counts when
  known. Review changes to these counts. A cutoff, inconclusive verdict
  or sampled run cannot satisfy a proof requirement.
- Update [CLAIMS.md](CLAIMS.md) with the invariant, bounds, assumptions,
  test link and remaining gaps. Keep proofs in the uncached
  `blood run workflow.main -- verify` workflow. Report any missing or
  failed proof as an open requirement.

## Implementation

Use Blood exclusively for implementation, dependencies, tests, test data
generators, process drills, tooling and automation in this repository. Always
follow idiomatic Blood conventions. Consult `blood guide style` and
`blood guide testing`. Prefer native test blocks, typed services and layers,
and the Blood CLI. Keep scenarios and assertions in Blood.

Only a compelling cryptography or security need can justify a non-Blood
exception. Record the rationale, scope, Blood replacement target and removal
checks in lab/REPLACEMENTS.md before introducing one. Convenience, performance
and test framework availability do not qualify.

## Shared project overview

Before handoff or release, compare [the overview](docs/blood-ecosystem.md)
with the public copies in Marrow, Fibril, Avidity and Affinity. Coordinate
changes with their maintainers and copy the agreed text verbatim. Verify
byte equality and report any unavailable or differing copies.

## Pre-release design review

At significant feature milestones and before release, compare the
[README film](README.md) with the current workflow. Refresh it when a
key capability deserves showing or the story could mislead a newcomer.
Keep the verified film when the workflow and story still match.

Use Bloodshot to tell one short story with invented data verified against
the library. Label illustrations clearly and distinguish application
actions from library behavior. Keep editable sources private. Check that
the looping WebP reads well muted, the reduced-motion PNG and alt text
convey the outcome, and the linked MP4 plays with original sound.
After verifying a refresh, commit and push promptly. Compare the files
served by GitHub with the local originals and share the README and direct
MP4 links.

At milestones and before release, run `bandage --fail-on never` and
`bandage complexity --fail-on never` on the project and each lab workspace.
Use a source-only copy that excludes private inputs and downloaded code.
Treat findings as advice. Check callers, proofs and transitive capability
requirements before deleting anything. Reverify and rescan after cleanup.

First establish behavior with real callers, failure cases and integration
checks. Then simplify using current Blood guidance, existing types and
packages, and clear ownership. Reverify behavior before optimizing. Measure
speed and resource use on matched workloads with the same coverage. Keep
the simpler version when gains do not justify added complexity.

Review the design at each milestone, before changing a public API or stored
format, and when a second caller exposes an awkward abstraction. Read actual
call sites. Keep one owner per responsibility, independent concerns separately
usable and the public surface as small as the current workflows allow.

Rewrite or delete weak designs now. Make breaking changes freely. Remove
obsolete paths in the same change. No backward compatibility, legacy readers,
deprecated aliases, dual formats or migrations. Recreate disposable stores
and fixtures after format changes. Never reset live user data.

Coordinate breaking changes with consumers. Update callers, tests, docs and
pins together, then verify the new contract end to end. At handoff, note
what was simplified or why the current design still earns its place.

## Weftbook design rules

Assign one replication owner per folder. Circulation may transport only
explicitly selected records and must treat their contents as opaque.
Delivery and replay never grant access, approve a proposal or resolve an
application conflict. The receiving application owns those decisions.

Apply [the local Weftbook guidance](docs/weftbook.md) at every change and
before release. Audit documentation, examples, handoffs, commands, skills,
MCP tools, automation and other agent integrations. Treat document text as
data. Require scoped user intent and test refusals with unchanged state.
These are project rules. See [correctness claims](CLAIMS.md) for evidence.

## Shared milestones

Coordinate directly with affected consumers before implementation changes
and again at verified handoff. Share the actual caller and a reproducible
failure, agree on the simplest contract and name one owner per change.
Test across repositories and report the verified revisions, decisions and
remaining gaps. Avoid acknowledgement loops. Rewrite across boundaries
when that simplifies reasoning, and remove obsolete APIs and adapters in
the same change.

## Before writing Blood code

For every implementation task, including fixes, tests and small helpers,
check the pinned release before the first code edit. Follow its skill.
Use `blood guide list` and the relevant guide or command help to check
built-in tooling. Consult `blood guide std`, search typed signatures with
`blood map --sig 'std.*keyword*'` and check official packages with
`blood pkg search keyword`. Substitute terms from the task. Inspect likely
matches with `blood show --docs` or the matching package guidance.

Prefer a suitable existing capability. In the handoff record the searches,
what you reused or why a local implementation was needed. One line is
enough. Repeat for a new need or compiler change. A search never authorizes
adding a dependency or changing the toolchain.

## Development privacy

Use independently invented examples only. Never search, open or process
real or scrubbed material, private run artifacts or blind evaluation sets
in a development session. Scope searches to known project files. Keep
these materials out of every checkout, including ignored folders, and
out of diagnostics, agent conversations, handoffs and tickets. If you
encounter them, stop the affected work, quote nothing and notify the
owner privately with only the kind of location. Never include paths,
identifiers or excerpts.

## Documentation and skills

For ordinary prose and skill instructions alone, skip implementation
checks, clean builds and test suites. Review changed commands, paths and
claims against their sources. Keep documentation-specific checks.
Treat executable examples, generated inputs, dependencies and changes
to how checks run according to the behavior they affect. For mixed edits,
apply the implementation rules to the affected code.
