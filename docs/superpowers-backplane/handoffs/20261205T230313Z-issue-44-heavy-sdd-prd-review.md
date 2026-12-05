# Session handoff

- Format: `superpowers-backplane-handoff/v1`
- Creation time: VERIFIED — 2026-12-05T23:03:13Z. Evidence: UTC clock sampled for exclusive creation.
- Repository identity: VERIFIED — `tvproductions/superpowers-backplane` at its standalone root with the canonical GitHub HTTPS origin. Evidence: Git top-level, common directory and origin reads.
- Branch: VERIFIED — `main`. Evidence: branch and workspace readback.
- HEAD: VERIFIED — `4cf0611408082545839e4c80d29442c56c73a9f7` at creation, after preserving the PRD drafts and dependency refresh. Evidence: Git HEAD and history reads.
- Incoming purpose: VERIFIED — Resume maintainer review of the exact Backplane 1.0 PRD and reconcile the pending Heavy SDD issue scope. Evidence: the in-chat review and the maintainer's request for a fresh handoff and Git sync.
- Work item: VERIFIED — [#44](https://github.com/tvproductions/superpowers-backplane/issues/44) at `2026-11-30T00:13:38Z` is the Heavy capability. Its only child [#45](https://github.com/tvproductions/superpowers-backplane/issues/45) at `2026-11-30T00:13:41Z` covers reconciliation. Both are open in backlog with zero blockers and zero closing PR references. Evidence: full native issue intake. UNVERIFIED — backlog intake pending for retained implementation and qualification outcomes. Required probe: after exact PRD approval, reconcile against live #44 children and obtain authority for the selected issue intake.
- Specification: VERIFIED — [Successor 1.0 PRD Draft 5](../specs/backplane-1.0-prd.md) is a review draft at Git blob `0fc1ad7ef9e04e4ee52f87defb497b18dcb50fb4` with SHA-256 `651132d5145edcf921b9675e5adde96f9c3cf020a83aa5fb98c9df647f901718`. Evidence: tracked Git object and exact bytes.
- Plan: VERIFIED — The [proposed follow-up sequence](../plans/2026-11-30-heavy-sdd-follow-up-sequence.md) at blob `fdfaee90c5d0fff559fea38dc2634e649e3130f3` guides discussion. The [#45 assessment plan](../plans/2026-11-30-issue-45-heavy-sdd-reconciliation.md) at blob `564c72be199a97dfae8d10d0b9d4dbdd4e4819db` applies to reconciliation. Evidence: tracked blobs and scope readback. UNVERIFIED — Current issue-bound implementation plans for the proposed Heavy outcomes. Required probe: select an approved bounded outcome after authorized intake and bind its plan to the current issue.
- Superpowers derivation provenance: VERIFIED — Codex exposes the project skill surface under `.agents/skills/superpowers/`, resolved to the independent 7.0.2 checkout at `22f0b463e7a5e579904dd6211a520321035526f7`. Evidence: [upstream Codex installation guidance](https://github.com/obra/superpowers/blob/v7.0.2/README.md#codex-app), active skill reads, checkout identity, and SHA-256 values for `using-superpowers` `82c5c8866ad7f5dd4440ce66bd7806ba48a2f13771beae5cf112e53f08fe36ba`, `brainstorming` `2c9ca71f94886f9ca9f4aef055f7cafb3e1a9bdf3aeebf8f4cb547c69405d207`, `writing-plans` `a6c67c1900064347c2a329990dd3c555657c51c3ec53b259a08aa01a2c26139a`, `using-git-worktrees` `8cfb86f121269e8f7f12361e6795c4f6738828340e28964c9229d365666c9edd`, `verification-before-completion` `2befe7fc55bcadaa3d97dd9e8efeb633d2561c0ebe74c5a8b17c4d9e7e4520b3`. The [December 5 verification](../../../tests/scenarios/2026-12-05-dependency-refresh.md) records fresh discovery.
- Predecessors: VERIFIED — [The #45 findings handoff](20261130T012351Z-issue-45-heavy-sdd-findings-and-sequence.md) at blob `ab5164d93f978ebc9b617a0be33d5f4642e92884` is the direct predecessor. Evidence: canonical containment and tracked Git object.
- Storage location: VERIFIED — `docs/superpowers-backplane/handoffs/20261205T230313Z-issue-44-heavy-sdd-prd-review.md`. Evidence: canonical parent and exclusive creation.

## Incoming purpose

VERIFIED — Pause the in-chat PRD review with the agreed decisions retained and the next approval decision visible. Evidence: the maintainer's review responses and request to sync everything.

## Authority anchors

VERIFIED — The [#45 report](../../../tests/scenarios/2026-11-30-issue-45-heavy-sdd-reconciliation.md) accounts for the archived requirements. [Draft 5](../specs/backplane-1.0-prd.md) is the current proposal. The [release policy](../../release-policy.md) and [ADR-0001 edition 1](../../decisions/ADR-0001-001-reference-decisions-through-existing-checkpoints.md) govern their respective scopes. Evidence: tracked report, draft, binding and decision approval record.

## Verified current state

VERIFIED — Git history preserves exact Drafts 1 through 5 at the same PRD path. The December 5 dependency refresh and its evidence are in `4434a18a6e70df6aa0c605bae04e354dd114175d`. The native worktree `038d/superpowers-backplane` was registered at the original base, shared the standalone Git directory, and carried the draft commits before the standalone fast-forward. Evidence: draft snapshot comparisons, worktree registration, Git history and the [maintenance record](../../../tests/scenarios/2026-12-05-dependency-refresh.md).

VERIFIED — Locked sync and lock check, all four pre-commit checks, nine Node adapter tests, and scoped whitespace checks passed during the sync. Evidence: the standalone and registered worktree command results.

## Live implementation thread

INFERRED — Continue at PRD review. The next product decision is maintainer approval of the exact requirements edition, followed by reconciliation of proposed outcome scope and ownership. Evidence and reasoning: #44 is a capability, its single child #45 covers assessment, and the live backlog has yet to capture the retained implementation outcomes.

## Corrections to durable artifacts

VERIFIED — Draft 5 distinguishes the three supported host families from the test environments that the later verification plan will map to public support claims. Evidence: the main-conversation clarification and the tracked change from Draft 4.

## Decisions and provenance

VERIFIED — The maintainer accepted independent Backplane and Superpowers as the Backplane verification baseline, the bundle owner's responsibility for its exact combination, full internal host coverage with external validation on the adopter's actual hosts, and optional Projects with an Issues-only end-to-end baseline. The maintainer deferred pilot planning. Evidence: direct review responses and [PRD Draft 5](../specs/backplane-1.0-prd.md). These individual scope decisions await approval of the complete PRD edition.

## Negative results

VERIFIED — The live repository Projects V2 query returned insufficient scope for `read:project`. Evidence: GitHub GraphQL response. Recheck a live board only when the task needs it and the active authorization permits reading it.

## Deferred obligations

VERIFIED — The Heavy pilot repository, accepting person and planning are deferred while PRD and backlog scope are under review. External intended-use validation remains part of candidate acceptance. Evidence: maintainer direction and the readiness section of the draft.

VERIFIED — [#6](https://github.com/tvproductions/superpowers-backplane/issues/6) at `2026-08-23T13:55:24Z` has all five blockers closed and owns the separate bounded Codex adoption pilot. [#9](https://github.com/tvproductions/superpowers-backplane/issues/9) at `2026-08-23T13:55:27Z` still awaits #6 field evidence for deterministic tooling. Evidence: full native issue intake.

## Risks and unknowns

UNVERIFIED — Approval of the complete PRD, formal acceptance of #45, and the owner of self-hosted qualification. Required probe: obtain the exact maintainer review decision and reconcile #45 closeout independently. UNVERIFIED — Live board setup and exact host test environments. Required probe: approve the verification plan and read any authorized Project when its integrated case is planned.

## Proposed next steps

1. INFERRED — Verify the transported Draft 5 Git blob and compare current issue revisions. Review the remaining PRD wording and capture the maintainer decision on that exact edition. Evidence and reasoning: the draft and fetched native relationships locate the current review boundary.
2. INFERRED — After approval, account for matching accepted evidence and obtain authorization for the bounded #44 outcome intake, beginning with requirement authority and stable identity. Evidence and reasoning: the [proposed sequence](../plans/2026-11-30-heavy-sdd-follow-up-sequence.md) supplies the order and #45 remains assessment scope.
3. INFERRED — Revisit the Heavy pilot when the external exercise can be planned against the approved requirements. Evidence and reasoning: the operator deferred pilot planning and the draft preserves separate intended-use validation.

## Suggested skills

VERIFIED — `superpowers-backplane:managing-superpowers-handoffs`, `superpowers-backplane:managing-superpowers-backlog`, and `superpowers:brainstorming` are available for review and intake. Evidence: active skill catalog and local skill reads.

## Resume instruction

Invoke `superpowers-backplane:managing-superpowers-handoffs` RESUME against `docs/superpowers-backplane/handoffs/20261205T230313Z-issue-44-heavy-sdd-prd-review.md` before selecting the next action.
