# Dependency refresh on December 19, 2026

The maintainer requested a dependency update on the clean standalone macOS
checkout of `tvproductions/superpowers-backplane`, `main` at
`4dc6c4eba4fc8b2430fa8af8ecf20d1cc64e9f36`. See the
[GZ Lite policy review](../../docs/release-policy.md#source-review-on-december-19-2026).

## Selections

| Surface | Decision | Evidence |
| --- | --- | --- |
| CPython | Retain managed 3.14.11 and `>=3.14,<3.15`. The newest stable family is 3.15, with patch 3.15.3. | [Python release index](https://www.python.org/downloads/) |
| uv | Advance resolver, dev and CI from 0.13.15 to 0.14.0. Keep the verified `>=0.13.5` floor. | [uv release](https://github.com/astral-sh/uv/releases/tag/0.14.0) |
| Ruff | Advance 0.17.7 to 0.17.8. Retain stable `py314` lint and format settings. | [Ruff release](https://github.com/astral-sh/ruff/releases/tag/0.17.8) |
| ty | Advance 1.4.0 to 1.5.0. Existing settings and diagnostics pass. | [ty release](https://github.com/astral-sh/ty/releases/tag/1.5.0) |
| Lizard | Advance 1.26.1 to 1.26.2 and remeasure the live Python scope. | [PyPI release](https://pypi.org/project/lizard/1.26.2/) |
| CI actions | Retain checkout `v7.0.1` at `3d3c42e5aac5ba805825da76410c181273ba90b1` and setup-uv `v10.4.2` at `36300bab3f61b84e19f32b6bd26b7897f3c7e951`. Both remain current stable releases. | [Checkout](https://github.com/actions/checkout/releases/tag/v7.0.1) · [setup-uv](https://github.com/astral-sh/setup-uv/releases/tag/v10.4.2) |
| Superpowers | Retain stable `v7.1.0`, `522986dabe61efd8bee711a6ffe30df679cf6195`. Git confirmed the clean independent checkout and official tag resolve to the same commit. | [Superpowers release](https://github.com/obra/superpowers/releases/tag/v7.1.0) |
| gz-skills | Retain `v0.16.3`, `d61f9805e63b261508f5507802e07bb3b18d658b`, in all three repository declarations. Claude's immutable marketplace index also selects that release. | [gz-skills release](https://github.com/tvproductions/gz-skills/releases/tag/v0.16.3) · [Claude index](https://github.com/tvproductions/gz-skills/blob/48c49e40ed894ca0e781d2ab8b5b8e9a62cf5c0b/.claude-plugin/marketplace.json) |

PyPI confirmed the existing direct pins for pre-commit 4.7.0, Bandit 1.9.4,
Cohesion 1.2.0, Cosmic Ray 8.9.0, coverage 7.18.0, interrogate 1.7.0,
pip-audit 2.10.1, and Vulture 2.16. The uv resolver advanced nine transitive
packages as part of the same lock refresh.

| Package | Previous → selected |
| --- | --- |
| filelock | 4.5.3 → 4.7.0 |
| markdown-it-py | 4.3.0 → 4.4.0 |
| multidict | 7.2.1 → 7.3.0 |
| platformdirs | 4.14.10 → 4.16.0 |
| pyparsing | 3.3.3 → 3.3.4 |
| python-discovery | 1.9.12 → 1.9.15 |
| PyYAML | 6.0.4 → 6.0.5 |
| urllib3 | 2.8.0 → 2.8.1 |
| virtualenv | 21.17.5 → 21.19.0 |

The JavaScript adapter has no npm dependencies. Backplane uses the operator's
Node, npm, Git, gh and host binaries. There is no adopted starter bundle,
container base or secondary package lock. Backplane's published product version
is [v0.4.0](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.4.0).

## Verification

| Acceptance rows | Observation |
| --- | --- |
| A01, A04 | Verified the standalone Git root, clean starting tree, candidate scope, and effective configuration. Ruff resolved the root `pyproject.toml` with preview disabled. ty used Darwin and Python 3.14. No relevant uv, Ruff, ty or Python environment overrides were present at entry. The current `Path.copy` API offers no benefit to this tooling-only diff. [Python 3.14 pathlib](https://docs.python.org/3.14/library/pathlib.html#pathlib.Path.copy) |
| A05 | Root `.venv` remains on the verified Astral December 8 build of CPython 3.14.11. The new uv catalog provisioned the December 15 build into an isolated profile. Its macOS arm64 archive independently matched published SHA-256 `31560ea435133f1f81691492e56a84471e618ce242a835eb87e24c79c57c993c`, and its launcher matched the installed launcher byte for byte. The release also lists Linux and Windows binaries. [Prior root provenance](2026-12-14-dependency-refresh.md#engineering-acceptance-evidence) · [Astral December 15 artifacts](https://github.com/astral-sh/python-build-standalone/releases/tag/20261215) |
| A06, A07, A10, A17 | uv 0.14.0 performed resolution. A second `uv lock --upgrade` reproduced lock blob `827d21348a683dd088a51dd064ba8210d2773e77`. `uv lock --check` passed on 0.14.0 and at the 0.13.5 floor. Exact all-group sync succeeded in the root `.venv` and a clean macOS environment. This exercises uv 0.14's default platform certificate store, cache behavior and enforced distribution sizes with the project's PyPI lock. |
| A08 | Ruff lint and format, ty, all five unittest checks, all nine Node adapter tests and whitespace checks passed. The clean Astral environment also passed the four configured pre-commit checks. `npm pack` included both skills and the adapter imported from the unpacked archive. |
| A09 | The existing generated Git pre-commit hook referenced the checkout's former path. The backup is retained with the execution records, and the project-managed pre-commit reinstalled the hook for the current `.venv`. `git hook run pre-commit` passed all four checks against the candidate in a disposable index. Hosted CI was pending at the time of local verification. |
| A18 | The hashed all-group audit checked 71 packages with zero skips and no known advisories. `uv pip list --outdated` returned an empty list, and `uv pip check` passed. Locked virtualenv created a separate environment using the verified December 15 interpreter. Lizard analyzed all five test functions and both guide helpers from nine current Python blocks. Maximum cyclomatic complexity was 10, highest per-file mean was 8.0, and overall mean was 4.6, all within the ceiling of 20. The prior guide behavior, coverage, mutation, and cognitive records retain their original scope. |
| A02, A03, A11–A16 | The [existing applicability decisions](2026-11-07-strict-astral-full-verification.md#current-a01a18-acceptance) still apply. Backplane has no runtime Python distribution, build backend, workspace members, private dependency source, installed Python API or Python deployment. |

Isolated Codex 0.179.0 and Claude Code 2.1.353 installed gz-skills v0.16.3 with
51 skill resources matching the tagged Git tree across all 21 skills. A fresh
Codex app server resolved the installed update skill, both Backplane skills,
and `using-superpowers` through this checkout's verified upstream link.
OpenCode 2.2.0's private server reported both pinned source revisions, exposed
all 21 gz-skills entries and both Backplane skills, and matched all 51 gz-skills
resources. The OpenCode catalog displays `GovZero Update Dependencies`, so the
discovery check verified the underlying skill path and source bytes.
The home-scoped Codex CLI listing omitted the repository marketplace. A fresh
normal-profile app server asked about this checkout found two active gz-skills
sources, both at v0.15.1. The user-profile marketplace supplied one copy. The
repository marketplace declared v0.16.3 and still served the stale local cache.
The repository now disables the inherited `gz-skills@gz-skills` entry. Codex's
native refresh installed the pinned version, and a fresh project catalog
exposed exactly 21 enabled gz-skills workflows from that one v0.16.3 source.
A second catalog check found both the independent Superpowers v7.1.0 checkout
and the inherited `superpowers@superpowers-dev` v7.0.2 plugin exposing the same
skill names. The repository disables that inherited entry too. Fresh catalogs
at the checkout root and a nested directory each exposed all 15 Superpowers
skills from the verified v7.1.0 checkout and 21 gz-skills workflows from v0.16.3.
Claude's normal-profile Backplane registration still uses the former project
path, and its shared marketplace cache points to v0.15.1. The isolated Claude
profile exercised the currently pinned source. The shared cache also serves
other projects.

The disposable native fixture, profiles and raw execution records are under
ignored `.sp-bp/work/dependency-refresh-20261219/`.
