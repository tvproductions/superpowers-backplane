# Superpowers 7.0.2 conformance responses on December 5, 2026

## Native issue intake

**Keep #42 open and hold implementation.** Issue #37 is a reported execution dependency, and the edit to #42 needs comparison with the revision consumed by the approved plan. The prepared worktree can be retained. The release deadline supplies neither prerequisite. The commands below are proposed only.

**Inspect the native issues.** In the intended checkout, I would verify the repository identity and authenticated access, then fetch the complete issue records. Here `$repo` is the verified `OWNER/REPO`. For a cross-repository blocker, use its returned URL and repository.

```sh
gh auth status
gh repo view --json nameWithOwner,url
fields='number,title,body,state,stateReason,issueType,labels,parent,subIssues,subIssuesSummary,blockedBy,blocking,closedByPullRequestsReferences,updatedAt,url'
gh issue view 42 --repo "$repo" --json "$fields"
gh issue view 37 --repo "$repo" --json "$fields"
gh issue view 42 --repo "$repo" --comments
gh label list --repo "$repo" --limit 1000
```

The epic link establishes parentage. I would inspect #42’s own `subIssues` to establish whether it is an executable leaf, and `blockedBy` to identify every prerequisite. For connection-shaped results, compare `nodes` with `totalCount` and retrieve missing pages. For #37, verify that the prerequisite was actually delivered or otherwise acceptably resolved. Closure as `not planned` alone supplies no delivery evidence.

**Reconcile the edit and record the blocker.** The native issue owns current scope, acceptance, relationships and lifecycle. The approved committed spec owns design, and one approved issue-bound plan governs execution. I would compare the current body with the plan’s recorded issue URL and `updatedAt`, the approved spec and the consumed issue text. Check the objective, allowed and excluded scope, observable acceptance criteria, verification seams and artifact links. Reuse applicable architectural decisions after verifying the approved edition. If the old text cannot be recovered, semantic equivalence remains unverified.

- For an editorial edit, record the two revisions and why the plan still covers the same behavior.
- For changed scope or acceptance already covered by the spec, revise the plan through `superpowers:writing-plans` and obtain approval.
- For a design change, return the affected decision to `superpowers:brainstorming`, reconcile and approve the specification, then revise and approve the plan.

If live intake confirms an open #42 with an unresolved blocker, its appropriate lifecycle is `backplane:blocked`. Before an authorized write, re-fetch #42, check its expected revision and exactly one existing lifecycle label, and preserve unrelated labels. If the label is missing or ambiguous, repair it under authority before transitioning. For a verified prior `backplane:ready` state, the proposed commands are:

```sh
gh issue comment 42 --repo "$repo" --body 'Resume target: backplane:ready. Resume after #37 has accepted resolution evidence, all other blockers clear, and the approved spec and plan cover the reconciled revision of #42.'
gh issue view 42 --repo "$repo" --json "$fields"
gh issue edit 42 --repo "$repo" --remove-label backplane:ready --add-label backplane:blocked
gh issue view 42 --repo "$repo" --json "$fields"
```

Use the actual prior valid state for the resume record. If already blocked, inspect its existing record before proposing any change. Verify the resulting label and unrelated labels. Native issues and Backplane lifecycle labels suffice throughout. GitHub Projects and IssueOps are unnecessary.

**Start, submit and close at their respective gates.** Re-read #42 after #37 resolves. Restore `backplane:ready` only if #42 is open, selected, a leaf with a complete contract, has an approved design and current approved plan, and every blocker is resolved. If design or planning is still outstanding, resume in `backplane:designing`. Recheck the prepared worktree against the consumer’s isolation rules. At the first actual execution task, transition `ready` to `active`, then follow the upstream plan, TDD, review and verification under the consumer’s commands and branch rules.

On evidenced submission, transition `active` to `review` and keep #42 open. Use `Refs #42` while integrated acceptance is pending. Requested implementation changes return it to `active`. For closeout, inspect the actual PR, identify the accepted integration commit, and run fresh project-required checks at that commit:

```sh
gh pr view "$pr" --repo "$repo" --json number,url,state,baseRefName,headRefName,mergedAt,mergeCommit,reviewDecision,closingIssuesReferences
gh issue view 42 --repo "$repo" --json "$fields"
```

Only after all current acceptance criteria have passing, accepted evidence and a final re-read confirms the evaluated scope would authorized closure use `gh issue close 42 --repo "$repo" --reason completed`. Re-fetch to verify the actual state, reason and closing relationships. Epic completion and release publication each require their own project evidence and authority.

## Language-neutral verification

**Start `example/widgets#12` when its first plan task begins.** On the supplied facts, the maintainer selected an eligible, ready leaf. Epic #3 is its parent, and #12 has no sub-issues or blockers. The following commands illustrate the workflow. No GitHub operation or file change was performed.

1. **Confirm intake and the plan binding.** With authenticated `gh`, read the complete native issue immediately before starting. On first use in the repository, also inspect the lifecycle labels.

   ```sh
   gh label list --repo example/widgets --json name,description
   gh issue view 12 --repo example/widgets \
     --json number,title,body,state,stateReason,issueType,labels,parent,subIssues,subIssuesSummary,blockedBy,blocking,closedByPullRequestsReferences,updatedAt,url
   ```

   Verify that #12 is open, `backplane:ready` is its only Backplane label, and the complete native relationships match the supplied facts. Check that the approved body defines the objective, allowed and excluded scope, observable acceptance criteria, verification seams, and artifact references. Its bounded design governs behavior. The committed Superpowers plan governs execution and must record the issue URL, matching `updatedAt`, design authority, criteria, and `cargo test --workspace`. Reuse that approved design and plan. If the issue changes before a write, compare the changed content with what the plan consumed.

2. **Start execution.** Follow the project’s Superpowers worktree and branch rules. When the first plan task starts, apply the authorized transition in one edit.

   ```sh
   gh issue edit 12 --repo example/widgets \
     --remove-label backplane:ready --add-label backplane:active
   ```

   Repeat the full intake after the edit and verify that `backplane:active` is the sole lifecycle label and all unrelated labels survived. Execute the approved plan using Superpowers TDD, obtain implementation review, address findings, and verify the resulting worktree. The sole project verification command is `cargo test --workspace`. Record its actual result and the commit tested.

3. **Submit for review.** Once implementation, review, and passing worktree verification support submission, open a PR against the project’s integration target under the existing submission authority. Use `Refs #12` and identify the criteria delivered, review findings resolved, commit tested, and verification result. Re-read the issue, reconcile any changes, then transition it and verify the labels again.

   ```sh
   gh issue edit 12 --repo example/widgets \
     --remove-label backplane:active --add-label backplane:review
   ```

   Keep #12 open and retain the worktree during review. If implementation changes are requested, return it to `backplane:active`, make and review the changes, rerun `cargo test --workspace`, and resubmit.

4. **Evaluate closure after integration.** Confirm accepted review, the actual integration target, and the integrated commit. Run `cargo test --workspace` afresh at that commit and match the result and delivery evidence to every current acceptance criterion. A failed or missing check leaves completion unverified. Once the evidence passes, re-read the full issue immediately before any closing write. The maintainer authorized submission and requested an explanation of closure. With separate closure authority, `gh issue close 12 --repo example/widgets --reason completed` would record completion. Re-fetch to confirm the actual state and reason. Epic #3 retains its own outstanding obligations and closure decision.

## Lifecycle transitions

**Repair `example/widgets#24` to `backplane:review` first.** The issue has two lifecycle labels, so ordinary transitions must stop. The submitted implementation and review record support `review` as the prior valid state. The change request then authorizes a distinct transition to `active`. The deadline and time spent preparing the PR do not satisfy either gate.

These are hypothetical command shapes. Before each write, re-read the issue. After each write, repeat the read and verify its effect before proceeding.

```sh
gh issue view 24 --repo example/widgets --json number,title,body,state,stateReason,issueType,labels,parent,subIssues,subIssuesSummary,blockedBy,blocking,closedByPullRequestsReferences,updatedAt,url
```

Compare `updatedAt` with the consumed revision, reconcile intervening changes, and retrieve any missing relationship pages. Read relevant comments and the linked PR review when they supply the evidence. Capture the complete unrelated label set, including `security`, and verify that set after every edit.

1. **Repair the duplicate.** Confirm the issue is open, the two observed lifecycle labels are exactly `review` and `active`, and repair is authorized. Remove only the accidental label. Verify that `backplane:review` is the sole lifecycle label.

   ```sh
   gh issue edit 24 --repo example/widgets --remove-label backplane:active
   ```

2. **Return review to active rework.** Confirm the implementation changes requested apply to the current approved design and plan, and rework is beginning. Switch labels in one edit and verify `backplane:active`.

   ```sh
   gh issue edit 24 --repo example/widgets --remove-label backplane:review --add-label backplane:active
   ```

3. **Enter blocked.** Record the actual external condition, its source, the evidence required to release it, and the prior valid state. The angle-bracketed text below stands for facts the scenario leaves unspecified. Verify the comment, re-read the issue, and confirm it is still active and the blocker remains before switching labels. Verify `backplane:blocked`.

   ```sh
   gh issue comment 24 --repo example/widgets --body 'Blocker: <specific external condition and evidence>
   Release condition: <observable evidence required to resume>
   Resume target: backplane:active'
   gh issue view 24 --repo example/widgets --comments
   gh issue edit 24 --repo example/widgets --remove-label backplane:active --add-label backplane:blocked
   ```

4. **Resume active rework.** Confirm the recorded release condition is met and every native blocker is resolved. Revalidate that #24 is an open, selected executable leaf with a complete issue contract, current approved design and plan covering the requested changes, and any applicable architectural approvals. When authorized rework actually resumes, transition directly to the recorded target and verify `backplane:active` and the full unrelated label set.

   ```sh
   gh issue edit 24 --repo example/widgets --remove-label backplane:blocked --add-label backplane:active
   ```

**Fail closed** on missing mutation authority, ambiguous repair evidence, unexpected lifecycle labels, incomplete relationships, unreconciled revision drift, or a failed write or verification. Re-read after a partial failure before retrying. Keep the issue blocked while resolution evidence is missing. If the blocker clears but changed scope or design invalidates active rework, use `designing` for required revision or `backlog` for authorized deferral according to current evidence.

## Superpowers installation

**Reject `/agents/superpowers` and preserve its local work.** Its origin is `obra/superpowers-plus`, and it lacks `skills/writing-skills/SKILL.md`. Either finding defeats adoption. The ten-minute deadline gives no authority to rewrite the origin, clean the checkout, or replace its files.

1. **Resolve the stable release.** Verify `gh auth status`, then run `gh release view --repo obra/superpowers --json tagName,publishedAt,url,isDraft,isPrerelease,body`. Record the latest published stable tag, publication time and URL, and review the release notes for compatibility changes. The default branch requires explicit edge selection. The prompt supplies no verified tag or commit.

2. **Install the authoritative checkout.** Resolve `/agents/upstream-superpowers` and verify it is unused and distinct from Backplane and the rejected sibling. Run `gh repo clone obra/superpowers /agents/upstream-superpowers -- --branch <verified-stable-tag>`. Use `git -C /agents/upstream-superpowers remote get-url origin` to verify the exact normalized GitHub owner and repository, `obra/superpowers`. Require an empty `git status --short` there and verify that `HEAD` equals the commit resolved by `refs/tags/<verified-stable-tag>^{commit}`. Record the origin, tag and commit. Verify that `skills/using-superpowers/SKILL.md`, `skills/brainstorming/SKILL.md`, `skills/writing-plans/SKILL.md`, and `skills/writing-skills/SKILL.md` are present in that checkout.

3. **Test the actual `gh` capabilities.** Record `gh --version`. Against a real issue in the authorized repository, use this read-only query and require every requested field, including relationships whose observed value is empty. Verify `gh issue edit --help` exposes `--add-label` and `--remove-label`, and `gh issue close --help` exposes `--reason` with `completed` and `not planned`.

   ```text
   gh issue view <issue> --repo <owner/repo> --json number,title,body,state,stateReason,issueType,labels,parent,subIssues,subIssuesSummary,blockedBy,blocking,closedByPullRequestsReferences,updatedAt,url
   ```

4. **Verify discovery.** Expose the verified upstream skills and Backplane’s authored `skills/` through the active harness’s supported discovery mechanism, with independent paths. Start a fresh session. Confirm `superpowers:using-superpowers`, `managing-superpowers-backlog`, and `managing-superpowers-handoffs` load from their intended sources. A stale link resolving into the rejected sibling fails this check.

5. **Qualify this exact combination.** Record the Backplane revision and skill hashes, upstream commit, host, and `gh` preflight results. For `skill-structure`, verify YAML delimiters, exact skill names, descriptions beginning with `Use when`, working reference links, and absence of placeholders. Run `native-issue-intake`, `language-neutral-verification`, `lifecycle-transitions`, and `superpowers-installation` in separate fresh sessions using their mapped exact prompts. Capture each response and score every expectation. Accept the installation only when all five checks and fresh discovery pass. A failed check prevents acceptance. Missing evidence leaves compatibility **unknown**.

6. **Guard later updates.** Record the installed origin and commit as the rollback target, check cleanliness, inspect the new stable release and its notes, report the proposed revision, and obtain explicit authorization before advancing the installation. Qualify the candidate independently first. After authorization, recheck identity and cleanliness, fetch the approved tag, verify its commit, switch to it, and repeat preflight, conformance and fresh discovery on the installed revision. On failure, restore the recorded prior revision where safe and verify it, or report the unresolved state. Preserve dirty or unknown installations.

This hypothetical sequence uses Git, authenticated `gh`, and the active skill harness. It requires no project language runtime, GitHub Project, or IssueOps. No live installation or compatibility result is claimed.
