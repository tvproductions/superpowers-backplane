# Anchor approved requirements and preserve work identity

**Status.** Proposed design for maintainer review.

## Intent and authority

[Backplane #46](https://github.com/tvproductions/superpowers-backplane/issues/46)
at `2026-12-15T20:06:40Z` is the bounded outcome `BP-REQ-IDENTITY` under #44.
It consumes `BP-R018`, the native issue portion of `BP-R014`, and `BP-R019`
from [approved Backplane 1.0 PRD Draft 7](backplane-1.0-prd.md#draft-7-approval).
A maintainer should be able to follow a requirement to its approved wording,
acceptance criteria and delivery, and recover the prior history when a
requirement or work item changes.

GZ Lite owns its approved requirement ID, revision, and approval. GitHub
owns work identity, hierarchy, and lifecycle. Backplane's existing governance
and backlog instructions define how those records relate. Reuse the scope of
[ADR-0001 edition 1](../../decisions/ADR-0001-001-reference-decisions-through-existing-checkpoints.md)
with its [actual approval](../../decisions/approvals/ADR-0001-001-approval.md)
for references to architectural decisions in existing records. The design uses
existing records and leaves `checkpoint/v1` intact.

## Approach

Use GZ Lite #30 and its released verifier evidence for the approved-source
trace. Use controlled cases for edits, identity decisions, and invalid
inputs. This gives the source trace a real adopter report and release while
allowing before-and-after comparisons in reproducible fixtures. A completely
invented trace is useful for the controls but cannot satisfy `BP-R018`'s
GZ Lite evidence requirement. Live issue mutations would require authorization
in the owning repository and would change the historical issue used as evidence.

Add focused guidance through existing Backplane governance and backlog
references where the cases reveal a missing rule. Keep one source for each
rule and use links from other workflow surfaces. Use existing native issue
fields and ordinary evidence records. Executable GZ-Requirements integration,
historical migration, Project views, release trace, and host or external
qualification are outside #46.

## Verification design

| Criterion | Exercise and pass condition |
| --- | --- |
| `BP-R018` approved source | Start with [GZ Lite #30](https://github.com/tvproductions/gzlite/issues/30). Preserve its issue snapshot and link it through a case record to the GZ Lite-owned immutable revision of `GZL-REQ-VERIFIER-ARTIFACTS` revision 1, the [actual approval](2026-12-18-gzlite-verifier-requirements-baseline-approval.md), and exact v0.23.0 delivery evidence. In a controlled copy, edit only issue wording. Verify the issue changes and the approved source bytes and approval still match. Until GZ Lite has an immutable owned source, leave this criterion open. |
| `BP-R014` native issue links | Treat #30 as the existing issue for a one-outcome feature. Exercise a participating capability with its backlog label and distinct contributing issues in controlled native issue snapshots. Show what obligation each issue covers. Accept an ordinary unpromoted issue by repository and issue identity. Reject a tracked outcome with zero or multiple lifecycle labels. Identify the bounded leaf when approved design, current plan, readiness and blocker evidence make it eligible. |
| `BP-R019` stable identity | Use controlled histories with explicit maintainer decisions for one continuing change and one replacement. The continuing change keeps its test requirement ID and advances its approved revision. The replacement gets a new ID with a predecessor link. Read back the original exact revision, approval and evidence, and identify which evidence needs review after each decision. Move the test work between parents and change its target while retaining its repository-scoped work code. Supply duplicate requirement IDs and dangling references as independent failure cases. |

Keep the real GZ Lite requirement at revision 1 throughout the exercise.
Obtain actual decisions for the controlled revision and replacement inputs and
record what the maintainer approved. Retain exact snapshots and before-and-after
evidence by criterion. Use the existing native issue intake and lifecycle
contract, the Backplane quality gate, and a fresh behavioral review against the
resulting guidance. Choose concrete fixture paths, evidence files and commands
in the issue-bound implementation plan.

## Prerequisite for the adoption case

The maintainer approved revision 1 as specified in the approval receipt. This
design proposes recording the exact reviewed text and receipt in the GZ Lite
repository as two additive documents, then referencing their immutable Git
revision from the Backplane case. The GZ Lite write, commit and any remote
transport follow that repository's authority. The other controlled exercises
can be planned independently of source arrival.
