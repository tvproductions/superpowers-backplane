# Session handoff

- Format: `superpowers-backplane-handoff/v1`
- Creation time: VERIFIED — 2026-11-29T19:41:14Z. Evidence: UTC clock at exclusive creation.
- Repository identity: VERIFIED — Standalone `tvproductions/superpowers-backplane` with its configured GitHub HTTPS origin. Evidence: canonical Git root, common Git directory and origin readback.
- Branch: VERIFIED — Standalone `main` tracks `origin/main`. Evidence: branch and Git ref readback.
- HEAD: VERIFIED — Local `a118c8ce84d8e78de5ea6b05faca7b719ae5f953` before storing this handoff. Remote `main` was `c3e23351ed3c18579b97d9550c69d3055a9fb27f` at fetch. Evidence: verified fast-forward of the two local acceptance-evidence commits.
- Incoming purpose: VERIFIED — Preserve #4 closeout and the now-unblocked external pilot for the next session. Evidence: the operator's fresh handoff and Git sync request.
- Work item: VERIFIED — [#4](https://github.com/tvproductions/superpowers-backplane/issues/4) is CLOSED/COMPLETED without a lifecycle label at `2026-11-29T19:35:46Z`. [#6](https://github.com/tvproductions/superpowers-backplane/issues/6) is open in backlog at `2026-08-23T13:55:24Z` with all five native blockers closed. Evidence: full native issue intake and post-closeout readback.
- Specification: VERIFIED — [Adoption contract](../../superpowers/specs/2026-09-19-v0.1-adoption-installation-contract-design.md), blob `a790d953691d178f711757e9164afb60932eb65a`. Evidence: tracked bytes and both issues' authority links.
- Plan: VERIFIED — [#4 license and adopter operations](../plans/2026-11-01-issue-4-license-and-operations.md), blob `949e561175ab0bbde3ac72416dc0a3e6324239e7`. #6's current issue records no implementation plan. Evidence: tracked plan and native issue bodies.
- Superpowers derivation provenance: VERIFIED — Fresh Codex app-server discovery exposed independent 7.0.2 at `22f0b463e7a5e579904dd6211a520321025526f7` and the integrated Backplane install. The discovered upstream paths were `codex-profile/plugins/cache/superpowers-dev/superpowers/7.0.2/skills/<name>/SKILL.md` in the isolated fixture. Observed blob hashes were `using-superpowers` `069d578445805a28b8dacbf70cdf045e1673def0`, `brainstorming` `9eb0edc7fedf26e1d3e2f3f223e5bcc5058aed6a`, `writing-plans` `4cf0275d88d67aa4ef09f4bbca9970ed6ff74a00`, `executing-plans` `ea23196d745043eefb0287387112825d2ca99f05`, and `verification-before-completion` `7d45333cc4a49c57a80df6c1fe2fa777a207afbc`. Evidence: native catalog, resolved file readback, exact cache payload comparison, [upstream Codex guidance](https://github.com/obra/superpowers#codex-cli), and repository storage overrides.
- Predecessors: VERIFIED — [#4 Codex and Claude setup handoff](20261129T170658Z-issue-4-codex-claude-setup.md), tracked blob `3a9c40df7dcd8d51ba9a695b2f1b7fda0a9b80af`. Evidence: canonical contained path and tracked Git object.
- Storage location: VERIFIED — `docs/superpowers-backplane/handoffs/20261129T194114Z-issue-4-closed-pilot-unblocked.md`. Evidence: resolved project-owned directory and exclusive creation.

## Incoming purpose

VERIFIED — Carry forward completed adopter operations and the exact remaining pilot gates. Evidence: operator handoff request, current native #4/#6 intake, and the tracked [integrated acceptance receipt](../../../tests/scenarios/2026-11-29-issue-4-integrated-verification.md).

## Authority anchors

VERIFIED — [PR #43](https://github.com/tvproductions/superpowers-backplane/pull/43) merged at `c3e23351ed3c18579b97d9550c69d3055a9fb27f`, tree `aadd15c32937c5419f7503a7bc57501baecdab1e). The [#4 acceptance mapping](https://github.com/tvproductions/superpowers-backplane/issues/4) binds all four criteria to that delivery. Evidence storage commit `a118c8ce84d8e78de5ea6b05faca7b719ae5f953` contains receipt blob `6e53bab30cae1cceb65ca49c447a3e5265083cf3`. Evidence: GitHub PR and issue readback, tracked Git objects and the accepted receipt.

## Verified current state

VERIFIED — Exact merged CI passed on Linux, macOS and Windows. GitHub recognizes the exact MIT license. Hosted Codex and Claude packages matched all 22 compared files each. Fresh Claude completed the three attributed Skill calls. OpenCode V2 matched all 114 bundled files and discovered the three separate skill entries. Evidence: [post-merge CI](https://github.com/tvproductions/superpowers-backplane/actions/runs/46300744545) and the [integrated receipt](../../../tests/scenarios/2026-11-29-issue-4-integrated-verification.md).

VERIFIED — The final independent acceptance review identified a missing positive literal Claude sibling launch. The exact PowerShell wrapper subsequently launched Claude 2.1.332 with the verified Superpowers sibling and exited successfully. #4 closed completed and its review label was removed. Evidence: the integrated receipt and native post-closeout readback.

## Live implementation thread

VERIFIED — #6 now has zero open native blockers. It remains an unselected backlog leaf and its issue has no plan. Evidence: current complete issue intake. The external adopting repository and operator authorization are needed before any pilot execution.

## Corrections to durable artifacts

VERIFIED — The previous handoff's pending Claude behavioral checks were completed with 23 of 23 expectations passing at the original candidate. The [99-row reconciliation](../../../tests/scenarios/2026-11-29-issue-4-operations-reconciliation.md) and integrated receipt preserve each operation's source and host scope. The README now dates the v0.4.0 publication status. Evidence: retained candidate receipts and the evidence commits.

## Decisions and provenance

VERIFIED — The operator directed the #4 PR, merge, verification, closeout, and this Git sync. The merge SHA identifies the tested delivery and the later evidence commits preserve the evaluation. Evidence: operator directives, PR #43, Git ancestry and verified native closure.

## Negative results

VERIFIED — The first Claude conformance replay lacked two required public references. The corrected repeat used the same exact scenario prompts and those references from the candidate. An optional exact-merge OpenCode authentication status probe hit a managed-service port conflict and produced no fresh model Skill trace. The actual earlier V2 Skill run retains its release identity, and the merged inventory/package checks passed. Evidence: [Claude conformance](../../../tests/scenarios/2026-11-29-issue-4-claude-conformance.md) and [integrated receipt](../../../tests/scenarios/2026-11-29-issue-4-integrated-verification.md).

## Deferred obligations

VERIFIED — [Release parent #1](https://github.com/tvproductions/superpowers-backplane/issues/1) is open with 15 of 17 children complete. Pilot #6 remains open and still blocks #7, #8 and #9. Evidence: current native issue graph. The published engineering release remains v0.4.0.

## Risks and unknowns

UNVERIFIED — Pilot repository identity, authorized scope, immutable inputs and actual native-host prerequisites. Required probe: after operator selection, identify the authorized adopting repository and preserved state, reconcile current stable Superpowers and the GitHub CLI capability, and prepare the pilot plan.

## Proposed next steps

1. INFERRED — Verify arrival of this handoff and the acceptance receipt on the intended branch. Evidence and reasoning: exact #4 delivery, acceptance storage and handoff are separate Git identities.
2. INFERRED — If the operator selects #6, reconcile its current issue and approval scope, then enter the applicable Superpowers stage for the authorized external Codex pilot. Evidence and reasoning: the native blockers are resolved, and the issue still requires an authorized adopting repository, an approved plan and fresh five-check evidence.

## Suggested skills

VERIFIED — `superpowers-backplane:managing-superpowers-handoffs`, `superpowers-backplane:managing-superpowers-backlog` and `superpowers:verification-before-completion` are available. Evidence: fresh independent Codex catalog and file readback.

## Resume instruction

Invoke `superpowers-backplane:managing-superpowers-handoffs` RESUME against `docs/superpowers-backplane/handoffs/20261129T194114Z-issue-4-closed-pilot-unblocked.md`.
