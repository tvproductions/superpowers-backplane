# Requirements Authority and Work Identity Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Deliver reproducible evidence for approved-source traceability, native issue decomposition, and stable requirement and work identity under Backplane #46.

**Architecture:** Keep requirements and approvals in their owning source, use native GitHub issue identity and relationships for work, and add language-neutral guidance in Backplane's existing governance. Use one read-only GZ Lite trace and controlled before-and-after snapshots for mutating and invalid cases.

**Tech Stack:** Markdown, Git, GitHub CLI, Superpowers, and the repository's locked quality tools.

**Spec:** [Approved #46 design](../specs/2026-12-18-requirements-authority-and-work-identity-design.md) and [design approval](../specs/2026-12-18-requirements-authority-and-work-identity-design-approval.md).

**Issue:** [Backplane #46](https://github.com/tvproductions/superpowers-backplane/issues/46), `BP-REQ-IDENTITY`, consumed semantic revision `2026-12-15T20:06:40Z`.

## Global Constraints

- Consume `BP-R018`, `BP-R019` and the native issue portion of `BP-R014` in [approved Backplane 1.0 PRD Draft 7](../specs/backplane-1.0-prd.md#draft-7-approval). The live issue supplies scope, criteria, and verification seams.
- Use the [actual ADR-0001 edition 1 approval](../../decisions/approvals/ADR-0001-001-approval.md) and existing typed records. Preserve `checkpoint/v1`, authority ownership, and native lifecycle.
- The GZ Lite case names `GZL-REQ-VERIFIER-ARTIFACTS` revision 1, commit `0f1dfa5684b8521c975f336a3716787991cbbef4`, baseline SHA-256 `af0fc4977b5a66757a1e7525c5cac0d2389797b6e2b1c0053a0650dadfdd1482`. Read both `docs/requirements/2026-12-18-gzlite-verifier-requirements-baseline-draft.md` and its `-approval.md` companion at that commit. Local availability is observed. Establish remote availability independently before citing a GitHub source link.
- Keep release tracing, Project verification, installed-host qualification, external validation, executable integration, and historical migration outside this plan. Preserve the GZ Lite issue and real requirement history.
- Before execution, reconcile the live issue body, current approval references, readiness and blocker evidence. Use the approved start revision and a verified dedicated worktree. Record the repository, branch, commit and fixture boundaries in `.sp-bp/work/issue-46/`. Obtain the required authorization for native lifecycle changes or remote transport. Apply `superpowers:writing-skills` before changing any skill instructions.
- Run each behavioral replay in a fresh evaluation context with fixed, versioned inputs. Keep the prompt, controlled snapshots, exact observed response, expected decision, evaluation and guidance revision with the task's tracked evidence. A reviewer must be able to reproduce the replay from those inputs after scratch storage is gone. Keep raw intermediates under `.sp-bp/work/issue-46/`.

## Review Focus

- An issue wording edit must leave the approved source and approval byte-identical. Cover a missing approval and a mismatched source digest in Task 1.
- A closed delivery issue can still provide historical evidence. Keep the original release and newer baseline dates visible in Task 1.
- Native unpromoted issues, tracked capabilities and candidate leaves have different entry conditions. Exercise positive and negative label and readiness cases in Task 2.
- A continuing requirement cannot silently overwrite the original edition, and a replacement cannot reuse the predecessor's ID. Exercise both and retrieve historical evidence in Task 3.
- An unchanged work code does not imply the hierarchy and target remained the same. Compare both recorded changes in Task 3.

## Task 1 — Trace the approved source and delivery

**Files:** Create `tests/scenarios/2026-12-18-issue-46-approved-source.md`. Use `.sp-bp/work/issue-46/source/` for raw readback and controls.

- [ ] Read [GZ Lite #30](https://github.com/tvproductions/gzlite/issues/30) with `gh issue view 30 --repo tvproductions/gzlite --json number,title,body,state,stateReason,updatedAt,url,closedByPullRequestsReferences`. Retain the exact response and the maintainer's release closeout comment. Resolve the baseline and approval blobs from the named GZ Lite source commit with `git show`. Verify the documented baseline SHA-256 and record both blob IDs. The local commit is sufficient to begin the trace. Record whether GitHub serves the exact source.
- [ ] Verify v0.23.0 release commit `30427c5581e51d98cb6811907b911dd8a189d034`, delivery ancestor `cb23ad8fce16260b7015ec45be5698d63b6c1bd2`, and the successful CI run `49153643610`. Record the scoped replay and the unrelated remaining link diagnostic.
- [ ] In a copy of the issue snapshot, change only the reproduction wording. Verify the changed snapshot digest and unchanged baseline and approval digests. Independently remove the approval and substitute a mismatched baseline revision. For each invalid control, require an unknown authority result with the specific missing or inconsistent input.
- [ ] Save the exact trace, relevant source references, controlled inputs, method and outcomes. For `BP-R018` acceptance, have a reviewer retrieve both exact documents at the named GZ Lite commit through an authorized source independently of the implementation checkout. Compare the two blob IDs and the baseline SHA-256 and retain the retrieval result. Keep `BP-R018` open if the reviewer cannot retrieve and verify both documents. Commit the observed evidence with timing and source reachability visible.

## Task 2 — Exercise native issue links and lifecycle

**Files:** Update `docs/superpowers-backplane/governance.md` and `skills/managing-superpowers-backlog/references/github-issue-contract.md` only where the behavior needs clarification. Create `tests/scenarios/2026-12-18-issue-46-native-issue-links.md`. Use `.sp-bp/work/issue-46/native/` for controlled inputs.

- [ ] Define replayable prompts and native snapshots for #30 as an ordinary existing issue and a synthetic capability with two distinct contributing outcomes. Include a tracked outcome with zero labels, the same outcome with two lifecycle labels, an approved bounded leaf with a ready label and clear blockers, and controls with a blocker or missing plan approval. Expected results are native-identity acceptance for #30, backlog acceptance for the capability, rejection for invalid labels, eligibility only for the bounded leaf with all gates met, and a scoped contribution for each child.
- [ ] Capture the baseline behaviors against shipped guidance in fresh evaluation contexts before editing. Retain the fixed inputs and score each response against the expected decisions. Clarify existing governance and the issue contract only where baseline observations show a gap. Preserve the existing lifecycle labels and native relationship authority.
- [ ] Rerun the same cases using the same inputs in fresh evaluation contexts with the resulting guidance. Require each response to match its expected decision, including each contribution's scope and the bounded leaf's eligibility. Save the replay materials and evaluation with the tracked scenario. Review exact bytes against `BP-R014` and commit the intended guidance and evidence.

## Task 3 — Exercise requirement and work identity

**Files:** Update the coverage and identity sections in `docs/superpowers-backplane/governance.md` where needed. Create `tests/scenarios/2026-12-18-issue-46-stable-identity.md`. Use `.sp-bp/work/issue-46/identity/` for fixture versions and evaluations.

- [ ] Prepare two synthetic requirements, `FIX-REQ-001` and `FIX-REQ-002`, revision 1, with retrievable source, approval and evidence. Present and retain actual maintainer decisions for a continuing change to `FIX-REQ-001` and a replacement of `FIX-REQ-002` by `FIX-REQ-003`. Bind each approval to the exact fixture proposal. Leave the real GZ Lite record at revision 1.
- [ ] Capture baseline behavior in fresh evaluation contexts before any guidance revision. Require the history to accept `FIX-REQ-001` revisions 1 and 2 under the same identity and require `FIX-REQ-003` to link to `FIX-REQ-002`. In each changed case, identify the exact earlier evidence by immutable reference, flag it for review, and retrieve it alongside the original approved requirement and approval. Move `FIX-WORK-001` to another parent and then change its target in successive work snapshots. Require identical work code, with the hierarchy and target changes independently visible.
- [ ] Run two independent negative controls. Introduce a separate obligation claiming `FIX-REQ-001` and require rejection as a duplicate identity. Introduce a replacement with an unresolved predecessor and require explicit detection of the dangling reference. Keep the valid two-revision history as the positive control.
- [ ] Clarify focused governance only where the baseline misses the contract. Rerun the same inputs in fresh evaluation contexts. Require every positive and negative control to produce its stated decision. Save the replay materials, exact observed responses and evaluation with the tracked scenario, then commit the reviewed task scope.

## Task 4 — Review and verify the candidate

- [ ] Obtain a fresh whole-change review. Require criterion-level evidence for approved-source authority, native links and stable identity. Check approved source bytes, ADR applicability, record ownership, the original evidence chain, and scope exclusions. Resolve relevant findings and repeat affected checks.
- [ ] Run `uv sync --locked --all-groups`, `uv lock --check`, `uv run --locked pre-commit run --all-files`, `node --test tests/opencode-adapter.test.mjs`, `git diff --check`, and `git diff --cached --check` from the verified candidate. Require the four hook checks and all nine adapter cases to pass. Keep hooks enabled for commits.
- [ ] Finish through the repository's approved branch workflow. Re-read the live issue and reconcile semantic drift. Record exact candidate, verification and review evidence separately from publication and integration. Require fresh integrated evidence and actual acceptance before completed closure.
