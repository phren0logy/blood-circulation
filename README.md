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

## Next experiments

1. Simulate interrupted delivery and out-of-order batches with gaps.
2. Persist the writer identity, clock and entries together and test restart.
3. Add document revisions and preserve concurrent replacements for review.
4. Test two local processes before adding Tailscale discovery and a Keeper.
