This Blood workspace contains the Circulation library, demo and verification workflow.
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test --skip-tag desktop` after edits.

Read the Blood skill for the pinned compiler before editing Blood code.
Use ~/.blood/toolchains/v<version>/share/skill/SKILL.md with the version from workspace.blood.
Also consult ~/.codex/skills/blood/SKILL.md for upstream changes. Prefer the installed compiler’s guide if they differ.
The upstream skill at https://github.com/anomalyco/blood/tree/HEAD/skills/blood may change between releases.
Run `blood run workflow.main -- verify` before finishing. It includes lint, uncached tests and the CLI build. Use disposable data. Start fresh after model changes. Do not add schema migration or compatibility code.

Use Blood exclusively for implementation, dependencies, tests, test data
generators, process drills, tooling and automation in this repository. Always
follow idiomatic Blood conventions. Consult `blood guide style` and
`blood guide testing`. Prefer native test blocks, typed services and layers,
and the Blood CLI. Keep scenarios and assertions in Blood.

Only a compelling cryptography or security need can justify a non-Blood
exception. Record the rationale, scope, Blood replacement target and removal
checks in lab/REPLACEMENTS.md before introducing one. Convenience, performance
and test framework availability do not qualify.
