# Follow a notification topic

Use Circulation to send a short update to another device that may be
offline. A publisher adds immutable records to its own replica. A subscriber
can receive the same topic through multiple routes and dismiss an alert
locally. No central account or notification server is required.

## Try it with two private stores

Run from the repository root on a POSIX machine. The example uses a new
temporary directory and two distinct writer numbers. Keep the same writer
number for the lifetime of a store. Never give a second writer a copy of
an active store or reuse a number after losing its history.

```sh
work=$(mktemp -d) || exit 1
blood --frozen build --offline link_lab.notifications.main -o "$work/circulation" || exit 1
cd "$work" || exit 1
./circulation --store desk init 11
./circulation --store tablet init 22
./circulation --store tablet subscribe builds
./circulation --store desk publish builds "Preview ready" --priority high --ttl 3600
./circulation --store desk export builds >builds.json
./circulation --store tablet import builds <builds.json
./circulation --store tablet notifications
```

Expect `11-1 [builds] high  Preview ready` within the hour. The ID is the
original writer and logical tick. Two intentional publications with the
same message have distinct IDs. To dismiss this one and try the same
delivery again, run

```sh
./circulation --store tablet acknowledge 11-1
./circulation --store tablet import builds <builds.json
./circulation --store tablet notifications
```

The second import prints `Added 0` and the list is empty. An acknowledgment
is local to this store. It gives the publisher no evidence of delivery
or attention. Use `subscriptions` to list topics and `unsubscribe builds`
to stop future imports and hide that topic. Resubscribing shows retained
unread notices again.

## Inspect a missing publish reply

If a publish reply is lost, keep the store and check it before publishing
again. For example, suppose writer 11 published `Ready` twice to `builds`
in a fresh store and missed the second reply. The writer can list IDs
without subscribing or displaying messages.

```sh
./circulation --store desk notice-ids builds
```

In this example the output is `11-1` and `11-2`, one per line. To inspect
the second record, choose its ID explicitly.

```sh
./circulation --store desk review-one builds 11-2
```

The list includes dismissed and expired records, ordered by tick and
then writer. A valid topic with no retained records prints nothing.
Neither command changes the store. Matching text or position alone cannot
tell you which attempt created a record. If the result is unclear, stop.
Publishing again creates another record.

## Carry just one alert

Use this when the recipient may see one alert but not the rest of the
topic. Use a fresh example directory with the same binary and create
two new stores. The first and third messages deliberately have equal
text. The review names the third record only.

```sh
./circulation --store sender init 11
./circulation --store reader init 22
./circulation --store reader subscribe builds
./circulation --store sender publish builds "Ready"
./circulation --store sender publish builds "Other"
./circulation --store sender publish builds "Ready"
./circulation --store sender review-one builds 11-3
```

Review the topic, ID, message, priority and expiry locally. Even dismissed
and expired records remain available for review. The digest covers the
canonical record, including its original writer and tick. It identifies
neither a person nor an audience. Approve the recipient and the transfer
separately. Retain the reviewed digest as `SENDER_DIGEST`. Use a new private
output path and stop on any failure.

```sh
(set -C; ./circulation --store sender export-one builds 11-3 "${SENDER_DIGEST:?}" >one.json) || exit 1
```

Carry only that file. The recipient must independently verify the sender,
selection and approval, keeping the expected digest as `RECEIVER_DIGEST`.
Never derive that decision from the incoming file. Use the restricted
command at both ends. Ordinary `import` accepts a whole topic.

```sh
./circulation --store reader import-one builds 11-3 "${RECEIVER_DIGEST:?}" <one.json
./circulation --store reader notifications
```

Expect `Added 1` and only `11-3`. An exact retry adds zero. An extra
record, even one already stored, refuses the entire import. A later
separately approved full import can fill the gaps. Single-record exports
use the same topic snapshot format and carry no local acknowledgment.

## Watch for new alerts

Open three terminals in the same private example directory. In the first,
start a publisher for one approved topic. Give it a new output directory
each time so it cannot take over someone else's feed.

```sh
./circulation --store desk serve builds channel
```

In the second, follow the feed. You can start the follower before the file
exists. With `--from`, both terminal and desktop alerts are limited to the
selected topic, including locally queued alerts while the feed is offline.
Other subscriptions stay unread.

```sh
./circulation --store tablet follow --from builds channel/feed
```

In the third, publish another message.

```sh
./circulation --store desk publish builds "Tests passed"
```

The follower prints the new alert once in this session. Stop either
process with Ctrl-C. Run `follow` alone to watch all local subscriptions,
including updates imported by other processes. Append `--desktop` to
either follow command to also request Linux desktop popups via
`/usr/bin/notify-send`. This sends the alert text to the desktop session.
Leave it off for sensitive topics. A failed popup leaves the alert unread.
Restarting the follower presents unread alerts again.

`follow --from` checks the subscription before each feed read, even when
the file is missing or unchanged. If it sees that you unsubscribed, it
exits with status 3 without importing or showing more alerts. A read
already in progress can finish. Unsubscribing keeps the topic history.
To resume, subscribe again and start a new follower.

The two processes check for changes every half second. Only the selected
topic goes into the feed. For separate machines, carry the exported file
over an approved channel or arrange for an existing trusted file carrier
to atomically replace the receiver's feed file. Share only that feed, never
the store. Assign one owner per replicated folder. These commands open no
network listener and cannot wake a sleeping device. Catch-up uses the
complete selected history, so missing an intermediate file is harmless
when the later snapshot includes those records.

## Choices and limits

- Use case-sensitive topic names of 1–64 ASCII letters, digits, hyphens
  or underscores. Publish 1–2,048 UTF-8 bytes on one line. Publication
  rejects control characters and the Unicode line and paragraph separators
  (U+2028 and U+2029) before allocating an ID.
  Priority is `low`, `normal` (default) or `high`. It affects presentation,
  never record order. `--ttl` accepts 1–31,536,000 seconds. Omit it for
  no deadline. Visibility depends on the receiving clock.
- A topic export includes its entire plaintext history, even expired,
  dismissed or relayed records. Only export to an audience approved for
  all those records. Expiry hides alerts and does not erase them. Use a
  new topic for a different audience. Subscribing grants no access.
- Authenticate each source independently. The importer checks topic,
  format and record consistency. Writer numbers are not authenticated
  identities. A conflicting record or a new entry claiming the receiver's
  writer number refuses the whole import. No message executes commands.
- Use a private local filesystem with trusted parent directories, file
  locks and atomic replacement. Stores and input snapshots are limited
  to 4 MiB each. This example suits small feeds. There is no compaction.
  Exit 2 indicates usage and 3 indicates refusal. On exit 1, preserve the
  files and inspect local state before retrying. A failed flush or output
  can leave a completed write. Reimporting an unchanged snapshot is safe.
  Publishing again allocates a new record.

## Embedding

[Notifications](../notifications.blood) wraps the in-memory Replica.
Use `Notifications.new`, `subscribe`, `publish`, `export_topic`,
`import_topic`, `unread` (UTC seconds), and `acknowledge`. For a single
record, list retained IDs with `notice_ids(topic)`, choose one for
`review_one`, then pass a `NoticeKey` containing the ID and
reviewed digest to `export_one` or `import_one`. Save a private
`snapshot` and reopen with `Notifications.restore`. The caller owns
storage, authorization, clocks and transport. See the
[relay and replay examples](../notifications_tests.blood) and
[bounded claims](../CLAIMS.md#notification-replay).

Older stores and incoming records can contain either separator.
`restore` and import accept those canonical records unchanged. Both
`unread` and `review_one` return the original message. Escape separators
only for display so the stored bytes, ID and reviewed digest stay intact.

The inbox, `follow` and popup body show `\u2028` and `\u2029` for these
characters. Literal backslash text can look the same there. For an exact
review, decode the JSON on the `Notice` line from `review-one`. It uses
`\u2028` for the separator and `\\u2028` for the literal text, with the
same distinction for U+2029.
