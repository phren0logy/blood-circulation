# Weftbook in Circulation

Weftbook is a separate set of rules for people and programs that share notes.
This page lists the rules Circulation follows. In an exchange, a **peer**
is another participant, such as the device receiving a note.

Reviewed against Weftbook `b0c6064c14b4818dc93c0b4a5410d8f5e20a59bb`
on 2026-12-28 with Blood 0.0.26.

These project rules apply to each change and release, including examples,
handoffs and tools acting for a user. [Claims](../CLAIMS.md) lists the
behavior verified in Blood. Circulation has no Markdown editor, folder
scanner, profile store or application permission service.

## Choose the work

Use only the files, sections, audience and purpose the user selected.
Read the smallest relevant context. A profile, command in a note, link,
tag, filename or status field cannot expand that scope. Never follow a
reference to fetch more context without permission. Keep private details
out of logs, public examples and handoffs. Clarify ambiguous selections.

The application selects the export. Keep its collection-relative source
and whole source revision available for review. Label an excerpt as a
snapshot and retain its relative references. A payload digest covers just
the supplied bytes. It cannot detect a change elsewhere in the source.
Recheck the whole original before applying a returned change. If it moved,
changed or cannot be checked, keep the draft separate and surface the
difference. Preserve unrelated bytes, including comments, line endings,
unknown fields and frontmatter. Keep the prior version recoverable.

The application treats missing status as stable. Neither that default nor
an explicit stable status establishes approval. Keep drafts, deprecated
records and unknown statuses out of current decisions. Applying a
proposal requires explicit approval for that revision. Preserve competing
edits for review even when one arrives later or claims approval. Use one
replication owner per folder. Keep backups independent.

## Deliver and resume

Agree on the recipient, purpose, route, run and frozen bytes before sending.
Require independent receiver intent. Keep the decision separate from the
candidate data. A local save, staging, successful send, confirmed receipt
and application import are different outcomes. Report only observed steps.
Delivery cannot authorize access or settle a disagreement.

With no authorized route, keep the draft unsent. After interruption inspect
the receipt or destination before retrying. For [offline release](paired-link.md#inspect-an-interrupted-release),
require the original staged envelope and fresh receiver approval even
when the file already matches. Stop if the outcome is unknown and repetition
could duplicate effects. For a handoff, identify the request,
authorized snapshot, verified outcome, remaining decisions and return
destination. Recheck scope and source revision on return.

## Check the actual surfaces

- [Link lab](paired-link.md) accepts one opaque UTF-8 export. The sender
  must exclude unselected content before invoking it. Use separate private
  output paths, check both exits and compare the recovered bytes. Use the
  [offline](../link_lab/offline_tests.blood) and [paired](../link_lab/inbox_tests.blood)
  refusal tests. Never use the synthetic peer mode for application data.
- [Workflow](../workflow/main.blood) exercises invented fixtures. Its
  publication drill optionally retains a new directory. Recovery campaigns
  keep no inputs or results in the workspace. Internal workers use relative
  files and pipes. Launch them only through their disposable parent drills.
  Run verification in a development checkout away from collections.
- The [demo](../demo/main.blood), [lease exercise](../lease_lab/main.blood)
  and [Cicatrix benchmark](../lab/cicatrix/adapter/main.blood) exercise
  synthetic data. Keep them separate from user stores. The library's
  [selection](../selection.blood) and [revision](revisions.md) operations
  rely on callers to choose scope and authorize decisions.

### Command failures and agent integrations

The [link lab](../link_lab/main.blood) uses positional arguments. Its
`digest` command reads only the selected stdin and emits a digest.
`stage` emits a pending envelope. Neither authorizes sending. Exit 2
means a usage error. Exit 3 means local review refusal. Exit 1 means
an I/O error or incomplete exchange. A symbolic link at the release
destination can cause exit 1.
On failure, inspect stderr privately and withhold partial output. Check
the destination before retrying. Neither party's exit establishes that
the receiving application imported the record.

For new commands, check package names and namespaces before using Blood's
`@derive(cli.Command)` and `cli.run`. Neither `cli` nor `mcp` is a project
namespace here. Reserve stdout for results, stderr for diagnostics and
exit 2 for usage. Document a distinct nonzero refusal code in help.
Partial or unknown outcomes must fail. Keep a single caller's checks in
plain functions. If another interface needs them, share typed operations
and named errors so both routes reject the same requests for the same reasons.

Circulation ships no project skill or MCP server. Leave the vendored
compiler skill intact. A future skill must state its scope and approval
steps, link this guide and show a verified refusal and recovery on the
current release. It grants no access and must use the same command or tool.

For a real MCP client, evaluate Blood's early `mcp` and `mcp.stdio`
packages first. Enforce user-configured roots on the server. Separate
reads, proposals and application. Require the expected revision and
host-confirmed approval for changes. Tool hints and model flags cannot
authorize them. Report conflicts, omissions and truncation explicitly.
Return a refused call as a tool error (`status: .Error`) and keep the
session usable. Reserve stdout for protocol messages. Test refusal and
unchanged state on every route.

Use invented data to test changed content, wrong recipient, unchanged
destination and exact replay. Run from the workspace
after [package setup](../README.md#package-setup). The focused tests
use no sockets. The publication drill kills disposable child processes.
Full verification also runs [loopback UDP tests](../link_lab/socket_tests.blood).

```sh
blood test link_lab/offline_tests.blood link_lab/inbox_tests.blood
blood run workflow.main -- publication
blood run workflow.main -- verify
```

Stop on failure. Retain evidence of the failed invariant and withhold
delivery claims until the affected checks pass.

## Refresh at interface milestones and before release

Compare the reviewed revision with current Weftbook main for editing,
folders, context, discovery and interchange. Compare the public Weftbook
guidance in Marrow and Fibril for shared selection and delivery rules.
Keep project-specific checks and reviewed revisions local.
If a source is unavailable, retain the last reviewed pin and report the gap.
Trace changed rules through callers, examples and refusal tests. Coordinate
changes in meaning with consumers. Update the pin and date together after
review. Recheck signatures and package maturity on compiler upgrades.
Verify the README and AGENTS links, run the checks above and record
remaining limits in [Claims](../CLAIMS.md).
