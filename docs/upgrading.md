# Upgrading Blood in blood-circulation

Start with `blood guide upgrading`. Blood is pre-alpha. Keep the previous
compiler installed, preserve outstanding edits, and use disposable data.
The worked example below moves from 0.0.25 to [0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26).
Substitute the actual old and new versions for later upgrades.

## Discover and stage

`blood update --check` checks the stable rollout. Exit 0 can also mean no
rollout for this machine, 1 means an update is available and 2 means an
error. `blood update` installs stable and changes the default. It leaves the
workspace pin alone. For reproducible upgrades select the version explicitly.

```sh
blood toolchain list
blood toolchain install 0.0.26
BLOOD_TOOLCHAIN=0.0.26 blood --version
```

Review the new toolchain's `share/migrations/UPGRADE.md`, `api-diff.txt`
and `to-*.blood` under `~/.blood/toolchains/v0.0.26/`. Check silent
behavior changes, messages about storage formats and package capabilities.
Read `share/skill/SKILL.md` and its references. Recheck built-ins with
`blood guide std`, `blood guide packages`, `blood pkg search`,
`blood map --sig` and `blood show --docs`. Look for custom code we can retire.

## Preview and apply

The override selects the new compiler while the manifest still pins the old
one. Update first-party dependencies before previewing rewrites. An old
`verify` lock can block the preview. Review the lock diff and preserve
independently pinned Git dependencies unless explicitly upgrading them.

```sh
BLOOD_TOOLCHAIN=0.0.26 blood pkg update --dry-run
BLOOD_TOOLCHAIN=0.0.26 blood pkg update verify
BLOOD_TOOLCHAIN=0.0.26 blood pkg fetch
BLOOD_TOOLCHAIN=0.0.26 blood rewrite --to 0.0.26 --from 0.0.25
BLOOD_TOOLCHAIN=0.0.26 blood rewrite --to 0.0.26 --from 0.0.25 --apply
```

Prefer a clean checkout. With work in progress, inspect the entire preview
before explicitly permitting `--allow-dirty`. Review notes even when the
only edit is the pin. For this upgrade none of the six flagged Tape uses
called `reject` or `assume`. `blood rewrite --list` shows individual passes.
`blood toolchain use 0.0.26` changes the pin alone. A full `--to` rewrite
normally updates it already. Check for deferred changes and bridge releases.

## Refresh the repository skill

Use the release matching the new `workspace.blood` pin. For a standalone
installation, verify `blood --version` and use that installation's root.
Replace the whole [repository skill](../.agents/skills/blood/SKILL.md)
so files removed upstream disappear too. Check for local edits first.
Copy the complete `share/skill` directory, including hidden `.version`,
examples, references and both signature files. Add the release root's
`LICENSE` inside the copy. Leave the project license alone.

Check the result against the release before committing it with the pin.
The recursive comparison below should print nothing.

```sh
release="$HOME/.blood/toolchains/v0.0.26"
cat .agents/skills/blood/.version
diff -r -x LICENSE "$release/share/skill" .agents/skills/blood
cmp "$release/LICENSE" .agents/skills/blood/LICENSE
git status --short -- .agents/skills/blood
```

## Verify and switch the default

For a cold cache, verify [package setup](../README.md#package-setup)
against the committed upgrade in a clean checkout.

```sh
blood --version
blood pkg fetch --frozen
blood lint --fix --dry-run
blood check
blood test --skip-tag desktop
blood run workflow.main -- verify
blood toolchain default 0.0.26
blood toolchain list
```

Check the actual proof counts, mutation assertions, restart checks, compiler
warnings and CLI output. Update version references and [claims](../CLAIMS.md).
Rerun any external campaign separately. [Blood Oath 0.7.4](ecosystem.md#blood-oath)
embeds Blood 0.0.26, BIR 32. Repeat proof, replay and the false-bound control.
Recheck its version and regenerate certificates before attributing a proof
to a new compiler. A previous compiler's result remains historical evidence.

On this workstation the Codex and Claude Blood skills resolve through
`~/.blood/default/share/skill`. Verify each skill's `.version`, `pkg.sig`
and `std.sig` after changing the default. In a pinned workspace always load
the exact version's skill first. Check [upstream](https://github.com/anomalyco/blood/tree/HEAD/skills/blood)
separately for changes since the release. A fresh machine may need those
skill links set up once.

If migration fails, restore the previous manifest, lock, repository skill and affected source
changes together. Keep unrelated edits. Use `blood toolchain default`
with the previous version if the machine default was switched. Start with
new disposable stores and rerun verification.

## Check dependency availability

Repeat the [offline dependency checks](diagnostics.md#before-relying-on-a-package)
before removing the previous toolchain. Review the separate diagnostics
workspace pin and test its adapter on the candidate compiler. Record a
decision to upgrade, replace or retire incompatible dependencies.
