# Recovering a writer from a backup

Read this before adding records to a restored or copied Circulation history.
Circulation is a library for exchanging records between copies of a history.
Each copy that adds records is a **writer** with its own number. A **tick** is
the counter value that orders its records. If two copies use the same number,
they can create different records with the same identity.

A snapshot records a writer ID and clock. It cannot tell whether that writer
has since appended elsewhere. A file lock on one copy cannot protect another
copy. If you lose a receipt, check what the other copy (the **peer**) holds now.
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
2. For a replacement writer, read the backup with `Replica.restore`.
   Create `Replica.new(fresh)` and call `replacement.receive(restored)`.
   Check the imported keys and payloads.
   Historical entries retain their original writers. The next append uses
   the fresh writer and advances past the largest imported tick, assuming
   clock space remains.
3. Persist the replacement separately and reopen it. Check its writer and
   history before allowing edits. Reconcile only authorized records with
   intact peers. A tail lost from every copy cannot be reconstructed.
4. If incompatible branches already exist, keep both for application review.
   A fresh ID protects future edits only. Never silently relabel old keys or
   discard a branch. Equal writes already collapsed need independent evidence
   to distinguish them.

## Application boundaries

Circulation compares immutable entries. The application owns ID allocation,
profile activation and endpoint authorization. Revalidate grants, delivery
progress and local bindings separately. A new writer ID cannot authorize
[replay of a previous selection](sender-retry.md).

Fibril's offline writer also supplies an operation prefix. A draft
locator is local and cannot establish that the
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
Marrow at `17088a5` issues the account on profile initialization. Its fork
operation preserves receipts and assigns a distinct account. A fork still
needs a separate writer reservation before authoring replicated entries.

[Clone regressions](../writer_reuse_tests.blood) and the
[bounded proof and disposable disk test](../writer_recovery_tests.blood)
use invented histories. See [proof limits](../CLAIMS.md).

## Interrupted installation

Run the [installation example](../recovery_install_tests.blood) with
`blood test recovery_install_tests.blood recovery_refusal_tests.blood --engine native`.
It uses a full replica backup in a disposable, trusted directory. Fibril
must use its selected journal delivery for a distinct peer so that local
bindings stay private.

The application provisions one unused writer and binds the reservation to
one immutable backup and one dedicated destination. Serialize provisioning
through activation. All writers must cooperate on the destination lock.
The example receives reservation state as an input. Its caller must keep
that state authoritative across restarts and exclude concurrent activation.

- With a pending reservation, lock the destination and reject writer IDs
  already visible in the backup. If absent, install by durable replacement.
  A timeout can leave the new file visible before its directory is flushed.
- Retry with the same reservation. For an exact match, flush the directory
  again and reopen. Refuse any other bytes, including a valid later edit.
  Blind replacement would delete that edit and allow its key to be reused.
- Ready means the snapshot was checked. Record activation durably before
  authoring. If activation is uncertain, stop and resolve it first. Once
  activated, never run installation with that reservation again, even if
  the file disappeared. A missing file alone cannot prove nonuse.

The [proof](../CLAIMS.md) models atomic replacement. The disk example
injects errors before rename and at directory flush. Neither simulates
power loss or supplies a durable identity registry.
