# Design, milestones, and release guide

This guide holds the design, exception, milestone, and pre-release rules
linked from [AGENTS.md](../AGENTS.md).

## Blood-only and exceptions

Applies to all code, dependencies, tests, test data generators, process
drills, tooling, and automation in this repository:

- Use Blood exclusively. Follow idiomatic Blood conventions in the pinned
  `blood guide naming`, `blood guide style`, and `blood guide testing`.
  Prefer native test blocks, typed services and layers, and the Blood CLI.
  Keep scenarios and assertions in Blood.
- Choose meaningful names and types that make invalid states
  unrepresentable, and document nonobvious obligations (invariants,
  ownership and cleanup, caller preconditions, and failure or refusal
  contracts).
- Only a compelling cryptography or security need can justify a non-Blood
  exception. Convenience, performance, and test framework availability do
  not qualify. Record the rationale, scope, Blood replacement target, and
  removal checks in [lab/REPLACEMENTS.md](../lab/REPLACEMENTS.md) before
  introducing an exception.

## Design review and simplification

Applies at each milestone, before changing a public API or stored format,
and when a second caller exposes an awkward abstraction:

- Establish behavior first with real callers, failure cases, and
  integration checks. Then simplify using current Blood guidance, existing
  types and packages, and clear ownership.
- Reverify behavior before optimizing. Measure speed and resource use on
  matched workloads with the same coverage, and keep the simpler version
  when gains do not justify added complexity.
- Read actual call sites. Keep one owner per responsibility, independent
  concerns separately usable, and the public surface as small as current
  workflows allow.
- Rewrite or delete weak designs now. Make breaking changes freely and
  remove obsolete paths in the same change. Keep no backward compatibility,
  legacy readers, deprecated aliases, dual formats, or schema migrations.
  Recreate disposable stores and fixtures after format changes, and never
  reset live user data.
- Coordinate breaking changes with consumers: update callers, tests, docs,
  and pins together, then verify the new contract end to end. At handoff,
  note what was simplified or why the current design still earns its place.

## Shared milestones

Applies when a change crosses repository boundaries:

- Coordinate directly with affected consumers before implementation changes
  and again at verified handoff.
- Share the actual caller and a reproducible failure, agree on the simplest
  contract, and name one owner per change.
- Test across repositories and report the verified revisions, decisions,
  and remaining gaps. Avoid acknowledgement loops.
- Rewrite across boundaries when that simplifies reasoning, and remove
  obsolete APIs and adapters in the same change.

## Shared project overview

Applies before handoff or release:

- Compare [the overview](blood-ecosystem.md) with the public copies in
  Marrow, Fibril, Avidity, and Affinity.
- Coordinate changes with their maintainers and copy the agreed text
  verbatim.
- Verify byte equality and report any unavailable or differing copies.

## Pre-release checks

Applies at significant feature milestones and before release:

### Complexity and dead-code scan

- Run `bandage --fail-on never` and `bandage complexity --fail-on never` on
  the project and each lab workspace (`lab/cicatrix`, `lab/diagnostics`,
  `lab/sera`).
- Use a source-only copy that excludes private inputs and downloaded code.
- Treat findings as advice. Check callers, proofs, and transitive
  capability requirements before deleting anything. Reverify and rescan
  after cleanup.

### README film

- Compare the [README film](../README.md) with the current workflow.
  Refresh it when a key capability deserves showing or the story could
  mislead a newcomer; keep the verified film when the workflow and story
  still match.
- Use Bloodshot to tell one short story with invented data verified against
  the library. Label illustrations clearly and distinguish application
  actions from library behavior. Keep editable sources private.
- Check that the looping WebP reads well muted, the reduced-motion PNG and
  alt text convey the outcome, and the linked MP4 plays with original
  sound.
- After verifying a refresh, commit and push promptly. Compare the files
  served by GitHub with the local originals and share the README and direct
  MP4 links.
