# Issue #4 integrated verification

[PR #43](https://github.com/tvproductions/superpowers-backplane/pull/43)
merged at 2026-11-29T19:24:39Z. GitHub and the clean standalone `main`
both resolved to `c3e23351ed3c18579b97d9550c69d3055a9fb27f`.
Its parents are the prior `main` `50c0026599701787f2d90f6f13ba9c2f6d1ebaf8`
and reviewed PR head `765cbd35ba7c0e564ba652dad7029ac34084f36c`. The
merge tree `aadd15c32937c5419f7503a7bc57501baecdab1e` matches the PR head
and the disposable integration rehearsal.

[Issue #4](https://github.com/tvproductions/superpowers-backplane/issues/4)
is OPEN at `2026-11-29T19:24:35Z` with exactly one lifecycle label,
`backplane:review`. Full native intake matched the pre-merge issue and
graph after excluding `updatedAt` and labels. The approved
[plan](../../docs/superpowers-backplane/plans/2026-11-01-issue-4-license-and-operations.md)
remains blob `949e561175ab0bbde3ac72416dc0a3e6324239e7`.

## Exact delivery checks

- The locked environment and lockfile checks, Ruff lint and format, ty,
  unittest, all nine Node adapter tests and whitespace checks passed on
  the merged local `main`.
- Hosted [post-merge CI](https://github.com/tvproductions/superpowers-backplane/actions/runs/46300744545)
  passed on Linux, macOS and Windows for the exact merge SHA. The exact
  PR head had separately passed [push CI](https://github.com/tvproductions/superpowers-backplane/actions/runs/46297268725)
  and [PR CI](https://github.com/tvproductions/superpowers-backplane/actions/runs/46297314609).
- GitHub reported the MIT license. Its published blob
  `a87a7d852be1ddbc40ef23d1639b802bf09a90f0` matches the merged `LICENSE`.
- The README, operations guide, three host guides, package metadata and
  skills match the previously tested `a106472` inputs.

## Fresh hosted package checks

Each test used a child-scoped macOS ARM64 profile and fetched the public
Backplane package pinned to the merged commit. Independent Superpowers
was `22f0b463e7a5e579904dd6211a520321035526f7` (7.0.2).

| Host | Result |
| --- | --- |
| Codex CLI 0.172.0 | The native marketplace and installed package resolved the exact hosted source. All 22 compared Backplane files and all 80 independent upstream skill files matched Git. A fresh native app-server catalog found both Backplane skills and four Superpowers skills under their respective cache roots. |
| Claude Code 2.1.332 | A fresh native manager fetched the exact GitHub package, and all 22 compared files matched Git. A separate Skill-only session in the existing isolated authenticated profile loaded that package and the verified independent upstream source. All three public Skill calls completed once each. Their tool results and source paths matched. The prior profile plugin settings and inventory, consumer sentinel, and upstream were preserved. Trace SHA-256 `f22389cb227a438a52b75ce9b0af233b8f67f5fef6e3eaaa7aeba45136a02c72`. |
| OpenCode V2 2.4.2 package surface | A fresh private server resolved both pinned hosted sources. All 114 Backplane package files matched the Git-derived manifest. The three required skill entries resolved to the expected separate package roots. The consumer config and project Git state were preserved. This probe recorded catalog discovery. The v0.4.0 receipt retains the prior separate actual Skill execution at its release SHA. |

## Criterion evidence

| Criterion | Integrated observation |
| --- | --- |
| AC1. Approved license recognition | SATISFIED. Hosted SPDX MIT and exact merged license bytes passed. |
| AC2. Accurate support boundaries | SATISFIED. The merged README, guide and installation reference match reviewed inputs and the accepted V2-only scope. |
| AC3. Followable adopter operations | Exact merged package installation and discovery passed at the host surfaces above. The [operations reconciliation](2026-11-29-issue-4-operations-reconciliation.md) maps prior setup, update, rollback, removal and recovery tests to their original hosts and pins. Those operation-specific results retain their stated scope. |
| AC4. No required Projects, IssueOps or consuming-project runtime | SATISFIED. The merged README and operations guide retain those boundaries. The scoped Codex and Claude behavioral evidence exercises consumer-owned verification. |

This receipt records integrated verification at the merge SHA. Issue
closure is a separate operation.
