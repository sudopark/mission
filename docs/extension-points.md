# Host contracts and extension points

This document is the single authority for what the `mission` plugin expects from the project that installs it (the host project). Every skill and template cites it instead of restating it. The plugin never names a host project, never hardcodes a host path, and never invokes host scripts. Everything project-bound is supplied by the host through the contracts below.

## Writing norms

The host project owns its writing norms and file conventions. The plugin does not ship them.

Skills assume the host has such norms: how issues, comments, and plan files are worded, and how files are named and laid out. Wherever a skill needs a judgment call about wording or file placement, it defers to "the host project's writing norms" or "the host project's file conventions" without citing a file or section number.

If the host provides no norms, every skill still runs. The judgment calls that would have consulted them fall back to the reviewer's discretion.

## Extension points

Skills never invoke scripts. They only declare named event moments, and the host decides whether anything happens there. Each place where an event can fire carries this exact declaration:

> Extension point: `<event>` fires here. See `docs/extension-points.md`.

The vocabulary is closed. Exactly three events exist:

| Event | Fires when | Typical use |
| --- | --- | --- |
| `skill-end` | A planning skill has finished its work. | Usage recording. |
| `progress-updated` | Plan or progress state changed. | Syncing a task board. |
| `report-posted` | A report went out to the user. | Sending a notification. |

The suggested payload for any event is free text: the event name, the skill that fired it, and the work id or plan file that was touched. The plugin does not enforce a schema, and a host may read as much or as little of it as it wants.

Hosts attach behavior through Claude Code hooks in their own settings. The plugin has no knowledge of what, if anything, is attached.

An unattached event is a no-op. With nothing attached, every event does nothing and the skills run unchanged.

## Work record

Skills speak of "the issue", "an issue comment", and "the issue body". Those are three roles of one work record, and where the record lives is the host's choice.

| Role | What the skills use it for | In an issue tracker | In the local record |
| --- | --- | --- | --- |
| Work id | Names the work; keys the directory under the operations directory | The issue number | A short slug the user gives or approves (`<operations directory>/<slug>/`) |
| Entry | An appended, never-edited record: approval request, approved original, change directive, report, the user's answer | An issue comment | A dated heading appended to `<operations directory>/<work id>/record.md`, full text beneath it |
| Mirror | The place the user reads the current plan and progress | The issue body | Nothing separate — the plan and progress files are that place, and every mirror-reassembly duty is skipped |

The host names its tracker in its `CLAUDE.md`. When it names none, the default is the issue tracker of the repository's hosting service. Work that has no issue — the host keeps no tracker, or the user starts the work without one — uses the local record, and the skill says so once when the work starts. The home is per work item, so a notice to another work item goes to that item's own record: an issue comment if it has an issue, otherwise an entry in its `record.md`. A work instruction states which on its `Record:` line, so an executor never has to infer it from the id.

With the local record:

- "Post" means append an entry to `record.md` and show the same text in the session's response. The approved original is the exception: it is appended, and the response gives only its heading and the `record.md` path. A session that dispatched the work reads `record.md` when the executor returns and shows the user every entry not yet shown. `report-posted` still fires, so a host can attach its own notification.
- "Read the comments" means read the entries added to `record.md` since the last read. The user answers in the session or by adding an entry; an answer given in the session is appended as an entry by the session that receives it.
- A link to a comment becomes the entry's heading.
- Where a ledger or title has an issue-number cell or a `#<issue>` slot, it holds the work id. Whether commit messages carry an id follows the host's commit conventions.
- The operations directory is the one in the repository's main worktree, for every session in every worktree — the directory is not committed, so a linked worktree starts without it and loses its own copy when it is removed. Resolve the main worktree as the parent of `git rev-parse --path-format=absolute --git-common-dir`; when that directory is not named `.git` (the repository is a submodule), it is the directory's `core.worktree` instead. Other sessions and worktrees read and write the plan, progress, and record files there.
- There is nothing to close or reopen. Where a skill closes or reopens an issue, append the reason or judgment as an entry; the ledger status is the state.
- The record does not travel to another machine; a host that needs that keeps a tracker.

## Report posting

The contract is: post the report through a channel that notifies the user.

Which channel is the host's choice. A host may designate a bot account or an MCP tool so that the user receives a mention notification. When the host specifies nothing, the default is a plain entry in the work record — an issue comment, or an entry in the local record.

Posting a report fires `report-posted`.

## Runtime environment

The `control-brief` skill needs an environment with session-to-session messaging. Specifically, it needs two things: a way to look up another session's address, and one reserved name for the controlling session.

This is an environment requirement, stated in the skill's preamble. It is not assumed anywhere else in the skill body. A host without this capability can still use every other skill in the plugin.

## Visual check

The contract is: a plan whose deliverable changes a screen appearance the user will judge by gets a visual confirmation (a mockup or equivalent) before approval.

The means is the host's choice — an HTML mockup, a design tool, a screenshot harness. The opord skill runs the check before its dry run (opord §3-7), and the campaign skill points screen-appearance assumptions at it (campaign §2-5). When the host specifies no means, the skills skip those sentences and the plans still run.

## Host artifacts

Plan and progress files are host artifacts. They live in one directory inside the host repository. The default is `docs/operations/`; the host may override it in its `CLAUDE.md`.

These files are working files, not committed history, so the host is expected to gitignore the directory. Skills refer to it as "the operations directory" and resolve the actual path from the host's configuration, falling back to the default.

Plugin assets such as templates are separate. Skills reference them as `${CLAUDE_PLUGIN_ROOT}/templates/<name>.md`, never through a host repository path.

## Workflow skills

Planning skills hand off to workflow skills that the host provides. The plugin does not ship them in this stage; a later stage ships defaults for intake, execution, and issue conventions. Each is optional, and every skill names the fallback below when the host has none.

| Workflow skill | Role | When absent |
| --- | --- | --- |
| Intake | Receives a work item and seeds the pre-research brief and the progress file. | The user starts the planning skill directly, and the skill proceeds from the issue body or, without an issue, from the user's request. |
| Execution skill (for example, an implement skill) | Carries the execution reporting duties and the gap-report loop. | The executor follows the reporting contract by hand. |
| Issue conventions | Define the body mirror and the comment protocol for a host that keeps a tracker. | The skill posts plain entries and keeps the local files authoritative. |
| PR skill | Owns the `in review` and `closed` transitions, invokes campaign evaluation mode after a DP merge, and on a revert moves the DP to `regressed` and posts the immediate report. | The user performs these transitions and posts the report. |
| Orchestration skill (optional) | A session mode that runs DPs back to back. | Nothing is required, except that the campaign skill winds an in-flight run down into the ledger. |
