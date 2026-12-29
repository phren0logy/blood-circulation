# Restarting a selected transfer

Use this when a program that shares selected Circulation records stops before
it knows whether they arrived. Circulation is a library for exchanging records
between copies of a history. The other copy is the **peer**. Each copy that
adds records is a **writer**. A **tick** is the counter value that orders
its records. This guide describes a tested example.

**Recheck both decisions before replay.** Retain the sender's review and
obtain current, independent receiver acceptance for the entire selection.
If either is missing, stop. In the [counterexample](../sender_retry_tests.blood),
ticks 1 and 3 have identical text. Comparing logs cannot tell which one
the sender approved. Full reconciliation also exposes private tick 2.

This guide covers a test of journal entries. For a staged file, follow
[offline release recovery](paired-link.md#inspect-an-interrupted-release).
Neither procedure approves an application import or restores access.

## What to retain

For this test-only example the application durably saves one trusted
approval before sending anything. Each field answers a separate question.

| Field | Why it remains |
| --- | --- |
| Approving sender | A relay can approve entries authored entirely by another writer. |
| Destination | Two devices can have identical histories and different permissions. |
| Ordered writer and tick pairs | Positions shift on late imports. Equal text cannot distinguish independent edits. |
| Digest of each reviewed entry | A restored fork can reuse a key with changed content. Reuse the [review key](../version_key_tests.blood) to check the document and text as well. |

The record contains no copied payloads, positional mask, progress cursor,
pending list, retry count or acknowledgement flag. Digests can cost more
than short payloads. The design avoids a second source of truth and makes
no storage savings claim. An application already retaining an equivalent
review can use it directly. Do not write a second Circulation approval.

## How to resume

1. Resolve current authorization and endpoint identities in the application.
   Stop if the decision is unavailable, expired or revoked. The fixture
   assumes trusted local storage. A digest cannot authenticate a grant.
   In the [offline handoff fixture](../sender_retry_tests.blood), the
   application supplies the receiver’s explicit acceptance separately.
   Compare it with the entire approved scope before filtering. Matching
   only the missing entries could hide a changed decision about a record
   already delivered. Neither an earlier write nor a lost reply implies
   acceptance. Withdrawal blocks retry but cannot retract a prior write.
2. Reopen the sender journal. Resolve every approved key against the sender
   and verify its contents **before** consulting peer state. Missing or
   replaced history, invalid order and wrong endpoints require fresh review.
3. By default, rebuild and replay the approved subset using only the sender
   journal and the intended destination ID. Duplicate entries add zero.
   When fresh peer evidence is already available, optionally filter out
   records the peer holds. A divergent approved key raises `Collision`
   at the receiver on replay or during filtering. A private conflict
   outside the selection cannot widen the transfer.
4. Deliver under the receiver lock. After a lost reply, have the receiver
   check its own state. Restart at step 1. Stop if a repeated operation could
   duplicate an unresolved application change.
   An empty plan describes current membership only. It cannot confirm an
   earlier directory flush or rule out subsequent rollback. The
   [duplicate delivery example](../selected_exchange_tests.blood) retries
   directory confirmation before reporting success.

The [disk test](../sender_disk_tests.blood) sends the last selected record
first, cuts publication before rename or during directory flush, drops the
batch, then reopens both stores and changes both histories. A lower writer
shifts the original positions. The retry sends either both approved entries
or just the first. Missing acceptance, partial acceptance and a different
revision under the same writer and tick leave the reopened file unchanged.
The accepted batch excludes the private gap and both later drafts.
A subsequent rebuild is empty. The [refusal cases](../sender_refusal_tests.blood)
check malformed approvals, endpoint substitution and conflicting histories.

The filtered exercise has both histories locally. For that optimization, a transport
must obtain scoped membership evidence without exchanging private logs.
The [rollback regression](../sender_retry_tests.blood) shows how a peer can
lose an edit between filtering and delivery. Replay the full approved subset
or recheck membership after a rollback. This requires no new durable state.
The existing [pipe outbox](../workflow/outbox.blood) retains ticket identity
for a different contract that accepts delayed acknowledgements without
direct access to the receiver. This example does not remove that need.
It introduces no production format, network protocol or durable grant service.

Run the bounded proof and examples with the current Blood release.

```sh
blood test sender_retry_tests.blood sender_disk_tests.blood sender_refusal_tests.blood --engine native
```
