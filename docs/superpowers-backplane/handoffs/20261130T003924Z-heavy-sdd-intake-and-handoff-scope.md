# Session handoff

- Format: `superpowers-backplane-handoff/v1`
- Creation time: VERIFIED — 2026-11-30T00:39:24Z. Evidence: UTC clock sampled for exclusive creation.
- Repository identity: VERIFIED — Standalone `tvproductions/superpowers-backplane` with its expected GitHub HTTPS origin. Evidence: Git root, common directory, and origin readback.
- Branch: VERIFIED — `main` tracks `origin/main` and is the sole local branch and primary checkout. Evidence: branch, upstream, and worktree inventory.
- HEAD: VERIFIED — `8a4400a531b9a61670b354d36213c37a4d560f5f` before creating this handoff. Evidence: local Git, fetch, and live GitHub main readback.
- Incoming purpose: VERIFIED — Carry forward the finished handoff correction, Heavy SDD backlog intake, external pilot status, and pending Codex Superpowers channel decision. Evidence: the operator's fresh handoff and Git sync request.
- Work item: VERIFIED — [#45](https://github.com/tvproductions/superpowers-backplane/issues/45) covers Heavy SDD scope reconciliation at revision `2026-11-30T00:13:41Z`. Its [capability parent #44](https://github.com/tvproductions/superpowers-backplane/issues/44) was observed at `2026-11-30T00:13:38Z`. Both are open in `backplane:backlog`. Evidence: fresh full native intake confirms scope, hierarchy, and zero blockers on #45. The archived implementation is outside #45's scope.
- Specification: VERIFIED — The historical [Heavy SDD design](https://github.com/tvproductions/superpowers-backplane/blob/bc23c2f72a4eabc99ae9b60f9fad13eec1949ffc/docs/superpowers/specs/2026-09-27-heavy-sdd-backplane-adr.md) is blob `091a4faa315cffd9a041e1934f50237f6aacd017` at the archived revision. Evidence: tracked Git object and #45's artifact references.
- Plan: UNVERIFIED — No current approved plan for #45 was identified. Required probe: if the operator selects #45, confirm its current authority and obtain approval for an issue-bound plan at the consumed revision.
- Superpowers derivation provenance: VERIFIED — This session discovered and read upstream skills under the repository's `.agents/skills/superpowers/<name>/SKILL.md` junction, resolving to the independent v7.0.1 checkout at `2ce8aa15d05bd57213e6f746f953aafb7ded7a8b`. Observed Git blobs were `using-superpowers` `069d578445805a28b8dacbf70cdf045e1673def0`, `brainstorming` `7f5eef02f894c4f24cea313660c0465ce9c084ed`, and `verification-before-completion` `7d45333cc4a49c57a80df6c1fe2fa777a207afbc`. Evidence: session catalog, direct reads, junction and Git readback, and [upstream installation guidance](https://github.com/obra/superpowers/blob/v7.0.2/README.md#codex-app).
- Predecessors: VERIFIED — The [pilot handoff](20261129T194114Z-issue-4-closed-pilot-unblocked.md) has blob `f25352d02ca8f2648291e6bcb69853e59a5250d4`. The [archived Heavy SDD handoff](https://github.com/tvproductions/superpowers-backplane/blob/bc23c2f72a4eabc99ae9b60f9fad13eec1949ffc/docs/superpowers/handoffs/20260928T012304Z-heavy-sdd-post-sync-resume.md) supplies the separate historical implementation lineage. Evidence: contained local predecessor and verified hosted archive revision.
- Storage location: VERIFIED — `docs/superpowers-backplane/handoffs/20261130T003924Z-heavy-sdd-intake-and-handoff-scope.md`. Evidence: canonical project-owned handoff directory and exclusive creation.

## Incoming purpose

VERIFIED — Preserve the verified repository state and make the open decisions discoverable from main. Evidence: operator direction, the native issue reads, and the published handoff correction.

## Authority anchors

VERIFIED — The historical [PRD](https://github.com/tvproductions/superpowers-backplane/blob/bc23c2f72a4eabc99ae9b60f9fad13eec1949ffc/docs/project/prd.md) blob `fb40f545fcc796ed5e9e5ebcfeb477e29a4e9004` and [plan](https://github.com/tvproductions/superpowers-backplane/blob/bc23c2f72a4eabc99ae9b60f9fad13eec1949ffc/docs/superpowers/plans/2026-09-27-heavy-sdd-migration-and-implementation.md) blob `cb88db99cce85b37227c783dd2b1c4cda080adba` are reconciliation inputs. Current [Heavy mode policy](../modes.md) and the live #45 scope govern the proposed review. Evidence: exact archived Git objects and current native intake.

## Verified current state

VERIFIED — The handoff scope check and [regression record](../../../tests/scenarios/2026-11-29-handoff-backlog-intake.md), blob `cad63a337dd277e3b1ad8a7e9ab8b302fd5c4a1c`, reached main at `8a4400a`. The locked local checks and nine adapter tests passed. The [exact hosted run](https://github.com/tvproductions/superpowers-backplane/actions/runs/46328829585) passed on Linux, macOS, and Windows. Evidence: local test output and hosted run readback.

VERIFIED — Local branch and linked worktree cleanup ended with one branch and primary checkout. The Heavy SDD archive tip `bc23c2f72a4eabc99ae9b60f9fad13eec1949ffc` is still on its historical GitHub branch. The original Windows governance evidence at `3bc0f7b0edc8db47c9c4dfeccbbb4654c7a190df` was retained in a local bundle. [PR #33](https://github.com/tvproductions/superpowers-backplane/pull/33) delivered the later implementation. Evidence: live refs, local bundle verification during cleanup, and PR history.

## Live implementation thread

VERIFIED — No implementation task was selected in this session. #45 is a bounded scope reconciliation. The archived Task 3 checkpoint remains historical. Evidence: operator approval for issue intake, the #45 body and lifecycle, and the archived handoff.

## Corrections to durable artifacts

VERIFIED — The September handoff named the v0.1 adoption parent as the work item for unfinished Heavy SDD implementation. The current [handoff contract](../../../skills/managing-superpowers-handoffs/references/handoff-contract.md#work-item-scope) requires a live issue that covers the carried implementation, or an explicit pending or deferred intake disposition alongside Git preservation. Evidence: September handoff, #44/#45 native intake, and the verified `8a4400a` correction.

## Decisions and provenance

VERIFIED — The operator approved creation of a separate Heavy SDD capability and its first reconciliation child, reduction to local main only, correction of the handoff workflow, and the subsequent source sync. Evidence: direct operator instructions, live native hierarchy, checkout inventory, and commit readback.

## Negative results

VERIFIED — The Windows development checkout still resolves to v7.0.1 while the latest stable upstream release is [v7.0.2](https://github.com/obra/superpowers/releases/tag/v7.0.2). At diagnosis, the native official Codex catalog offered v7.0.1. The upstream marketplace at v7.0.2 has isolated discovery evidence in the [pilot predecessor](20261129T194114Z-issue-4-closed-pilot-unblocked.md). Evidence: checkout and upstream release readback, prior catalog observation, and retained isolated evidence.

## Deferred obligations

VERIFIED — [Pilot #6](https://github.com/tvproductions/superpowers-backplane/issues/6) remains open in backlog under #1 at revision `2026-08-23T13:55:24Z`. Its five native blockers are closed. It still needs the authorized adopting repository and its own plan. Published Backplane remains [v0.4.0](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.4.0). Evidence: fresh pilot intake and latest GitHub release.

## Risks and unknowns

UNVERIFIED — The remaining Heavy SDD implementation outcomes and future release scope. Required probe: reconcile the archived requirements against current Backplane and accepted [#31](https://github.com/tvproductions/superpowers-backplane/issues/31) and [#37](https://github.com/tvproductions/superpowers-backplane/issues/37) evidence under #45. Any uncovered implementation needs separately authorized intake before resumption.

UNVERIFIED — Approval and fresh discovery for a marketplace switch on the normal Codex setup. Required probe: obtain the selected channel, recheck upstream and catalog versions, and verify discovery from the installed package after an authorized change.

UNVERIFIED — Availability of the ignored Windows recovery data on another host. Required probe: if original Windows evidence is needed, check the local recovery manifest at `.sp-bp/work/git-hygiene-20261129/remaining-worktrees/recovery.json` on the originating machine. The hosted Heavy SDD archive and accepted governance evidence can be read independently.

## Proposed next steps

1. INFERRED — Verify the containing commit on GitHub main and refresh #44, #45, and #6. Evidence and reasoning: the handoff records its pre-write source identity and observed native revisions.
2. INFERRED — If #45 is selected, reconcile the archived scope with current authorities and approve a current issue-bound plan before execution. Evidence and reasoning: native #45 is a backlog reconciliation leaf, and implementation intake follows from accepted dispositions.
3. INFERRED — If the operator prioritizes the pilot or marketplace migration, confirm its separate prerequisites and authority first. Evidence and reasoning: the pilot has no open blockers, while the catalog and checkout observations come from different installation sources.

## Suggested skills

VERIFIED — The current session loaded `superpowers-backplane:managing-superpowers-handoffs`, `superpowers-backplane:managing-superpowers-backlog`, `gz-skills:gzs-git-sync`, and `superpowers:verification-before-completion`. Evidence: session catalog and direct skill reads.

## Resume instruction

Invoke `superpowers-backplane:managing-superpowers-handoffs` RESUME against `docs/superpowers-backplane/handoffs/20261130T003924Z-heavy-sdd-intake-and-handoff-scope.md`.
