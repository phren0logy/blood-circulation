# Recovery diagnostics and dependency lifetime

## What to keep

Use Blood's derived JSON for the [recovery record](../workflow/diagnostics_tests.blood)
and the failure identity and tape from Blood's `verify` and `std.tape` for
replay. When the model and
storage disagree, the [campaign](../workflow/recovery_campaign_tests.blood)
reports `circulation.recovery.v1`, code `membership`, the zero-based step,
the requested action and expected and observed membership masks. The stale
ACK control checks step 2 and exact diagnostic equality after replay. Other
campaign failures still use their existing text details.

The [five-line fixture](fixtures/recovery.ndjson) comes from running the
storage implementation in MemFs. Deliver two edits, reject a stale ACK,
confirm both, roll back to one edit and audit. The receipt mask stays at
3 while the target falls to 1, then the audit reduces the receipt to 1.
Each line is a single JSON record. The root test checks the exact bytes
and compares every step with the independent model. Keep the action type
limited to synthetic slots, cut points, masks and flags. Review any new
field before exporting it. Never capture document text, raw frames or paths.

The fixture records outcomes. To regenerate choices use the campaign token and
[replay command](coag.md). A matching fixture alone cannot prove convergence,
durability or freedom from races. This experiment changes no protocol guarantee.

## Optional lab

From the repository root with the pinned Blood release installed, run

```sh
cd lab/diagnostics
git clone https://github.com/elcoosp/thrombin.git
git -C thrombin checkout --detach 64ff88cd3bb7d2d8a9e1ce71b15eff641f050981
git clone https://github.com/lestercrafton/blood-cassette.git
git -C blood-cassette checkout --detach 9b3be54eb2f05625bcf74751c96b6a59587c4376
blood test adapter/replay_tests.blood --engine native --show-output
```

The [adapter](../lab/diagnostics/adapter/replay_tests.blood) treats each
line as a synthetic tool response. blood-cassette accepts the clean trace,
rejects substituting the next response at step 1, rejects swapping two
calls, detects a missing final call and classifies a lost ACK as a fault.
Thrombin renders the first substitution as `REC-TRACE` with
`response_mismatch` and step 1. These are fixture mutations, independent
of the campaign's actual stale ACK control. No transport is involved.

These checkouts are disposable and ignored by Git. Neither is required
for the root workflow. When we built this lab, Blood 0.0.26
rejected the Git dependency name `core` and a renamed alias for it.
A separate workspace accepts that local member and prevents either
library's compiler requirements from blocking the main workspace.

## Before relying on a package

1. Check the current standard library and first-party packages. Isolate
   third-party types behind one adapter. Own the data format, invariants,
   replay examples and negative controls in Circulation.
2. Pin revisions and review the content hashes in [package.lock](../package.lock).
   After [package setup](../README.md#package-setup), run `blood pkg fetch --offline --frozen`
   and `BLOOD_OFFLINE=1 blood run workflow.main -- verify`. A lockfile
   identifies bytes. A warm cache only protects that machine.
3. Do not archive or vendor third-party libraries. When a better option
   emerges or support ends, compare the current Blood standard library
   and maintained alternatives using the same fixtures and controls.
4. Update the adapter and pin together. Review capabilities and licenses,
   rerun all proofs and drills, and record any remaining gaps.

Fibrine supplies a comparison and Hemocyte supplies the lease experiment.
Their Git sources still matter for a fresh full verification. When replacing them,
preserve the differential examples for Fibrine and the crash and stale
completion drills for Hemocyte. Blood's `verify` and `std.tape` now drive the
[campaigns](coag.md) that used Coag, with the same model and tokens.
Never count an omitted comparison, drill or proof as passing.
