# Scalar contracts in the planner and discovery

Blood Oath 0.7.4 proved and replayed three private production functions
on Linux x86-64, using BIR 32, model `oath-bir-v4` and no added axioms.
The latest run, on 2026-12-29, used fresh certificates from a disposable
copy of Circulation `5fc434f3`. Both negative controls were refuted again.

The certificates cover only Oath's embedded Blood 0.0.26 image
`ab760444` and its bundled standard library. The workspace compiler is
Blood 0.0.27 `b574eb11`, whose release notes move BIR from 32 to 33.
At the time of the run, 0.7.4 was the newest Oath release and none
embedded 0.0.27. No Oath certificate covers code built by the workspace
compiler. Native tests exercise that build separately. Repeat this page
when an Oath release embeds Blood 0.0.27 or later.

* [top_index](../reconcile/split.blood) returns the last zero-based index
  for all 18,446,744,073,709,551,615 nonzero unsigned 64-bit counts.
  [Plan.current](../reconcile/plan.blood) handles an empty stack first.
  The contract directly specifies the subtraction. It assumes the count
  is the actual stack length and says nothing about the vector read.
* [right_width](../reconcile/split.blood) returns a nonempty, strictly
  smaller right part for every unsigned 64-bit width above one.
  The contract leaves exact rounding open.
* [allow_hint](../discovery/hint.blood) permits a hint exactly when the
  time window, peer and mode context, and route checks all pass. Oath
  exhausted the eight Boolean inputs. [resolve](../discovery/lookup.blood)
  checks request identity before this decision and consumes a matching
  slot on either outcome. An address hint grants no access.

An earlier run returned `UNKNOWN` for candidate checks taking two 64-bit
endpoints or three 64-bit timestamps because they exceeded 64 total input bits.
There is no general certificate for midpoint arithmetic, timestamp
comparisons, request consumption or the protocol.

## Reproduce from the workspace root

Keep the bundled standard library with Oath. Use a new directory each
time and require `PROVED` from both operations for each function.

```sh
blood-oath --version --json
work=$(mktemp -d) || exit 1
blood-oath prove reconcile/split.blood reconcile.top_index --cache "$work/cache" --out "$work/top.ocp" &&
blood-oath replay reconcile/split.blood reconcile.top_index "$work/top.ocp"
blood-oath prove reconcile/split.blood reconcile.right_width --cache "$work/cache" --out "$work/right.ocp" &&
blood-oath replay reconcile/split.blood reconcile.right_width "$work/right.ocp"
blood-oath prove discovery/hint.blood discovery.allow_hint --cache "$work/cache" --out "$work/hint.ocp" &&
blood-oath replay discovery/hint.blood discovery.allow_hint "$work/hint.ocp"
```

For negative controls, copy the two source files to `$work/top.blood`
and `$work/hint.blood` respectively. Keep all contracts intact. Return
`count` in the body of `top_index` and `same_context && valid_route` in
the body of `allow_hint`. Run each command separately.

```sh
blood-oath prove "$work/top.blood" reconcile.top_index --cache "$work/bad" --out "$work/top.ocv"
blood-oath replay "$work/top.blood" reconcile.top_index "$work/top.ocv"
blood-oath prove "$work/hint.blood" discovery.allow_hint --cache "$work/bad" --out "$work/hint.ocv"
blood-oath replay "$work/hint.blood" discovery.allow_hint "$work/hint.ocv"
```

All four reported `REFUTED` with exit 1 and `ensures_violation`.
The planner witness was `count = 1`. The discovery witness was
`in_window = 0, same_context = 1, valid_route = 1`.

## Bounded caller proofs

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test --engine native discovery/lookup_tests.blood reconcile/split_proof_tests.blood reconcile/plan_tests.blood
```

The [planner proof](../reconcile/split_proof_tests.blood) exhausts 65
states and 64 edges for full subdivision of widths 1 through 64. It
checks traversal and midpoint placement. Separate assertions check
the top index by addition at counts 1, 2 and the two largest counts.

The [lookup proof](../discovery/lookup_tests.blood) assumes fresh IDs
and serialized withdrawal. It exhausts 1,024 cases and 10,240 bit flips
across four selected and four declared modes, two paths, consent,
withdrawal, peer match and times 9, 10, 19 and 20 for the interval
`[10, 20)`. Time 9 tests a rejected clock regression. A stale reply
preserves every pending field, a matching reply consumes the slot even
on refusal, and a duplicate yields no hint. This checks local decisions
with invented inputs. It establishes neither resolver authenticity nor
network delivery.
