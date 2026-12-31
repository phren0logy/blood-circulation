# Restarting an offline restore

The [offline edit example](offline-edit-restore.md) passes `Reserved` and
`Activated` by hand. The [caller example](../restore_caller_tests.blood)
reads both the writer number and its state from a separate file on every
attempt. Run it with the existing test-only [installer](../recovery_install_tests.blood)
from the workspace root.

```sh
BLOOD_JOBS=1 blood test restore_caller_tests.blood --engine native --skip-tag desktop
```

Use one trusted, private directory per restore. One application owner
serializes setup, installation, activation and edits, including the gap
between destination locks. Keep the same paths without aliases.

1. Place the selected immutable snapshot at `backup`. Obtain an unused
   writer from the application under its [recovery rules](writer-recovery.md).
   Call `begin_restore(root, 54)` once for the example writer. It creates
   `owner/state` under a new directory. Keep `owner` outside anything you
   restore or roll back.
2. After a clean exit, call `resume_restore(root)`. The caller reads the
   record, runs the installer against `backup` and `active`, then records
   activation before returning `Ready`. Only then may the owner append.
   A busy lock leaves the record unchanged. Retry in the same directory
   once the lock is free. Preserve an occupied destination for review.
3. After activation, another install returns `Reused` even if `active`
   disappeared or was rolled back to the exact first installation. In the
   example, another first edit would reuse writer 54 at tick 2. Keep the
   rolled-back copy read-only and follow writer recovery again.

On any error, withhold edits. An installation or activation write may
already be visible. Inspect the original files and resolve uncertainty
before continuing. Never recreate a missing or damaged record from the
backup. A valid older copy of `owner/state` cannot be detected here.

The disk test reopens files within one process. A separate in-memory test
checks missing and malformed records. This illustrates clean restart under
single ownership. It adds no library guarantee, writer allocator, protection
against direct appends outside the caller, or power-loss recovery.
