# Circulation

Circulation is an experimental [Blood](https://github.com/anomalyco/blood)
library for apps that exchange records after working offline. It compares
two copies, adds missing records and ignores exact repeats.

This illustration of the [offline parcel exercise](docs/i2p.md#offline-parcel-and-status-exercise)
shows a simulated file transfer. A desk computer saves two pieces of
a trail map before the connection breaks. After a check and a new approval,
the tablet sends only the missing pieces. When the final reply gets lost,
a [status check](docs/architecture.md#recovery-and-disposal) confirms the
desk saved the map without sending it again. Saving the file gives no
permission to open or import it.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/media/circulation.png">
  <img src="docs/media/circulation.gif" width="960" alt="A tablet resumes a four-piece map transfer at piece three, then checks that the desk saved the map.">
</picture>

[Open the silent GIF (16 seconds, 159 KiB)](docs/media/circulation.gif?raw=true)
· [Silent MP4](docs/media/circulation.mp4?raw=true) · [Animated WebP](docs/media/circulation.webp?raw=true)

The [core library](replica.blood) works in memory. Your app handles files,
network connections and permissions.

| Circulation does | Your application does |
| --- | --- |
| Finds missing records and adds them in the same order on every copy | Chooses which records may be shared, and with whom |
| Ignores exact repeats | Saves data and moves it between devices |
| Refuses a delivery that contradicts a record it already has | Asks a person to settle competing edits |

Records are only ever added. Circulation does not merge the text of two edits,
and it does not check who sent something. **Receiving a record gives nobody
permission to open anything else.**

## Quick start

This runs a demo in memory, with no devices or network to set up. You need Blood
to build anything that uses Circulation, and Clang 16 or later. Follow Blood's
[setup steps](https://github.com/anomalyco/blood#get-started).
The [workspace](workspace.blood) and three optional labs pin Blood 0.0.30.

```sh
git clone https://github.com/phren0logy/blood-circulation.git
cd blood-circulation
```

### Package setup

On a new POSIX host, run `blood toolchain install 0.0.30` with network
access, then `blood --version` from the checkout. In a trusted checkout
you can instead run `BLOOD_TOOLCHAIN_AUTO=1 blood --version` once to
install the pin. Do this before offline or frozen checks. Leave
`BLOOD_TOOLCHAIN` unset and keep your machine default. Change pins only
as part of an [explicit upgrade](docs/upgrading.md).

Blood keeps downloaded packages outside this folder. Run this once with
network access, from a checkout without local changes. Stop if
[package.lock](package.lock) changes.

```sh
blood pkg fetch &&
git diff --exit-code HEAD -- package.lock &&
blood pkg fetch --frozen
```

To test setup in isolation, set `BLOOD_PKG_CACHE` to a new empty directory
outside the checkout for the entire sequence.

### Run the demo

```sh
blood run demo.main
```

The [demo](demo/main.blood) uses an invented shopping list on three devices.
The laptop collects entries from the desktop and the phone. It sends the phone
two deliveries. The first is lost and the second arrives twice. On retry, the
laptop finds the gap and fills it.

```text
Phone before retry  Bread, Eggs
Desktop  Milk, Bread, Eggs
Laptop  Milk, Bread, Eggs
Phone  Milk, Bread, Eggs
```

The demo worked if the last three lists match. “Milk” was in the lost delivery,
and no item appears twice.

The three “devices” are variables in one program. The demo opens no network
connection and discards the lists on exit. It shares **every document** in each
copy. A document here is a named list, such as `shopping`. Each entry in it is
one **record**. The next example shares only some records.

## Use it in your own program

You do not need a copy of this repository for this. Start in a disposable
directory outside it. The last command downloads a published version of the
library.

```sh
blood new sync_demo
cd sync_demo
blood pkg add github:phren0logy/blood-circulation@8490103e237381ca772c859871d30b8ebffe31e6 --name circulation
```

Replace the generated `main.blood` with this. The laptop shares two shopping
entries and keeps an invented diary entry to itself.

```blood
namespace sync_demo

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError, NotFound, circulation.ClockExhausted, circulation.Collision } {
    let laptop = circulation.Replica.new(1)
    laptop.append("shopping", "Bread")?
    laptop.append("diary", "Private entry")?
    laptop.append("shopping", "Milk")?

    // One choice per record, oldest first. The diary entry stays behind.
    let reviewed = laptop.selected([true, false, true])?

    let phone = circulation.Replica.new(2)
    let first = phone.apply(reviewed)?
    let retry = phone.apply(reviewed)?
    std.sys.Stdio.write_out("added $first, retry added $retry\n")?
    std.sys.Stdio.write_out("${std.text.join(phone.lines("shopping"), ", ")}\n")?
    std.sys.Stdio.write_out("diary entries ${phone.lines("diary").len()}\n")?
}
```

`blood run` prints

```text
added 2, retry added 0
Bread, Milk
diary entries 0
```

A `Replica` is one copy of the history. A copy that creates records is a
**writer**. The other copy in an exchange is its **peer**. Give each writer
its own number. Never assign that number to another writer.

`append` can fail with `circulation.ClockExhausted`. The largest storable
tick is `u64.MAX - 1`. At that tick the history remains readable and
an attempted append leaves it unchanged. An imported entry can take a
replica straight to that limit. When accepting outside files, enforce
your application's clock limit before merging. Retrying the same write
cannot create room for another tick.

## Choose what to replicate

Each new record gets a counter value, called a tick, that is higher than any its
writer has seen. Records are ordered by tick, then by writer number. Two writers
can add the same text and both records are kept. If a delivery has different
content for a tick and writer already present, `apply` fails with `Collision`
and adds nothing from it.

- **Selected records.** Let the user review the records, then call
  [`Replica.selected`](selection.blood) and keep the batch it returns. Do not
  reuse the list of choices after an edit, because positions can shift and
  expose a different record. Check references in the text. A gap in the ticks
  can hint at other activity, even when the text stays private.
- **Entire history.** Use this only when every record may be shared. Call
  `source.batches_for(target, limit)` and then `target.apply(batch)` for each.
  `limit` is the most records per batch and must be above zero. All missing
  records are still held in memory. Each batch is added on its own, so plan
  again after an interruption.

## Recover safely

| Situation | Next step |
| --- | --- |
| The sender restarted | [Rebuild the exact selection](docs/sender-retry.md) from the saved review. Check that both sides still agree before sending again. |
| A delivery receipt may be out of date | [Ask what the receiver has now](docs/testing.md#receiver-rollback-over-pipes), within the permitted records. Past delivery does not prove the record is still there. |
| A backup was restored, or a copy was cloned | [Stop before adding records](docs/writer-recovery.md). Reserve a new writer number unless you can confirm exclusive use and the latest counter value. |
| Release of a single staged envelope was interrupted | [Compare the destination with the staged payload](docs/paired-link.md#inspect-an-interrupted-release). Retry only with the original envelope and fresh receiver approval. |
| You have a parts checkpoint after an interruption | [Compare the destination with the checked pieces](docs/chunks.md#compare-the-destination-without-accepting). If the [checkpoint is closed](docs/chunks.md#close-a-stopped-checkpoint), inspect locally only. Do not retry transfer or release, even with prior approval. If it is open, get fresh receiver approval before retrying release, even with all pieces present. |
| The fixed two-file binary drill ended without a clear result | After both processes stop, [check the run marker and both files](docs/binary-endpoints.md#inspect-an-uncertain-finish). Use a fresh directory to repeat the drill. |
| Both local stores survived a restart, but the last attempt is unclear | [Inspect both counters and the saved pieces](link_lab/recovery.md) without spending an attempt to distinguish a lost reply (`staged`, no missing pieces) from unfinished pieces or unfinished staging before confirming status or approving a higher transfer attempt. |
| A single-file transfer ended without confirmation | Stop both peers, preserve both stores, and [check both sides locally](link_lab/stream.md#inspect-an-uncertain-finish). With fresh approval and an attempt above both counters, [pair `query` with `answer`](link_lab/stream_status.md#pair-query-with-answer-under-fresh-approval) on a new stream or in a fresh private local mailbox: stop without resending if staging is confirmed, or approve a higher transfer attempt across stream, private mailbox, or an eligible [UTF-8 file envelope](link_lab/parcel_receive.md) if delivery is unfinished. |

A match shows only what is there now. It neither proves prior acceptance nor
authorizes release. Keep conflicting files intact for review.

A local save, a confirmed delivery and acceptance by the receiving application
are three separate events. Report only those you have checked.

## Send notifications

[Publish and follow a topic](docs/notifications.md) across private stores.
Catch up after a disconnect, dismiss an alert locally, or watch new messages
with optional Linux desktop popups. No central service is required.

## Optional delivery experiments

The library does not send anything. These labs show ways to do it. You need none
of them to use the library. Start with the first, which needs no network. The
later ones record research and assume networking experience. Use invented data
only.

- **[By file](docs/paired-link.md#offline-handoff).** The sender prepares a
  reviewed UTF-8 text file of up to 4 MiB. The receiver must approve those exact
  bytes before it is released. No network connection is opened. See
  [how Marrow and Fibril preview a released file](docs/paired-link.md#carry-a-marrow-or-fibril-file).
  Apps can [stage a new private file](docs/paired-link.md#stage-from-an-application)
  without a shell. A [local handoff check](docs/paired-link.md#release-directly-to-a-picker)
  exercises refusal and retry. Pass the receiver's approved digest to
  the picker so it can detect a file changed after release.
- **[Resume a file transfer](docs/chunks.md).** Save checked pieces in
  a private folder and request only the missing ones. The same 4 MiB
  limit applies. A fresh receiver decision releases the complete file.
- **[Between two paired computers](docs/paired-link.md#send-a-reviewed-export).** This sends a
  reviewed text of up to 384 bytes over Tailscale, a private network service. You
  can also try it on one computer.
- **[Through Iroh](docs/iroh.md#receiver-controlled-pairing)**, an outside
  connection library. The receiver approves storing and then releasing one file.
  It needs a separate adapter that you trust. In one
  [trial between two networks](docs/iroh.md#automatic-path-selection), the
  connection started through a relay server and switched to a direct path. Allow
  automatic switching only if the user approves both routes.
- [Resuming over Iroh](docs/iroh.md#withdrawal-during-a-live-write) survived
  a sender kill mid-piece on loopback and through a public relay. A delayed
  receipt for identical bytes could not confirm the new attempt.
- [Public I2P via SAM](docs/i2p.md#public-i2p-trial) tried I2P, a network
  designed to hide who is talking to whom, through SAM, its interface for
  programs. The trial failed its first
  lookup. With fresh destinations in the reverse direction, it detected
  EOF at 4,096 bytes and verified a new 64 KiB stream from byte zero.
  [Ten private trials](docs/i2p.md#router-restart-and-long-outages)
  also recovered from router crashes and link outages. All live router
  tests ran on one host, and anonymity was not tested. The fixed-frame
  probe also includes [split `receive` and `send` endpoint roles](docs/i2p.md#run-separate-endpoints-on-two-hosts)
  checked offline in SimNet (with an earlier disposable two-process
  loopback run at `61dbf5b` without routers); live two-host router
  execution is untested and live I2P remains unavailable for caller
  parcels.
- [Slow-link reconciliation](docs/slow-link.md) looks for missing records with
  fewer back-and-forth messages. It runs two workers with
  separate stores. When a repair is too large or a concurrent edit makes
  it stale, the sender checks the history in smaller ranges before sending
  batches. [Grouping the questions](docs/slow-link.md#batching-exact-questions)
  reduced the oversized trial from 10,168 turns to 278.
  [Grouping receipts](docs/slow-link.md#pipelining-delivery-receipts)
  brought it down to 127. Skipping ranges the receiver confirmed were
  empty brought it to **18 turns** with all 154 saves. The workers can
  [stream one record](docs/slow-link.md#streaming-one-entry) up to 8 MiB
  encoded. After a complete exchange, the [outbox](docs/exchange-progress.md)
  remembers what the peer confirmed. Edits made during the exchange wait
  for the next delivery.
- [Finding a device's address](docs/discovery.md) covers optional checks on
  an address reply. In the [live renewal trial](docs/iroh.md#live-renewal-before-a-delayed-answer),
  an old answer was refused even after permission was granted again.
  A [public relay trial](docs/iroh.md#public-lookup-during-resumable-delivery)
  also resumed a transfer after the sender stopped during lookup.
- [Many devices at once](docs/mesh.md) simulates 25 devices, a withdrawal
  while messages are in flight and a 30-day outage.

The [pair_protocol package](docs/bloodchat.md#package-boundaries) checks which
kinds of connection were approved. It opens no connections or files. Programs
that use only the library do not need it.

## Where other projects fit

Circulation does not need either of these projects.

- [Hound](https://github.com/phren0logy/blood-hound) brings
  [Fibril](https://github.com/phren0logy/blood-fibril), Avidity and
  Affinity into one workspace for tagging and search. Its Tags package
  uses Circulation for tag history and decides who may read each file;
  the archived Fibril repository preserves earlier revisions referenced
  by existing trials.
- [Marrow](https://github.com/phren0logy/blood-marrow) is an offline scratchpad.
  In one [two-note trial](docs/paired-link.md#two-selected-notes) it hands a
  fixed export to a separate delivery program. Marrow keeps each draft's history
  and checks for conflicts.

Weftbook is a separate set of rules for handling shared notes. The
[rules for choosing and delivering records](docs/weftbook.md) are written here,
so you do not need its repository.

See [how the phren0logy Blood projects fit together](docs/blood-ecosystem.md).

## Verification

These checks are for people changing the library.

Check selection and refusal locally without opening sockets.

```sh
blood test selection_replay_tests.blood link_lab/publication_race_tests.blood link_lab/publication_race_proof_tests.blood link_lab/publication_crash_tests.blood link_lab/offline_tests.blood link_lab/offline_proof_tests.blood link_lab/partition_tests.blood link_lab/inbox_tests.blood --engine native
```

For full verification in a disposable development checkout, run
`blood run workflow.main -- verify`. If your default compiler differs,
use the [pinned workflow commands](docs/upgrading.md#blood-0029-review)
so child processes also use the pinned release.
Verification includes [loopback UDP tests](link_lab/socket_tests.blood),
process interruptions, lint and a build of `circulation-demo`.
See [testing](docs/testing.md) and the [handoff](HANDOFF.md) for replay.

The [claims ledger](CLAIMS.md) separates bounded proofs from sampled
schedules and observed drills. The [combined recovery proof](workflow/recovery_model_tests.blood)
assumes one route and atomic file replacement. A successful handoff or
process restart cannot establish power-loss durability.

### Proof requirements

Every new or changed replication, delivery, reconciliation or persistence
guarantee requires an [executable proof](AGENTS.md#proof-requirements)
using Blood’s locked `verify` package. Check the implementation directly
or against an independent model. Require `Proved` and exhaustion of the
declared finite domain. Record assumptions and gaps in the claims ledger
and include the proof in the uncached workflow.

[Blood Oath 0.7.4](docs/oath.md) separately checks range splitting,
the last pending index and the decision to use an address hint. It runs
outside the normal verification workflow.

See the [roadmap](docs/ecosystem.md#circulation-roadmap),
[reconciliation costs](docs/reconciliation-costs.md) and
[upgrade checklist](docs/upgrading.md).

## Credit

[Fibrine by elcoosp](https://github.com/elcoosp/fibrine/tree/66e3eeabaa8fa407a6ba36e83f3ea1d67df6c53f)
inspired the claims ledger, merge laws, differential and mutation tests,
range reconciliation and package boundaries. Only the
[comparison tests](comparison/differential_tests.blood) use its pinned OR-Set.

- The [BloodChat whitepaper](https://github.com/bloodchat/core/blob/aa8fcf3/WHITEPAPER.md)
  inspired the [separation of
  route permissions from the path a connection actually used](docs/bloodchat.md).
- [I2P](https://i2p.net/en/docs/api/samv3/) defines SAM. [i2pd](https://github.com/PurpleI2P/i2pd) supplied the isolated routers.
- [Iroh](https://github.com/n0-computer/iroh) supplied the encrypted
  connections and signed address lookup in our [live trials](docs/iroh.md#live-public-discovery).
  Its public services help one device find another by ID. Finding a device
  gives it no permission to send or open a file.
- [Bloody Agents](https://github.com/hlix-ai/bloody-agents) inspired
  [tests for interrupted writes and retries](docs/ecosystem.md).
  [Coag](https://github.com/elcoosp/coag) inspired our [replay of the sequence
  of events](docs/coag.md) that exposed a failure.

## License

[MIT](LICENSE) © 2026 Andrew Nanton.
