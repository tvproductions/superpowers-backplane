# Dependency refresh on December 5, 2026

Local macOS maintenance on standalone `tvproductions/superpowers-backplane`,
based on `main` at `720c0d631ac4d32af1054c9f583021b94994e434`. The starting
worktree was clean. The source-policy comparison is in the
[release-policy record](../../docs/release-policy.md#source-review-on-december-5-2026).

## Selections

| Surface | Previous | Verified selection |
| --- | --- | --- |
| Managed CPython | 3.14.10 | 3.14.10, latest patch in the approved family. Python.org lists 3.15.2 in the newer family. [Release index](https://www.python.org/downloads/) |
| uv development tool, resolver and CI | 0.13.10 | [0.13.13](https://github.com/astral-sh/uv/releases/tag/0.13.13). The compatibility floor is `>=0.13.5`. |
| ty | 0.0.113 | [1.2.0](https://github.com/astral-sh/ty/releases/tag/1.2.0). Reviewed the stable family's inference and diagnostics changes, then ran the existing full check. [1.0 release notes](https://github.com/astral-sh/ty/releases/tag/1.0.0) |
| coverage | 7.17.5 | [7.18.0](https://pypi.org/project/coverage/7.18.0/), exercised against the existing guide fixture |
| setup-uv action | v10.4.0 | [v10.4.2](https://github.com/astral-sh/setup-uv/commit/36300bab3f61b84e19f32b6bd26b7897f3c7e951), pinned by full SHA |
| checkout action | v7.0.1 | [v7.0.1](https://github.com/actions/checkout/commit/3d3c42e5aac5ba805825da76410c181273ba90b1), verified against stable |
| Superpowers | Local v7.0.1, project v7.0.2 | Both select [v7.0.2](https://github.com/obra/superpowers/commit/22f0b463e7a5e579904dd6211a520321035526f7), the latest stable release |
| gz-skills | Project v0.15.0, local Backplane Codex and Claude installs v0.8.3 | [v0.15.1](https://github.com/tvproductions/gz-skills/commit/217ae5eca2817b21c7668093929c9848b5ec60d8). Claude's [marketplace index](https://github.com/tvproductions/gz-skills/commit/75372b73f8c8aaf840310755984b8b8c525e2a91) selects that release. |

Ruff 0.17.6, pre-commit 4.7.0, Bandit 1.9.4, Cohesion 1.2.0, Cosmic Ray 8.9.0,
interrogate 1.7.0, Lizard 1.26.1, pip-audit 2.10.1 and Vulture 2.16 matched
PyPI. The resolver also advanced cyclonedx-python-lib 11.13.0 → 11.14.0,
filelock 4.3.2 → 4.3.3, idna 3.20 → 3.21, python-discovery 1.9.8 → 1.9.10,
SQLAlchemy 2.1.9 → 2.1.10 and virtualenv 21.15.14 → 21.16.0. All 71
registry versions in the final lock matched their current PyPI releases.
Backplane ships zero JavaScript runtime dependencies. Its host tools, Git
and gh are operator installations. The project hooks invoke locked tools.

## Superpowers and plugin compatibility

The development checkout was clean and independently rooted, with the exact
upstream origin and rollback commit `2ce8aa15d05bd57213e6f746f953aafb7ded7a8b`.
An independently fetched stable candidate and the final installed checkout
have tree `8fddc972a73e9af7501442df0e638d8e29842b6b`. The release revises
brainstorming, harness bootstrap and helper guards. gh 2.106.1 authenticated,
returned all 15 native issue fields on #45, and exposed the required label
and closure flags.

| Compatibility check | Observed result |
| --- | --- |
| Skill structure | Both Backplane entry points passed name, description and reference checks. The entry-point placeholder scan was clear. |
| Native issue intake | 6/6. Full graph, blocked and edited issue, layered authority, native lifecycle, consumer gates and integrated closure. |
| Language-neutral verification | 5/5. Workspace Cargo command, consumer runtime, native revision binding, upstream execution and verified integrated closure. |
| Lifecycle transitions | 6/6. Invalid cardinality, preservation of security label, repair then rework, recorded resume target, revalidation and verified swaps. |
| Superpowers installation | 6/6. Reject unsafe sibling, unused authoritative destination, stable default, complete preflight and discovery, guarded future updates and language neutrality. |

Four fresh Codex agent contexts used the exact scenario prompts, candidate
upstream skill and authored Backplane sources. Their
[captured answers](transcripts/2026-12-05-superpowers-compatibility.md) supply
the behavioral evidence. The backlog and handoff skill SHA-256 values are
`21cf2ac4a6a7f4cb85fdffcd68afc7741acca608475fbe0636ead4f9786fe3de` and
`4096231257651ac934c2d8490b372ee8e660c92868e19a1cdfa88e5626047491`.
Fresh Codex app servers resolved the four required upstream entry points
and both authored skills in the isolated candidate and actual project.

Codex 0.174.0 and Claude Code 2.1.337 installed the project-selected gz-skills
release through their native managers. The Codex installer used a child config
for enablement and the native shared cache. Claude's project-scoped update
reported 0.8.3 → 0.15.1. OpenCode 2.2.0 loaded both exact plugin revisions
in private servers for an isolated profile and the actual project. The first
OpenCode probe filtered display names. Reading native skill IDs confirmed all
21 workflows. All three project hosts exposed 21 gz-skills workflows, and
all 51 installed skill resources in each matched the release's Git blobs.

## Local engineering verification

| Acceptance rows | Evidence |
| --- | --- |
| A01, A04–A06 | Verified standalone root, managed CPython 3.14.10 and project-local tool executables. Inspected uv, Ruff and ty configuration locations and override names. Ruff resolved the root pyproject and ty checked its full Python scope for 3.14 on macOS. |
| A07, A10, A17 | Bootstrapped the selected uv through `uv tool run --from uv==0.13.13`. A second `uv lock --upgrade` produced the same lock bytes. `uv sync --locked --all-groups` and `uv lock --check` passed. The dev and hygiene groups retained their roles. |
| A08 | `uv run --locked pre-commit run --all-files` passed Ruff lint, Ruff format, ty and unittest. Direct unittest discovery passed all five tests. All nine Node adapter tests passed. Local npm packaging and import of the extracted adapter passed. |
| A09 | `git hook run pre-commit` passed all four checks with the candidate staged in a disposable index. The normal index remained empty. Hosted Linux, macOS and Windows execution for these local edits remains pending publication. |
| A18 | Hashed all-group export and pip-audit checked 71 packages, zero skipped and zero known vulnerabilities. The synced environment's outdated list was empty. Coverage 7.18.0 ran 11 retained tests against hash-verified fixture sources whose two helper ASTs matched the current guide. All 42 statements and 14 branches were covered. |
| A02, A03, A11–A16 | The tooling project remains non-distributable, with public package resolution, no workspace members, Python runtime API, build backend or embedded Python deployment. The [existing applicability decisions](2026-11-07-strict-astral-full-verification.md) still apply. |

The Python code and tested interpreter patch retain their prior semantics.
Existing mutation and cognitive results retain their original source identities.
Backplane's product version remains 0.4.0.
