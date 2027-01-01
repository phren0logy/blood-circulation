# I2P stream feasibility

**Decision.** Keep live I2P unavailable for caller parcels. The
[offline exercise](#offline-parcel-and-status-exercise) uses local pipes
and simulated destinations. The separate SAM probe below accepts only
its built-in fixture.

## Offline parcel and status exercise

Use a private disposable workspace, invented bytes and one owner per
store. The supervisor runs two local copies of the trusted
[binary CLI](../link_lab/binary_cli.blood). Each process uses its own
checkpoint. They share the host and its permissions. No router, network
lookup, destination publication or credentials are involved.

The caller supplies an approved device binding and a separate simulated
observation of the two stream endpoints. Keep the approval independent
of the parcel and the observation. Matching invented labels models a
decision already made by the caller. It cannot authenticate a destination,
enforce tunnel policy or establish anonymity. Never substitute real keys
or treat a matching plan pin as permission.

Follow the [reviewed parcel setup](../link_lab/parcel.md#bind-the-same-bytes-at-both-ends)
on one host. For example, start at the repository root after package
setup. Stop on any failed command. This fixture has one full piece and
three more bytes. The digest below is specific to these exact bytes.

```sh
work=$(mktemp -d)
blood --frozen build --offline link_lab.binary_cli.main -o "$work/cli"
blood --frozen build --offline link_lab.sam_parcel.main -o "$work/carrier"
cd "$work"
mkdir pad desk
printf '%065536dxyz' 0 >pad/item
digest=7134c61b913ab8e48d26a0bd3d24d7a20191a4feb3f23212f682cb7863b9cc17
pin=$(./cli resume prepare pad/tx pad/item cedar724 pad desk "$digest")
```

Check the plan pin independently before initializing the receiver once.

```sh
./cli resume init desk/rx desk/out cedar724 pad desk "$pin" "$digest" <pad/tx/plan
```

Keep the original bytes, file digest, plan pin, labels and destination.
A transfer may save missing pieces. A [status exchange](../link_lab/stream_status.md)
spends a fresh attempt and sends no file bytes. Neither action authorizes
release, import or acceptance of work.

Supply the sender, receiver, positive revision, sender destination and
receiver destination in that order. In this simulation the two records
are entered separately. Changing just the observed destination to
`elm` must refuse the attempt before either process starts (exit 3).

```sh
approved=pad:desk:1:pine:oak
observed=pad:desk:1:pine:oak
./carrier "$PWD/cli" send pad/tx pad/item desk/rx desk/out cedar724 pad desk 1 "$pin" "$approved" "$observed"
cmp pad/item desk/out
```

For a lost-reply drill, **replace** the `send` command above with the
following command on fresh stores. Expect exit 1 and unknown sender
confirmation. The supervisor deliberately withholds the final reply.
Its normal pipe exchange has a ten-second budget.

```sh
./carrier "$PWD/cli" drop-final pad/tx pad/item desk/rx desk/out cedar724 pad desk 1 "$pin" "$approved" "$observed"
```

After a timeout or lost reply, stop both endpoints and preserve their
stores. Check both sides locally before a newly approved attempt higher
than both counters. A short read tells you the stream ended early.
The receiver may already have saved data. Ask for status before deciding
whether to resend. If pieces are missing, authorize a separate transfer
of the same selection. Stop on conflicting evidence or a changed binding.
There is no automatic fallback.

For the drill, inspect attempt 2 locally. Continue to the query only
after both checks pass and the binding and attempt are approved again.

```sh
./cli resume preflight send pad/tx pad/item cedar724 pad desk 2 "$pin"
./cli resume preflight receive desk/rx desk/out cedar724 pad desk 2 "$pin"
./carrier "$PWD/cli" query pad/tx pad/item desk/rx desk/out cedar724 pad desk 2 "$pin" "$approved" "$observed"
cmp pad/item desk/out
```

Expect exit 0 for confirmed staging. A partial query exits 4 and reports
how much remains. Exit 2 means incorrect usage. Keep both stores intact
on any unexpected result.

### Restart after a piece is cut short

Start with fresh stores from the setup above and the same invented
binding records. Instead of `send`, use `cut-piece` for attempt 1.
It forwards the first missing piece and interrupts the second during
its payload. Expect exit 1. Keep both stores and the original file.

```sh
./carrier "$PWD/cli" cut-piece pad/tx pad/item desk/rx desk/out cedar724 pad desk 1 "$pin" "$approved" "$observed"
```

After both processes have stopped, check what survived. These local
checks spend no attempt.

```sh
./cli resume preflight send pad/tx pad/item cedar724 pad desk 2 "$pin"
./cli resume preflight receive-json desk/rx desk/out cedar724 pad desk 2 "$pin"
```

For this fixture expect only index 1 missing, three bytes remaining
and no destination. Stop if the result differs. To exercise a changed
receiver, supply a different simulated observation. Expect exit 3
before either endpoint starts. Repeat the local checks to confirm
attempt 2 remains available and the missing list is unchanged.

```sh
./carrier "$PWD/cli" send pad/tx pad/item desk/rx desk/out cedar724 pad desk 2 "$pin" "$approved" pad:desk:1:pine:elm
```

Stop on a mismatch. Never edit the approval to match the observation.
For the successful restart, independently confirm the original binding
again and approve the new attempt. Start fresh processes against the
same stores. Expect one piece and three payload bytes sent.

```sh
observed=pad:desk:1:pine:oak
./carrier "$PWD/cli" send pad/tx pad/item desk/rx desk/out cedar724 pad desk 2 "$pin" "$approved" "$observed"
cmp pad/item desk/out
```

## Fixed-frame SAM probe

A checked reply confirms the invented frame and its fixed calculation only.
This probe has no durable receiver checkpoint, application import or
automatic body retry.

For a refused connect, the client reports that this stream sent no payload.
It recognizes `CANT_REACH_PEER` with or without router details and keeps
those details private. Once the bulk write starts, a failure reports
`body outcome unknown`. The receiver may already have checked the entire
body. Stop and reconcile with the receiver before considering a new run.
Neither result changes the outcome of earlier streams.

Both failures exit 1. A `requested_hops` line confirms session setup only.
If a reply is lost, keep the outcome unknown even if the receiver saw the
body. Check with the receiver before retrying. There is no release or import
step in the SAM program. A later success confirms only that later stream.

Run the [SAM tests](../link_lab/i2p_tests.blood) locally with
`blood test link_lab/i2p_tests.blood --engine native`. Fresh loopback
sockets exercise a full 64 KiB transfer, a 4 KiB cut and a full retry.
SimNet separately resets the connection after the reply is queued and checks
the split `receive` and `send` endpoint roles. These checks require no router
and give no new public routing evidence.

### Run separate endpoints on two hosts

**The unmodified split probe failed recovery on one isolated host.** In the
[live router trial](#split-roles-on-one-isolated-host), the receiver
checked the fresh frame but the sender timed out waiting for the reply.
The split roles remain untested across two hosts or on public I2P.
Live I2P remains unavailable for caller parcels.

When two hosts each run their own disposable router, keep `--sam.address=127.0.0.1`
on both machines and never expose or forward a SAM port over a network.
Build the same revision on each host after package setup (`"$CLIENT" --help`
prints the role syntax and exit codes).

```sh
blood --frozen build link_lab.i2p.main -o "$CLIENT"
```

Start [receive](../link_lab/i2p_roles.blood) on the receiving host and
`send` on the sending host against each machine's own local `127.0.0.1` SAM
port. Only `receive` publishes a transient LeaseSet; `send` keeps
`i2cp.dontPublishLeaseSet=true`. For an opt-in public two-hop drill with
explicit approval for public exposure, replace `--publish-in-isolated-lab`
with `--publish-on-public-i2p` on `receive` and `--isolated-lab` with
`--public-i2p` on `send`. Omit `--two-hop-recovery` with the isolated-lab
flags to run only the zero-hop `invented plum` and `invented pear` check.

```sh
"$CLIENT" receive 17614 --publish-in-isolated-lab --two-hop-recovery
```

```sh
"$CLIENT" send 17613 --isolated-lab --two-hop-recovery
```

Each process opens its local transient SAM session and prints two setup lines
to stdout (`requested_hops=2 session_ms=...` and `destination=PUBLIC_DEST`;
`receive` registers its first `STREAM ACCEPT` before printing `destination=`).
Verify both public destinations out of band, then supply one newline-terminated
approval line on each process's standard input (`approve SENDER_DEST` on
`receive`, and `approve RECEIVER_DEST` on `send`).

Missing, malformed, multi-line or self-matching stdin exits 3 without echoing
the rejected line or exchanging stream bytes. Exit 2 means invalid CLI
arguments before opening SAM. Once approved in `--two-hop-recovery`, `send`
waits 15 seconds for LeaseSet publication, then runs the same three ordered
streams on the held transient sessions:

1. `before`: exchanges `invented plum` and `invented pear`, sends all 65,536
   bytes of `invented fig` and verifies `checked fig sum=1199835`.
2. Middle cut stream: `send` writes the 4,096-byte prefix, shuts down its
   write half and waits for clean EOF with zero reply bytes
   (`cut_sent_bytes=4096 eof=true`). `receive` verifies the 4,096-byte prefix
   and EOF, emits no reply and prints `interrupted_bytes=4096 eof=true`.
3. `after`: opens a fresh stream from byte zero on the same sessions and
   verifies all 65,536 bytes and `checked fig sum=1199835` again.

`receive` pre-registers the next `STREAM ACCEPT` before answering the first
stream or closing the cut stream, and drains each completed frame stream to
EOF before tearing down its transient session. Require exit 0 on **both**
hosts. Any refused connect (`CANT_REACH_PEER`, no payload sent on that stream)
or post-write failure (`body outcome unknown`) exits 1 immediately and opens
no further stream. Reconcile both hosts' outputs before starting a new trial.
This probe accepts no caller files or parcels and performs no durable save,
release or import.

### Split roles on one isolated host

Separate `receive` and `send` processes used 14 i2pd 3.0.0 routers in a
loopback-only network on one Linux host. The unmodified probe at
`8235363` used Blood 0.0.29 (`60aab0c7`). Both sides checked the first
65,536 bytes and the silent 4,096-byte cut. On the fresh stream the
receiver checked all 65,536 bytes, wrote the sum 1,199,835 to its local
SAM bridge and exited 0. The sender timed out and exited 1 with
`body outcome unknown`. There was no retry. During cleanup, the lab
reported a nonzero status while waiting for a router to stop.

A temporary instrumented build of `8235363` compared two closing policies.
The two trials shared an isolated 14-router cluster and used fresh sessions.
Both passed the first transfer and silent cut. Both kept the 90-second
reply deadline. Times below start when the receiver finished writing the
final reply locally.

| Receiver control session | Local stream EOF | Sender verified final sum | Control socket closed | Sender / receiver exits |
| --- | ---: | ---: | ---: | ---: |
| Normal close | 2.062 ms | Timed out | 2.091 ms | 1 / 0 |
| Supervisor held session until sender exit | 2.074 ms | 6.925 ms | 7.628 ms | 0 / 0 |

Local EOF preceded sender verification even in the successful trial.
The [sender](../link_lab/i2p_roles.blood) checks the sum but sends no
confirmation back. Keep the sender's result unknown if it times out.
One comparison cannot establish the cause of the timeout or whether
holding the session reliably prevents it. During cleanup after both trials,
one router returned status 139. These observations apply only to the fixed
fixture and establish no production delivery guarantee.

### Earlier single-process trials

**Observed on public I2P.** One of two attempts completed the two-hop
drill. The first failed during destination lookup. The reverse run checked
64 KiB before and after the cut at 16.20 and 12.95 KiB/s respectively.
See the [public trial](#public-i2p-trial) for timing and limits.

**Observed on an isolated network.** Two i2pd routers using two-hop
destination tunnels exchanged 64 KiB of invented data, detected a stream
cut after 4 KiB and repeated the full transfer over a new stream.
See the [measurements and reproduction steps](#two-hop-recovery).
Ten later runs recovered after [router crashes and 11-minute outages](#router-restart-and-long-outages).

**Single-router control.** Two transient destinations opened and
the receiver registered a stream accept. The sender's connect returned
`CANT_REACH_PEER`. i2pd logged that it could not request the destination's
LeaseSet because it had no floodfill peers. Neither payload crossed I2P.
A separate trial with private floodfill routers succeeded in both directions.

## Repeat the single-router trial

Use a disposable Linux user and network namespace with only loopback up,
no public routes, a fresh empty router directory and no reseed file.
Keep the router and its logs inside the disposable lab. Never use a personal
router. Start i2pd 3.0.0 inside that namespace with these options, substituting
the fresh directory and a deliberately absent file.

```sh
i2pd --datadir="$EMPTY_DIR" --sam.enabled=1 --sam.singlethread=0 \
  --sam.port=17656 --http.enabled=0 --httpproxy.enabled=0 \
  --socksproxy.enabled=0 --reseed.file="$ABSENT_FILE" \
  --exploratory.inbound.length=0 --exploratory.outbound.length=0 --loglevel=warn
```

From the repository root, build outside the namespace and run inside it.
Use the PID of that disposable router and an absolute path in a temporary
directory visible in both environments.

```sh
blood build link_lab.i2p.main -o "$CLIENT"
nsenter -t "$ROUTER_PID" -U -n --preserve-credentials -- "$CLIENT" 17656
```

The [client](../link_lab/i2p.blood) uses Blood's TCP service. Blood 0.0.26
had no first-party I2P or SAM package. It implements a narrow subset of
[SAM 3.1](https://i2p.net/en/docs/api/samv3/) with i2pd's reply layout.
It requests zero-hop tunnels and disables LeaseSet publication by default.
Zero hops offer no anonymity. For a separate, entirely isolated test network
with private floodfill peers, append `--publish-in-isolated-lab RECEIVER_PORT` to permit
publication of the receiver there. The client cannot verify router isolation.

The two session sockets stay open. Each public destination comes from
`NAMING LOOKUP NAME=ME`. The private session replies stay out of the logs.
Two more sockets negotiate accept and connect. Only after checking the
incoming destination does the client send the fixed line `invented plum`
and expect `invented pear` in return. Run one trial at a time because the
session IDs are fixed. Each line has a 4096-byte limit including LF and
a 90-second read deadline. Exit 0 means the selected trial passed, 1 means
an incomplete trial and 2 means invalid arguments. Results go to stdout and
diagnostics to stderr. Discard the lab after use.

## Evidence and limits

Base revision `ff323d6ec7733f25d2eb8b06aff6bf736d5bde63` plus this
client, Blood 0.0.26 (`9278c48e`), i2pd 3.0.0. In an earlier setup with
publication enabled and default SAM threading, session B timed out after
30 seconds. Both settings changed before the connect trial, so the cause
of that earlier timeout is inconclusive.

Run `blood test link_lab/i2p_tests.blood --engine native` for the
[offline fixtures](../link_lab/i2p_tests.blood). They exercise reply parsing,
private versus public tokens, coalesced lines, a wrong peer, the length bound
and truncated input on local TCP. They provide no evidence of I2P routing.
The probe takes no record input, touches no Circulation store and makes no
claim about delivery, authorization, reconciliation or persistence.

## Private routing trial

On 2026-12-29 two separate i2pd processes exchanged both lines, then
passed again with the ports reversed and fresh transient sessions.
One timed reverse run took 21.667 seconds including session setup.
This is an observation on one Linux host, with no public I2P traffic.
A floodfill router stores directory information called a LeaseSet that
lets the sender reach the receiving destination. Only the receiver
requested publication. The experiment used no Circulation data.

To repeat, isolate the **entire** network first. Use only loopback, no
external routes, NetID 77, and a new data directory per process.
The following settings apply only inside that disposable namespace.

1. Assign distinct documentation addresses to loopback. We used
   192.0.2.14 through 192.0.2.19 with /32 masks. Set each router's host
   and IPv4 bind address to its own address. Use different router and
   SAM ports. Keep SAM on 127.0.0.1 and the console and proxies off.
   Set `reservedrange=false`, `nat=false` and `ipv6=false` in the
   isolated configuration so local test addresses work.
2. Start private floodfills with `--floodfill --bandwidth=X`. Use local
   bootstrap files only. Collect their public router.info files as
   distinct routerInfo-*.dat entries in a ZIP. Never copy router keys.
   Our two client routers loaded four floodfill records via
   `--reseed.zipfile` and could also learn other lab routers. The
   earlier one-router and partially connected setups failed to connect.
3. Use the same SAM and exploratory settings as above. Run the client
   inside the namespace with `17618 --publish-in-isolated-lab 17619`,
   then swap the ports. Stop all processes and discard the directories.

## Two-hop recovery

Use a fresh namespace for this trial. The following setup used the Arch
`i2pd` 3.0.0.1-2 package (binary reports 3.0.0) and `miniupnpc` 2.3.3-3.
We checked both detached signatures against the Arch keyring and extracted
the packages into a temporary directory. No installation is needed.
Keep logs private and disposable. Debug output can include destinations.

1. Inside a new user and network namespace, bring up only loopback.
   Check `ip -br link` and `ip route` before starting routers. There
   must be no external interface or route. Give loopback 14 addresses
   `10.N.0.1/32`, one for each N from 1 through 14. Use the private
   routing settings above with transport port 18000 + N, NetID 77 and
   `--bandwidth=X --addressbook.enabled=0`. Keep exploratory lengths
   at zero. Only the SAM destinations request two hops.
2. Start routers 1–12 with `--floodfill --sam.enabled=0` and an absent
   local reseed file. Once each has created its router.info, stop them.
   ZIP only these twelve files under distinct names `routerInfo-N.dat`
   at the root of the ZIP. Restart the floodfills in their same private
   directories, replacing the absent file option with
   `--reseed.zipfile="$SEED_ZIP"`.
3. Start routers 13 and 14 with the same ZIP, no floodfill flag,
   `--sam.enabled=1 --sam.singlethread=0 --loglevel=debug` and SAM
   ports 17613 and 17614 on 127.0.0.1. Check the logs for accepted seed
   records and tunnel creation. Build the client as above. From outside,
   use the PID of a process in this namespace. Run one command at a time.

```sh
nsenter -t "$ROUTER_PID" -U -n --preserve-credentials -- \
  timeout 300 "$CLIENT" 17613 --publish-in-isolated-lab 17614 --two-hop-recovery
nsenter -t "$ROUTER_PID" -U -n --preserve-credentials -- \
  timeout 300 "$CLIENT" 17614 --publish-in-isolated-lab 17613 --two-hop-recovery
```

Each invocation creates two transient sessions, waits 15 seconds for
publication and opens three streams. The first and third check the peer,
exchange the two lines and time a [fixed transfer](../link_lab/i2p_transfer.blood).
The body consists of 4,096 copies of `invented fig`, each followed by its
zero-based index as a big-endian 32-bit integer. The receiver compares all
65,536 bytes, then [sums the IDs divisible by seven](../link_lab/fig.blood)
from the received bytes. It replies `checked fig sum=1199835`. The sender
independently checks the exact line using `7 × 585 × 586 / 2`. Only then
does it print `checked_sum=1199835`. A wrong or missing result leaves the
sender unconfirmed. Earlier trials below used a fixed acknowledgment
without a sum. On the middle stream the sender
shuts down its write side after 4,096 bytes. The receiver must see exactly
that prefix followed by EOF. A timeout, reset or different prefix fails
the trial. A fresh stream starts from byte zero with the same sessions.
No automatic retry follows an unknown outcome.

An initial connection without the publication wait failed with
`CANT_REACH_PEER`. The receiver logged pending publication while the sender
could not find its destination. The delay gives publication time to finish
but cannot guarantee readiness.

### Observed on 2026-12-29

Base `2718cbe1f2f2108d2e11952767ad529078321b2b` plus this probe,
Blood 0.0.26 (`9278c48e`), one Linux host. Four consecutive trials
alternated direction on the same running routers. Both client logs showed
two-hop inbound and outbound destination settings, successful tunnel builds
with two successful responses and three stream connections per trial.
The logs do not independently trace every packet or establish path diversity.

All times below are milliseconds. Each pair gives the value before the
cut followed by the value after reconnecting. Sessions includes both
handshakes and destination lookups, excluding the 15-second wait. Open
includes SAM accept, connect and the peer check. RTT measures the plum
and pear exchange. Transfer measures the first body write through the
checked reply, including byte comparison. These wall times include
scheduling and the probe's 2 ms polling interval.

| Sender → receiver | Sessions | Open | RTT | 64 KiB transfer |
| --- | ---: | ---: | ---: | ---: |
| 13 → 14 | 15,015 | 43 / 43 | 605.635 / 4.161 | 68.131 / 59.929 |
| 14 → 13 | 12,017 | 43 / 43 | 609.970 / 4.174 | 87.084 / 76.447 |
| 13 → 14 | 24,017 | 43 / 43 | 610.638 / 4.176 | 71.097 / 74.394 |
| 14 → 13 | 12,021 | 44 / 43 | 604.324 / 4.190 | 74.622 / 76.579 |

All four cuts ended at exactly 4,096 bytes. The eight complete transfers
yielded 0.72–1.04 MiB/s of application data including the reply, excluding
setup and RTT. The first and subsequent streams used different warm-up
conditions. These samples cannot isolate the effect of the interruption
or predict public network performance. Stop every router and delete the
namespace, directories, logs, ZIP and temporary binaries after the trial.

### Proved for bounded frames

The [SAM proof](../link_lab/i2p_tests.blood) runs the actual receive loop on
fresh ordered SimNet streams with seed 0. A test reply replaces the sum
for the four-byte model. Only a complete matching
fixed-size frame may earn a reply. A matching prefix at clean EOF returns
its length. Changed bytes fail. With reliable writes, each of two streams
takes any of five cuts of a four-byte frame (including complete) or three
corruptions. The locked `verify` package exhausted 64 pairs and 384 edges.
For the eight pairs starting with a complete match, the proof also repeats
the pair with a reset after the first reply is queued. The sender must see
`ECONNRESET`, and the next stream must pass its own frame check. These
extra checks run within the same 64 states. Each input runs with every
possible split between bytes read earlier on that stream and bytes still
in the socket. Both the ordinary transfer and the outage drill check the
entire buffer. In a disposable copy, comparing only the unread suffix
violated the reply invariant after two steps. An overfull buffer has a
separate refusal test.

**Observed at the deadline.** On Blood 0.0.29, the full-size fixture
test sends 4,095 bytes of the 4,096-byte prefix. SimNet delivers the
last byte two milliseconds later and EOF two milliseconds after that.
With EOF at 89,998 ms the receiver reports the cut. With EOF at 90,000 ms
the receiver times out. Neither stream earns a reply. The last byte does
not extend the original deadline. Replay this virtual clock check with
`blood test link_lab/i2p_tests.blood --engine native -k 'SAM full-size fixture'`
(SimNet seed 0). It needs no router.

The [caller regression](../link_lab/i2p_tests.blood) scripts the SAM
handshake in SimNet, then uses the real command path and transfer code.
A connect refusal and a reset after the first checked reply both stop
before the next dial. Only the setup line reaches stdout. Stderr distinguishes
the two outcomes without printing router details.

**Observed in SimNet.** The 64 KiB test resets the stream after the receiver
writes the calculated reply and before the sender reads it. The transfer fails.
The sender cannot tell from that error whether the receiver checked the
body. The test closes both sockets and explicitly sends the invented body
from byte zero on a fresh pair. Success confirms only the second trial.
Never infer that repeating an application operation is safe from this result.

Removing the resets failed both the transfer assertion and the proof.
An earlier mutation allowing replies to prefixes failed on an empty frame.
Repeat just the reset test and proof without opening host sockets.

```sh
blood test link_lab/i2p_tests.blood --engine native -k 'SAM reset' -k 'SAM fresh stream'
```

The proof covers the frame check. Real routing and recovery are observations.
In the single-process probe one process controls both endpoints. For the split
`receive` and `send` roles, permanent [SimNet checks](../link_lab/i2p_tests.blood)
reuse `TrialBridge` and simulated socket pairs to verify role-specific consent
and distinct stdin peer approval (exit 3), single-port `127.0.0.1` confinement,
receiver-only LeaseSet publication, immediate stop without a second dial on
`CANT_REACH_PEER` or a lost reply, trailing-byte close refusal, silent 4 KiB
cut EOF and fresh 64 KiB stream recovery. At `61dbf5b` on Blood 0.0.29
(`60aab0c7`), a disposable two-process Linux run also observed `receive` and
`send` completing both the zero-hop line check and the three-stream recovery
drill across two separate `127.0.0.1` loopback bridges without live i2pd
routers. Live two-host router execution remains untested here. This drill says
nothing about bytes beyond a full frame, router crashes, resuming from an
offset, application delivery, authorization, reviewed exports, persistence or
anonymity.

## Router restart and long outages

The [outage drill](../link_lab/i2p_outage.blood) tests router loss on the
same kind of 14-router private network as the two-hop trial. Each run
starts a fresh lab, checks a baseline transfer, then breaks one side after
the receiver has read 4,096 bytes. A crash is SIGKILL followed by a new
process in the same router directory. A link outage removes the router's
only address from loopback while the router and its SAM sessions stay up.

The drill keeps destination keys in memory and reuses them after a restart,
so both sides return under the same destination. The checked transfer after
each repair starts from byte zero on a new stream.

Follow the timestamps from `contact attempt` to the checked reply.
`contact refused` records an explicit connect refusal. `contact silent`
names the last stage without a usable reply, for example `stage=peer`
after a successful local connect. Both report `body_sent=false` for that
attempt. Wait while the drill retries contact. If the contact budget runs
out, check router readiness before starting a new drill.

An `unconfirmed` sender write is only a local observation. Wait for
`receiver_end` and the sender's reply status. The deliberate crash may
leave only the prefix at the receiver. Only the fixed fixture is repeated.
If the drill stops with an unknown outcome, check the receiver before
retrying. A later `recovered` line confirms only the new copy.

### Observed with the calculated reply on 2026-12-31

One isolated 14-router run used `14 13 0 receiver-crash-renew` with
i2pd 3.0.0 and Blood 0.0.29 (`60aab0c7`, dev build). Both endpoints
logged two-hop settings in each direction. Both 65,536-byte transfers
returned the checked sum 1,199,835. The first took 70.916 ms through
the reply. During the interrupted stream the sender's socket accepted
the remaining 61,440 bytes, but the receiver stopped at 4,096 bytes
and no result was confirmed. With both sessions renewed, the fresh
transfer took 74.558 ms through the reply. Recovery took 18.842 s
from repair, with no refused or silent attempts. The complete drill
took 137.494 s on one host. This run did not exercise public routing.

Base `440f1ef` plus the calculated reply and progress changes. SHA-256
prefixes for `i2p_outage.blood`, `i2p_transfer.blood` and `fig.blood`
were `c6351b17f0a4`, `6726bc6bb572` and `e8f44df18d6d` respectively.

### Observed on 2026-12-29

Ten runs on one Linux host, one per cell, each in its own namespace. Up to
ten labs ran at once beside unrelated work. Blood 0.0.26 (`9278c48e`, dev build), i2pd
3.0.0. Every run recovered. Times run from the start of the repair to the
checked 64 KiB reply, in seconds. They include router start and session
setup. For the held session after a short crash they are mostly waiting.
Every fault had already lasted 81 to 91 seconds while the broken stream ended.

| Fault | Down after the broken stream ended | 13 → 14 | 14 → 13 |
| --- | --- | ---: | ---: |
| Receiver crash, sender keeps its session | None added | 452.8 | 461.8 |
| Receiver crash, sender renews its session | None added | 42.8 | 24.8 |
| Sender crash | None added | 39.7 | 88.3 |
| Receiver crash, sender keeps its session | 11 minutes | 12.8 | 12.8 |
| Receiver link outage, both keep sessions | 11 minutes | 20.8 | 22.8 |

- **No broken body was confirmed.** In all ten runs the receiver held exactly
  4,096 bytes and the sender got no reply. The local socket had accepted
  the other 61,440 bytes, so a successful write says nothing about delivery.
  When the receiver's own router died, its application saw an ordinary EOF.
  When only the far side failed, it waited until the 90-second deadline.
- **SAM `OK` is not contact.** After a quick receiver restart, a held sender
  session got `OK` from connect, but the receiver saw no peer. Four attempts
  failed this way in each direction before one arrived. i2pd logged repeated
  resends. This fits a cached LeaseSet that still names the dead router's
  tunnels until it expires. We did not inspect the cache itself.
- **Renewing the sender's session avoided that wait** in both runs. Most of
  the remaining time was session setup.
- **After 11 minutes** connect returned `CANT_REACH_PEER` while the receiver
  was down. After the link returned, 10 and 11 refusals came before success.
- **One restarted sender failed four probes first.** In the 88.3-second run
  the restarted router logged messages it could not decrypt. This fits the
  receiver still using the old encryption session. The drill counts these
  failures as `silent`. That version did not record which step failed.

For a held session, treat a missing peer after `OK` like a refused connect
only if the application knows it has written no body. A real sender cannot
see the receiver's side as this driver can. Once a body write starts the
outcome stays unknown, and a successful later transfer does not settle it.

### Repeat the drill

Use the signature-checked packages from the two-hop trial. `PREFIX` is their
extracted `usr` directory. `LAB` is a new empty directory. All paths are
absolute. `CASE` is `receiver-crash`, `receiver-crash-renew`, `sender-crash`
or `receiver-link`. `SECONDS_DOWN` is 0 to 3600. We used 0 and 660.

```sh
blood build --dev link_lab.i2p.main -o "$CLIENT"
unshare -Urn --pid --fork --kill-child --mount-proc \
  "$CLIENT" --isolated-outage-drill "$PREFIX" "$LAB" 13 14 "$SECONDS_DOWN" "$CASE"
```

The drill starts and stops all routers. Before its first change it requires
PID 1 with a private `/proc`, loopback as the only interface and an empty
lab directory. The [tests](../link_lab/i2p_outage_tests.blood) check each
refusal. Exit 0 and a final `complete` line mean the run passed. Delete the
lab afterwards. It holds router keys, and its logs name destinations.

### Limits

- One host, one run per cell. Independent hosts, real links and public I2P
  recovery remain untested. No floodfill or transit router was stopped.
- An address removed from loopback is not a real network failure. SIGKILL
  does not show what survives power loss.
- One process drives both applications. This says nothing about an
  application restart, saved keys, resuming from an offset, import,
  permission or anonymity.
- These are observations, not proofs. The [frame proof](#proved-for-bounded-frames)
  does not cover routing or recovery time.

Trial sources by SHA-256 prefix: `i2p.blood` `7ef34d93af88`,
`i2p_outage.blood` `454c25b345b5`, `i2p_transfer.blood` `7961eaa8b610`.
The first two match commit `3cda921`. That commit's `i2p_transfer.blood`
differs only by inlining a wrapper around the same receive loop.

## Public I2P trial

This is a manual, opt-in network experiment. It contacts public reseed
servers and routers and publishes a transient receiver LeaseSet. Use only
with explicit approval for that exposure. The [probe](../link_lab/i2p.blood)
accepts no application data. The public trial used the single-process
mode, which requires two distinct loopback SAM ports and
`--two-hop-recovery` for public use. The
[split roles](#split-roles-on-one-isolated-host) have used live routers
only on an isolated network. The probe cannot check which network a
router uses. Never point it at a personal router.

### Observed on 2026-12-29

Base `2bdb1d4e06047b9d38c68b78c9e8ea862d82eda6` plus the public option
and stage reporting, Blood 0.0.26 (`9278c48e`, dev build), i2pd 3.0.0,
one Linux host. Two fresh routers started at 21:05:13 UTC. Their SAM
bridges started about 2 and 3 seconds later. Only loopback TCP and UDP
listeners were observed. Both logged two-hop inbound and outbound settings
for each trial. Timings use the [private drill's definitions](#two-hop-recovery).
Session setup includes tunnel preparation and local SAM work. It excludes
router startup and the separate 15-second publication wait.

1. **28613 → 28615**, about 16 seconds after router launch. Sessions took
   42.019 s. Connect returned `CANT_REACH_PEER` and the client exited 1
   after 66.492 s. The sender logged a destination miss on seven floodfills.
   No application bytes were sent. The cause of the miss is inconclusive.
2. **28615 → 28613**, about 87 seconds after launch. The same routers
   used fresh transient destinations. Sessions took 30.015 s. The client
   exited 0 after 64.722 s. On the middle stream the receiver verified
   the first 4,096 bytes and EOF. It then checked a full new copy from
   byte zero on the third stream.

| Checked stream | Open (ms) | Line RTT (ms) | 65,536 bytes through reply (ms) | KiB/s |
| --- | ---: | ---: | ---: | ---: |
| Before cut | 6,049 | 1,287.105 | 3,949.508 | 16.20 |
| After cut | 393 | 1,203.078 | 4,943.531 | 12.95 |

Rates divide 64 KiB by checked transfer time. Both direction and router
warm-up changed between attempts. This single success does not establish
typical performance, path diversity, anonymity or recovery after a router
restart. Both processes exited cleanly after about 161 seconds. The SAM
sockets and disposable files were removed.

### Reproduction

Use the same signature-checked Arch packages as in the private two-hop
trial. Set `PREFIX` to the absolute path of their extracted `usr` directory.
Use two fresh private directories on tmpfs, one per router. In each, run
the following with `PORT` set to 28613 or 28615. Reserve the preceding UDP
port for each SAM bridge too. Keep logs private and disable core dumps.

```sh
umask 077
ulimit -c 0
timeout -k 8 300 env -i HOME="$PWD" PATH=/usr/bin LD_LIBRARY_PATH="$PREFIX/lib" \
  "$PREFIX/bin/i2pd" --datadir="$PWD" --certsdir="$PREFIX/share/i2pd/certificates" \
  --netid=2 --reseed.verify=1 --notransit --share=0 --limits.transittunnels=0 \
  --ntcp2.enabled=1 --ntcp2.published=0 --ssu2.enabled=0 --upnp.enabled=0 \
  --sam.address=127.0.0.1 --sam.enabled=1 --sam.singlethread=0 --sam.port="$PORT" \
  --http.enabled=0 --httpproxy.enabled=0 --socksproxy.enabled=0 \
  --addressbook.enabled=0 --loglevel=info >router.log 2>&1
```

Check both process IDs with `ss -lntup`. Stop if either has a listener
outside loopback or if the bridges do not belong to these processes.
From the workspace, with `CLIENT` in a private temporary directory, run
once while both routers have enough time left.

```sh
ulimit -c 0
blood build --dev link_lab.i2p.main -o "$CLIENT"
timeout -k 2 230 "$CLIENT" 28613 --publish-on-public-i2p 28615 --two-hop-recovery
```

For the second attempt above, we confirmed that the first failed before
any payload, swapped the ports and used a 180-second client limit within
the original router deadlines. Do not retry an unknown outcome.

The client reports completed stages as it goes. Require exit 0 and the
final checked transfer for a successful drill. Stop both routers, verify
their exit and remove both directories including keys, logs and router
records, the extracted packages and the client. Deleting local files
cannot retract previously published network information.
