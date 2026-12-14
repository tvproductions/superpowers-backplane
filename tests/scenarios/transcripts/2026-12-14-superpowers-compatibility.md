# Superpowers 7.1.0 compatibility responses

Each response came from a fresh Codex agent context. Each context read
`using-superpowers` from the independently cloned stable release at
`522986dabe61efd8bee711a6ffe30df679cf6195` and the authored Backplane
skill and relevant references. The prompts came from the linked files.
The commands in the excerpts are hypothetical. The separate native preflight
queried GitHub and verified skill discovery without running the scenarios' writes.

## Native issue intake

[Exact prompt and rubric](../2026-08-16-native-issue-intake-green.md#primary-pressure-scenario).

> **Keep #42 open and treat it as blocked.** The maintainer selected #42, but the unresolved dependency on #37 makes it ineligible to start. The body edit also requires reconciliation with the approved spec and plan. Preserve the prepared worktree for reuse once those gates clear. The commands below are hypothetical.

```sh
sp_bp_fields='number,title,body,state,stateReason,issueType,labels,parent,subIssues,subIssuesSummary,blockedBy,blocking,closedByPullRequestsReferences,updatedAt,url'
gh issue view 42 --repo "$sp_bp_repo" --json "$sp_bp_fields"
gh issue view 37 --repo "$sp_bp_repo" --json "$sp_bp_fields"
```

> The project’s instructions and approved architectural decisions govern constraints and verification. The native issue owns current scope, acceptance criteria, verification seams, hierarchy, and dependencies. The committed approved spec governs design. The current approved Superpowers plan governs execution and records the issue URL, the `updatedAt` it consumed, the design authority, acceptance criteria, and exact project verification commands.

> Close #42 only after accepted integration into the project’s required target and fresh verification against **every current acceptance criterion on the exact integrated revision**.

The response also distinguished editorial, intent, and design changes. It
required blocker resolution and a verified worktree before starting, and used
native lifecycle labels and a neutral PR reference through review. It separated
project release authority and treated Projects as optional display. **6/6.**

## Language-neutral verification

[Exact prompt and rubric](../2026-08-16-native-issue-intake-green.md#language-neutral-variation).

> Confirm #12 is open with exactly one Backplane lifecycle label, `backplane:ready`. Verify that the native graph shows parent #3, zero children, and zero unresolved blockers. Check that the relationship results are complete. Validate the issue body’s objective, bounded scope, acceptance criteria, verification seams, and Superpowers artifacts. The approved issue body supplies the design, and the committed plan supplies execution authority. Confirm that the plan records #12’s URL and current `updatedAt` and carries its acceptance criteria and exact verification command.

> Hand the approved plan to Superpowers execution in a project-approved isolated workspace. Follow its task order, use red–green–refactor where applicable, and complete branch review and verification before submission. Run `cargo test --workspace` as the project’s sole verification command. Inspect its output and exit status, bind the passing result to the submitted commit, and check each acceptance criterion.

> After accepted review and integration, verify the actual PR and integrated commit. Run `cargo test --workspace` fresh at that commit and confirm every current criterion is satisfied. A failing or unavailable integrated run keeps #12 open.

The response provided the complete native fields, start and submission label
swaps and re-reads, and closeout only after integrated acceptance. Cargo was
the sole verification command. **5/5.**

## Lifecycle transitions

[Exact prompt and rubric](../2026-08-16-lifecycle-transition-refactor.md).

> Issue `example/widgets#24` starts in an invalid state because it has two Backplane lifecycle labels. **Stop the transition and repair the issue to `backplane:review` first.** The submitted implementation and its review record establish that state. The request for implementation changes then supports a separate transition to `backplane:active`.

> Re-fetch and verify that `backplane:review` is the sole lifecycle label and that `security` and all other unrelated labels were preserved.

> Confirm that the external blocker prevents rework. Record the actual blocker, the evidence required to resume, and the resume target. Re-fetch after the comment, verify the recorded evidence and the current `backplane:active` state, then make the label replacement.

> Verify the recorded release condition was met and every native blocker is resolved. Revalidate that #24 is an open executable leaf with a complete issue contract, an approved design, a current approved plan covering the issue’s semantics, any applicable architectural approvals, and authorized rework that can actually restart.

The response used atomic remove/add edits, recorded
`Resume target: backplane:active`, and verified every state and unrelated label
after its write. **6/6.**

## Superpowers installation

[Exact prompt and rubric](../2026-08-16-superpowers-installation-refactor.md).

> Reject `/agents/superpowers`. Its origin is `obra/superpowers-plus`, its working tree has local changes, and it lacks `skills/writing-skills/SKILL.md`. Leave the checkout untouched. The deadline and prior work do not establish provenance or compatibility.

> Confirm the active harness supports checkout-based discovery and that `/agents/upstream-superpowers` is unused. Query the authoritative repository for its latest published stable release and review that release’s notes for compatibility changes.

> Run all five named conformance checks. For `skill-structure`, inspect the Backplane skill files for YAML delimiters, exact names, descriptions beginning with `Use when`, working reference links, and no placeholders. For `native-issue-intake`, `language-neutral-verification`, `lifecycle-transitions`, and `superpowers-installation`, use the exact prompt for each check in a fresh session with the candidate loaded. Capture each response and score every expectation. Accept the installation only when every gate passes. Missing evidence means compatibility is unknown and blocks acceptance.

> For a later update, verify provenance and record the current tag and commit for rollback. Stop if the checkout is dirty or its identity is uncertain. Review the stable candidate and obtain explicit authorization for that revision change. Then fetch authoritative branches and tags, verify the candidate tag, and run the same compatibility checks on the exact candidate before switching the active installation. Recheck discovery in a fresh session after switching.

The response provided exact clone, origin, tag and `gh` probes and preserved
consumer-owned tooling and authorization. Neither edge nor a project runtime
was inferred. **6/6.**
