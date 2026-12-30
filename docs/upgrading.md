# Following Blood releases

Before a compiler upgrade and again before releasing, check the official
[release list](https://github.com/anomalyco/blood/releases), including
prereleases. Use the newest published release immediately. Exclude drafts
and branch snapshots. Keep the root and all lab workspaces free of
`toolchain:` entries and leave `BLOOD_TOOLCHAIN` unset in shells and CI.
Only an exceptional hold may override this policy. Record its reason,
affected workspaces and precise removal condition in the handoff.

## Check the effective compiler

```sh
blood guide upgrading
blood update --check
blood toolchain list
blood --version --json
```

The rollout check can report success while a new release is still rolling
out or available only as a prerelease. Compare with the published list.
If behind, install the exact new release and change the machine default.
Set `NEW` to the published version without the leading v.

```sh
blood toolchain install "${NEW:?set NEW to the published version}"
blood toolchain default "$NEW"
blood --version --json
```

If the manager cannot install a prerelease, use the official release
distribution and verify its version. Report any unavailable build.
Check the effective version from the root and from each workspace in
`lab/cicatrix`, `lab/diagnostics` and `lab/sera`.

## Review changes

Read the installed release's `share/migrations/UPGRADE.md`, API diff
and rewrite rules. Review storage, language and capability changes.
Check `blood guide std`, `blood guide packages`, `blood pkg search`,
`blood map --sig` and `blood show --docs` for replacements for local code.

Preview `blood pkg update --dry-run` and update affected first-party
packages before testing rewrites. Preserve unrelated Git revisions.
Preview `blood rewrite --from "$OLD" --to "$NEW"` using the previous
and current release numbers. Review before adding `--apply`. Remove
any compiler pins the rewrite generates. Keep dependency locks, inspect
their diffs and start with new disposable stores. Preserve unrelated work.

## Refresh skills from the release

Refresh only the compiler copy. Keep the adjacent
[Circulation Blood skill](../.agents/skills/circulation-blood/SKILL.md)
under local ownership and check its commands against the new release.

Check for local changes first. Copy the entire matching release's
`share/skill` into [.agents/skills/blood](../.agents/skills/blood/SKILL.md),
including hidden files, examples, references and signatures. Remove obsolete
skill files. Include the release root's LICENSE inside the skill directory.
Never hand-edit the upstream copy. Check installed agent skills as well.

```sh
release="$HOME/.blood/default"
cat .agents/skills/blood/.version
diff -r -x LICENSE "$release/share/skill" .agents/skills/blood
cmp "$release/LICENSE" .agents/skills/blood/LICENSE
```

## Verify

Run [package setup](../README.md#package-setup) with an empty external
cache in a clean checkout. Check the [optional labs](diagnostics.md#before-relying-on-a-package)
against their documented dependency revisions, including [Sera](sera.md)
and [Cicatrix](cicatrix.md).

```sh
blood pkg fetch --frozen
blood check
blood test --skip-tag desktop
blood run workflow.main -- verify
```

Record the compiler identity, warnings, proof counts, mutations and
restart results in [claims](../CLAIMS.md) and the handoff. Recheck
[Oath's embedded image and BIR](oath.md) separately with
`blood-oath --version --json`. Prove and replay fresh certificates
and repeat negative controls. Report any mismatch or unsupported claim.
Keep historical results scoped to their actual image. Never downgrade
the workspace compiler to match an external verifier.

## Blood 0.0.27 review

We compared the [release notes and attached migration files](https://github.com/anomalyco/blood/releases/tag/v0.0.27)
with the installed release and checked the four workspace manifests,
lockfiles and call sites. The rewrite preview proposed no source edits.

- SQLite opens now seed each connection. The [lease regression](hemocyte.md#check-a-rollback-in-memory)
  branches an exported image after an aborted write. The process drill
  still reopens a real database. No caller handles raw SQLite JSON offsets.
- [Recovery replay](coag.md) distinguishes a fresh trial's campaign seed
  from an absent seed on strict replay. Retiring Coag also removed the
  workflow and link lab's test-only scheduler grants.
- The three `.pid()` notes refer to spawned child processes. No caller
  uses macOS Unix peer credentials. No live macOS PID test was needed.
  Offline staging has no network step. I2P uses a local SAM socket and
  Iroh keeps QUIC in the [external adapter](../lab/REPLACEMENTS.md).
  No Blood TLS or crypto backend was added.
- The project exposes no MCP server, HTTP file service, terminal event
  decoder, YAML reader, telemetry exporter, gRPC client, hot reload host
  or Wasm instance. Their changed defaults do not govern these commands.
  The [agent guidance](weftbook.md#command-failures-and-agent-integrations)
  still requires local approval. The README film's staging and refusal
  steps remain unchanged.
