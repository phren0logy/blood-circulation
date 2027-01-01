# Resume after a binding change

The [offline trial](../link_lab/binary_binding_trial_tests.blood) exercises
the [route change example](architecture.md#what-survives-a-route-change)
with one invented delivery, two private directories in a fresh MemFs and
one serialized caller. Run from the workspace root with Blood 0.0.30.

```sh
blood --frozen test --engine native link_lab/binary_binding_trial_tests.blood
```

## What the caller receives

The fixture selects device 41 for transfer A. It supplies the current
binding revision for that device and a separate permission decision for
each try. The test caller compares the proposed device and revision with
those inputs before invoking the [sender](../link_lab/binary_endpoint_adapter.blood).
The receiver has fixed consent for A throughout, so it would answer an
accidental lookup. Labels and addresses are invented display data.

Attempt 1 uses revision 7. The receiver saves piece 0 and answers the put.
The test drops that acknowledgement, discards the adapter and supplies
revision 8 as independently approved for device 41. The sender still has
the original 65,539 bytes. Both stores retain the plan for A.

Each refusal offers the same unused attempt number 2. Device 52 reuses
the original label, address or both, with revision 8 and permission.
Device 41 tries retired revision 7 and unapproved revision 9 with
permission, then revision 8 with permission withheld. After **each** probe
both counters still read 1, both plans and piece 0 match byte for byte,
and the directory inventories show no tail or staged copy.

## What crosses the link

The meter sits between [WireBinary](../link_lab/binary_wire.blood) and
LocalBinary. It counts decoded opens, closes and put payload bytes before
receiver checks. It counts every returned status and acknowledgement
before simulated loss or delay. Counts are increments per step. The last
two rows are separate runs from the same interrupted state.

| Step | Opens | Payload bytes | Closes | Replies |
| --- | ---: | ---: | ---: | ---: |
| Attempt 1, acknowledgement lost | 1 | 65,536 | 0 | 2 |
| Each refused retry | 0 | 0 | 0 | 0 |
| Attempt 2, delayed callback | 1 | 0 | 0 | 1 |
| Attempt 2, current callback | 1 | 3 | 1 | 3 |

Both approved retries use device 41 at revision 8 with a changed label
and address. Both reserve attempt 2 at each end. After the fresh opening
returns missing index 1, the delayed case substitutes the saved opening
answer from attempt 1 listing indices 0 and 1. The sender rejects it and
leaves the partial copy intact. With the current answer the sender sends
only index 1. The test checks the three tail bytes, the complete private
copy, the staging marker and both unchanged plans under A.

These are observations of the existing offline binary path. The device
IDs, revision decisions, permission and callback timing are simulated.
The preselected slot uses a fixed test ID and a plan pin. The trial has
no pairing, credential verification, fresh authenticated challenge,
live transport, release or import. It establishes no application policy,
restart durability or new delivery guarantee.
