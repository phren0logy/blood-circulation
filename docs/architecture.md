# Carrying one file across different routes

**Design proposal.** The common transfer contract and trials below
are targets for future implementation.

A laptop sends a scan to the office computer. The office saves it, but
the reply disappears. After approving another route, the laptop can ask
the same computer what it still holds **by transfer ID**. A staging
confirmation says only that the receiver saved and verified those bytes
at that point. It grants no permission to import or delete them.

An **arrival** records how something entered a case. The application
records each independent arrival even when the bytes match. Moving a
copy between the user's own devices never creates an arrival. One
arrival can need several transfers, or none.

## What exists today

Circulation's [in-memory replica](../replica.blood) reconciles append-only
records, ignores exact repeats and rejects contradictory entries.
[Selection](../selection.blood) and [storage](../storage/files.blood)
are separate. The following observations come from experiments with
invented data. [Claims](../CLAIMS.md) lists the bounds of the evidence.

| Experiment | What it shows | What remains open |
| --- | --- | --- |
| [Offline pieces](chunks.md) | The [checkpoint](../link_lab/chunks.blood) tracks 64 KiB pieces of one UTF-8 export up to 4 MiB. The receiver reassembles it in memory. | Files are plaintext. Local creation gives no evidence of remote staging. |
| [Paired UDP](paired-link.md) | Two hosts exchanged selected records over an existing Tailscale network. The [socket code](../link_lab/socket.blood) filters addresses and packet sizes. | This is a UDP lab. There is no Tailscale adapter that establishes membership, service identity or path policy. |
| [Iroh](iroh.md) | An external adapter exercised endpoint checks, direct and relay modes, and [interrupted writes](../lab/iroh/write_cut_tests.blood.in). One trial over Tailscale reported direct Iroh paths and zero Iroh relay bytes. | Those counters say nothing about relays beneath Iroh. Paths can change between samples. |
| [I2P](i2p.md) | The [SAM stream exercise](../link_lab/i2p_transfer.blood) replies after comparing a complete 64 KiB frame. | A checked frame establishes no durable save. |
| [Simulation](../link_lab/mesh_tests.blood) | Controlled schedules exercise interruption and replay. | Synthetic peers cannot establish live authentication. |

The rest of this document proposes public library boundaries and tests.
The labs do not yet implement this common contract or establish production
security.

## Which library does a caller need?

- **Circulation's pure replica** reconciles records without a network,
  filesystem, pairing service or request model. A caller that only wants
  to send a file can skip it entirely.
- **A separate binary transfer package** moves one opaque file per
  transfer. It checks lengths, piece integrity, progress and completion.
  Give it access only to the frozen input, private staging area and
  approved carrier operations for this transfer. It needs no folder
  traversal, unrestricted network access, replica or job semantics.
  The caller groups multiple transfers and decides what to do if only
  some arrive. A group has no implicit atomic commit.
- **Optional carrier adapters** implement only the operations they can
  support. A file carrier can write pieces without a connection. A stream
  may lack status queries. Expose limits and unsupported operations
  explicitly. Keep provider libraries, addresses and credential handling
  inside the adapter.
- **Work delegation** is an independent design for coordinating work.
  Local callers can delegate without a transfer. A receiver can stage
  a file without taking responsibility for any work.

The application selects the export, retains its source revision, sets
policy and decides on release, import and conflict review. Assign one
replication owner per folder. A provider connector reconciles changes
in the source system, including edits and removals since its last
checkpoint. It can run without a UI. Neither a carrier receipt nor a
screen refresh tells it which source changes have been reconciled.

Product rules stay in the caller. Continuum's short-lived clipboard
must stay off disk, so it bypasses durable transfer entirely, including
retry queues and staging. Practice may optionally transfer a selected
administrative record. Receiving it grants no access to case evidence.
Neither product needs a special mode in the transfer package.

## What survives a route change?

| Identifier | Owner and lifetime |
| --- | --- |
| Device ID | The application establishes a stable identity through trusted pairing. A replacement device gets a new ID and no inherited grants. |
| Binding revision | The application records which route credentials currently represent that device. Independently verify changes and advance the revision. A label, address, discovery result or replica writer number cannot establish continuity. |
| Route credential | The adapter proves control of a particular endpoint or service credential. Its validity can end while the device ID stays the same. |
| Transfer ID | The sender generates a fresh random ID for each deliberate delivery and durably saves it **before sending**. Bind it to both device IDs, purpose, byte length, digest and immutable piece plan. |
| Attempt ID | Reserve a fresh ID before each try. Record the transfer, route, credentials, binding revisions and current permission decision. Retire superseded attempts and ignore their callbacks. |
| Work key | The requester and work ID identify one request across routes. The application keeps that key and its input manifest outside the transfer package. |

A route switch preserves both the transfer ID and any associated work
key. Give the new attempt its own ID. Query the authorized peer by
transfer ID with a fresh challenge. Authenticate the reply against the
challenge, peer, attempt and transfer, then compare the expected file
description. A manifest or digest can match several deliveries and must
never serve as the lookup key. An old receipt cannot answer a new query.

The transfer digest covers the exact exported bytes. An application
content ID might identify a logical document across encodings. Neither
identifies a delivery or proves origin. Keep [reviewed version keys](sender-retry.md)
and the whole source revision with the application's selection. Retain
the frozen bytes or a way to recover them exactly for the approved retry
period. Never rebuild from a changed source under the same transfer ID.

## Who checks before disclosure?

1. The application obtains scoped intent for the actor, devices, action,
   purpose, run, file, validity period and allowed routes. Include what
   each discovery service, relay and carrier may learn. The receiver
   independently decides what it will accept and what status it may reveal.
2. Before lookup or contact, the application checks the adapter's declared
   limits and enforceable properties against that intent. Even a lookup
   can expose an identifier. Withhold file metadata and bytes until the
   adapter verifies the bound peer and enforces the required path and
   confidentiality. The transfer package checks the active attempt before
   handing over each piece. The adapter must stop writes when its conditions
   cease to hold. Refuse a requirement the stack cannot enforce throughout.
3. After a wait, restart or route change, recheck permission, binding and
   capabilities. Automatic switching is allowed within the preapproved
   set after these checks. Obtain new permission **before** using any
   other route. If an adapter can change paths internally, constrain all
   possible paths up front or decline the attempt. A later path sample
   cannot protect an earlier disclosure.

Retiring a credential invalidates attempts that rely on it. Resume only
after independently binding a current credential to the same device,
checking current authority and verifying the saved transfer and pieces.
A new attempt can reuse that progress. A replacement device cannot.
Revocation stops further authorized work. Cancel outstanding writes where
possible and record what may already have crossed.

**Offline delivery** needs a separately verified recipient and approved
protection for the medium before writing. Carry the plan and pieces
privately. The receiver checks them against its own approval before
staging. A missing-piece list or fresh authenticated answer can travel
back separately. Without a return path the sender remains unconfirmed.
Offline copies cannot be recalled or learn immediate revocation. If the
decision requires live checks, leave the file unsent.

## Recovery and disposal

The receiver keeps private state for each transfer. Reject a conflicting
description under an existing ID without changing saved state. Count only
verified, recoverable pieces as **partial**. Verify the whole file and
durably save it before reporting **staged**. An exact retry returns the
existing state without creating a second copy for that delivery.

The sender starts **prepared**. After a possible write, a lost response
leaves the outcome **unknown**. Confirm staging only from an authenticated
reply matching the active attempt and transfer, or a fresh status answer.
On retry, ask first. Resume missing pieces if partial. If status is
unavailable, replay only while the receiver can safely recognize repeats.
Expired evidence does not prove absence. Stop for review when repetition
could duplicate an effect.

Release to a destination requires fresh receiver approval for the exact
file. Never overwrite different bytes. After [interrupted release](paired-link.md#inspect-an-interrupted-release),
inspect the destination with the original envelope and renewed approval.
Only the application can authorize and report import. Keep the original
source and any released copy outside transfer cleanup.

Agree on retention before sending. On discard or expiry, stop attempts
and durably close the transfer before removing its staging references,
manifest and temporary files. Reject late packets even after restart.
Keep a closure record while old approvals could still be used. Before
forgetting it, ensure those approvals can no longer open a transfer.
An unsolicited piece can never create one. A new delivery needs fresh
authorization and a new ID.

The sender retires its frozen copy separately. If another authorized
transfer or queue still needs the same stored bytes, remove only the
closing transfer's access and report that the bytes remain. Reclaim
storage after the last permitted use ends. Retry interrupted cleanup
after restart and report each side separately. If physical erasure is
required, resolve any conflict with shared retention before accepting
the transfer. File removal alone cannot prove erasure on disk, in
backups, on carried media or at a remote device.

## When can the laptop go offline?

Only staging belongs to transport. The independent **Work delegation**
design defines how to recover a request, assignment or uncertain external
action. Each participant answers a different question.

| Question | Evidence the caller needs |
| --- | --- |
| Are the bytes staged? | The receiver confirms verified, durable staging for this transfer. |
| Can the office carry on without the laptop? | The coordinator verifies every required input against the request and checks it can still read and use each one while the laptop is offline. It secures retention for the queued work and durably records responsibility before acknowledging it. |
| Who will run it? | The coordinator records a separate assignment to an authorized worker. |
| What came back? | The coordinator checks the worker's report against the assignment, exact inputs and revision. A return transfer can only confirm staging of the output. |
| Did the requester collect the result? | The authorized collector saved, reopened and verified the exact result. Only that action can produce a collection receipt. |
| May it change the case? | The application checks current access and the whole source revision. A person reviews and approves the specific proposal before it is applied. |

Temporary staging can expire overnight. The coordinator needs its own
durable copy or an enforceable hold that survives staging cleanup.
If it cannot secure viable inputs, leave responsibility unconfirmed.
After a lost acknowledgement, ask the coordinator by work key before
relying on it. A transfer receipt cannot answer that question. Text in
the scan cannot authorize a worker, a rental or a change to the case.

## Shared trial across applications

Use an invented three-page, 5 MiB binary scan. On page 2 two boxes
are labelled “Yes”. The upper box is marked. The lower box is empty.
An empty box does not mean “No”. The application preserves both positions.

1. Record two independent case arrivals, blue and green, with identical
   bytes. Exclude blue offline. Select green alone and pin its revision.
   Green includes a separate continuation sheet.
   The laptop sends the scan and sheet under separate transfer IDs. Both arrival records remain
   distinct and the copy creates no third arrival.
2. Lose the scan's staging reply and interrupt the sheet. Restart, approve a different route,
   verify the same office device and query the original transfer ID on
   a new attempt. Resume the sheet under its own ID. The caller waits for both files. Submit the original work key twice
   and verify one durable commitment from the office before relying on
   it overnight. Expire staging and verify the queue still has its input.
3. Assign the work. Lose the response to an approved overnight rental
   launch. Restart and cancel. Keep the launch outcome unknown and issue
   no second launch. Locate the rental by its original effect ID with
   the provider. Confirm shutdown separately and preserve any charges.
4. Revise green before the result returns. Keep the result tied to the
   earlier revision as history where retention is allowed. Never apply it automatically. Leave revised green and excluded blue
   untouched. An expert may save and sign with unresolved findings. No transfer status establishes an arrival, an answer on
   the form, a work decision, a rental outcome or human approval.

## Conformance scenario for the proposed package

Test each carrier separately from the application trial. Use an opaque
5 MiB fixture with zero bytes and invalid UTF-8. Compare the exported
and recovered bytes independently. No scan reader or work queue is needed.

1. Deliberately send the identical file twice to the same device for the
   same purpose. Expect equal digests, distinct saved transfer IDs and
   independent staging decisions. Neither delivery may satisfy the other.
2. Drop the first delivery's response after durable staging. Restart both
   sides. Expect unknown at the sender. Retry on another preapproved route
   with a new attempt and fresh status challenge. Reject the delayed reply.
   Confirm the original staging once, without another copy or import.
3. Interrupt the second delivery after one verified piece. Discard it,
   crash during cleanup and restart. Check that late pieces cannot reopen
   it, its private references are gone, and the first delivery and
   original source remain intact. Repeat with shared storage and verify
   retained bytes are reported accurately. Expect zero imports.
4. Repeat with a retired credential, substituted device, unapproved relay,
   changed byte and revoked lookup permission. Check the precise refusal
   point, what actually crossed and unchanged destination. A one-way
   carrier must leave remote status unknown. A smaller carrier must refuse
   the file before disclosure.

Run supported cases offline, in simulation and through live adapters.
Test delegation independently. Keep failing schedules and demonstrate
that planted faults trip the intended assertions. Before claiming delivery
or durability, prove bounded transitions against the implementation,
record assumptions in [Claims](../CLAIMS.md) and exercise real restarts.
Process termination alone cannot establish power-loss durability.
