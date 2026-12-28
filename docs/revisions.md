# Offline revision review

The [executable experiment](../revision_tests.blood) uses one invented
document and the existing append-only replica. Run it with
`blood test revision_tests.blood --engine native`. No application API,
stored replica format or dependency changed.

## What is a current version?

A revision contains a replacement or a deletion marker and the parents
it supersedes. A head is a revision that no known child supersedes.
A deletion remains in history and can conflict with an offline edit.
Two writers can also resolve the same conflict differently. Keep both
decisions visible for a second review. Sorting by tick and writer gives
deterministic presentation, never a winner.

A parent reference includes writer, tick and the hex BLAKE3 digest of the
Blood JSON encoding of the entire entry, including document, body and
parents. This assumes stable encoding and no digest collision in the
fixture. It provides no authentication. Use one encoding for this
experiment and rebuild the disposable fixture when it changes.

Selection can omit a conflicting key. A receiver might already have a
different revision at that key. Checking just writer and tick would then
attach a child to content its author never saw. The projection checks
each parent against earlier entries of the same document and requires
a strictly smaller tick. Missing or mismatched ancestry blocks review.
A child arriving before its real parent becomes usable once that parent
arrives. If a different entry occupies the key, the core rejects the
conflicting import. Recovery from writer reuse remains outside this model.

## Review and replay

Read the complete ordered head list and present all choices. Immediately
before appending a decision, recompute the heads and compare the exact
list with what the reviewer saw. The test uses one mutable replica borrow.
Reject an empty, incomplete or changed view without modifying the log.
A resolution names all reviewed heads as parents. A later sibling can
reopen review. This local check cannot account for unseen remote work.

The [claims ledger](../CLAIMS.md) separates the finite approval proof
from the scenarios. The oracle uses a fixed graph and bit masks instead
of traversing the implementation's parent links. Further examples compare
independent replicas, including replay after snapshot restore. The scope
excludes forged input, arbitrary graphs, authenticated authors, physical
deletion, disk transactions and simultaneous store writers.

## Design review and consumers

- Keep the revision projection in tests until an application needs it.
  It reads private entry metadata. Public `lines` returns only text.
  Fibril already freezes review and export together using its own operation
  IDs. No caller needs a second replication API or a catalogue migration.
- Keep direct intersection for co-located logs and range audits for separated
  peers. Both establish entry membership. Neither decides ancestry, grants,
  review policy or whether removing a tag deletes a document.
- [Continuum and Dashtext](testing.md#selection-and-replay-for-fibril) motivate
  stale-review checks and explicit conflict handling. [Fibrine](ecosystem.md#fibrine)
  remains a comparison for add-only membership. Whole-revision selection
  does not require a text CRDT. A Hemodiff-style comparison could display
  differences later without owning the choice of parents.
- Before exposing editing, coordinate a real caller's identity requirements,
  test recovery when an ancestor cannot be obtained, and exercise competing
  review commits through a single durable owner. Stale review must fail
  inside the same transaction that publishes the decision.
