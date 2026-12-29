# I2P stream feasibility

**Observed on one isolated router.** Two transient destinations opened and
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
a 90-second deadline. Exit 0 means both lines matched, 1 means an incomplete
trial and 2 means invalid arguments. Discard the lab after use.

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

The two client identities run under one Blood process. This tests
stream interoperability. Multi-hop routing, anonymity, failure recovery,
and transfer of reviewed exports remain untested.
