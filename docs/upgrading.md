# Following Blood releases

Before a compiler upgrade and again before releasing, check the official
[release list](https://github.com/anomalyco/blood/releases), including
prereleases. Exclude drafts and branch snapshots. Keep the four workspace
pins until an explicit upgrade. Leave the machine default unchanged and
`BLOOD_TOOLCHAIN` unset in shells and CI. For an existing pin on a new
host use [package setup](../README.md#package-setup) before offline checks.

## Check the effective compiler

```sh
blood guide upgrading
blood update --check
blood toolchain list
blood --version --json
```

The rollout check can report success while a new release is still rolling
out or available only as a prerelease. Compare with the published list.
For an approved upgrade, set `OLD` to the existing pin and `NEW` to the
chosen release without the leading v. From the repository root run

```sh
blood toolchain install "${NEW:?set NEW to the published version}"
blood toolchain use "$NEW"
(cd lab/cicatrix && blood toolchain use "$NEW")
(cd lab/diagnostics && blood toolchain use "$NEW")
(cd lab/sera && blood toolchain use "$NEW")
blood --version --json
```

If the manager cannot install a prerelease, use the official release
distribution and verify its version. Report any unavailable build.
Check the effective version from the root and from each workspace in
`lab/cicatrix`, `lab/diagnostics` and `lab/sera`. Check the installed
skill version and read it before continuing. Update the README setup example.

## Review changes

Read the installed release's `share/migrations/UPGRADE.md`, API diff
and rewrite rules. Review storage, language and capability changes.
Check `blood guide std`, `blood guide packages`, `blood pkg search`,
`blood map --sig` and `blood show --docs` for replacements for local code.

Preview `blood pkg update --dry-run` and update affected first-party
packages before testing rewrites. Preserve unrelated Git revisions.
Preview `blood rewrite --from "$OLD" --to "$NEW"` using the previous
and current release numbers. Review before adding `--apply`. Confirm
all four pins still match. Keep dependency locks, inspect
their diffs and start with new disposable stores. Preserve unrelated work.

## Check the installed skill

Read the compiler's own skill using [AGENTS.md](../AGENTS.md). Check
its version in each affected workspace. Review the commands in the
[Circulation guide](../.agents/skills/circulation-blood/SKILL.md) after
the upgrade. No compiler files or licenses need copying into the project.

## Verify

Run [package setup](../README.md#package-setup) with an empty external
cache in a clean checkout. Check the [optional labs](diagnostics.md#before-relying-on-a-package)
against their documented dependency revisions, including [Sera](sera.md)
and [Cicatrix](cicatrix.md).

```sh
blood pkg fetch --frozen
blood pkg fetch --offline --frozen
blood check
blood test --skip-tag desktop
BLOOD_OFFLINE=1 blood run workflow.main -- verify
blood run workflow.main -- recovery
```

Record the compiler identity, warnings, proof counts, mutations and
restart results in [claims](../CLAIMS.md) and the handoff. Recheck
[Oath's embedded image and BIR](oath.md) separately with
`blood-oath --version --json`. Prove and replay fresh certificates
and repeat negative controls. Report any mismatch or unsupported claim.
Keep historical results scoped to their actual image. Never downgrade
the workspace compiler to match an external verifier.

## Blood 0.0.29 review

The [release](https://github.com/anomalyco/blood/releases/tag/v0.0.29)
kept BIR 33 and changed the store vintage to `0a10e4f8`. The four
workspaces use compiler `60aab0c7`. The root lock moved `bsqlite`, `sql`,
`sql.sqlite` and `verify` to `e81cbcb1`. Sera moved `cbor` and `msgpack`
to that revision. Git pins and capability grants stayed unchanged.

Rewrite previews proposed no edits. Sera's upstream one-argument
`msgpack.Reader.new` call still works with the new optional argument.
The [SAM tests](../link_lab/i2p_tests.blood) needed a manual change.
SimNet now encodes a virtual socket as a negative raw descriptor.
Passing it directly to `NetCtrl.reset_socket` gave a bad descriptor
instead of a connection reset in three cases. Use `virtual_id()` before
injecting a reset. No production transport or stored format changed.

With 0.0.28 as the host default, the first nested `blood check` expected
0.0.28 packages even though `blood --version` in the workspace reported
0.0.29. For a managed POSIX installation, scope the executable search
path to each workflow invocation after package setup.

```sh
PATH="$HOME/.blood/toolchains/v0.0.29:$PATH" BLOOD_OFFLINE=1 blood run workflow.main -- verify
PATH="$HOME/.blood/toolchains/v0.0.29:$PATH" blood run workflow.main -- recovery
```

## Blood 0.0.28 review

The [release](https://github.com/anomalyco/blood/releases/tag/v0.0.28)
kept BIR 33 and the store format. All four workspaces pinned 0.0.28
(`de7e0ab5`) with matching installed skill. The root lock moved `verify`, `bsqlite`,
`sql` and `sql.sqlite` to `c3b7430d`. Sera moved `cbor` and `msgpack`
to the same revision. The Git dependencies and grants stayed unchanged.

The migration rules concern removed OpenSSL providers and UI wheel
events. No owned source uses those APIs. The new packages and standard
library APIs supplied no replacement for range reconciliation or resume.
Workflow help already handles output errors directly. The change to
per-trial VM scheduling makes it important to run both the seeded VM
lane and the [recovery campaign](coag.md), even with no source changes.

### Repeating the lab previews

Keep each lab's documented checkout for its tests. Preserve the relative
path to [the recovery fixture](fixtures/recovery.ndjson) when copying
diagnostics. Copying only the lab caused an I/O error before comparison.

On 0.0.28, `blood rewrite` reported unbound adapter names with the
dependencies in nested Git checkouts. For a second preview, use a fresh
temporary copy of the assembled workspace with the same locked sources
and paths, excluding Git metadata and compiler stores. For example, from
the assembled lab directory on Linux:

```sh
preview=$(mktemp -d) || exit 1
tar --exclude=.git --exclude=.blood -cf - . | tar -C "$preview" -xf -
(cd "$preview" && blood rewrite --from 0.0.27 --to 0.0.28)
```

The root and all three lab previews then reported zero files to change.
Never apply edits to downloaded members or include them in a commit.
Run the actual checks against the original pinned checkouts.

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
