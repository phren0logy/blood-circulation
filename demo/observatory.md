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

Pass only the successful ID list to a reader such as Hound. The reader
needs its own permitted copies of the passages. Circulation exchanges
identifiers here. It carries no passage text or recordings. Discard output
on failure (1 for output, 2 for usage, 3 for incomplete exchange).

This local example exercises one interruption schedule. It opens no live
route and tests no persistent storage, real permission service, timing
channels or recall of material already seen.
