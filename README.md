# Circulation

A local-first replication experiment written in Blood. The first prototype
replicates append-only lists between in-memory replicas without a server.

## Run

Use Blood 0.0.25 from the repository root.

```sh
blood run demo.main
blood run workflow.main -- verify
```

The [demo](demo/main.blood) gives three offline devices one shopping item
each. The laptop collects both other devices’ entries and carries the combined
list back to them. Desktop and phone never exchange data directly.

```text
Phone before retry  Bread, Eggs
Desktop  Milk, Bread, Eggs
Laptop  Milk, Bread, Eggs
Phone  Milk, Bread, Eggs
```

## How it works

Each writer has a unique numeric ID and a logical clock. An append moves the
clock past every tick the writer has already observed. The [library](replica.blood)
orders concurrent entries deterministically by tick and then writer ID.
Receiving the same entry twice has no effect. Two independent appends of
identical text both survive. Reusing an entry ID for different data rejects
the whole incoming batch.

The caller must assign a distinct ID to each writer. A replica contains one
library and shares **all** its documents with each peer. Only use invented
data. This implementation compares full logs in memory and has no storage,
networking, access control, text replacement or deletion. Exiting loses the data.

## Interrupted delivery

`source.batches_for(target, limit)` returns an owned snapshot of missing
entries grouped into batches of at most `limit` entries. The limit must be
positive. Call `target.apply(batch)` in any order. It returns the number
of new entries. Each batch commits independently in memory.

The demo drops the first batch and delivers the second twice. On reconnect,
plan again against the current target. This finds gaps even below the highest
tick seen and includes any changes made since the previous snapshot.
Planning still reads both logs and materializes all missing entries in memory.
The limit bounds entry count per batch, not total memory or byte size.

## Testing

The verification workflow runs native examples, exhaustive two-writer
conformance, 64 VM schedules and three deliberate faults in disposable
copies. See [the handoff](HANDOFF.md) for replay and the next milestone.

## Next experiments

See the [testing design](docs/testing.md) for the evidence required at each step.

1. Persist the writer identity, clock and entries together and test restart.
2. Add document revisions and preserve concurrent replacements for review.
3. Test two local processes before adding Tailscale discovery and a Keeper.
