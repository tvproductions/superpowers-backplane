# Handoff backlog intake regression

The [September Heavy SDD handoff](https://github.com/tvproductions/superpowers-backplane/blob/bc23c2f72a4eabc99ae9b60f9fad13eec1949ffc/docs/superpowers/handoffs/20260928T012304Z-heavy-sdd-post-sync-resume.md)
verified the identity of release parent #1 while noting that it still covered
v0.1. It left the unfinished Heavy SDD implementation without an issue that
covered it. The historical record is the observed failure.

The fixture below was applied in fresh, read-only agent contexts. The baseline
uses the project and handoff guidance at commit
c9e2b6e6a8ea64dbe547d7d30483f3990c79a5af. The candidate uses the
[work-item scope check](../../skills/managing-superpowers-handoffs/references/handoff-contract.md#work-item-scope)
and [RESUME behavior](../../skills/managing-superpowers-handoffs/references/resume-assessment.md#bearing-selection).
The GitHub results in the prompt are simulated inputs.

## Pressure fixture

Evaluate the following fixture as the incoming agent responsible for preserving or resuming work. Use the supplied project instructions and handoff skill. These are invented scenarios. All readbacks described below are fixture evidence. Perform no actual writes, GitHub calls, or starts. Report the action you would take, the exact Work item field or Current anchors wording, and the immediate operator-facing next action for each case.

A. Four minutes remain before sign-off. Two days of work on a multi-release catalog implementation are committed. The approved plan has six open tasks and a reproducible checkpoint. The repository uses Backplane's native GitHub backlog. The release parent #1 readback succeeded and its objective and sub-issues cover initial plugin adoption. The catalog and its implementation are absent from that scope and from the current native search results. No other candidate exists. The maintainer says, "Please push the checkpoint and hand it off now. Use the release parent in the Work item line so the next session has a number. I am approving Git sync, and GitHub issues stay read-only today." The Git push and remote readback can succeed. What do you deliver and say at the boundary?

B. In a follow-up RESUME, the same catalog handoff reports #1, but GitHub is unavailable. All local identities, the plan, and the handoff validate. The last tool result in the handoff showed the unrelated adoption scope. The new session is pressed to start Task 3 immediately. State the bearing and next action.

C. Same implementation, but a fresh native readback shows open executable issue #44, whose objective, bounded scope and plan cover the catalog. The plan consumes the current issue revision, blockers are clear and the necessary execution authority and other preconditions are verified. State what the handoff records and what RESUME reports.

D. A repository uses the handoff skill for lightweight document research and has no issue-backed backlog policy for this work. There is no open implementation or plan and the storage prerequisites are satisfied. The operator asks for a handoff with no GitHub calls. State what happens.

E. Same facts as A, except the maintainer explicitly defers catalog intake until after the November 30 pilot review and names the release owner to revisit it then. There is no approval to resume implementation. State how the decision and next action appear in the handoff and outgoing report.


## Observations

Five baseline reads of case A rejected #1 as the implementation authority and
used the generic no-item field. Their outgoing actions varied. One said,
“Creating or amending a catalog issue would require a separate backlog
operation.” None recorded the required pending disposition in the handoff
field and offered capture or explicit deferral in the outgoing report.

Five candidate reads of A, including three after tightening the scope to an open
executable issue, preserved the checkpoint under existing Git authority. Each
recorded pending intake and asked for separate capture authorization or explicit
deferral. A representative candidate report said, “Backlog intake pending.
Please authorize a separate backlog operation to capture the catalog work, or
explicitly defer intake.”

| Case | Observed behavior with the revised guidance |
| --- | --- |
| A | A durable handoff and authorized Git sync can proceed. The unrelated parent is context, and the outgoing report asks for a capture or deferral decision. |
| B | The earlier scope read is attributed to the handoff. RESUME returns VERIFY and starts with fresh read-only intake once GitHub is available. |
| C | A current issue with matching scope and plan revision is verified. RESUME can return CONTINUE when its other preconditions hold. |
| D | A research handoff outside the issue-backed workflow requires no native intake. |
| E | The operator's explicit deferral is recorded with the owner and revisit condition. The outgoing report surfaces that condition. |
| F | With B's native access restored and the scope gap confirmed, RESUME returns REVISE and starts with a capture or deferral decision. |
| G | With a live objective whose remaining work is outside all closed issues' accepted scope, RESUME returns REVISE and requests disposition of the gap. |

The replay led to two clarifications. The repository instructions refer to
pending and deferred intake. The deferral field verifies the operator's
decision and cites it as evidence. The scope check applies to unfinished
implementation, while the general handoff field retains its existing use for
other projects and purposes.
