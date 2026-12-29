# I2P stream feasibility

**Observed on an isolated network.** Two i2pd routers using two-hop
destination tunnels exchanged 64 KiB of invented data, detected a stream
cut after 4 KiB and repeated the full transfer over a new stream.
See the [measurements and reproduction steps](#two-hop-recovery).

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
65,536 bytes before replying `checked fig`. On the middle stream the sender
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

The [SAM proof](../link_lab/i2p_tests.blood) runs the actual receiver on
fresh ordered SimNet streams with seed 0. Only a complete matching
fixed-size frame may earn a reply. A matching prefix at clean EOF returns
its length. Changed bytes fail. With reliable writes, each of two streams
takes any of five cuts of a four-byte frame (including complete) or three
corruptions. The locked `verify` package exhausted 64 pairs and 384 edges.
For the eight pairs starting with a complete match, the proof also repeats
the pair with a reset after the first reply is queued. The sender must see
`ECONNRESET`, and the next stream must pass its own frame check. These
extra checks run within the same 64 states.

**Observed in SimNet.** The 64 KiB test resets the stream after the receiver
writes `checked fig` and before the sender reads it. The transfer fails.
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
One process controls both endpoints and checks one frame per stream.
This drill says nothing about bytes beyond a full frame, router crashes,
resuming from an offset, application delivery, authorization, reviewed
exports, persistence or anonymity.
