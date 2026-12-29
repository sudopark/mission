# Delegation Rules — defaults

**The executor reads this whole file before the first task.** A work instruction points here from its section 3; a session that dispatches a subagent passes the text of this file and of every format the executor writes in (`frago.md` and the start, immediate, progress, and completion reports: `report-backbrief.md`, `report-immediate.md`, `report-periodic.md`, `report-debrief.md`) along with the work instruction.

"The issue" below is the work record named on the work instruction's `Record:` line. When that line says `issue`, entries are issue comments and the mirror is the issue body. When it says `local`, the work has no issue, and the plan, progress, and record files are the ones at the path on that line — in the main worktree, not a copy in the executor's own worktree:

- "post" and "comment" mean an entry appended to `record.md` there (a dated heading, full text beneath, also shown in the response);
- "read the comments" means read the entries added since the last read, and an answer the user gives in the session is appended as an entry by the session that receives it;
- "the operations directory" is the parent of that path, so patch files and a campaign's progress file are written there too, never in the executor's own worktree;
- a dispatched executor lists the entries it appended when it returns, since its response reaches the dispatcher and not the user;
- the mirror duties are skipped.

Under either, a notice to another work item goes to that item's own record: a comment on its issue if it has one, otherwise an entry in its `record.md` (its directory under the main worktree's operations directory).

campaign.md item 15 and work instruction section 3 inherit this table. Narrowing it is the author's call. A work instruction may also widen it — a prior-approval matter granted in advance, for a run the user will be away from. That is the user's call, and each grant is listed in item 1 of the approval summary. A grant does not override a narrowing the parent plan made unless item 1 names it as doing so. Adjustments after measuring actual use are made by revising this file.

## Decision authority table

| Matter | Autonomous | Report after | Prior approval |
|---|---|---|---|
| Implementation method inside a file, private helpers | ● | | |
| Adding or naming test cases | ● | | |
| Creating a file in an in-scope module | | ● | |
| In-scope refactor that passed the refactor gate | | ● | |
| Changing task order | | ● | |
| Changing the commit sequence | | ● | |
| New types, protocols, or indirection layers | | | ● |
| Editing files outside scope (check against the item 9 owned scope; if it belongs to an adjacent DP, escalate as below) | | | ● |
| Dependency, build/test configuration, or CI changes | | | ● |
| Database migrations, public APIs, localization keys | | | ● |

## Escalation rules

| Situation | Handling |
|---|---|
| A decision-point row names the executor as the one who decides | The executor acts; reported in completion report item 7 |
| No decision-point row covers it, but it is within intent and scope | Change directive (after-the-fact approval if it is in the report-after tier) |
| A matter in the prior-approval tier | Follow the matching row's `while undecided`. With no matching row and no grant in advance: park (below) |
| Confirmed that an adjacent DP's owned scope must be encroached on | Immediate report + notification comment on the other DP's issue; park the tasks that need the encroachment until the user approves |
| A limit or delegation judgment splits and no rule clause covers it | Immediate report + harness gap record; the user judges. Park the affected task meanwhile |
| The same check still fails after three distinct fix attempts on one task | Park that task. It waits on the user's call to retry in another direction or drop it |
| The work instruction's end state cannot be reached | Rewrite or stop — the user decides. Park what depends on the unreachable part meanwhile |
| Campaign plan assumption collapses / affects an LOE goal | If campaign.md item 10 (decision points and branches) has a match, trigger it (progress report); if not, escalate to a campaign plan re-review → fix it, then rewrite the order |

## Parking

A pending decision sets one task aside; it does not stop the run, whether the user is present or away. The unit is one task (`T-n`); tasks that appendix B puts in one commit are one unit and park together.

- **Counting attempts** — each failed fix attempt adds one line under the progress file's task table: `T-n attempt k — <check> — <what was tried>`. Attempts count per check, whatever the error text says, and a restarted session continues the count from those lines. A user's answer to retry is recorded as a line there too, and the count starts again from it.
- **Before parking** — a unit is committed when it is finished, before the next one starts, so a parked unit never shares an uncommitted change with a finished one.
- **Parking a task** — save its uncommitted change as a patch file in the operations directory and revert it; commits already made for the task stay. Add a row to the progress file's `Parked` table: the task, what it waits on, the patch path and the earlier commits, the reproduction command and last error, the suspected cause. Post the immediate report (`report-immediate.md`, beside this file). Then go on with the tasks that do not depend on it.
- **Dependents** — a task depends on the parked one when its `Consumes` names something the parked task `Produces`, or its steps need a change the parked task makes (a migration, a configuration). Dependents are parked with it, each naming the task it waits behind.
- **Resuming** — read the issue's comments at each task end, before closing, and at session start, for the user's answer or an adjacent DP's notice. On an answer to go on, the task leaves the table and resumes from its patch. On an answer to drop it, the task leaves the table as dropped and its patch is discarded — when the patch also holds other tasks of the same commit unit, apply it, take out the dropped task's part, and finish and commit the rest. An adjacent DP's notice is recorded as a change directive (`frago.md`, reason `adjacent-DP encroachment notice received`). A dependent leaves the table when the task it waits behind finishes, and is dropped with it.
- **Keeping the files current** — at every task start, park, un-park, and close, update the progress file's `Next:` line (the one command or step a restarted session runs first). On every park, un-park, and close, also reassemble the issue-body mirror, so a user reading the issue sees what is parked.
- **A `default` taken** — recorded with its commits in completion report item 7 and in the next progress report. If the user's later answer goes the other way, rework forward: reopen the task that took the default and every task that consumed its result, change them to the user's answer, and re-run their section-4 checks. Do not revert commits that later work sits on.
- **`stop`** — only for a row whose reason says nothing else can safely proceed.
- **Closing** — the work instruction's section 5. A `blocked` close is a progress report (`report-periodic.md`) headed `blocked`; the order status stays `executing`, and for a DP the campaign progress file's `Waiting:` line is set to what is awaited.

## Checks

A check named in the work instruction's section 4 is not loosened, skipped, or re-recorded to make it pass.

- An expected value changes only where the task body lists it in advance: the test and old → new, or for a recorded snapshot its name and the intended change.
- Input data a check reads (a fixture) may be regenerated when each changed value traces to a specific change in this work.
- Anything else — an unplanned snapshot change, a check that looks wrong — is parked as a decision.
