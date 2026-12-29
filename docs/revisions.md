# Offline revision review

What should happen when two people edit the same document offline? This test
keeps both versions and models a person's choice. It uses Circulation to
exchange records between copies of a history (called **peers**). The
experiment handles the review decisions separately.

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
- [Related application designs](testing.md#selection-and-replay-for-fibril) motivate
  stale-review checks and explicit conflict handling. [Fibrine](ecosystem.md#fibrine)
  remains a comparison for add-only membership. Whole-revision selection
  does not require a text CRDT. A Hemodiff-style comparison could display
  differences later without owning the choice of parents.
- Before exposing editing, coordinate a real caller's identity requirements,
  decide how to recover when an ancestor cannot be obtained, and serialize
  local review commits through one durable owner. Stale review must fail
  inside the same transaction that publishes the decision.

## Competing reviews on disk

Run `blood test durable_review_tests.blood --engine native`. The [application
fixture](../durable_review_tests.blood) uses disposable files and the existing
snapshot encoding. Only tests gain filesystem and environment access. No
application dependency, public API or second storage format is needed.

Two reviewers on one device can independently inspect the same heads.
A decision attempts the sibling lock, reloads the file, validates every
parent and the reviewed heads, then replaces the snapshot with
`Fs.write_durable` in stable mode while holding the lock. Another
descriptor must fail to acquire ownership even at the rename boundary.
After a busy result or timeout, release ownership and start again from
the file. Never save an old in-memory candidate over a newer decision.

| Injected interruption | Observed on reopen | Retry with original heads |
|---|---|---|
| Before rename | Original siblings | Either reviewer can commit first |
| Before parent-directory flush | First decision visible | Both old reviews are stale |

The finite proof checks both choices of first reviewer, both publication
outcomes and both retry orders. It exercises the actual review logic and
snapshot codec under exclusive ownership. The host test injects failures
in the filesystem calls and compares reopened files for the same eight
cases. These tests cannot guarantee persistence after a power cut between
rename and directory flush. A timeout alone cannot tell the caller whether
its decision survived. A stale response requires inspecting current history.

Independent offline stores have no shared owner. Both can resolve the same
heads. After exchange and reopen, both decisions remain heads. A third
late sibling invalidates the pending two-way review. Only a fresh decision
naming all three heads unifies the branches, and all seven records remain.
Separate disk examples reject missing and substituted ancestors without
changing the file, then accept the complete ancestry on a fresh store.

For Marrow, keep draft identity, review policy, and the meaning of deletion
in the application. This fixture assumes every local writer shares the
same lock. Setup and offline exchange are serialized by the harness. It
does not cover simultaneous device access to a shared file, live drafts,
remote permission checks or recovery of a lost writer identity.
