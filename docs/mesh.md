# Many devices at once

This page is for developers checking how Circulation behaves when many devices
exchange edits on an unreliable network. It covers two tests. One simulates
25 devices running together. The other checks every step order in a small
two-writer model. Neither contacts a real network.

## What the 25-device test does

The [fleet test](../link_lab/mesh_fleet_tests.blood) keeps 25 sockets open on
one simulated network. Each device sends one frozen edit to the other 24.
All 600 address lookups are open before any is answered.

1. The first packets leave with random delays and losses. About a quarter of
   the one-way routes are cut. None has been read when a different set
   of routes is cut.
2. After some packets arrive, one device loses power. It has staged jobs
   that it has not yet applied to its log.
3. The other devices withdraw permission for a second device, which keeps
   sending. Packets it sent earlier are still on their way.
4. Three retry rounds follow, ten days apart, with new route cuts during
   each round. Lookups left open since the first round are answered late
   and refused.
5. The powered-off device returns after 30 days. It reloads its saved log
   and applies staged jobs whose senders still have permission. Only then
   does it open its socket.
6. The routes heal for one last round. Then every original packet is sent again.

At the end, each device other than the withdrawn one holds every edit from
the others and has their receipts. The withdrawn device's edits appear only
where they were applied before withdrawal. Final logs, saved logs and staged
files must match bytes built separately from a record of which packets were read.
The final replay changes no log except possibly the withdrawn device's own,
which may still accept packets because it never withdrew anyone.

The test calls the project's lookup, packet, staging, permission and log code.
A receipt means a job was staged, not that it was applied.

## What the proof covers

The [proof](../link_lab/mesh_proof_tests.blood) has one receiver and two
writers with overlapping deliveries. Steps are delivery, applying a staged
job, withdrawal, forged packets, saving, a crash and a restart. Withdrawal
can also happen while the receiver is down.

- After withdrawal, a writer can stage nothing new. A staged job that was
  not applied stays out of the log.
- Withdrawing one writer does not change the other's permission, staged job
  or edit.
- A restart keeps saved edits. A staged job can be applied afterwards
  without another delivery if permission still stands.

Blood 0.0.26 exhausted 130 states and 730 edges and matched the actual code on
every edge. Both counts were worked out by hand before the first run.
Six deliberate defects in the test adapter each failed at the intended step.

The proof assumes authenticated writers, whole steps and storage that
survives a crash. It leaves out renewed permission, disk faults, later edits
and digest collisions. It does not show that delivery eventually happens.

## Limits

- **Withdrawal does not spread.** Circulation tells no other device about it.
  Each owner must withdraw locally. A device that was off must do so before
  it reads the network, or it will still accept the withdrawn device's packets.
- Withdrawal cannot recall packets already sent or edits already applied.
- Applying a job is test code standing in for the receiving application. It
  rechecks permission through the staging call. A real application must do the same.
- Source addresses stand in for authenticated identities. Devices take turns
  in one process, so this does not test concurrent processes or threads.
- Convergence is observed for the sampled plans after routes heal. It is not
  proved for 25 devices or for permanent loss.
- Each device sends one short edit. The simulated disk loses power once per
  run, for all devices together. This says nothing about real hardware.

## Run and replay

The fixed test uses seed 43. Coag, a tool that samples and replays test
schedules, tries 16 more with campaign seed 42. They vary both chosen
devices, how much arrives before the outage, and the seed for order, routes,
delays and losses. Four workers run the campaign. Each trial has a
25-second wall-clock budget within the 120-second test. A budget
overrun fails separately from a short count or a replay mismatch.

```sh
blood test link_lab/mesh_proof_tests.blood link_lab/mesh_fleet_tests.blood --engine native
CIRCULATION_FLEET_REPLAY=bt1_20_circulation-fleet-v1_42_z4 BLOOD_NO_VERDICT_CACHE=1 blood test link_lab/mesh_fleet_tests.blood -k 'fleet replay' --engine native --show-output
```

To reproduce a failure, replace the token with the printed one. Use the same
revision, compiler and lockfile.

Changes made in disposable copies failed the fixed test at the intended check:

| Change | Reported failure |
|---|---|
| Staging ignores permission | A withdrawn writer's packet was staged |
| Lookups ignore their deadline | A late answer supplied an address |
| An unrelated answer clears the lookup | The open lookup disappeared |
| Applying skips the permission recheck | A withdrawn writer's staged job was applied |
| Logs are saved without a flush | A saved log was lost with power |

The earlier [one-receiver exercise](discovery.md#simulated-delivery) remains.
It also checks a conflicting edit.
