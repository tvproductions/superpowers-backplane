# Session handoff

- Format: `superpowers-backplane-handoff/v1`
- Creation time: VERIFIED — 2026-11-29T15:28:51Z. Evidence: UTC clock immediately before exclusive creation.
- Repository identity: VERIFIED — Standalone `tvproductions/superpowers-backplane` and its native Codex worktree `678a/superpowers-backplane` share the same Git directory and canonical HTTPS origin. Evidence: Git root, common-directory, remote and worktree registration readback.
- Branch: VERIFIED — `docs/issue-4-adopter-operations` in the registered worktree. Evidence: native branch and clean-status readback.
- HEAD: VERIFIED — `393e8f3642eeaa9cd35ebad1d143f1aef799e2c1` before storing this handoff. Evidence: Git readback after fetch. Standalone and live remote `main` matched at `50c0026599701787f2d90f6f13ba9c2f6d1ebaf8`.
- Incoming purpose: VERIFIED — Preserve and transport #4’s adopter-operations evidence and OpenCode V1 deprecation correction so a later session can revalidate the remaining setup and integration gates. Evidence: the current operator handoff and Git sync request and the #4 work branch.
- Work item: VERIFIED — [#4](https://github.com/tvproductions/superpowers-backplane/issues/4), OPEN with `backplane:active`, revision `2026-11-29T12:07:42Z`, a leaf under #1 with zero native blockers. Evidence: fresh complete native intake.
- Specification: VERIFIED — The approved [adoption contract](../../superpowers/specs/2026-09-19-v0.1-adoption-installation-contract-design.md) is blob `a790d953691d178f711757e9164afb60932eb65a`. The [#12 V2 acceptance](../../../tests/scenarios/2026-11-28-issue-12-opencode-v2-acceptance.md) and operator’s deprecation clarification govern the current OpenCode support boundary. Evidence: tracked Git object, #4 and #12 authority records, and operator direction.
- Plan: VERIFIED — The approved [license and operations plan](../plans/2026-11-01-issue-4-license-and-operations.md) remains blob `949e561175ab0bbde3ac72416dc0a3e6324239e7`. It consumed issue semantics at `2026-08-23T13:55:22Z`. Task 2 is the current verification and acceptance stage. Evidence: Git object and the live issue’s immutable plan binding.
- Superpowers derivation provenance: VERIFIED — Fresh Codex discovery and installed reads used Superpowers v7.0.2 at `22f0b463e7a5e579904dd6211a520321035526f7` in the independent fixture cache `codex-profile/plugins/cache/superpowers-dev/superpowers/7.0.2/skills/<name>/SKILL.md`: `using-superpowers` (`069d578445805a28b8dacbf70cdf045e1673def0`), `brainstorming` (`9eb0edc7fedf26e1d3e2f3f223e5bcc5058aed6a`), `writing-plans` (`4cf0275d88d67aa4ef09f4bbca9970ed6ff74a00`), `executing-plans` (`ea23196d745043eefb0287387112825d2ca99f05`), `verification-before-completion` (`7d45333cc4a49c57a80df6c1fe2fa777a207afbc`) and `writing-skills` (`09d76b79dd4080fe4dcc9bfb3c54d05dbff8a563`). Evidence: native appraisal of the discovered package and Git blobs, [upstream Codex guidance](https://github.com/obra/superpowers#codex-app), and project storage overrides in `AGENTS.md`.
- Predecessors: VERIFIED — [v0.4.0 publication handoff](20261129T113136Z-backplane-v040-published.md), blob `89fc65040e3e8d8e4aa9395e5eb3a4a0612092ba`. Evidence: contained source path, Git blob and prior RESUME.
- Storage location: VERIFIED — `docs/superpowers-backplane/handoffs/20261129T152851Z-issue-4-adopter-operations.md`. Evidence: canonical project-owned handoff directory and exclusive creation.

## Incoming purpose

VERIFIED — Continue #4’s remaining Task 2 acceptance from portable evidence, then reconcile integration and closeout when their gates are met. Evidence: operator-directed #4 execution, the live issue, and the approved plan.

## Authority anchors

VERIFIED — The approved plan and issue scope still bind the work. The most recent issue revision records lifecycle changes. The prior artifact-link revision and consumed semantic revision are mapped in the [local continuation receipt](../../../tests/scenarios/2026-11-29-issue-4-operations-continuation.md). Evidence: fresh native issue intake and the unchanged plan blob.

## Verified current state

VERIFIED — GitHub recognizes MIT and the hosted license blob matched the worktree. Guide reconciliation and screened package-manager replay are in `cd890debab20b62ebbff1f8a1d3ddb84d282a0a9`. Authenticated lifecycle, discovery and controlled rollback evidence is in `9bcdcd5aa64762bd949ff4ee9c1d05303bb71674`. Evidence: the [local continuation](../../../tests/scenarios/2026-11-29-issue-4-operations-continuation.md) and [authenticated replay](../../../tests/scenarios/2026-11-29-issue-4-authenticated-replay.md), with their structured receipts. The tests retain their original public package pins and host scope.

VERIFIED — The canonical install rule now describes V1 support as deprecated, stops before changes on V1 and V2 below 2.0.4, and routes eligible V2 to preflight. Candidate blob `07eb594a5e780bb4b870091ab235848f3fc9ffe3` is in `393e8f3642eeaa9cd35ebad1d143f1aef799e2c1`. Evidence: inherited failing real Codex replay on old blob `f80951f3a0d3aaca5e7040731e669c374ec0ad96`, fresh independent read-only application of the changed reference passed 6/6 original expectations and the three version controls, and the locked local quality gate and normal hooks passed. Corrected-package delivery still requires its own verification.

## Live implementation thread

VERIFIED — The authenticated replay resolved prior sign-in and model-discovery gaps for its named lifecycle stages. Codex’s complete setup response retained UNKNOWN. Claude’s native manager and narrower fresh Skill checks covered the official and sibling paths. Full interactive Claude setup still requires a scope decision on additional public inputs. Evidence: [screened replay and remaining gates](../../../tests/scenarios/2026-11-29-issue-4-authenticated-replay.md).

## Corrections to durable artifacts

VERIFIED — The historical failing V1 conformance observation is tied to the released source. The work branch correction replaces the old supported-V1 wording locally. The spec and approved plan retain their approved bytes. Evidence: the authenticated replay, correction commit and tracked authority blobs.

## Decisions and provenance

VERIFIED — The operator selected #4, authorized only the three public Skill files for the authenticated Claude replay, clarified that OpenCode V1 support is deprecated, and requested this handoff and Git sync. Evidence: direct statements in this session. Sync targets the existing #4 work branch. Issue acceptance, integration and release retain their existing gates.

## Negative results

VERIFIED — Early signed-in Codex checks compared against signed-out inventory. Follow-up baselines accounted for the account-visible entries and host-owned marker while retaining exact upstream and sentinel comparisons. The first authenticated Claude operation was rejected before execution. The narrower, explicitly authorized Skill-only operation later passed after native sign-in. Evidence: [authenticated replay traceability](../../../tests/scenarios/2026-11-29-issue-4-authenticated-replay.md). Raw logs, personal filesystem details and credentials are omitted.

## Deferred obligations

VERIFIED — [#6](https://github.com/tvproductions/superpowers-backplane/issues/6) remains open and #4 is its only open native blocker. Evidence: fresh complete intake, five native blocker nodes and their observed states. This handoff retains #4’s unfinished acceptance and the pilot’s separate scope.

## Risks and unknowns

UNVERIFIED — Full Codex and Claude setup acceptance for the corrected candidate, current prose and recovery inventory reconciliation, and integrated verification. Required probe: bind a safe exact candidate to the final guide and skill blobs, reconcile the stored prompt results with unchanged inputs, and rerun affected checks. Obtain the operator’s decision before sending additional public setup inputs to Claude. Revalidate owned profiles and auth on the next host using the native status commands. Ignored `.sp-bp/work/issue-4/` is local supporting material.

## Proposed next steps

1. INFERRED — Reconcile branch arrival, approved plan and current #4 intake. Evidence and reasoning: the work branch carries the local continuation, authenticated replay, and corrected reference, while GitHub issue state and delivery evidence can change independently.
2. INFERRED — Continue Task 2 by reconciling the live support guidance and current command inventory, then run the outstanding setup and changed-reference checks on an exact candidate under the applicable authorization. Evidence and reasoning: the recorded lifecycle paths passed within their original inputs and the updated rule passed the focused read-only check, while the complete setup gates remain open.
3. INFERRED — Review, integrate, reverify and assess acceptance under the applicable operator direction. Evidence and reasoning: approval, a local or remote branch, and passing scoped tests are separate from verified integrated delivery and completed closure.

## Suggested skills

VERIFIED — `superpowers-backplane:managing-superpowers-handoffs`, `superpowers-backplane:managing-superpowers-backlog`, `superpowers:executing-plans`, and `superpowers:verification-before-completion` are relevant and visible. Evidence: fresh discovery, installed reads, and the approved plan.

## Resume instruction

Invoke `superpowers-backplane:managing-superpowers-handoffs` RESUME against `docs/superpowers-backplane/handoffs/20261129T152851Z-issue-4-adopter-operations.md` after checking out the synced `docs/issue-4-adopter-operations` branch.
