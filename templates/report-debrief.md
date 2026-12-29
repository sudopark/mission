# Completion Report (Debrief) — at PR creation

Posting: full text as an issue comment through the host's notification channel (`report-posted` extension point; default: a plain issue comment, or an entry in the local record for work with no issue) — awaiting review

```
Completion report — #<issue> DP-<x.y>     Author: executor   Date:
1. End-state comparison | Item | achieved / partial / missed | Evidence |   → PR body
2. Deliverables and verification                  → PR body
3. Known limitations and parked items (state "none" explicitly)    → PR body
4. Residual risks                                 → campaign.md 12
5. Assumption validation | ID | confirmed / broken / unconfirmed | Reflected in plan |   → campaign.md 11
6. Issued change directives
7. Autonomous decision list (after-action) | Decision | Reason |
8. Harness gaps | Matter | Handling (reflected in doctrine / reflection timing chosen by the user) |
9. Feedback to the higher plan                    → campaign.md revision
10. Reviewer checklist                            → PR body
```

Items 1–3 and 10 always appear. Items 4–9 are left out when empty; the remaining items keep their numbers.
