# Session handoff

- Format: `superpowers-backplane-handoff/v1`
- Creation time: VERIFIED — `20261226T132648Z`. Evidence: UTC clock at creation.
- Repository identity: VERIFIED — `tvproductions/superpowers-backplane`. Evidence: standalone root, common Git directory and matching HTTPS fetch and push URLs.
- Branch: VERIFIED — `main` tracks `origin/main`. Evidence: Git branch and upstream readback.
- HEAD: VERIFIED — `f68524026570b1d580ce3965b6c539415cad0b73` before adding this handoff. Evidence: clean capture tree and Git HEAD.
- Incoming purpose: VERIFIED — Resume the evidence review at the two outstanding decisions in #48. Evidence: the operator's handoff request and the [review disposition](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md#verification-and-limits).
- Work item: VERIFIED — [#48](https://github.com/tvproductions/superpowers-backplane/issues/48) is the active executable leaf under [#44](https://github.com/tvproductions/superpowers-backplane/issues/44), updated `2026-12-24T16:32:09Z`. Evidence: native issue body, labels, parent, zero children and zero blockers. The evaluation and its remaining evidence gaps fit this issue.
- Specification: VERIFIED — [Reviewed design](../../superpowers-backplane/specs/2026-12-24-issue-48-requirement-trace-design.md), blob `01fbd18b44d5a02f18418593a06e03207624f35b` at `11f7b4fadaabc292e5e59000609fd962d52de13b`. Evidence: [approval](../../superpowers-backplane/specs/2026-12-24-issue-48-requirement-trace-design-approval.md) and tracked bytes.
- Plan: VERIFIED — [Issue-bound plan](../../superpowers-backplane/plans/2026-12-24-issue-48-requirement-trace.md), blob `312436064d84ee74fe5215c0de17fa06c4fc3456` at `39513d50d30c8cbbf359fd5565fa57b0c9f5c3d9`. Evidence: Git objects and the execution direction in the [scenario](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md#scope-and-authority).
- Superpowers derivation provenance: VERIFIED — `superpowers:using-superpowers`, `superpowers:brainstorming`, `superpowers:writing-plans`, `superpowers:executing-plans` and `superpowers:verification-before-completion` at `.agents/superpowers/skills/<name>/SKILL.md`, `v7.0.1` commit `2ce8aa15d05bd57213e6f746f953aafb7ded7a8b`. Evidence: Codex root `skills/list`, project discovery link reads and Git blob checks. AGENTS.md supplies the project paths and the [handoff contract](../../../skills/managing-superpowers-handoffs/references/handoff-contract.md) supplies storage.
- Predecessors: VERIFIED — [#46 closeout](../../superpowers-backplane/handoffs/20261218T095138Z-issue-46-closed-and-parent-remaining-scope.md) → [development stack](../../superpowers/handoffs/20261219T221622Z-backplane-development-stack-and-producer-appraisal.md) → [maintenance closeout](../../superpowers/handoffs/20261220T013309Z-claude-maintenance-closeout.md). Evidence: the HANDOFF.md history and previous lineage. Each supplied repository path resolved to the same tracked path under the root.
- Storage location: VERIFIED — `docs/superpowers/handoffs/20261226T132648Z-issue-48-evidence-review-and-remaining-gaps.md`. Evidence: canonical parent checks and exclusive creation.

## Incoming purpose

VERIFIED — Determine which parts of the v0.3.0 delivery a maintainer can independently recover and which observations still apply when the requirement changes. Evidence: #48 and the approved design.

## Authority anchors

VERIFIED — [Draft 7](../../superpowers-backplane/specs/backplane-1.0-prd.md#draft-7-approval) at `d8234ac63682dea7d23d15128b9c4d7ed38e24b4` governs the December assessment. The historical obligations are [#37](https://github.com/tvproductions/superpowers-backplane/issues/37) AC2 and AC5 at delivery. Evidence: the scenario's scope, native #48 and the design and plan above. Reconcile the consumed `2026-12-24T15:08:02Z` issue revision with the live issue before acting.

## Verified current state

VERIFIED — At capture, local main was seven commits ahead and zero behind fetched `origin/main` at `6f5f792c1ea58e84885a0acd0d9799c289138f86`. The four changed files contain the design, approval, plan and scenario. Evidence: Git status, revision counts and the origin-to-HEAD diff.

VERIFIED — On the integrated tree, `uv sync --locked --all-groups`, `uv lock --check`, `uv run --locked pre-commit run --all-files`, `node --test tests/opencode-adapter.test.mjs` and the full range whitespace check passed. Evidence: four passing hooks under the isolated managed Python 3.14 environment, nine passing adapter tests and a clean Git diff check.

## Live implementation thread

VERIFIED — Use the [reconciled report](../../../tests/scenarios/2026-12-24-issue-48-requirement-trace.md) at `f68524026570b1d580ce3965b6c539415cad0b73`, blob `15785a676ca28d19ab940620ef4d26499309a74b`. The frozen accounts at `a8b64dc2f4104037116ed291b9b53e166e1f5aa6` and reviewed candidate at `7dab469426b11c73624cd70f0db8184862ce512a` explain the corrections. The tracked report carries the accounts, hashes, seven controls and blind rechecks for cross-machine recovery. Evidence: scenario history and verification limits.

VERIFIED — **BP-R015 remains open.** The isolated reverse account recovered behavior but missed exact authority and contribution identities. Independent review covers `3ec6819aeaaab6d90d4b2078ed86e351805103f1`. The tag `v0.3.0` adds the evidence correction at `39fbe3065c16ac119c4c10a3c2428fda39d57e61`. The [publication receipt](../../../tests/scenarios/2026-11-15-adr-publication.json) at `cc0910aeb2d190aefeb04f15533ab82cc29a137e` leaves acceptance of that correction unattributed. Evidence: the comparison and historical assessment in the report. The assessment records UNKNOWN for both criteria.

VERIFIED — **BP-R006 remains open.** Run 6 supports simulated AC2 only. In run 7 removing the failed-lookup observation and its acceptance returned AC2 to UNKNOWN on recheck. AC5 remains UNKNOWN throughout the candidate cases. Evidence: control matrix and sealed judgments.

## Corrections to durable artifacts

VERIFIED — The final scenario removes duplicate controls, excludes the assisted account and corrects the parent interpretation. Native #37 has no parent. The copied #44 link is a conflict introduced for the exercise. Evidence: whole-change review, corrected report and GitHub parent lookup.

## Decisions and provenance

VERIFIED — The maintainer accepted the revised design, directed native execution after plan review, chose local integration and requested Git sync. Evidence: design approval, scenario authorization and session choices. The evaluator recommends keeping both claims open. The report reserves acceptance for the maintainer.

## Negative results

VERIFIED — The first reverse session read startup hints. Exclude it and require an isolated, unhinted start for a new lookup. The first scorer credited successful lookups alone. Require explicit evidence for the failure branch before granting full AC2. Evidence: excluded session and run 7 replay in the report.

## Deferred obligations

VERIFIED — #44 remains open with #48 as its only open child. Outcome and acceptance owners await maintainer confirmation. Wider pilot and release qualification require separate authority. Evidence: native parent and child scope and ownership fields.

## Risks and unknowns

UNVERIFIED — Historical acceptance of the correction. Required probe: find a dated, attributable review that binds the tagged explanation to its exact inputs. Record any fresh assessment with its actual date and scope.

UNVERIFIED — Arrival of the containing handoff commit and its hosted checks at capture. Required probe: fetch main, verify the containing commit and the four blob IDs against the remote tree, and inspect the exact push run with GitHub CLI.

VERIFIED — Codex also lists a starter plugin copy. The project checkout reports `v7.0.1` while [SUPERPOWERS.md](../../../SUPERPOWERS.md) records `v7.1.0`. Evidence: native inventory, Git describe and the dependency record. Recheck project skill resolution before relying on the earlier maintenance closeout.

## Proposed next steps

1. Refresh #48, #44 and #37 with GitHub CLI. Compare the live scope and approval references with the transported revisions and confirm responsibility with the maintainer.
2. If scope still matches, search for the original correction assessment. For a new independent lookup, supply only the release URL and approved question in an empty session. Seal the response before comparing exact identities against the forward chain.
3. Reconcile each affected claim with the recovered evidence. Keep gaps UNKNOWN and present the dated results for maintainer disposition before changing issue state.

## Suggested skills

Use `superpowers-backplane:managing-superpowers-handoffs` for RESUME, `superpowers-backplane:managing-superpowers-backlog` for native intake and `superpowers:verification-before-completion` for verification. Use `superpowers:executing-plans` when authorized plan work applies.

## Resume instruction

Invoke `superpowers-backplane:managing-superpowers-handoffs` in RESUME mode against `docs/superpowers/handoffs/20261226T132648Z-issue-48-evidence-review-and-remaining-gaps.md` before selecting a next action.
