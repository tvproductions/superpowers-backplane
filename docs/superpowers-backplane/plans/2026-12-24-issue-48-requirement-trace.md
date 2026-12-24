# Requirement trace and evidence freshness implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Show whether a maintainer can trace one shipped outcome in both directions and judge which evidence still applies after a requirement changes.

**Architecture:** Two reviewers independently reconstruct one historical delivery. A single Markdown scenario preserves both accounts and records controlled changes to copies of the inputs.

**Tech Stack:** Git, GitHub CLI, Markdown and the repository's locked checks.

**Spec:** [Approved design](../specs/2026-12-24-issue-48-requirement-trace-design.md) at `11f7b4f` and [approval](../specs/2026-12-24-issue-48-requirement-trace-design-approval.md).

**Issue:** [Backplane #48](https://github.com/tvproductions/superpowers-backplane/issues/48), `BP-REQ-TRACE`, consumed `updatedAt` `2026-12-24T15:08:02Z`. Proposed for plan review.

## Global Constraints

- [Approved Draft 7](../specs/backplane-1.0-prd.md#draft-7-approval) governs this exercise. Use the approved November inputs for historical claims. Follow [ADR-0001 edition 1](../../decisions/approvals/ADR-0001-001-approval.md) and preserve `checkpoint/v1`.
- Read #48 with the [native intake command](../../../skills/managing-superpowers-backlog/references/github-issue-contract.md#required-intake) before execution. Reconcile changed scope, criteria, design, blockers and lifecycle. Require plan approval, an eligible selected leaf, authorized transitions and a verified dedicated branch and worktree containing the approved inputs.
- Keep readbacks and separate reviewer notes in `.sp-bp/work/issue-48/` after checking containment and ignore rules. Preserve the exact evidence needed for replay in the scenario. Leave live records intact. Limit this run to manual review. Record any reproducible guidance gap before proposing a change.

## Review Focus

- A reviewer who saw the solution cannot supply an independent reverse account (T1).
- An issue edit or a different ADR edition can change the apparent authority (T1).
- Acceptance of a reviewed commit can leave a later correction unresolved (T1).
- One missing input can break a path even when both accounts agree (T2).
- Evidence for an earlier candidate can falsely clear a changed obligation (T2).

## Task 1 — Reconstruct the delivery independently (BP-R015)

**File:** Create `tests/scenarios/2026-12-24-issue-48-requirement-trace.md` after the independent lookups. Keep both original accounts in it. For each link record direction, source revision, relationship, target revision, supporting locator and any assumption.

- [ ] Start the reverse reviewer in a fresh session with only these two inputs. Have the reviewer save the response privately until both accounts are complete.

  > https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.3.0
  >
  > What did this release promise about reusing approved decisions, and how did Backplane demonstrate and independently review that behavior?

- [ ] Preserve the unedited response with its sources before comparison. Use read-only discovery from the release. If the reviewer sees #48, this plan, its design or the forward answer, discard that run and repeat in a clean context. Record any help needed to find a link.
- [ ] Independently follow the November 15 [design](../specs/2026-11-15-architectural-decision-integration-design.md), [intake](../specs/2026-11-15-architectural-decision-integration-intake.md) and [plan](2026-11-15-architectural-decision-integration.md) forward. Read #37 and #48 separately using the [full native intake command](../../../skills/managing-superpowers-backlog/references/github-issue-contract.md#required-intake). Retain the consumed and current revisions, exact wording, native relationships and any differences. Resolve each delegated baseline to its exact approved revision. Verify ADR-0001 edition 1 against its reviewed bytes and human approval.
- [ ] Preserve the forward account before opening the reverse result. For every clause of AC2 and AC5 record the governing revision, outcome, contribution, observed behavior, evidence locator, evaluator, acceptance scope and verdict. Check real internal reuse, independent alignment, duplicate decisions and redundant approval requests. Reject green checks, labels and simulated approvals as authority. Require a source for each finding.
- [ ] Resolve the published source with `git rev-parse 'v0.3.0^{commit}'`. Compare `git rev-parse refs/tags/v0.3.0` and the resolved commit against the [later receipt](../../../tests/scenarios/2026-11-15-adr-publication.json) at `cc0910a`. Run `git diff v0.3.0^1 v0.3.0` and `git merge-base --is-ancestor v0.3.0 cc0910a`. Expect the implementation at `3ec6819`, evidence correction at `39fbe30` and separate receipt. Verify only the integration and final-review reports changed and explain continued applicability of each reused result.
- [ ] Compare the accounts against each other and the approved design, including exact source and issue revisions, native edges, ADR edition, approvals, plan, contributions, evaluation and published commit. Identify the person, revision and scope of correction acceptance. Keep missing acceptance `UNKNOWN` even with green CI. Keep BP-R015 open if any path is missing, assumed or contradictory, even if the accounts agree. Review the original accounts against the comparison and commit only the scenario.

## Task 2 — Challenge the evidence and recover history (BP-R006)

**File:** Extend the same scenario with a table of case, exact input delta, expected result, observed result, evidence and restored baseline.

- [ ] Freeze the baseline inputs and evaluation by immutable revision and digest. In separate copies hide the approval, introduce competing source revisions and assert a conflicting native parent. Require `UNKNOWN` on the specific affected path each time. Restore each input and compare the recovered evaluation with the frozen original.
- [ ] Change only AC2 in a simulated approved revision to require a fresh lookup on every reuse. Keep the delivery and tests fixed. Identify the stale evidence and require `UNKNOWN` for the later candidate. Record AC5's applicability separately.
- [ ] Fork two independent simulations from that stale case. For the same candidate and wording, accepted evidence of reuse after a failed lookup yields `UNSATISFIED`. Fresh accepted proof of lookup, refusal on failure and every retained AC2 clause yields `SATISFIED` for that candidate's AC2 alone. In each copy record the exact simulated inputs, method, results, acceptance and scope, then retrieve the unchanged historical evaluation and verify its digest. When AC2 passes and AC5 is still unknown, the outcome stays `UNKNOWN`.
- [ ] Compare all observations with the [governance rules](../governance.md#coverage-and-satisfaction). Record separate conclusions for BP-R015 and BP-R006. A passing simulation cannot resolve a missing historical acceptance. Commit the reviewed scenario update.

## Task 3 — Verify the result

**File:** Complete the review and verification section of the same scenario.

- [ ] Have a fresh whole-change reviewer check independence, both claim histories, the correction and each controlled result against the approved inputs. Resolve findings and repeat affected cases. Preserve unresolved evidence gaps.
- [ ] Run the following from the verified candidate and repeat on the integrated revision before closeout.

  ```text
  uv sync --locked --all-groups
  uv lock --check
  uv run --locked pre-commit run --all-files
  node --test tests/opencode-adapter.test.mjs
  git diff --check
  git diff --cached --check
  ```

- [ ] Require all four hooks and nine adapter tests to pass and both diffs to be clean of whitespace errors. Record exact verified commit, review, results and limits separately from evidence storage. Reconcile #48 again. Commit the reviewed record with normal hooks. Require integrated evidence and maintainer acceptance for closure.
