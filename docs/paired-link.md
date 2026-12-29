# Paired selected replication exercise

The [link lab](../link_lab/main.blood) runs a two- or three-process star
with disposable records. The hub is writer 1. Each peer contributes one
shared edit and keeps a second edit private. The fixture approves exactly
those first entries for every participant. It accepts no user documents.

## Run locally

Use Blood 0.0.26 and the [package setup](../README.md#package-setup).
Build once, then run one command per terminal with the same fresh run ID
and ordered list of endpoints. For two processes omit the last address
from both commands and skip the third process.

```sh
blood build link_lab.main -o /tmp/circulation-link
/tmp/circulation-link hub sample-run-01 127.0.0.1:45741 127.0.0.1:45742 127.0.0.1:45743
/tmp/circulation-link 2 sample-run-01 127.0.0.1:45741 127.0.0.1:45742 127.0.0.1:45743
/tmp/circulation-link 3 sample-run-01 127.0.0.1:45741 127.0.0.1:45742 127.0.0.1:45743
```

For an existing Tailscale pairing, verify each device and its current
Tailscale IPv4 address beforehand. Build the same revision on each machine.
Substitute the verified addresses and agreed ports in the same order on
every machine. Use a different run ID for each exercise. No discovery,
automatic pairing, public binding, ACL edits or background service is needed.
The lab accepts only loopback or addresses in the shared IPv4 range
100.64.0.0/10. That range alone cannot attest to Tailscale membership.
Peer addresses and the run ID filter packets. They do not authenticate
users or authorize access. Only use invented data on trusted routes.

## What runs

1. Peers send frozen selected snapshots over UDP. The hub accepts only
   the configured endpoint and the exact fixture for its writer. It closes
   the socket without acknowledging the offers, then saves the merged
   snapshot in a temporary directory.
2. A fresh worker process reopens the snapshot and binds the same endpoint.
   It compares retried offers with the committed entries. Each must add zero.
3. The worker announces restart, then deliberately answers a second-round
   request with a first-round reply. Each peer checks that rejection leaves
   its log unchanged, retries and receives the full reviewed group.
4. Each peer applies the current reply twice, checks exact shared lines and
   its own private line, and sends completion. The hub requires every
   completion and an unchanged snapshot. Discard the temporary directory
   on exit. The initial exchange and peers time out after three minutes,
   the restarted worker after one minute.

The [proof](../CLAIMS.md) covers the hub’s bounded acceptance and restart
model. The socket runs observe datagram delivery under controlled faults.
They do not establish power-loss durability, reliable completion under
arbitrary packet loss, authenticated pairing or application integration.
The final completion datagrams can all be lost. Treat a timeout as
inconclusive. The hub starts a new worker after closing its socket. This
does not simulate a machine reboot or disconnect the Tailscale service.

Circulation transports selected immutable entries. Fibril owns review,
local bindings, grants and tags. Marrow owns draft ancestry and conflict
decisions. The fixture does not transmit any of those application records.

## Observed on 2026-12-28

Blood 0.0.26 at `763bb4a` passed two live Tailscale runs. The two Linux
hosts used run ID `pair-dec28-763b`. Adding a macOS peer for
`trio-dec28-763b` exercised the same restart with two outstanding offers.
Every process exited zero. The restarted hub received completion from
each peer. Every host reported exactly `[edit-1, edit-2]` in the first run
and `[edit-1, edit-2, edit-3]` in the second, plus only its own private
line. Each peer reported stale reply rejection and unchanged duplicate
replay. Use fresh IDs when repeating these runs.
