# Can we still rely on what shipped in v0.3.0?

**Proposed design for [#48](https://github.com/tvproductions/superpowers-backplane/issues/48)** · Issue revision `2026-12-24T15:08:02Z` · Pending maintainer approval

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

Review two claims from #37. AC2 lets covered work proceed under an existing
approval. AC5 requires Backplane to demonstrate that reuse in its own work
and obtain independent review. Both must pass for this example.

- **Forward.** Start with the [approved design](2026-11-15-architectural-decision-integration-design.md).
  Match its wording to the [intake](2026-11-15-architectural-decision-integration-intake.md)
  and #37 at the revision consumed by the [approved plan](../plans/2026-11-15-architectural-decision-integration.md).
  Reconcile later issue edits. Match ADR-0001 edition 1's reviewed bytes to
  its [separate approval](../../decisions/approvals/ADR-0001-001-approval.md).
  Follow the [implementation and qualification](../../../tests/scenarios/2026-11-15-adr-integration.md)
  at `3ec6819` and [review correction](../../../tests/scenarios/2026-11-15-adr-final-review.md)
  at `39fbe30`. The correction explains which prior tests apply. Verify both
  contributions in the tagged history. For each claim, identify the result,
  who accepted it, the scope they accepted and the exact inputs they reviewed.
- **Reverse.** Give a fresh reviewer only the release URL and the question
  “What authorized reuse of an existing decision?” Resolve the tag to source
  and recover the chain independently. Compare both accounts only after each
  is recorded. Require matching source, criteria, issue, decision edition,
  approvals, plan, contributions, evidence and published commit. The
  [publication receipt](../../../tests/scenarios/2026-11-15-adr-publication.json)
  at `cc0910a` records the earlier delivery. Keep those commits distinct.

## Check whether evidence still applies

In separate copies, change one input at a time. Keep all originals retrievable.

| Change | Expected decision |
| --- | --- |
| Hide the ADR approval, supply two competing source revisions, or assert a parent for #37 that conflicts with GitHub. | Run each separately. Identify the broken link and leave that path unresolved. Restore the original input and recover the baseline result. |
| Advance AC2 in a simulated approved revision to require a fresh approval lookup on every reuse. Keep the old implementation and tests. | Withhold the candidate verdict. Recover the v0.3.0 evaluation unchanged. Recheck lookup behavior on the exact candidate and obtain acceptance against the new wording. Reconcile AC5 separately. |
| Supply accepted evidence that the changed candidate reused a decision despite a failed required lookup. | Record a demonstrated failure for AC2 even if AC5 passes. |

Record exact inputs, expected and observed results, and evidence for each claim.
Apply [governance](../governance.md#coverage-and-satisfaction). A gap yields
`UNKNOWN`, an established failure yields `UNSATISFIED`, and only accepted,
current passes for both claims yield `SATISFIED`. A gap in the historical
round trip keeps the trace criterion open even when all controls pass.
