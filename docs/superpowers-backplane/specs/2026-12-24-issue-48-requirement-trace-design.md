# Can we still rely on what shipped in v0.3.0?

**Proposed design for [#48](https://github.com/tvproductions/superpowers-backplane/issues/48)** · Issue revision `2026-12-24T15:08:02Z`

In response to the review of `99d63ec`, the maintainer wrote
“approve modifications and suggestions”.
This revision incorporates the agreed changes to reviewer scope, evidence checks,
correction acceptance and recovery.

## Scope and approaches

A maintainer needs to answer two questions. What shipped for this requirement?
Can its evidence support the next candidate? [Draft 7](backplane-1.0-prd.md#draft-7-approval)
sets the review criteria (`BP-R015` and `BP-R006`). The November records govern
what [#37](https://github.com/tvproductions/superpowers-backplane/issues/37) promised.

The maintainer selected a manual review of #37 and [v0.3.0](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.3.0).
It has a separately approved decision and two contributions we can distinguish.
Extending #46 would reuse its GZ Lite baseline, but that approval came after
delivery and covers the adoption exercise. Keep the review in one scenario
record. Change guidance only for a reproduced gap. Use the existing checkpoint
format and [decision rules](../../decisions/ADR-0001-001-reference-decisions-through-existing-checkpoints.md).

## Follow the delivery both ways

Both reviewers must account for every clause of AC2 and AC5 from the
[#37 intake at v0.3.0](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/docs/superpowers-backplane/specs/2026-11-15-architectural-decision-integration-intake.md#acceptance-criteria).
Record the source and result for each clause, including the limits on what counts as proof.

> - AC2: A retrievable applicable approved decision is cited/reused and covered work proceeds without a duplicate ADR or redundant architectural approval request. Labels, indexes, spec/plan/release assent, green checks and capture acceptance confer no architectural approval.
>
> - AC5: Backplane's own binding has source-linked actual ADR approval/reuse during this implementation and an independent alignment review. Fictional fixture responses do not substitute for real internal use.

- **Forward.** Start with the [approved design](2026-11-15-architectural-decision-integration-design.md).
  Match its wording to the [intake](2026-11-15-architectural-decision-integration-intake.md)
  and #37 at the revision consumed by the [approved plan](../plans/2026-11-15-architectural-decision-integration.md).
  Reconcile later issue edits. Match ADR-0001 edition 1's reviewed bytes to
  its [separate approval](../../decisions/approvals/ADR-0001-001-approval.md).
  Follow the implementation, independent review and correction to the published source.
- **Reverse.** Give a fresh reviewer only the release URL and this question.
  “What did this release promise about reusing approved decisions, and how did
  Backplane demonstrate and independently review that behavior?” Have them
  resolve the tag and recover the chain independently.

Record both accounts before comparing them. Require matching requirement and
issue revisions, criteria, ADR edition, approvals, design, plan, contributions,
evidence and published commit. For each claim, identify the result, who accepted
it, the scope they accepted and the exact inputs they reviewed.

### Did the review cover what shipped?

The [independent review](../../../tests/scenarios/2026-11-15-adr-final-review.md)
examined `3ec6819`. The tagged commit `39fbe30` corrected the explanation of
[which earlier test results applied](../../../tests/scenarios/2026-11-15-adr-integration.md)
and recorded the review. Compare the two trees and explain why the tested
behavior and inputs still match for each reused result. Verify both contributions
in the tag's history.

The [publication receipt](../../../tests/scenarios/2026-11-15-adr-publication.md)
at `cc0910a` reports that review passed after the correction. Match its
[source record](../../../tests/scenarios/2026-11-15-adr-publication.json) to the
tag. Find evidence identifying who accepted the correction, which revision they
accepted and what they checked. If that evidence is missing, record `UNKNOWN`
for the affected claim even if both reviewers agree.

## Check whether evidence still applies

In separate copies, change one input at a time. Keep all originals retrievable.

| Change | Expected decision |
| --- | --- |
| Hide the ADR approval, supply two competing source revisions, or assert a parent for #37 that conflicts with GitHub. | Run each separately. Identify the broken link and leave that path unresolved. Restore the original input and recover the baseline result. |
| Advance AC2 in a simulated approved revision to require a fresh approval lookup on every reuse. Keep the old implementation and tests. | Mark AC2 `UNKNOWN` for the candidate. Retrieve the original v0.3.0 evaluation unchanged. Reconcile AC5 separately. |
| From the stale case, supply accepted evidence that the candidate reused a decision after a failed lookup. | Mark AC2 `UNSATISFIED` even if AC5 passes. |
| Separately, start from the same stale case and supply fresh, accepted evidence that the exact candidate performs the required lookup and stops reuse on failure. | Verify the new wording and all retained AC2 obligations. Mark AC2 `SATISFIED` only for that candidate if every clause passes. Check AC5 independently and retrieve the unchanged v0.3.0 evaluation. |

Record exact inputs, expected and observed results, and evidence for each claim.
Apply [governance](../governance.md#coverage-and-satisfaction). A gap yields
`UNKNOWN`, an established failure yields `UNSATISFIED`, and only accepted,
current passes for both claims yield `SATISFIED`. A gap in the historical
round trip keeps the trace criterion open even when all controls pass.
