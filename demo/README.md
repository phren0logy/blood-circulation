# Circulation demo

Run the built-in in-memory shopping-list demo or compare two separately
retained local replica snapshots without modifying either file.

To save two offline edits and retry after a lost reply in a fresh process,
try the [observatory question](observatory.md#stop-after-the-lost-reply-and-reopen-in-another-process).

## Run from the workspace

```sh
blood run demo.main
blood run demo.main -- --help
blood run demo.main -- compare --help
```

With no arguments, `circulation-demo` runs the three-device in-memory
shopping-list demo using invented entries. It opens no network
connections and writes no files.

## Compare two saved snapshots (read-only)

After restoring an older copy of a replica, compare two explicitly
supplied snapshot files before deciding whether to share again:

```sh
circulation-demo compare sender.snap restored-receiver.snap
```

Or from the workspace:

```sh
blood run demo.main -- compare sender.snap restored-receiver.snap
```

`LEFT` and `RIGHT` must be regular UTF-8 JSON snapshot files created by
`circulation.Replica.snapshot` (at most 4 MiB each; symlinks are
refused) for wholly shareable invented replicas.

### What the output means

- `shared` counts records present on both sides with the same
  `(writer, tick)` identity and identical contents. Identical visible
  text under different identities is not counted as shared.
- `only in left (missing from right)` and
  `only in right (missing from left)` report directional differences.
- No record text or document names are printed in the summary.
- Nothing is appended, applied, released, or written, and no receipts
  are altered.
- Membership reflects current local snapshots only. It neither proves
  prior acceptance nor authorizes sharing or release.
- If both snapshots declare the same writer ID, reserve a fresh writer
  ID before appending if one copy was restored or cloned.

### Exit codes

- `0`: Both snapshots were validated and compared with no identity
  collision.
- `1`: One snapshot could not be read or failed validation. Nothing was
  written and no recovery recommendation is made.
- `2`: Usage or argument error.
- `3`: Refused due to an identity collision (same writer and tick with
  different content). Actionable counts and recovery recommendations are
  withheld, and nothing was written. Keep both snapshots intact for
  manual review.

See `circulation-demo --help` and `circulation-demo compare --help` for
the authoritative option summary.
