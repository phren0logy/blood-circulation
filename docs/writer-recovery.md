# Recovering a writer from a backup

A snapshot records a writer ID and clock. It cannot tell whether that writer
has since appended elsewhere. A file lock on one copy cannot protect another
copy. Losing a peer receipt only calls for rechecking what that peer holds.
Losing confidence in the writer's identity or latest clock requires a
decision **before the next append**.

For example, restore writer 7 at tick 1 twice. Both copies append at tick 2.
If both append “pine” to “trail”, the second delivery looks like a retry.
If one appends “birch”, the conflicting batch fails with `Collision` when
the keys meet. If one copy first learns a later tick, both writes can merge
without warning. Successful reconciliation cannot establish exclusive use.

## Recover before writing

1. Keep the old snapshot read-only. Resume the same writer only when the
   application can establish exclusive ownership and an intact latest clock.
   Otherwise reserve a previously unused writer ID across the full replication
   group, including disconnected devices. The largest visible ID plus one
   cannot establish freshness. Stay read-only if allocation is uncertain.
2. Read the backup with `Replica.restore`. Create `Replica.new(fresh)` and
   call `replacement.receive(restored)`. Check the imported keys and payloads.
   Historical entries retain their original writers. The next append uses
   the fresh writer and advances past the largest imported tick, assuming
   clock space remains.
3. Persist the replacement separately and reopen it. Check its writer and
   history before allowing edits. Reconcile with intact peers to recover
   missing records. A tail lost from every copy cannot be reconstructed.
4. If incompatible branches already exist, keep both for application review.
   A fresh ID protects future edits only. Never silently relabel old keys or
   discard a branch. Equal writes already collapsed need independent evidence
   to distinguish them.

## Application boundaries

Circulation compares immutable entries. The application owns ID allocation,
profile activation and endpoint authorization. Revalidate grants, delivery
progress and local bindings separately. Fibril's offline writer also supplies
an operation prefix. A draft locator is local and cannot establish that the
prefix is unused. In Fibril, two decoded copies bound different private
drafts to operation `7:2`. Identical shared metadata made delivery a no-op.
Use selected delivery to a fresh catalogue for a distinct peer. The tested
replacement retained `7:2`, authored `8:2` and imported no private bindings.

Marrow's submission ID identifies a retry even after a
writer change. Resolve an uncertain submission against the original durable
receipt before stale checks. Keep the original request identity and contents.
Two cloned owners can independently assign request 2 and draft 2 to
different notes. Cross-retry then fails with `ReusedRequest`. Marrow needs
a fresh profile token before registering a clone or rolled-back profile.
Allocating that token remains an application responsibility.

[Clone regressions](../writer_reuse_tests.blood) and the
[bounded proof and disposable disk test](../writer_recovery_tests.blood)
use invented histories. See [proof limits](../CLAIMS.md).
