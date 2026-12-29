# Work Instruction — M · DP

> Terms — DP: unit of work (one work instruction = one PR) · LOE: work line (owns one aspect of the end state) · FRAGO: change directive

```
Work instruction — #<issue, or the work id where there is no issue> <name>
Record: <`issue <id>` | `local — <absolute path of this work's directory under the main worktree's operations directory>`>       Draft: agent   Approval: user   Date:
Parent: campaign.md #<n> / LOE-<x> / phase <y> / DP-<x.y> / predecessor DP     (for M: "standalone")

■ Core — "why, what, and how" must stand here without reading the full text
   Why — the parent purpose and intent in one sentence (what is the problem, and where does this work land)
   What — the mission statement in one sentence: this work will <verb of the task + object> until <condition>, so that <intermediate goal of the work line / parent purpose>
   How — the core change (one) in a sentence or two + the section-2 unit names listed (half a line per unit, 1:1 with section 2)
   End state — one line each, only the applicable ones of behavior, code, structure, verification, external. Each line is a state a check can pass or fail, not "as much as possible"

■ Status — one sentence each
   Current state and what remains — which task it has reached and what is unfinished ("draft, before start" if this is a draft)
   This change directive — what the previous FRAGO changed ("none" if there is none)
   User decisions pending — items awaiting approval or a choice ("none" if empty). Parked items are not repeated here — they are in the progress file's `Parked` table

1. Premises — only what the executor cannot cheaply rediscover
   a. Facts — pre-research results that affect the plan, with file:line (reuse the pre-research output)
   b. Assumptions | ID | Assumption (mark `unasked` if it stands in for a question that was not asked) | If broken |
   c. Adjacent work — concurrent PRs, worktrees, DPs, and planned base changes whose owned scope overlaps, and whom to notify on encroachment
2. Direction — split into large units. A unit = one axis of change: tasks that share one "achieves" sentence form one unit; when the sentence splits, split the unit (if everything shares one sentence, there is one unit)
   K-n. <unit name>
       Achieves — one sentence (a condition to satisfy, not a method)
       Approach — core decision / preparatory work / alternatives + conditions for switching / phases (state conditions) — only the applicable ones
       Tasks — T-n: <verb of the task + object>, so that <purpose>. (details in appendix A — T numbers run through across units)
   Flowchart — only when branching really exists: a mermaid flowchart, same derivation rule as campaign.md item 8. Do not draw one for a linear flow
3. Conditions of execution
   Limits — what must not be touched or exceeded, each with its reason: files and interfaces, resource limits (machine load, cost, what may run at the same time), accepted risks
   Delegation — only what narrows or widens the default table
   Decision points | ID | Trigger (what is observed) | Affects (T-n) | Decision, and who makes it | While undecided |
       A row the executor decides has no `while undecided` — the executor acts and reports after. For a row the user decides it is one of: `default: <action>` (go on with it; reversible — on a prior-approval matter it is a grant, listed in the approval summary) / `park` (set the affected tasks aside and go on with the rest) / `stop` (nothing proceeds — give the reason it cannot be parked)
   Parking and check rules — the `mission` plugin's `templates/delegation.md`, read in full before the first task (this line is never deleted)
4. Verification | End-state line | Check that proves it | When it runs (every change / task end / integration) |
   Expected values this work is meant to change are listed in the task body; no other check is changed to pass (`delegation.md` § Checks)
5. Reporting and absence
   Absence — `present` / `away until <time, or the end state>`. Being away changes two things: scheduled reports are posted, and the prior-approval matters the run will need are asked for at approval. An ungranted one parks either way
   Reports — when a row the user decides fires (posted at once; the run goes on unless the row says `stop`) / scheduled (<when> — only while away) / completion
   Closing — when no unparked task is left. End state met: completion report, with what is still parked in item 3. End state not met: a progress report headed `blocked`, listing what each parked task waits on

Appendix A. Task details — `### Task N: <title>` headings (task-brief compatible) · Files · Interfaces · checkbox Steps / signatures, paths, analogous file:line, edge cases, test case names
Appendix B. Commit sequence (changes are reported after the fact)
Appendix C. Model tier table
Appendix D. Accumulated change directives
No appendix E — progress (order status, the `Key:` line, the `Next:` line, per-task status, commit shas, parked tasks, reports) lives in <operations dir>/<issue>/progress.md, mirrored into the `<!-- progress -->` block of the issue body
```

- **An item with nothing to say is deleted, not filled with "none".** The `Record:` line, ■ Core, ■ Status, the decision-points table, the parking-rules line, and the section-5 absence line always appear — their absence would be read as a skipped check
- **Keep each table cell within three lines (about 200 characters).** If it runs over, it is carrying several decisions or change history — keep only what is currently settled and move the history to appendix D
- **Do not cite change directive numbers in the body.** The body states only what is settled now; appendix D alone records what changed and why — the reading load does not grow as changes accumulate
- **Do not restate.** A fact, limit, or decision is written in one place; other places point to it. The parent's purpose and end-state prose is not quoted — the `Parent:` line and ■ Core's `Why` carry it. What the parent binds this work to is not prose and is carried over: interface contracts and standing constraints go into section-3 limits, a delegation narrowing into section-3 delegation, standing report conditions into decision-point rows
- This full text goes in the approval comment (the original) — only the key blocks go into the issue body (opord skill §7)
- Writing order: derive tasks (stated, implied, essential) → settle the mission statement (the sentence for ■ Core's `What` — written into the document last) → group the units → 2 Direction (per unit: achieves → approach → tasks) → 3 → 1 → 4 and 5 → fill ■ Core and ■ Status last, after the full text is written. Per unit, the achieves and approach lines ≥ the task lines (if the tasks run longer, you are dictating the method)
- Do not ask what pre-research can answer. What could not be asked goes into 1-b as an `unasked` assumption, and the draft goes out
- At approval, the user corrects only what diverges from intent. Specifying a method is allowed in only three cases: sub-work synchronization / no discretion because of the host project's rules and norms / order of shared resources
