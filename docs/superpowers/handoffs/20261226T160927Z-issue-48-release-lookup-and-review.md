# Session handoff

- Format: `superpowers-backplane-handoff/v1`
- Creation time: VERIFIED — `20261226T160927Z`. Evidence: UTC clock at capture.
- Repository identity: VERIFIED — `tvproductions/superpowers-backplane`. Evidence: standalone root, common Git directory and matching origin fetch and push URLs.
- Branch: VERIFIED — `main` tracks `origin/main`. Evidence: Git branch and upstream readback.
- HEAD: VERIFIED — `ab52d1d18c08027590a9241e96fbeab3180fc53c` before handoff creation. Evidence: Git HEAD and clean tracked tree.
- Incoming purpose: VERIFIED — Determine what evidence would complete the v0.3.0 review. Evidence: operator handoff request and [the two replies](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md#comparing-the-replies).
- Work item: VERIFIED — [#48](https://github.com/tvproductions/superpowers-backplane/issues/48), updated `2026-12-24T16:32:09Z`, covers both remaining criteria. Evidence: native issue body, active label, zero children and blockers and [#44](https://github.com/tvproductions/superpowers-backplane/issues/44) with #45 and #46 closed and #48 open.
- Specification: VERIFIED — [docs/superpowers-backplane/specs/2026-12-24-issue-48-requirement-trace-design.md](../../../docs/superpowers-backplane/specs/2026-12-24-issue-48-requirement-trace-design.md), blob `01fbd18b44d5a02f18418593a06e03207624f35b` at `11f7b4fadaabc292e5e59000609fd962d52de13b`. Evidence: tracked bytes and [design approval](../../../docs/superpowers-backplane/specs/2026-12-24-issue-48-requirement-trace-design-approval.md).
- Plan: VERIFIED — [docs/superpowers-backplane/plans/2026-12-24-issue-48-requirement-trace.md](../../../docs/superpowers-backplane/plans/2026-12-24-issue-48-requirement-trace.md), blob `312436064d84ee74fe5215c0de17fa06c4fc3456` at `39513d50d30c8cbbf359fd5565fa57b0c9f5c3d9`. Evidence: Git objects and [native execution approval](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md#scope-and-authority).
- Superpowers derivation provenance: VERIFIED — `superpowers:using-superpowers` at `.agents/superpowers/skills/using-superpowers/SKILL.md`, `superpowers:brainstorming` at `.agents/superpowers/skills/brainstorming/SKILL.md`, `superpowers:writing-plans` at `.agents/superpowers/skills/writing-plans/SKILL.md`, `superpowers:executing-plans` at `.agents/superpowers/skills/executing-plans/SKILL.md`, `superpowers:verification-before-completion` at `.agents/superpowers/skills/verification-before-completion/SKILL.md` from v7.1.0 at `522986dabe61efd8bee711a6ffe30df679cf6195`. Evidence: Codex skills/list, discovery links and Git content checks. The [Backplane contract](../../../skills/managing-superpowers-handoffs/references/handoff-contract.md) defines this artifact.
- Predecessors: VERIFIED — [docs/superpowers-backplane/handoffs/20261218T095138Z-issue-46-closed-and-parent-remaining-scope.md](../../../docs/superpowers-backplane/handoffs/20261218T095138Z-issue-46-closed-and-parent-remaining-scope.md) → [docs/superpowers/handoffs/20261219T221622Z-backplane-development-stack-and-producer-appraisal.md](../../../docs/superpowers/handoffs/20261219T221622Z-backplane-development-stack-and-producer-appraisal.md) → [docs/superpowers/handoffs/20261220T013309Z-claude-maintenance-closeout.md](../../../docs/superpowers/handoffs/20261220T013309Z-claude-maintenance-closeout.md) → [docs/superpowers/handoffs/20261226T132648Z-issue-48-evidence-review-and-remaining-gaps.md](../../../docs/superpowers/handoffs/20261226T132648Z-issue-48-evidence-review-and-remaining-gaps.md). Evidence: HANDOFF.md and the prior #48 lineage. Each supplied path resolved to that same tracked path under the repository root.
- Storage location: VERIFIED — `docs/superpowers/handoffs/20261226T160927Z-issue-48-release-lookup-and-review.md`. Evidence: checked repository and storage ancestors and exclusive creation.

## Incoming purpose

VERIFIED — #48 asks whether a maintainer can recover the requirement from the release and judge which evidence still applies. Evidence: [acceptance criteria](https://github.com/tvproductions/superpowers-backplane/issues/48) and [review record](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md).

## Authority anchors

VERIFIED — The specification and plan above govern `tvproductions/superpowers-backplane` on main. The plan consumed #48 at `2026-12-24T15:08:02Z`. Evidence: the live issue references both revisions and [the scenario](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md#scope-and-authority) identifies the approved PRD and delivery clauses.

## Verified current state

VERIFIED — Main advanced from `f5ef143d3080585a9429cf4af2df9512d29a51b0` through the [review](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md) at `271404f10eb20508fdbf15decaa6a9a8451d4366`, the maintainer decision at `ed7a3866aadc1e99b4e3c8dc8af2f99fa0a1a0b1` and the separately scored trials at `752daf94e350a82fb5c43bc2dca403174909e285`. Evidence: git log, scenario blob `66a8f59dd2476020955069ca7b6e182d215131dd` and a fast-forward from the registered `issue-48-evidence-recovery` worktree. Both tracked trees were clean after the Codex commit. Ignored test files remain in the worktree.

VERIFIED — On integrated main with the Codex override, `uv sync --locked --all-groups`, `uv lock --check`, `uv run --locked pre-commit run --all-files` and Git whitespace checks passed. Evidence: Ruff lint and format, ty and unittest passed, and `node --test tests/opencode-adapter.test.mjs` passed 9/9 with zero skips.

VERIFIED — The project now disables the inherited starter copy in `.codex/config.toml`. Evidence: the capture commit and a Codex app-server probe found 15 distinct upstream skills at the root and under docs/engineering, both Backplane skills, and the starter set in the parent directory.

## Live implementation thread

VERIFIED — A explained the behavior but omitted the owner revision. B recovered #37 AC2 and AC5 at `2026-11-15T18:53:19Z`, the approval, both contributions, annotated tag and receipt. Evidence: [separately preserved replies](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md#sealed-replies). Both saw #37, the intake time and plan path during startup. B read the native body and state. The executor checked the wider graph separately.

VERIFIED — Run 6 receives conservative AC2 UNKNOWN on review. M4 alone passed simulated AC2 with explicit acceptance of exclusive authority and both lookup outcomes. K9 lacked that acceptance. H2 lacked the failed lookup. AC5 and combined results stayed UNKNOWN. Evidence: [original scores and clause replays](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md#what-did-r-accept-in-run-6).

## Corrections to durable artifacts

VERIFIED — The previous #48 handoff reported an older upstream checkout and a pending technical decision. Evidence: [SUPERPOWERS.md](../../../SUPERPOWERS.md), the clean checkout at v7.1.0, the discovery probe and the [dated ruling](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md#maintainer-decision-on-48). The approved design and plan still match their tracked blobs.

## Decisions and provenance

VERIFIED — The maintainer accepted the December 26 assessment of all sixteen explanations within the Windows Codex scope. B15 covers the upstream exercise alone. Evidence: [recorded decision](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md#maintainer-decision-on-48).

VERIFIED — The operator authorized one additional trial with the extra sentence. The executor scored A and B separately. Evidence: operator reply, [inputs](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md#inputs-and-assistance) and comparison at `752daf94e350a82fb5c43bc2dca403174909e285`.

## Negative results

VERIFIED — Earlier startup contamination excluded a reverse lookup. A’s hosted lookup failed and B recovered after network errors. Both release-day checkouts supplied leads. Evidence: [verification limits](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md#verification-and-limits) and [assistance record](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md#inputs-and-assistance). Establish an unassisted start and working release access before another independence test.

VERIFIED — H2 initially received credit on two successful lookups. Clause replay exposed the missing failure path. Evidence: the [H2 row](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md#what-did-r-accept-in-run-6). Require both branches and explicit authority before crediting a complete case.

## Deferred obligations

VERIFIED — #48 retains BP-R015 and BP-R006 as UNKNOWN. Evidence: GitHub coverage rows and [scope limits](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md#maintainer-decision-on-48). The maintainer still owns the acceptance decision and any change to the approved test.

## Risks and unknowns

UNVERIFIED — Independent recovery of the entire delivery chain and November acceptance of the tagged correction. Required probe: compare the sealed citations with #37’s relationships and each AC2 exclusion, then locate a dated evaluator decision on the exact corrected source.

UNVERIFIED — Publication of the outgoing handoff at capture. Required probe: compare the containing commit with origin/main, confirm the tracked blobs there and inspect the push run for that commit.

## Proposed next steps

1. INFERRED — Refresh native #48, #44 and #37 and compare the consumed wording, graph and Git objects first. Evidence and reasoning: live issue relationships can change after capture and B checked only part of the graph.
2. INFERRED — If the anchors still match, assess B claim by claim against the fixed question and search the dated correction records for an evaluator. Evidence and reasoning: the assisted result and December ruling leave distinct gaps. Bring any proposed change to the trial or acceptance scope to the maintainer before execution.

## Suggested skills

VERIFIED — Use `superpowers-backplane:managing-superpowers-handoffs` for RESUME, `superpowers-backplane:managing-superpowers-backlog` for intake and `superpowers:verification-before-completion` for evidence checks. Evidence: Codex discovery and repository skill paths.

## Resume instruction

VERIFIED — Invoke `superpowers-backplane:managing-superpowers-handoffs` in RESUME mode against `docs/superpowers/handoffs/20261226T160927Z-issue-48-release-lookup-and-review.md` before selecting the next action. Evidence: the CREATE contract and this artifact’s checked path.
