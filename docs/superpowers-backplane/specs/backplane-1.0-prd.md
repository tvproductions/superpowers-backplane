# Superpowers Backplane 1.0 PRD

| Field | Value |
| --- | --- |
| Document revision | Draft 6 of the successor PRD |
| Status | Proposed for maintainer review |
| Product release in scope | Prospective Backplane `1.0.0` |
| Capability | [Backplane 1.0 workflow, #44](https://github.com/tvproductions/superpowers-backplane/issues/44) |
| Proposed PRD approver | Jeffry Babb, Backplane maintainer |
| Prior draft | [Draft 5](https://github.com/tvproductions/superpowers-backplane/blob/4cf0611408082545839e4c80d29442c56c73a9f7/docs/superpowers-backplane/specs/backplane-1.0-prd.md), SHA-256 `651132d5145edcf921b9675e5adde96f9c3cf020a83aa5fb98c9df647f901718` |
| Historical predecessor | [Approved September PRD at its archived commit](https://github.com/tvproductions/superpowers-backplane/blob/bc23c2f72a4eabc99ae9b60f9fad13eec1949ffc/docs/project/prd.md) |
| Review inputs | [#45 reconciliation report](../../../tests/scenarios/2026-11-30-issue-45-heavy-sdd-reconciliation.md) and [December 14 review handoff](../handoffs/20261214T233046Z-issue-44-prd-review-foundations.md) |

## Purpose and users

Backplane 1.0 should let a maintainer of a GitHub repository using Superpowers answer three questions. Which requirements govern the work? Which outcomes have current evidence? What remains before a human can approve the exact release candidate? Contributors need one bounded issue and its current Superpowers plan. Release approvers need to see the evidence for the candidate, including what an adopter validated in use.

The primary user is a maintainer adopting Backplane alongside Superpowers in a real repository. Backplane uses one method and record structure for all adopters. Superpowers governs feature design, planning, implementation, and review. Each adopter owns its approval authorities, repository policy, verification commands, and declared hosts. [Governance](../governance.md)

## What Backplane tracks

| Area | What a maintainer can follow |
| --- | --- |
| Requirements | The approved obligation, its stable ID and revision, its acceptance criteria, and the evidence that applies to it. |
| Features | A deliverable outcome, the requirements it covers, its supporting contributions, and the evidence needed to accept it. A bounded feature can occupy a single issue. |
| Workflow | The applicable design, issue-bound Superpowers plan, review, verification, and handoff. A fresh session reconciles those artifacts with current work and evidence. |
| Issues | Native GitHub identity, hierarchy, blockers, and lifecycle. Issue-backed Project views show the same work records and accepted evidence. |
| Releases | The exact candidate, included outcomes, current verification, intended-use validation, human authorization, and permanent published inclusion. Corrections are new work linked to the original delivery. |

## Scope

- Propose Codex, Claude Code, and OpenCode V2 as the 1.0 host baseline. Backplane owns verification of its workflow with independently installed Backplane and Superpowers on each host variant in its public support matrix. Use existing installed-host evidence where the tested inputs and claim match. [Current host support](../../adopter-operations.md)
- The bundle owner qualifies its exact gz-skills, Superpowers, and Backplane combination against the bundle's own support commitments. A bundle test that exposes a defect in Backplane's public contract counts as a Backplane release finding. Backplane 1.0 readiness depends on Backplane's public contract and the evidence specified below.
- Reuse the existing GitHub issue hierarchy, dependencies, lifecycle rules, and typed evidence references. ADR references use the existing `checkpoint/v1` collections under ADR-0001 edition 1. [Governance](../governance.md) · [ADR-0001 edition 1](../../decisions/ADR-0001-001-reference-decisions-through-existing-checkpoints.md)
- Support GitHub Projects in 1.0 and use Backplane's live Project for real 1.0 work. Verify its product decomposition, execution, satisfaction, and release-target views against native issues and accepted evidence. A separate Issues-only exercise verifies the same workflow and records without Project access. [GitHub presentation contract](../governance.md#github-presentation)
- Use GZ Lite as the adoption case. Trace work carried forward within the same repository by its title, stable ID, and existing GitHub issue where one already captures the work. GZ Lite projects may use GZ-Requirements for approving versioned requirements and acceptance criteria. Backplane links those approved sources to native issues, delivery evidence, and releases. [GZ-Requirements rulebook](https://github.com/tvproductions/gz-requirements/blob/ea28a2223ca563e0abda3e1db0621780ba137c1b/RULEBOOK.md) · [Addendum 001](https://github.com/tvproductions/gz-requirements/blob/86afb64a242ab5b8994728d36edfccf60932228e/docs/design/ADDENDUM-001.md)
- Carry forward legacy issue identities and accepted evidence. Keep [the adoption arc #1](https://github.com/tvproductions/superpowers-backplane/issues/1) and its [external Codex pilot #6](https://github.com/tvproductions/superpowers-backplane/issues/6) under their existing criteria. A pilot observation can contribute to 1.0 acceptance when it supports a specific criterion at matching inputs.
- Defer OpenCode V1 qualification and formal legacy migration unless an adopter need justifies their scope. Leave deterministic tooling and generated views to [the field-evidence decision in #9](https://github.com/tvproductions/superpowers-backplane/issues/9). Material changes to runtime, persistence, schema, or authority boundaries require separate architectural approval before dependent implementation.

## Proposed requirements

Carried requirements keep their archived wording and criteria. The crosswalk identifies the proposed successors to changed September obligations. Where Draft 6 revises a Draft 5 proposal, the draft edition identifies the wording under review. The issue that tracks an outcome records the stable requirement ID and exact approved source revision.

| ID | Requirement | Measurable success criterion |
| --- | --- | --- |
| `BP-R013` | Before claiming readiness to use Backplane, the adopter identifies its approved project rules, requirements and architecture sources or their equivalents, and names a human approver. The adopter declares its hosts and whether it uses independent components or a bundle. | A readiness check identifies the approved sources and exact installed components for each declared variant. A missing or stale approval prevents a ready result. A bundled adopter also verifies that its exact installed combination matches the bundle owner's qualification. |
| `BP-R014` | Backplane uses its current capability, outcome, gate, and external-boundary record kinds and native issue types under one lifecycle. Incidental issues may enter with only their native identity. Repositories can use GitHub Issues directly or add a GitHub Project that displays the same records. | An intake exercise accepts an ordinary unpromoted issue without a record code, accepts a participating capability with its backlog label, and rejects a tracked outcome with missing or conflicting lifecycle labels. Execution selection identifies an approved bounded leaf. The live Backplane Project's four views agree with their source issues and accepted evidence, and the Issues-only exercise reaches the same lifecycle and satisfaction decisions for matching inputs. |
| `BP-R015` | Backplane lets a maintainer trace approved requirements in both directions through outcomes, applicable decisions, Superpowers artifacts, accepted evidence, and release inclusion. GitHub owns native hierarchy and blockers. | A reviewed example resolves both directions across multiple contributions and an exact-edition ADR reference. An unavailable target or contradictory native edge leaves the affected trace unresolved. |
| `BP-R006` | SP-BP shall reconcile each claimed requirement-to-outcome trace against current approved PRD and issue revisions and flag missing, ambiguous, or stale links and evidence. | An outcome cannot be marked verified when any claimed governing requirement lacks current evidence; a changed requirement invalidates later-release use of affected evidence while retaining history. |
| `BP-R007` | SP-BP shall distinguish verification of specified requirements from validation of intended use and stakeholder needs. | The release gate requires separately identified verification and validation evidence with methods, results, source revisions, and accepting person; neither substitutes for the other. |
| `BP-R009` | A release shall have a stable record and issue anchor independent of its mutable target version, selected outcomes, immutable published inclusion, and separate gate and publication states. | A slipped target version does not rename semantic IDs; `released_in` cannot change after publication without a new corrective record. |
| `BP-R010` | Publication shall require verified included outcomes on integrated source, current traces, distinct intended-use validation, a review against the project's declared public compatibility contract and SemVer, and explicit human authorization for the exact candidate. | A missing or unknown input blocks publication; agent-authored approval, plan completion, PR creation, issue closure, or tag existence alone does not satisfy the human decision. |
| `BP-R016` | Backplane supports native adoption and independent Superpowers discovery on the declared Codex, Claude Code, and OpenCode V2 variants while preserving unrelated user state. | Each declared variant passes applicable install, update, rollback, Backplane-only removal, source-provenance and conformance checks with independently installed Backplane and Superpowers. A fresh session observes both sources and exercises the Backplane workflow. |
| `BP-R017` | Backplane carries forward the existing adoption arc and its accepted evidence with their original identities, relationships, closure meanings and acceptance revisions. | A before-and-after review accounts for the 21 archived issue identities and explains each authorized relationship or scope change. Prior evidence remains retrievable at its accepted revisions. |
| `BP-R018` | The PRD records approved requirements or identifies a project-approved baseline with their exact wording, criteria, intended users, and approvals. GitHub issues anchor delivery work. Requirement IDs and planned work codes are stable, never reused, and independent of issue numbers and release versions. The same obligation keeps its ID across approved revisions. A distinct replacement obligation receives a new ID and an explicit predecessor link. | A GZ Lite adoption case follows a carried requirement to its exact approved source revision, existing issue, and delivery evidence. An issue-only edit leaves requirement approval intact. An approved revision to the same obligation keeps its ID and triggers evidence review. A distinct replacement has its own ID and a lineage link. Moving an outcome or changing its release target preserves its code. Duplicate IDs and dangling references are detected. Earlier revisions and shipped evidence remain retrievable. |

`BP-R018` is the proposed successor to `BP-R002` and `BP-R004` for requirements authority and identity. The adopting project owns its code namespace and history. When the PRD names a requirements baseline, the trace under `BP-R006` includes the approved baseline and the exact requirement revision it supplies. For `BP-R009`, `released_in` names the published inclusion relationship. Track a correction in new work linked to the original delivery, and link any release that delivers the correction. The original release keeps its published inclusion. The representation belongs to the subsequent design.

## Crosswalk from the September PRD

| Archived IDs | Proposed disposition |
| --- | --- |
| `BP-R006`, `BP-R007`, `BP-R009`, `BP-R010` | Carry the wording and criteria forward. Reconcile any reused evidence against the approved revision and the delivery being evaluated. |
| `BP-R001` → `BP-R013` | Verify adopter-owned approval sources and distinguish independent installation from bundled qualification. |
| `BP-R002`, `BP-R004` → `BP-R018` | Use the PRD or its named approved requirements baseline. Use requirement revisions for a continuing obligation and distinct IDs for replacement obligations. Keep stable, never-reused codes for planned work across parentage and target-version changes. |
| `BP-R003` → `BP-R014` | Use the shipped record kinds and lifecycle policy. Verify the same method with Issues alone and with Backplane's own live Project. |
| `BP-R005` → `BP-R015` | Require a verified trace through the existing records. Leave the validation mechanism to design. |
| `BP-R008` | Defer generated views pending #9 and a demonstrated adopter need. |
| `BP-R011` → `BP-R016` | Use the current three-host baseline, with V2 as the OpenCode variant. Keep OpenCode V1 observations at their historical scope. |
| `BP-R012` → `BP-R017` | Carry the native graph and historical evidence forward. Consider separate migration work if an approved requirement calls for it. |

## Proposed public compatibility contract

At 1.0, document the supported skill and plugin identifiers, their adopter-facing behavior, the declared host and installation lifecycle, native issue and evidence conventions, optional Project presentation, and the release decision criteria. For the portable checkpoint, use the existing `checkpoint/v1` contract. The 1.0 verification plan will identify the operating systems, host versions, and install paths it will exercise. It will map each environment to the public support claims it verifies. The maintainer reviews the proposed coverage before it governs candidate acceptance. Apply the release policy to the whole candidate and its impact on adopters. [Release policy](../../release-policy.md)

## Evidence of readiness

1. **Self-hosted verification.** Exercise the Backplane workflow on the public host matrix with independently installed Backplane and Superpowers. Use approved requirements, a bounded issue and plan, integrated delivery evidence, a checkpoint using the existing schema, and a release rehearsal. Retain a separate Issues-only run with evidence that the lifecycle and acceptance rules still hold without Project access.
2. **Live Project dogfooding.** Use Backplane's own Project with real 1.0 issues and a real candidate under review. In a fresh session, trace between an approved requirement and that candidate in both directions, identify the next bounded outcome and its acceptance evidence, and reconcile all four views with their source records. In a controlled change to an approved input, show which traces and candidate evidence become stale and retrieve the earlier evidence. An unavailable Project leaves an integrated capture incomplete. [GitHub presentation contract](../governance.md#github-presentation)
3. **External intended-use validation.** An authorized maintainer of an adopting repository exercises the complete approved workflow on the host variants the adopter actually uses. They trace an approved requirement through an issue-bound plan and integrated delivery to current evidence, demonstrate a handoff, and use that evidence to assess a release candidate in rehearsal. Capture actual results, host and source identities, and the named adopter's acceptance. If the pilot uses a bundle, verify the exact installed combination against the bundle owner's qualification before accepting the pilot results.
4. **Candidate review.** The release approver reviews the actual integrated source, fresh criterion evidence, separate external validation, public compatibility, and SemVer classification. Reconcile changed inputs before asking for authorization of the exact candidate. Keep the earlier acceptance evidence and the later publication decision at their respective revisions.

Defer pilot planning and repository selection while the PRD and backlog scope are under review. When planning the external exercise against the approved PRD, name the authorized repository, accepting person, and the adopter's host variants. External validation remains a condition of 1.0 candidate acceptance. The owner of the self-hosted exercise remains to be named during planning.

## Backlog intake after approval

Review the #45 assessment independently and reconcile the live #44 hierarchy against the approved edition before authorizing intake. The first proposed outcome covers approved requirements authority, feature-to-issue relationships, and stable identity. Use the single workflow in future #44 issue wording and adopter guidance. Inventory published references to the earlier participation model and reconcile them as part of the 1.0 compatibility review. Preserve historical records under their original scope. [Proposed sequence](../plans/2026-11-30-heavy-sdd-follow-up-sequence.md)

## Document revision and approval

Give each circulated edition a distinct document revision. Identify its predecessor and the exact Git revision or content hash under review. The human approval record identifies that edition and its accepted scope. Preserve previously reviewed editions through Git history and record the affected requirements and evidence when scope changes.

The PRD revision identifies the requirements under review. The product version identifies the release. Approving the PRD establishes the conditions a future candidate must satisfy. Candidate selection, SemVer classification and publication follow the separate release policy and approval process.
