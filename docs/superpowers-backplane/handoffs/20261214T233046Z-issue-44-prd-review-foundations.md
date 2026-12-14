# Session handoff

- Format: `superpowers-backplane-handoff/v1`
- Creation time: VERIFIED — `2026-12-14T23:30:46Z`. Evidence: UTC clock sampled for exclusive creation.
- Repository identity: VERIFIED — `tvproductions/superpowers-backplane`, standalone root and canonical GitHub HTTPS origin. Evidence: Git top-level, Git directory and origin reads.
- Branch: VERIFIED — `main`. Evidence: Git branch readback.
- HEAD: VERIFIED — `787091a145b200086a609e45c07bbe1875e139c3`. Evidence: Git HEAD and live `origin/main` reads.
- Incoming purpose: VERIFIED — Carry the in-chat 1.0 PRD review into a distinct successor draft for maintainer review. Evidence: the current conversation and the maintainer's request to capture it for future use.
- Work item: VERIFIED — [#44](https://github.com/tvproductions/superpowers-backplane/issues/44) at `2026-11-30T00:13:38Z` is the capability and [#45](https://github.com/tvproductions/superpowers-backplane/issues/45) at `2026-11-30T00:13:41Z` is its sole child, scoped to assessment. Both are open in backlog, with zero blockers and zero closing PR references. Evidence: current native intake. UNVERIFIED — backlog intake pending for the prospective implementation and qualification outcomes. Required probe: after the exact PRD edition is approved, check the native graph for matching bounded issues and obtain authorization for the selected intake.
- Specification: VERIFIED — [Backplane 1.0 PRD Draft 5](../specs/backplane-1.0-prd.md), Git blob `0fc1ad7ef9e04e4ee52f87defb497b18dcb50fb4`, SHA-256 `651132d5145edcf921b9675e5adde96f9c3cf020a83aa5fb98c9df647f901718`. Evidence: tracked blob and worktree content. This is the review input.
- Plan: VERIFIED — The [proposed sequence](../plans/2026-11-30-heavy-sdd-follow-up-sequence.md) is blob `fdfaee90c5d0fff559fea38dc2634e649e3130f3`; the [#45 assessment plan](../plans/2026-11-30-issue-45-heavy-sdd-reconciliation.md) is blob `564c72be199a97dfae8d10d0b9d4dbdd4e4819db`. Evidence: tracked objects and artifact review. UNVERIFIED — An approved execution plan for a 1.0 outcome. Required probe: identify the selected issue and bind its plan to the approved requirements and current issue revision.
- Superpowers derivation provenance: VERIFIED — A fresh Codex app server resolved `using-superpowers`, `brainstorming`, and `writing-plans` through project skill discovery to `.agents/superpowers/skills/<skill>/SKILL.md` at v7.1.0, `522986dabe61efd8bee711a6ffe30df679cf6195`. It also resolved both authored Backplane skills. Evidence: live `skills/list` paths, direct reads, and the [upstream Codex installation guide](https://github.com/obra/superpowers/blob/v7.1.0/README.md#codex-app). Local artifact conventions follow the project overrides in `AGENTS.md`.
- Predecessors: VERIFIED — [December 5 PRD review](20261205T230313Z-issue-44-heavy-sdd-prd-review.md), blob `b534a5dd0b860d604c2a8b9ab9eec5eee63fdeb9`, is the direct predecessor. Evidence: canonical path, artifact scope, and tracked blob.
- Storage location: VERIFIED — `docs/superpowers-backplane/handoffs/20261214T233046Z-issue-44-prd-review-foundations.md`. Evidence: project-owned parent containment and exclusive creation.

## Incoming purpose

VERIFIED — Preserve the maintainer's decisions about product scope, adoption,
GitHub Projects and release history, and preserve the proposed requirements
engineering refinements with their status. Evidence: the current PRD review.

## Authority anchors

VERIFIED — The approved [September PRD](https://github.com/tvproductions/superpowers-backplane/blob/bc23c2f72a4eabc99ae9b60f9fad13eec1949ffc/docs/project/prd.md)
remains the historical baseline. Draft 5 is its proposed successor. The
[#45 reconciliation](../../../tests/scenarios/2026-11-30-issue-45-heavy-sdd-reconciliation.md)
accounts for all twelve original requirements. The [release policy](../../release-policy.md)
and [ADR-0001 edition 1](../../decisions/ADR-0001-001-reference-decisions-through-existing-checkpoints.md)
govern their respective scopes. Evidence: tracked artifacts and native issue intake.

## Verified current state

VERIFIED — Draft 5 still matches the predecessor handoff. Local `main` and the
live remote reference match at the recorded HEAD. The worktree also has local
Superpowers and dependency-maintenance changes and their verification records.
Evidence: Git status, file hashes, and live remote readback. This capture lives
in the working tree.

## Live implementation thread

VERIFIED — The maintainer identified five foundations for Backplane:
requirements, features, workflow, issues, and releases. Evidence: the current
PRD conversation.

INFERRED — Frame the next draft around what maintainers can trace through those
five areas. Requirements express approved obligations and acceptance criteria.
Features describe deliverable outcomes. Superpowers governs design and
execution, while Backplane tracks the governing artifacts, evidence, and
handoff. GitHub issues own native work state and relationships. Release records
bind candidate inclusion, evidence, authorization, and shipped history.
Evidence and reasoning: the five named foundations, Draft 5, and the existing
[GitHub governance contract](../governance.md).

## Corrections to durable artifacts

VERIFIED — The maintainer selected a single product framing. Describe Backplane
as a complement to Superpowers, using its requirements, feature, workflow,
issue, and release tracking capabilities. Use the GZ Lite transition as an
adoption case. Evidence: the maintainer's corrections to the proposed product
and mode wording in this review.

INFERRED — In the successor draft, explain the GZ Lite case as a repository
adopting Backplane while preserving the identity and history of carried work.
Lead with the item's human-readable title, then show its stable ID and GitHub
issue when useful. Reuse an existing issue when it represents the same work.
Evidence and reasoning: the maintainer clarified the source as the same
repository and called out the risk of confusing model references.

## Decisions and provenance

- VERIFIED — GitHub Projects support belongs in 1.0. Backplane will dogfood its
  own live Project for real 1.0 work. Verify the product breakdown, execution,
  satisfaction, and release-target views against the issues and evidence they
  display. Retain a separate Issues-only exercise for adopter coverage.
  Evidence: the maintainer confirmed Projects and dogfooding in this review.
- VERIFIED — Shipped work is permanent history. Corrections are new work linked
  to the original delivery. Evidence attached to an older requirement revision
  remains historical and may need re-evaluation for later use. Evidence: the
  maintainer's shipped-work decision and the discussion of changed requirements.
- VERIFIED — A GZ Lite project may use GZ-Requirements with Backplane. The
  reviewed inputs were the [public rulebook](https://github.com/tvproductions/gz-requirements/blob/ea28a2223ca563e0abda3e1db0621780ba137c1b/RULEBOOK.md)
  and [Addendum 001](https://github.com/tvproductions/gz-requirements/blob/86afb64a242ab5b8994728d36edfccf60932228e/docs/design/ADDENDUM-001.md).
  The maintainer confirmed the composition. GZ-Requirements supplies a method
  for approved versioned obligations and acceptance. Backplane links approved
  inputs to delivery and release records. Evidence: the in-chat review and the
  cited source revisions.
- INFERRED — Let the PRD hold the approved wording or point to a project-approved
  requirements baseline. Keep the ID when the same obligation evolves, record
  its revision, and use a new linked ID when a distinct obligation replaces it.
  Evidence and reasoning: the proposed reconciliation of Draft 5's `BP-R002`
  and `BP-R004` with the GZ-Requirements rulebook. The precise revision rules
  remain a draft decision.
- VERIFIED — The maintainer cited FDAU as a model for making work legible.
  Backplane already used it as precedent for [the governance design](../specs/2026-10-11-fdau-github-governance-design.md)
  shipped through [#31](https://github.com/tvproductions/superpowers-backplane/issues/31).
  Evidence: this review and the existing design record.

## Negative results

VERIFIED — Current native intake found no additional child under #44 covering
implementation. #45 covers the assessment. Evidence: native relationship counts
and the issue bodies. Product approval, intake, and execution remain distinct.

## Deferred obligations

VERIFIED — The existing [Codex adoption pilot #6](https://github.com/tvproductions/superpowers-backplane/issues/6)
keeps its separate scope. Draft 5 also retains external intended-use validation
for the prospective 1.0 candidate. Evidence: the PRD and predecessor handoff.
INFERRED — Select repositories, accepting people, and host variants during
planning against the approved scope. Evidence and reasoning: those inputs
belong to the future verification and adoption decisions.

## Risks and unknowns

UNVERIFIED — Exact successor PRD approval, formal acceptance of #45, the live
Project configuration and access, and verification ownership. Required probe:
review the successor edition with the maintainer, assess #45 independently,
and inspect the Project and name owners during authorized planning.

UNVERIFIED — Executable GZ-Requirements integration and a ratified cross-project
baseline reference contract. Required probe: reconcile the selected component
editions and evidence before promising integration. GZ-Requirements' later
published [Addendum 002](https://github.com/tvproductions/gz-requirements/blob/4004fc2/docs/design/ADDENDUM-002.md)
and local Addendum 004 at `e66a39066ef2b6e4f959a05e47b7de032f329d45` appeared
in the capture-time source check. Review applicable boundaries before defining
an integration contract.

## Proposed next steps

1. INFERRED — Prepare Draft 6 using this review. Preserve the historical
   crosswalk and separately identify any changed obligation. Confirm the exact
   wording and revision semantics with the maintainer before treating that
   edition as approved. Evidence and reasoning: Draft 5 remains unchanged and
   the review supplied substantive corrections for its successor.
2. INFERRED — Define the dogfooding case so a fresh session can trace in both
   directions between an approved requirement and a real release candidate,
   identify the next bounded outcome and its acceptance evidence, and spot stale
   evidence after a controlled requirement revision. Reconcile all four live
   Project views with source records and retain the Issues-only proof. Evidence
   and reasoning: the maintainer's dogfooding decision and FDAU precedent.
3. INFERRED — After exact PRD approval, reconcile #44 against accepted evidence
   and obtain authority for bounded intake, beginning with requirement
   authority, feature and issue relationships, and stable identity. Evidence
   and reasoning: live #44 hierarchy and the existing proposed sequence.

## Suggested skills

VERIFIED — `superpowers-backplane:managing-superpowers-handoffs`,
`superpowers-backplane:managing-superpowers-backlog`, and
`superpowers:brainstorming` resolved from the project skills. Evidence: current
native skill discovery. Use the active Superpowers writing-plans procedure once
an approved scope and issue are ready for execution planning.

## Resume instruction

Invoke `superpowers-backplane:managing-superpowers-handoffs` RESUME against
`docs/superpowers-backplane/handoffs/20261214T233046Z-issue-44-prd-review-foundations.md` before selecting the next action.
