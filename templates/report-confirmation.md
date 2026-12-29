# Approval Request — shown with a plan draft; for a work instruction, also the post before approval

Posting (work instruction — a campaign or release plan follows the campaign skill's posting rule): Post as an issue comment through the host's notification channel (`report-posted` extension point; default: a plain issue comment, or an entry in the local record for work with no issue) — awaiting approval

```
■ Approval summary
1. Decisions for approval — <the user decisions this approval finalizes, one by one: what the author settled without asking, the prior-approval matters granted in advance for the time the user is away (a `default` on such a matter is one), any decision point left at `stop`, and the questions still open; "none" if empty; the one-line visual-check result goes here even though it is not a decision>
2. Mission · end state — <what is done and how far, one paragraph, in the author's own words — not a copy of the plan's head block, so the user can catch a misread intent>
3. Scale · user time · new elements — <number of tasks and commits (for a campaign, number of DPs) · where and how many times user time is spent, and how long the run goes on without the user · the list of new types and protocols ("none" if empty)>
4. First review — <name of the session that passed plan-review, or "none designated">
```

The post is exactly these four blocks — details live in the document body; this is the minimum needed to decide on approval.
