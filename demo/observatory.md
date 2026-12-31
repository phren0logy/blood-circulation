# Two edits to one observatory question

Run these commands from the workspace root. Each starts the same invented
story in memory and prints the IDs visible at one point, one per line.

```sh
blood run demo.observatory.main -- laptop
blood run demo.observatory.main -- office
blood run demo.observatory.main -- interrupted
blood run demo.observatory.main -- absent
blood run demo.observatory.main -- withdrawn
blood run demo.observatory.main -- authorized
```

Both devices know `question-base`. Offline, the laptop adds
`question-laptop` alongside the report and logs. The office adds
`question-office` alongside the manual, camera observation, maintenance
note and earlier consensus. In `interrupted` the laptop has received only
the office edit from the other device. Its reply is lost.

The last three runs inspect the shared entries and replay the same frozen
batches in both directions twice. Both devices must share all ten entries
after each retry. Neither edit wins. In `absent` the laptop prints

```text
question-base
question-laptop
question-office
report
command
lamp
manual
camera
maintenance
consensus
```

In `withdrawn` a separate recorder stages a late ID after permission has
lapsed. It stays there. The reader gets the same bytes, empty stderr and
exit 0 as in `absent`. In `authorized` the laptop receives one more line,
`trace`. The scenario choice simulates an application decision. Never use
a tag, ID or delivery receipt to grant access.

## Stop after the lost reply and reopen in another process

Choose a new directory under a trusted scratch directory outside the
checkout. Replace `../dusk` throughout if that name is already in use.
Run one command at a time and stop on any error.

```sh
blood run demo.observatory.main -- stop ../dusk
blood run demo.main -- compare ../dusk/laptop.snap ../dusk/office.snap
blood run demo.observatory.main -- reopen ../dusk authorized
blood run demo.observatory.main -- reopen ../dusk withdrawn
blood run demo.observatory.main -- reopen ../dusk absent
```

`stop` creates the directory, saves the two ordinary replica snapshots
and prints the same six IDs as `interrupted`. The optional comparison
shows six entries on each device. They share two, the base question
and the office edit. Each still has four entries the other lacks.

Each `reopen` checks both files against the exact invented snapshots,
restores them and repeats the exchange in memory. Both devices end up
with the same ten IDs, including both edits. The recorder choice is
required each time. Only the first reopening above adds `trace` to the
laptop output. The other two print the identical ten lines shown above.
The saved files stay at the interruption, with no recorder decision or
late result. You can repeat the comparison to see that point again.

`stop` refuses an existing directory. The two writes are separate, so a
failure can leave a partial pair. Keep those files aside and start again
in a new directory. `reopen` refuses missing or changed snapshots and
symbolic links at either filename. Check the directory before retrying.

## Using the result

Pass only the successful ID list to a reader such as Hound. The reader
needs its own permitted copies of the passages. Circulation exchanges
identifiers here. It carries no passage text or recordings. Discard output
on failure (1 for output, 2 for usage, 3 for a snapshot or exchange failure).

This local example exercises one interruption schedule. It opens no live
route and tests no power loss, real permission service, timing channels
or recall of material already seen.
