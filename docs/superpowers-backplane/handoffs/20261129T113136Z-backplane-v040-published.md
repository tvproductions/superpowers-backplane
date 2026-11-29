# Session handoff

- Format: `superpowers-backplane-handoff/v1`
- Creation time: VERIFIED — 2026-11-29T11:31:36Z. Evidence: UTC clock immediately before exclusive creation.
- Repository identity: VERIFIED — Standalone `tvproductions/superpowers-backplane` at the canonical Git root. Evidence: `git rev-parse --show-toplevel` and configured HTTPS origin.
- Branch: VERIFIED — `main` tracks `origin/main`. Evidence: fetch, live remote ref, and clean status before creation.
- HEAD: VERIFIED — `2dbcf70b20ac197c1024709de9d2b22c18039a98` is the publication receipt commit on both branches before this handoff. Evidence: local and remote Git readback and [receipt CI](https://github.com/tvproductions/superpowers-backplane/actions/runs/46256960053).
- Incoming purpose: VERIFIED — Resume from the completed v0.4.0 publication and reconcile remaining adoption work before choosing another item. Evidence: operator-requested fresh handoff and Git sync.
- Work item: VERIFIED — [#12](https://github.com/tvproductions/superpowers-backplane/issues/12) is closed completed without a lifecycle label, revision `2026-11-28T20:28:44Z`. Evidence: fresh native issue intake.
- Specification: VERIFIED — [Adoption contract](../../superpowers/specs/2026-09-19-v0.1-adoption-installation-contract-design.md) blob `a790d953691d178f711757e9164afb60932eb65a` and [host rescope](../../superpowers/specs/2026-09-19-host-installation-leaf-rescoping-design.md) blob `e1e42d0b89bf950b988b05097dd011c6490aefe6`. Evidence: tracked Git objects and accepted #12 assessment.
- Plan: VERIFIED — [V2 integrated acceptance](../plans/2026-11-28-issue-12-opencode-v2-integrated-acceptance.md) blob `9108806d19027b636c71c74399a78a46800a61d7`. [Release scope](../releases/2026-11-28-v0.4.0.md) blob `6093bfaa3aab81996eda3b966ac0582972bcdd50`. Evidence: tracked Git objects and the identified acceptance and publication records.
- Superpowers derivation provenance: VERIFIED — Fresh Codex app-server discovery exposed the repository-local independent v7.0.1 checkout at `2ce8aa15d05bd57213e6f746f953aafb7ded7a8b`. Its `.agents/superpowers/skills/<name>/SKILL.md` entries resolved for `using-superpowers` (`069d578445805a28b8dacbf70cdf045e1673def0`), `brainstorming` (`7f5eef02f894c4f24cea313660c0465ce9c084ed`), `writing-plans` (`4cf0275d88d67aa4ef09f4bbca9970ed6ff74a00`), `executing-plans` (`ac77129d7c695734105004b6da10169de8d13df3`), and `verification-before-completion` (`7d45333cc4a49c57a80df6c1fe2fa777a207afbc`). Evidence: native `skills/list`, file readback, Git blobs, and the [current stable upstream installation guide](https://github.com/obra/superpowers/blob/v7.0.2/README.md#codex-cli).
- Predecessors: VERIFIED — [#12 closeout and release continuation](20261128T204014Z-issue-12-closed-v040-continuation.md), tracked blob `b94584d16e9416273bbafcc3b2c35b7945a13f3a`, carries forward its integrated acceptance lineage. Evidence: contained predecessor path and Git blob.
- Storage location: VERIFIED — `docs/superpowers-backplane/handoffs/20261129T113136Z-backplane-v040-published.md`. Evidence: canonical project-owned handoff directory and exclusive creation.

## Incoming purpose

VERIFIED — Carry the completed OpenCode V2 release and the remaining adoption obligations into the next session. Evidence: operator direction and [publication receipt](../../../tests/scenarios/2026-11-29-v0.4.0-publication.md).

## Authority anchors

VERIFIED — The accepted [#12 assessment](../../../tests/scenarios/2026-11-28-issue-12-opencode-v2-acceptance.md), [closeout](../../../tests/scenarios/2026-11-28-issue-12-closeout.json), and [release scope](../releases/2026-11-28-v0.4.0.md) bind the delivered scope. Evidence: [PR #42](https://github.com/tvproductions/superpowers-backplane/pull/42), the tracked acceptance plan, and current native readback.

## Verified current state

VERIFIED — [v0.4.0](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.4.0) is the latest stable release. The annotated tag resolves to `0963ecd460cce3219bbb7100bab9c068025871b6`. The tagged archive matched all 632 source entries, exact-source CI passed on Linux, macOS, and Windows, and the native OpenCode 2.4.2 package matched 111 files and completed all three Skill calls with independent Superpowers 7.0.2. Evidence: live release and peeled tag readback, [release CI](https://github.com/tvproductions/superpowers-backplane/actions/runs/46254831282), and the [publication receipt](../../../tests/scenarios/2026-11-29-v0.4.0-publication.md).

## Live implementation thread

VERIFIED — Release work is complete and the operator has selected no next issue. Evidence: published artifact readback and the current handoff-only request.

## Corrections to durable artifacts

VERIFIED — The predecessor's pending candidate verification and publication are resolved. Its Windows OpenCode 2.1.4 acceptance and the release's macOS OpenCode 2.4.2 verification retain their separate source and host identities. Evidence: accepted #12 assessment and publication receipt.

## Decisions and provenance

VERIFIED — The operator authorized the bounded v0.4.0 publication and later the handoff and ordinary Git sync. The receipt was committed after the tagged source. Evidence: operator direction, annotated tag, and receipt commit.

## Negative results

VERIFIED — Free-model quota refusals and failed isolated sign-in attempts blocked the first Skill probe. A later device sign-in connected, and the first authenticated probe still resolved ancestor skills. The successful repeat bound the child `PWD` and working directory to the fixture and checked both tool and response paths. Evidence: observed OpenCode diagnostics and the [publication receipt](../../../tests/scenarios/2026-11-29-v0.4.0-publication.md). Authentication URLs, codes, and raw traces are omitted.

## Deferred obligations

VERIFIED — [#1](https://github.com/tvproductions/superpowers-backplane/issues/1) remains open with 14 of 17 children complete. [#4](https://github.com/tvproductions/superpowers-backplane/issues/4) is open in backlog at revision `2026-11-01T22:00:15Z` and is the only open native blocker of pilot [#6](https://github.com/tvproductions/superpowers-backplane/issues/6). Evidence: fresh intake of the four issues and their native graph.

## Risks and unknowns

UNVERIFIED — Isolated native authentication and skill discovery on a future host. Required probe: verify that host's executable, profile ownership, model availability, and installed paths when a selected task needs native verification.

## Proposed next steps

1. INFERRED — Reconcile the handoff commit's arrival, the release tag, and the current native graph before choosing work. Evidence and reasoning: publication and receipt use distinct commits, and issues may change after this observation.
2. INFERRED — If the operator selects #4, reconcile its issue and approved artifacts before applying the existing readiness gate. Evidence and reasoning: live #4 is in backlog and its outcome gates the pilot.

## Suggested skills

VERIFIED — Fresh Codex discovery exposed `superpowers:using-superpowers`, `superpowers:verification-before-completion`, `superpowers-backplane:managing-superpowers-handoffs`, and `superpowers-backplane:managing-superpowers-backlog`. Evidence: native `skills/list` and readback.

## Resume instruction

Invoke `superpowers-backplane:managing-superpowers-handoffs` RESUME against `docs/superpowers-backplane/handoffs/20261129T113136Z-backplane-v040-published.md` before selecting a next action.
