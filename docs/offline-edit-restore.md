# Offline edit and backup restore

What happens when one copy of a note is restored from an older backup while
the original writer keeps editing offline? This single-host caller exercise
combines [writer recovery](writer-recovery.md) with
[offline revision review](revisions.md) using only the existing Circulation
APIs and disk test helpers. No core code, stored format, `link_lab` code, or
dependency changed.

Run the focused native test offline with:

```sh
BLOOD_JOBS=1 blood test offline_edit_restore_tests.blood --engine native
```

## Why this case is separate

The [recovery installation test](../recovery_install_tests.blood) checks
installing an older backup onto a fresh reserved writer using plain lines,
without revision parents or review conflicts. The
[competing disk review test](../durable_review_tests.blood) checks stale-head
refusal and explicit conflict resolution on disk, but starts every branch from
an already distinct writer without restoring a backup.
[offline_edit_restore_tests.blood](../offline_edit_restore_tests.blood) covers
the gap where both happen to the same note.

## Caller sequence

1. **Create a base note and immutable backup:** Writer `7` writes an invented
   base revision (`"lantern draft"`) and publishes both an immutable backup
   snapshot and its own active store on disk.
2. **Edit offline on the original store:** Writer `7` appends a competing
   revision (`"north lantern"`) against the base head on its active disk file.
3. **Restore the old backup onto a fresh reserved writer:** Attempting to
   install the backup using writer `7` is refused (`Reused`). Installing the
   backup onto a separate file with a fresh reserved writer (`8`) succeeds
   (`Ready`) and leaves the backup file untouched.
4. **Edit offline on the restored store:** After activation, writer `8`
   appends its own competing revision (`"south lantern"`) against the same
   base head. Retrying installation with the activated reservation is refused
   (`Reused`).
5. **Reconcile and reopen the disk conflict:** Both stores exchange records
   and publish their updated snapshots. Reopening either disk file shows both
   offline edits (`(2, 7)` and `(2, 8)`) as current heads.
6. **Withhold stale overwrites:** Attempting to save a decision using only the
   old base head or only one branch returns `Stale` and leaves the disk bytes
   unchanged.
7. **Resolve both parents explicitly:** Saving a fresh decision
   (`"combined lantern"`) naming both competing heads succeeds (`Saved`) under
   writer `8` at tick `3`. All four records remain in history, a duplicate
   resolution against the old conflict is withheld as `Stale`, reconciling back
   to the original store converges both reopened files on the single resolved
   head, and the backup snapshot remains unchanged.

## Scope and boundaries

- Runs offline on a single host with disposable files and cooperative locking
  per store file.
- The application still owns writer reservation, activation durability, and
  conflict resolution policy; delivery and replay never pick a winner.
- Inherits the limits documented in [revisions.md](revisions.md) and
  [writer-recovery.md](writer-recovery.md): no network transport, no
  simultaneous multi-host access to one file, no power-loss simulation, and no
  authenticated authorship.
