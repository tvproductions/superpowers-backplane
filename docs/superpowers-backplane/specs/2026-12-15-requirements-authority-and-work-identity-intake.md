# Proposed intake for Anchor approved requirements and preserve work identity

**Status** · Proposed issue scope for maintainer review, 2026-12-15.

On 2026-12-15 the maintainer authorized intake. [Anchor approved requirements and preserve work identity (#46)](https://github.com/tvproductions/superpowers-backplane/issues/46)
now owns the live scope, state, and relationships. The proposal below records
the inputs and observed state before intake.

## Authority and live issue reconciliation

The [approved 1.0 PRD](backplane-1.0-prd.md#draft-7-approval) governs this
proposal at reviewed commit `d8234ac63682dea7d23d15128b9c4d7ed38e24b4`.
The maintainer accepted the [September requirements reconciliation](../../../tests/scenarios/2026-11-30-issue-45-heavy-sdd-reconciliation.md)
as recorded in the [handoff](../../../HANDOFF.md). That report supplies the
historical assessment and proposed sequencing. The approved PRD governs the
current requirement wording and acceptance criteria.

| Existing issue | Observed state and proposed disposition |
| --- | --- |
| [Heavy SDD for Superpowers Backplane (#44)](https://github.com/tvproductions/superpowers-backplane/issues/44) | Open in `backplane:backlog`, revision `2026-11-30T00:13:38Z`. The parent owns the Backplane 1.0 workflow. Propose one bounded child for this outcome. |
| [Reconcile Heavy SDD requirements against current Backplane (#45)](https://github.com/tvproductions/superpowers-backplane/issues/45) | Sole child, open in `backplane:backlog`, revision `2026-11-30T00:13:41Z`. The accepted report covers assessment. Reuse the report as evidence and record native closeout separately. |
| [Implement GitHub-aligned product governance and Superpowers bridges (#31)](https://github.com/tvproductions/superpowers-backplane/issues/31) | Closed completed. Reuse the accepted authority, identity, and native relationship conventions from D1–D4 at their [original evaluation](../../../tests/scenarios/2026-10-24-issue-31-satisfaction.md). The new case needs its own evidence. |
| [Integrate architectural decision approvals at existing Backplane checkpoints (#37)](https://github.com/tvproductions/superpowers-backplane/issues/37) | Closed completed. Reuse [ADR-0001 edition 1](../../decisions/ADR-0001-001-reference-decisions-through-existing-checkpoints.md) if an architecture decision is referenced in the case. Use the approved typed records and existing checkpoint format. |

The proposed issue is a native `Task` with `backplane:backlog` and an `outcome`
record kind. Its proposed parent is **Heavy SDD for Superpowers Backplane (#44)**.
No native blocker is proposed. The accepted assessment is an input, and the
external pilot supplies evidence only for later criteria it actually exercises.
Confirm an outcome owner, acceptance owner, and the project code and namespace
before the corresponding issue fields are populated.

The PRD requires integrated Project dogfooding and a separate Issues-only
exercise. The current `gh` credential lacks `read:project`, so Project access,
membership, and view configuration are unverified. The native issue graph is
visible, and the proposed child uses its ordinary Issues contract.

## Proposed issue body

### Objective

Demonstrate that a maintainer can follow an approved requirement to its exact
source revision and existing GitHub work, and preserve the identities of the
requirement and the work as each changes.

### Bounded Scope

#### Allowed

- Apply the approved requirements-source and identity rules to one bounded
  feature with existing GitHub work. Use the GZ Lite adoption case for the
  `BP-R018` acceptance evidence once its approved source and existing issue are
  identified. The source may be the project's approved PRD or its referenced
  approved baseline.
- Exercise the shipped native capability and outcome conventions. Where a
  feature fits one bounded outcome, use its existing issue. Where a feature
  has multiple outcomes, verify that the feature's requirement coverage and
  the issues' separate contributions are apparent from existing records and
  native relationships.
- Exercise the approver's revision and replacement decisions and the behavior
  of work codes across parent and release-target changes. Preserve the earlier
  requirement revision and evidence.

#### Out of Scope

- Broad bidirectional release trace and freshness verification, live Project
  view qualification, installed-host qualification, and external validation.
- An executable GZ-Requirements integration, a change to `checkpoint/v1`, a
  new authority store, or migration of historical issues and codes.

### Acceptance Criteria

1. **Approved source (`BP-R018`).** Follow a carried requirement from an
   existing issue to the exact approved source revision, the approval, and
   delivery evidence in the GZ Lite adoption case. In a controlled case,
   editing the issue leaves the approved wording and approval intact.
2. **Feature-to-issue links (native issue portion of `BP-R014`).** Show the
   feature, its native issue or bounded contributing issues, and the
   obligation each contribution covers. Accept an ordinary unpromoted issue
   by its native identity and a participating capability with its backlog
   label. Reject an outcome with missing or conflicting lifecycle labels.
   Identify the bounded issue that would enter execution after its design,
   plan, and readiness gates pass.
3. **Stable identity (`BP-R019`).** Exercise one approved revision that keeps
   the requirement ID and one approved replacement that has a new ID and
   links to its predecessor. Record the approver's decision, identify affected
   evidence for review, and retrieve the original revision and evidence.
   Verify that a work code survives both a parent change and a target change.
   Detect duplicate IDs and dangling references in controlled inputs.

### Verification Seams

- Retain the consumed approval and source identities, native issue snapshots,
  work codes, and exact observed outcomes for each criterion. Compare before
  and after records for the issue-only edit, revision, replacement, and work
  moves. Keep the stronger freshness and release trace claims with their
  later evidence owners.
- Verify the affected workflow against existing governance and native issue
  seams. Use the exact repository-owned quality checks selected in the
  issue-bound plan and keep the controlled cases inside the authorized scope.

### Superpowers Artifacts

- Product authority is [approved Backplane 1.0 PRD Draft 7](backplane-1.0-prd.md).
- The design and one issue-bound Superpowers plan are pending selection and
  approval. Bind the plan to the resulting issue revision and approved design.

### Backplane Record

Kind is `outcome`. The code, namespace, and owner are pending confirmation.
The requirement source and identity criteria each need their own evidence.

### Obligation Dispositions

This proposed outcome is a bounded leaf. Its three criteria contribute to the
parent capability. The remainder of `BP-R014` stays with Project and
Issues-only qualification.

### Coverage and Satisfaction

| Criterion | Governing requirement at approved Draft 7 | Current result |
| --- | --- | --- |
| Approved source | `BP-R018` | UNKNOWN. The accepted governance evidence supplies conventions. The GZ Lite source, issue, and case results are pending verification. |
| Feature-to-issue links | `BP-R014`, native issue and lifecycle portion | UNKNOWN. The shipped governance cases supply bounded groundwork. The proposed feature case remains to be exercised. |
| Stable identity | `BP-R019` | UNKNOWN. The approved rule is in the PRD. Current revision, replacement, and work-code evidence remains to be produced. |

## Remaining parent obligations

These are proposed ownership boundaries for later intake. Confirm the owners
and the native issue matches before opening additional work.

| Approved requirements | Proposed follow-through |
| --- | --- |
| `BP-R013`, `BP-R016` | Adopter readiness and installed-host workflow qualification. Reuse matching host evidence and identify the owner of any exact bundle qualification. |
| `BP-R014` presentation and combined readiness evidence | Live Project dogfooding across all four views and a separate Issues-only verification exercise. Confirm the Project, access, and evidence owner. |
| `BP-R015`, `BP-R006` | Bidirectional trace and current evidence review after source and identity behavior are verified. |
| `BP-R007`, `BP-R009`, `BP-R010` | Release candidate accounting and independent intended-use validation. Name the accepting adopter and candidate approver. |
| `BP-R017` | Preserve the adoption arc and accepted historical evidence. Reuse the assessed 21-issue comparison and reconcile current inputs at qualification. |
| `BP-R020` | Assign a 1.0 guidance reconciliation owner. Check the README, governance, adopter guidance, and project instructions against the single workflow at candidate review. |
| Archived `BP-R008` | Generated views remain deferred under the approved PRD. Retain [Evaluate deterministic Backplane helpers after field experience (#9)](https://github.com/tvproductions/superpowers-backplane/issues/9) and its existing dependency on [Run an external adoption pilot and fresh conformance suite (#6)](https://github.com/tvproductions/superpowers-backplane/issues/6). |

## Next decisions

For authorized native closeout of the accepted assessment, reconcile its current
lifecycle and verify completed closure against the accepted report.
Confirm the proposed issue scope and owner, and authorize creation of the
selected child. Re-read the parent and existing candidates before intake.
Use the new issue's actual revision for design and planning. Assess readiness
and select execution after those approvals and verification preconditions hold.
