This Blood workspace contains the Circulation library, demo and verification workflow.
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test --skip-tag desktop` after edits.

Read the Blood skill for the pinned compiler before editing Blood code.
Use ~/.blood/toolchains/v<version>/share/skill/SKILL.md with the version from workspace.blood.
Also consult ~/.codex/skills/blood/SKILL.md for upstream changes. Prefer the installed compiler’s guide if they differ.
The upstream skill at https://github.com/anomalyco/blood/tree/HEAD/skills/blood may change between releases.
Run `blood run workflow.main -- verify` before finishing. It includes lint, uncached tests and the CLI build. Use disposable data. Start fresh after model changes. Do not add schema migration or compatibility code.

Prefer idiomatic Blood packages, services, test blocks and compiler commands.
Write new scenarios and assertions in Blood. Track every non-Blood exception
in lab/REPLACEMENTS.md with its native target and removal checks.
