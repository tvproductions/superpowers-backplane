# Session handoff

- Format: `superpowers-backplane-handoff/v1`
- Creation time: VERIFIED — `20261219T221622Z`. Evidence: UTC clock sampled at capture.
- Repository identity: VERIFIED — Standalone `tvproductions/superpowers-backplane` checkout. Evidence: canonical root, Git common directory and HTTPS origin.
- Branch: VERIFIED — `main`, tracking `origin/main`. Evidence: Git status and fetched refs.
- HEAD: VERIFIED — Capture base `4dc6c4eba4fc8b2430fa8af8ecf20d1cc64e9f36`, aligned with fetched `origin/main` at `0 0`. Evidence: `git rev-list --left-right --count HEAD...@{upstream}` before the save-point commit.
- Incoming purpose: VERIFIED — Resume development-stack maintenance and the GZ Lite producer/consumer appraisal. Evidence: the operator's appraisal, read-only scope and handoff requests.
- Work item: VERIFIED — No product implementation is carried by this save point. [#44](https://github.com/tvproductions/superpowers-backplane/issues/44) remains open in `backplane:backlog` at `2026-12-18T09:41:33Z`. [#46](https://github.com/tvproductions/superpowers-backplane/issues/46) is closed completed at `2026-12-18T09:41:06Z`. Evidence: native issue and sub-issue readback. The appraisal has no selected implementation item.
- Specification: VERIFIED — [Backplane 1.0 PRD Draft 7](../../superpowers-backplane/specs/backplane-1.0-prd.md#draft-7-approval), blob `f00200e37ed311179c7d33bdb20c8e7eeb206e34`, approved review commit `d8234ac63682dea7d23d15128b9c4d7ed38e24b4`. Evidence: tracked Git identity and approval.
- Plan: VERIFIED — The predecessor anchors the completed #46 plan. Evidence: its tracked [closeout](../../superpowers-backplane/handoffs/20261218T095138Z-issue-46-closed-and-parent-remaining-scope.md). UNVERIFIED — Any next implementation plan. Required probe: select the bounded outcome and identify its approved plan before execution.
- Superpowers derivation provenance: VERIFIED — Fresh Codex `skills/list` exposed `superpowers:using-superpowers`, `superpowers:brainstorming`, `superpowers:writing-plans`, and `superpowers:executing-plans`. Their readable `SKILL.md` paths resolve under `.agents/superpowers/skills/` at v7.1.0 commit `522986dabe61efd8bee711a6ffe30df679cf6195`. Evidence: project-root and nested app-server discovery, exact skill readback and [upstream Codex documentation](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/README.md#codex-app).
- Predecessors: VERIFIED — [#46 closeout](../../superpowers-backplane/handoffs/20261218T095138Z-issue-46-closed-and-parent-remaining-scope.md), blob `bbd3fc23cab173c53b0ede11653d374edd88b40d`. Evidence: canonical containment and tracked Git object.
- Storage location: VERIFIED — `docs/superpowers/handoffs/20261219T221622Z-backplane-development-stack-and-producer-appraisal.md`. Evidence: canonical containment and exclusive creation.

## Incoming purpose

VERIFIED — Carry the repaired Backplane development selection, exact verification scope, and the remaining decision about whether a published GZ Lite tool or catalog serves component authors. Evidence: the [December 19 maintenance receipt](../../../tests/scenarios/2026-12-19-dependency-refresh.md) and the operator's architecture questions.

## Authority anchors

- VERIFIED — Backplane aligns engineering and release policy to GZ Lite and owns issue-bound acceptance, publication, backlog, handoffs and lite/heavy workflow. Upstream Superpowers owns the feature workflow. Backplane's own guidance prohibits direct starter adoption or bundle bootstrap and permits useful practices through independently owned decisions. Evidence: [agent instructions](../../../AGENTS.md#companion-starter-guidance), [release policy](../../release-policy.md), and [mode definitions](../../superpowers-backplane/modes.md).
- VERIFIED — BP-R006 requires revision-current evidence for claimed delivery. BP-R013 distinguishes independent from exact bundled readiness. BP-R016 covers Backplane's independent three-host adoption. Evidence: [approved PRD](../../superpowers-backplane/specs/backplane-1.0-prd.md). GZ Lite ADR-0011 requires candidate verification before accepting a migrated binding, and ADR-0016 separates checkout-local Codex activation from Git transport. Evidence: [ADR-0011](https://github.com/tvproductions/gzlite/blob/v0.28.1/docs/decisions/ADR-0011-001-verify-codex-before-accepting-a-migrated-binding.md) and [ADR-0016](https://github.com/tvproductions/gzlite/blob/v0.28.1/docs/decisions/ADR-0016-001-separate-codex-activation-from-git.md).

## Verified current state

- VERIFIED — A fresh normal-profile Codex app server at the project root and `docs/engineering` found 15 Superpowers v7.1.0 skills from the independent checkout, 21 gz-skills v0.16.3 skills from the Backplane marketplace, and both locally authored Backplane skills. The repository's opt-outs suppress the two inherited providers in this checkout. Evidence: fresh `skills/list`, resolved skill paths, [repository configuration](../../../.codex/config.toml), and the [maintenance receipt](../../../tests/scenarios/2026-12-19-dependency-refresh.md).
- VERIFIED — uv 0.14.0 completed `uv sync --locked --all-groups` and `uv lock --check` with managed CPython 3.14.11. The receipt records the local gate, repaired hook, isolated host and distribution checks. Backplane v0.4.0 at `0963ecd460cce3219bbb7100bab9c068025871b6` remains the published product. Evidence: command output, lock blob `827d21348a683dd088a51dd064ba8210d2773e77`, and [release metadata](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.4.0).

## Live implementation thread

- VERIFIED — GZ Lite v0.28.1 at `6b7e8b3532b1bf1a282a77cb2e0c748bf6d1d4c5` references the already published Backplane v0.4.0 with `enabled_by_default: false`. Backplane's shipped skills and JavaScript adapter have no GZ Lite runtime dependency. GZ Lite's own tracked Codex and Claude selections still point at catalogs 0.20.0 and 0.16.0 respectively. Evidence: [tagged GZ Lite source and host configuration](https://github.com/tvproductions/gzlite/tree/6b7e8b3532b1bf1a282a77cb2e0c748bf6d1d4c5) and [Backplane package](../../../package.json).
- INFERRED — A future Backplane checkout could depend for development on a prior GZ Lite release that references an older disabled Backplane release. The versioned graph has no release cycle unless one publisher requires the other's same unpublished candidate. Version ordering cannot resolve overlapping workflow authority if both outer loops are adopted. Evidence and reasoning: current manifests, enablement and release gates, and the authority documents above.
- INFERRED — Selective, published tools can fit present policy. gz-skills invokes the released GZ Lite catalog checker while keeping its own Node gate and declining starter adoption. GZ Lite consumes an older release of its own catalog, and gz-mindload consumes a prior GZ Lite tooling release while newer GZ Lite consumes a published scorer. The gz-mcp-lsp maintenance record shows a guarded Codex rollout with Backplane disabled. Evidence and reasoning: [gz-skills publisher gate](https://github.com/tvproductions/gz-skills/tree/e63ab8f091756ba99c56799e837eafa59b8a5d51), [gz-mindload source](https://github.com/tvproductions/gz-mindload/tree/911889b7d4be8e098dc2c159bcf3968782656b71), and [gz-mcp-lsp qualification](https://github.com/tvproductions/gz-mcp-lsp/blob/9a7b7fc6f44a8e5ea011f2e0a6ce0b586da5332a/docs/evidence/2026-12-13-release-qualification.md#gz-lite-0281-maintenance). GZ Requirements and GZ Architecture are prospective producer cases.
- INFERRED — Existing canonical, tracked source paths, component ownership, exact catalog pins and observed host enablement can identify the authorized provider in the cases examined. A provider-aware check could retain detection of two enabled providers while accepting a locally authored skill when its packaged counterpart is disabled. Evidence and reasoning: the controls below and the [December 19 portfolio postmortem](https://github.com/tvproductions/gz-research/blob/b9cb02a48b1938fe6bf4963bdcc4e4653ea2cf28/sessions/2026-12-19-workshop-maintenance/POSTMORTEM.md).

## Corrections to durable artifacts

- VERIFIED — The December 19 policy review describes the source reviewed at the time and the maintenance it supported. The later appraisal used GZ Lite v0.28.1. GitHub reports `isImmutable: false` for that release. Its exact source SHA pins the source identity. Its [publisher CI](https://github.com/tvproductions/gzlite/actions/runs/50527135373) passed at that SHA. Evidence: [GZ Lite release readback](https://github.com/tvproductions/gzlite/releases/tag/v0.28.1), publisher CI and the [policy review](../../release-policy.md#source-review-on-december-19-2026).
- VERIFIED — A declared plugin pin alone was insufficient to identify the live provider. Backplane initially exposed two stale gz-skills v0.15.1 sources and two Superpowers revisions. Native refresh plus repository-local overrides yielded the current single-provider result. Evidence: the maintenance receipt's before/after discovery.

## Decisions and provenance

- VERIFIED — The operator requested Backplane repair and a read-only appraisal. The current handoff and Git sync preserve the evidence. Evidence: the operator's instructions.
- INFERRED — Retain the full-adoption exemption and current independent integration for now. Consider selective use only where one released utility or one native host catalog replaces concrete maintenance with demonstrated coverage. A qualified development catalog could retire a host's independent developer source declarations and refresh operation if it supplants them, while still needing Backplane product manifests, native ownership and lifecycle checks, requirements and issue evidence, and portable publisher gates. Evidence and reasoning: current policy, direct publisher checks and the current discovery and verifier gaps.

## Negative results

- VERIFIED — A read-only AST replay of the exact v0.28.1 functions used Backplane's three real discovery links and observed Codex skill paths. `_check_discovery_entry` rejected the local Superpowers link and both authored Backplane links. `Preparation._check_skills` rejected the two authored Backplane paths when the package was modeled as disabled. The replay also rejected a real inherited gz-skills duplicate and accepted the single-provider control and the unrelated authored `gzr-release` control. Evidence: tagged [configure guard](https://github.com/tvproductions/gzlite/blob/6b7e8b3532b1bf1a282a77cb2e0c748bf6d1d4c5/src/gzlite/cli.py#L324) and [Codex skill checker](https://github.com/tvproductions/gzlite/blob/6b7e8b3532b1bf1a282a77cb2e0c748bf6d1d4c5/src/gzlite/codex_native.py#L485), replayed against the before/after inventories. The replay establishes predicate behavior. A live mixed-catalog load remains unverified.
- VERIFIED — The published `catalog check` accepted gz-skills and produced four Backplane findings involving two required headings, the Claude local source and a difference between Codex and Claude catalog entries. It has different coverage from Backplane's packaging, adapter and native checks. Evidence: read-only v0.28.1 checker execution and the [Backplane gate](../../engineering/python.md#canonical-commands).
- VERIFIED — Claude Code's normal profile still uses the former Backplane path and its shared gz-skills v0.15.1 cache. Its isolated profile matched the pinned v0.16.3 resources. Evidence: native readback in the maintenance receipt.

## Deferred obligations

VERIFIED — The #44 continuation and the remaining requirement-evidence, host, pilot, release-trace and workflow obligations remain under the [predecessor's scope](../../superpowers-backplane/handoffs/20261218T095138Z-issue-46-closed-and-parent-remaining-scope.md#deferred-obligations). The maintainer retains the choice to keep the current development integration or authorize a bounded qualification. Evidence: current issue readback, approved PRD and read-only appraisal scope.

## Risks and unknowns

- UNVERIFIED — An immutable, independently qualified GZ Lite release for this Backplane development use. Required probe: identify the exact candidate and its immutability and qualification evidence, then establish whether the candidate can keep the Backplane plugin disabled while observing locally authored skills and one provider per capability.
- UNVERIFIED — Equal or lower maintenance for a candidate host. Required probe: exercise the actual replacement of a developer pin and refresh path, verify cold and stale-cache controls, root, nested and outside discovery and rollback. Apply the two-machine publisher-conversion condition and maintainer approval if ADR-0016's publisher path is selected. Claude and OpenCode would need their own evidence.
- UNVERIFIED — The next #44 executable outcome. Required probe: reconcile approved uncovered requirements and current native issues, then obtain the maintainer's selection.

## Proposed next steps

1. INFERRED — Reconcile this save point against current GitHub and exact-SHA CI, then refresh #44 if continuing product work. Evidence and reasoning: the closed #46 contribution and the new engineering maintenance have separate evidence.
2. INFERRED — If the maintainer selects catalog qualification, compare one candidate with the verified independent setup using the existing ADR preparation and native observation path. Require a single loaded provider per skill, locally authored Backplane skills, disabled packaged Backplane, and evidence that the candidate replaces an actual recurring operation. Evidence and reasoning: the reproduced guard conflicts and BP-R006, BP-R013 and BP-R016.
3. INFERRED — Refer any material change to the exemption or lifecycle authority to the maintainer before depending on it. Evidence and reasoning: the existing [architecture decision binding](../../engineering/architectural-decisions.md) and the absence of an approved change in this thread.

## Suggested skills

VERIFIED — Use `superpowers-backplane:managing-superpowers-handoffs` for re-entry. Use `superpowers-backplane:managing-superpowers-backlog` if a new bounded #44 outcome enters native intake. Evidence: Backplane's workflow and the current handoff scope.

## Resume instruction

Invoke `superpowers-backplane:managing-superpowers-handoffs` RESUME against
`docs/superpowers/handoffs/20261219T221622Z-backplane-development-stack-and-producer-appraisal.md` before selecting the next action.
