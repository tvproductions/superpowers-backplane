# Superpowers Backplane 1.0 PRD

| Field | Value |
| --- | --- |
| Document revision | Draft 5 of the successor PRD |
| Status | Proposed for maintainer review |
| Product release in scope | Prospective Backplane `1.0.0` |
| Capability | [Heavy SDD, #44](https://github.com/tvproductions/superpowers-backplane/issues/44) |
| Proposed PRD approver | Jeffry Babb, Backplane maintainer |
| Prior draft | Draft 4, SHA-256 `f850021f80c67eddb6fb9f228010f29477705fd91c35a639010eee07093509d2` |
| Historical predecessor | [Approved September PRD at its archived commit](https://github.com/tvproductions/superpowers-backplane/blob/bc23c2f72a4eabc99ae9b60f9fad13eec1949ffc/docs/project/prd.md) |
| Review input | [#45 reconciliation report](../../../tests/scenarios/2026-11-30-issue-45-heavy-sdd-reconciliation.md) |

## Purpose and users

Backplane 1.0 should let a maintainer of a GitHub repository using Superpowers answer three questions. Which requirements govern the work? Which outcomes have current evidence? What remains before a human can approve the exact release candidate? Contributors need one bounded issue and its current Superpowers plan. Release approvers need to see the evidence for the candidate, including what an adopter validated in use.

The primary user is a maintainer adopting Heavy mode in a real repository. Backplane provides product continuity through approved documents, native GitHub relationships, Superpowers artifacts, and accepted evidence. Superpowers owns feature design and implementation. Each adopter owns its approval authorities, repository policy, verification commands, and declared hosts. [Mode definitions](../modes.md) · [Governance](../governance.md)

## Scope

- Propose Codex, Claude Code, and OpenCode V2 as the 1.0 host baseline. Backplane owns verification of the complete Heavy workflow with independently installed Backplane and Superpowers on each host variant in its public support matrix. Use existing installed-host evidence where the tested inputs and claim match. [Current host support](../../adopter-operations.md)
- The bundle owner qualifies its exact gz-skills, Superpowers, and Backplane combination against the bundle's own support commitments. A bundle test that exposes a defect in Backplane's public contract counts as a Backplane release finding. Backplane 1.0 readiness depends on Backplane's public contract and the evidence specified below.
- Reuse the existing GitHub issue hierarchy, dependencies, lifecycle rules, and typed evidence references. ADR references use the existing `checkpoint/v1` collections under ADR-0001 edition 1. [Governance](../governance.md) · [ADR-0001 edition 1](../../decisions/ADR-0001-001-reference-decisions-through-existing-checkpoints.md)
- Use Issues-only mode for the self-hosted end-to-end exercise. Support integrated GitHub Projects as an option for displaying the same records. Its four views cover product decomposition, execution, satisfaction, and release targets. GitHub Issues and accepted evidence remain authoritative. Backplane can separately decide whether to use a live Project for its own backlog. [GitHub presentation contract](../governance.md#github-presentation)
- Carry forward the legacy issue identities and accepted evidence. Keep [the adoption arc #1](https://github.com/tvproductions/superpowers-backplane/issues/1) and its [external Codex pilot #6](https://github.com/tvproductions/superpowers-backplane/issues/6) under their existing criteria. A pilot observation can contribute to Heavy acceptance when it supports a specific criterion at matching inputs.
- Defer OpenCode V1 qualification and formal legacy migration unless an adopter need justifies their scope. Leave deterministic tooling and generated views to [the field-evidence decision in #9](https://github.com/tvproductions/superpowers-backplane/issues/9). Material changes to runtime, persistence, schema, or authority boundaries require separate architectural approval before dependent implementation.

## Proposed requirements

Carried requirements keep their archived wording and criteria. A changed obligation has a new proposed ID and an explicit predecessor in the crosswalk. The issue that tracks an outcome records the requirement ID and approved document revision.

| ID | Requirement | Measurable success criterion |
| --- | --- | --- |
| `BP-R013` | Before claiming Heavy readiness, the adopter identifies its approved project rules, requirements and architecture sources or their equivalents, and names a human approver. The adopter declares its hosts and whether it uses independent components or a bundle. | A readiness check identifies the approved sources and exact installed components for each declared variant. A missing or stale approval prevents a ready result. A bundled adopter also verifies that its exact installed combination matches the bundle owner's qualification. |
| `BP-R002` | The project PRD shall own each approved requirement's stable ID, exact wording, approval, intended users, and success criteria; a GitHub issue shall anchor and track the requirement without superseding its wording. | Changing an issue alone leaves requirement approval unchanged; a PRD change is detected and affected traces/evidence are re-evaluated. |
| `BP-R014` | Backplane uses its current capability, outcome, gate, and external-boundary record kinds and native issue types. Participating tracked issues follow the existing lifecycle rules. Incidental issues may enter with only their native identity. Repositories can present these records through integrated GitHub Projects or use Issues-only mode. | An intake exercise accepts an ordinary unpromoted issue without a record code, accepts a participating capability with its backlog label, and rejects a tracked outcome with missing or conflicting lifecycle labels. Execution selection identifies an approved bounded leaf. One focused check compares the four Project views with their source issues and accepted evidence. |
| `BP-R004` | Approved planned nodes and requirements shall have never-reused semantic IDs independent of GitHub issue numbers and release versions. | Family moves preserve IDs; a semantic change creates a new ID with an explicit historical link; duplicate and dangling IDs fail validation. |
| `BP-R015` | The Heavy workflow lets a maintainer trace approved requirements in both directions through outcomes, applicable decisions, Superpowers artifacts, accepted evidence, and release inclusion. GitHub owns native hierarchy and blockers. | A reviewed example resolves both directions across multiple contributions and an exact-edition ADR reference. An unavailable target or contradictory native edge leaves the affected trace unresolved. |
| `BP-R006` | SP-BP shall reconcile each claimed requirement-to-outcome trace against current approved PRD and issue revisions and flag missing, ambiguous, or stale links and evidence. | An outcome cannot be marked verified when any claimed governing requirement lacks current evidence; a changed requirement invalidates later-release use of affected evidence while retaining history. |
| `BP-R007` | SP-BP shall distinguish verification of specified requirements from validation of intended use and stakeholder needs. | The release gate requires separately identified verification and validation evidence with methods, results, source revisions, and accepting person; neither substitutes for the other. |
| `BP-R009` | A release shall have a stable record and issue anchor independent of its mutable target version, selected outcomes, immutable published inclusion, and separate gate and publication states. | A slipped target version does not rename semantic IDs; `released_in` cannot change after publication without a new corrective record. |
| `BP-R010` | Publication shall require verified included outcomes on integrated source, current traces, distinct intended-use validation, a review against the project's declared public compatibility contract and SemVer, and explicit human authorization for the exact candidate. | A missing or unknown input blocks publication; agent-authored approval, plan completion, PR creation, issue closure, or tag existence alone does not satisfy the human decision. |
| `BP-R016` | Backplane supports native adoption and independent Superpowers discovery on the declared Codex, Claude Code, and OpenCode V2 variants while preserving unrelated user state. | Each declared variant passes applicable install, update, rollback, Backplane-only removal, source-provenance and conformance checks with independently installed Backplane and Superpowers. A fresh session observes both sources and exercises the Heavy workflow. |
| `BP-R017` | Backplane carries forward the existing adoption arc and its accepted evidence with their original identities, relationships, closure meanings and acceptance revisions. | A before-and-after review accounts for the 21 archived issue identities and explains each authorized relationship or scope change. Prior evidence remains retrievable at its accepted revisions. |

For `BP-R004`, the adopting project owns the code namespace and the history within it. For `BP-R009`, `released_in` names the published inclusion relationship. Its representation belongs to the subsequent design.

## Crosswalk from the September PRD

| Archived IDs | Proposed disposition |
| --- | --- |
| `BP-R002`, `BP-R004`, `BP-R006`, `BP-R007`, `BP-R009`, `BP-R010` | Carry the wording and criteria forward. Reconcile any reused evidence against the approved revision and the delivery being evaluated. |
| `BP-R001` → `BP-R013` | Verify adopter-owned approval sources and distinguish independent installation from bundled qualification. |
| `BP-R003` → `BP-R014` | Use the shipped record kinds, lifecycle policy, and optional Project presentation as the baseline. Approve any additional kinds against adopter needs. |
| `BP-R005` → `BP-R015` | Require a verified trace through the existing records. Leave the validation mechanism to design. |
| `BP-R008` | Defer generated views pending #9 and a demonstrated adopter need. |
| `BP-R011` → `BP-R016` | Use the current three-host baseline, with V2 as the OpenCode variant. Keep OpenCode V1 observations at their historical scope. |
| `BP-R012` → `BP-R017` | Carry the native graph and historical evidence forward. Consider separate migration work if an approved requirement calls for it. |

## Proposed public compatibility contract

At 1.0, document the supported skill and plugin identifiers, their adopter-facing behavior, the declared host and installation lifecycle, native issue and evidence conventions, optional Project presentation, and the release decision criteria. For the portable checkpoint, use the existing `checkpoint/v1` contract. The 1.0 verification plan will identify the operating systems, host versions, and install paths it will exercise. It will map each environment to the public support claims it verifies. The maintainer reviews the proposed coverage before it governs candidate acceptance. Apply the release policy to the whole candidate and its impact on adopters. [Release policy](../../release-policy.md)

## Evidence of readiness

1. **Self-hosted verification.** Run the selected Heavy workflow in Issues-only mode on Backplane across its full public host matrix with independently installed Backplane and Superpowers. Exercise approved requirements, an issue-bound plan, integrated outcome evidence, a checkpoint using the existing schema, and a release rehearsal. Reconcile the existing issue graph. Change an approved input in a controlled case and observe that the affected trace and candidate lose their current status while the prior evidence remains available.
2. **Projects compatibility.** In one integrated case, compare each of the four views to its source issues and evidence. Apply the documented mapping for any optional fields used in the case. An unavailable Project leaves an integrated capture incomplete. [GitHub presentation contract](../governance.md#github-presentation)
3. **External intended-use validation.** An authorized maintainer of an adopting repository exercises the complete approved Heavy workflow on the host variants the adopter actually uses. They trace an approved requirement through an issue-bound plan and integrated delivery to current evidence, demonstrate a handoff, and use that evidence to assess a release candidate in rehearsal. Capture actual results, host and source identities, and the named adopter's acceptance. If the pilot uses a bundle, verify the exact installed combination against the bundle owner's qualification before accepting the pilot results.
4. **Candidate review.** The release approver reviews the actual integrated source, fresh criterion evidence, separate external validation, public compatibility, and SemVer classification. Reconcile changed inputs before asking for authorization of the exact candidate. Keep the earlier acceptance evidence and the later publication decision at their respective revisions.

Defer pilot planning and repository selection while the PRD and backlog scope are under review. When planning the external exercise against the approved PRD, name the authorized repository, accepting person, and the adopter's host variants. External validation remains a condition of 1.0 candidate acceptance. The owner of the self-hosted exercise remains to be named during planning.

## Document revision and approval

Give each circulated edition a distinct document revision. Identify its predecessor and the exact Git revision or content hash under review. The human approval record identifies that edition and its accepted scope. Preserve previously reviewed editions through Git history and record the affected requirements and evidence when scope changes.

The PRD revision identifies the requirements under review. The product version identifies the release. Approving the PRD establishes the conditions a future candidate must satisfy. Candidate selection, SemVer classification and publication follow the separate release policy and approval process.
