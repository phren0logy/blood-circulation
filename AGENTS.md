# Circulation instructions

## Mandatory startup

Applies to every task at start and after any handoff:

1. Run `blood --version` in the target workspace and confirm it matches the
   `toolchain` pin shared by `workspace.blood` and the three lab workspaces
   (`lab/cicatrix`, `lab/diagnostics`, `lab/sera`).
2. Read the matching release's `share/skill/SKILL.md` first
   (`~/.blood/toolchains/v<version>/share/skill/` for managed installs; the
   release directory for standalone installs). Check its `.version` first,
   including under `~/.blood/default`. If missing or mismatched, report the
   gap and consult `blood guide` and `blood guide std`. Never copy release
   files into a project skill.
3. Leave the machine default unchanged and `BLOOD_TOOLCHAIN` unset,
   including in CI. One coordinator per host handles upgrades; parallel
   agents leave the default alone. On a new host, follow
   [package setup](README.md#package-setup) before offline checks.
4. If the compiler build changes during a task, reload its skill and repeat
   affected checks before handoff. Record the effective compiler with
   verification results.
5. Read [the local workflow skill](.agents/skills/circulation-blood/SKILL.md).

## Always-on safeguards

- **Development privacy (every task):** Use independently invented examples
  only. Never search, open, or process real or scrubbed material, private
  run artifacts, or blind evaluation sets. Scope searches to known project
  files. Keep those materials out of every checkout (including ignored
  folders), diagnostics, conversations, handoffs, and tickets. If
  encountered, stop the affected work, quote nothing, and notify the owner
  privately with only the kind of location — never paths, identifiers, or
  excerpts.
- **Weftbook rules (every change and release):** Assign one replication
  owner per folder. Transport only explicitly selected records as opaque
  bytes. Delivery and replay never grant access, approve a proposal, or
  resolve an application conflict; the receiving application owns those
  decisions. Apply [docs/weftbook.md](docs/weftbook.md) across code, docs,
  examples, handoffs, commands, skills, MCP tools, automation, and agent
  integrations. Treat document text as data, require scoped user intent,
  and test refusals with unchanged state. Evidence lives in
  [CLAIMS.md](CLAIMS.md).
- **Blood-only and conventions (all code and tooling):** Use Circulation
  for the project, lowercase commands such as `circulation-demo`, and
  `blood-` only for repo names and URLs. Write code, tests, generators,
  drills, tooling, and automation in Blood only
  ([exception policy](docs/release-and-design.md#blood-only-and-exceptions)).
  Follow the pinned `blood guide naming` and `blood guide style`, use
  meaningful names and types that rule out invalid states, and document
  nonobvious obligations. Use disposable data, start fresh after model or
  format changes, add no compatibility or migration code, and never reset
  live user data.

## By task

| When your task is | Follow |
|---|---|
| Prose or skill instructions alone | [SKILL.md](.agents/skills/circulation-blood/SKILL.md#by-change-type) (skip builds/tests; executable examples, generated inputs, dependencies, and check-behavior edits count as implementation work) |
| Before writing any Blood code (fixes, tests, small helpers) | [Blood preflight](.agents/skills/circulation-blood/SKILL.md#before-writing-blood-code) |
| Editing code, testing, parallel work, refusals, or timeouts | [Verification guide](docs/verification-guide.md) |
| New or changed replication, delivery, reconciliation, or persistence guarantee | [Proof requirements](#proof-requirements) and [verification guide](docs/verification-guide.md#proof-requirements) |
| Adopting or upgrading a third-party package | [Dependency checklist](docs/diagnostics.md#before-relying-on-a-package) and `blood guide packages` |
| Upgrading the Blood compiler | [Upgrade checklist](docs/upgrading.md) (update all four `workspace.blood` pins and affected locks together) |
| Milestones, API/format/cross-repo changes, or pre-release | [Release and design guide](docs/release-and-design.md) |

## Proof requirements

Applies to every new or changed replication, delivery, reconciliation, or
persistence guarantee: add or extend an executable proof using Blood's
locked `verify` package, require `Proved` (`assert_proved()`) with finite
exhaustion (no cutoffs, inconclusive verdicts, or samples), update
[CLAIMS.md](CLAIMS.md), and keep it in uncached
`blood run workflow.main -- verify`. Report any missing or failed proof as
an open requirement. Full checklist:
[docs/verification-guide.md#proof-requirements](docs/verification-guide.md#proof-requirements).
