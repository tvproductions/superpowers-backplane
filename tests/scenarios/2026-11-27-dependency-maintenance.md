# Backplane dependency maintenance, November 27, 2026

The starting `main` revision is `a9bc1ec28d56176b704e3f791eb9ea0d1b76b2cf`.
This refresh covers Backplane's locked development tooling, CI setup and
repository-scoped supporting plugin. Backplane product metadata remains `0.3.0`.

## Tooling and resolution

Python.org lists [3.14.10](https://www.python.org/downloads/release/python-31410/)
as current on the approved 3.14 line. Python 3.15.2 is outside the approved
family. The interpreter, `.python-version`, CI and Ruff/ty targets agree.
The current 3.14 library and deprecation notes do not require changes to the
existing guide helpers' `pathlib`, explicit encoding or subprocess usage.

The existing minimum-only `uv>=0.13.5` constraint remains compatible. An isolated
0.13.5 executable passed `uv lock --check --offline` on the regenerated lock. The
normal dev and CI selections use [uv 0.13.10](https://github.com/astral-sh/uv/releases/tag/0.13.10),
which includes the vendor's advisory fix and stricter lock validation. CI uses
[setup-uv v10.4.0](https://github.com/astral-sh/setup-uv/releases/tag/v10.4.0)
at `1db35dd8eee11c5894872e0b383ae6c406cf738d`; the inputs and 0.13.10 assets
were checked for all three runner platforms. `actions/checkout` remains current
at v7.0.1. Hook definitions and dependency groups retain their existing scope.

| Locked package | Before | After |
| --- | --- | --- |
| cachecontrol | 0.14.4 | 0.15.0 |
| certifi | 2026.10.23 | 2026.11.20 |
| charset-normalizer | 3.5.2 | 3.5.3 |
| coverage | 7.17.3 | 7.17.5 |
| cyclonedx-python-lib | 11.12.0 | 11.13.0 |
| decorator | 5.3.1 | 5.3.2 |
| filelock | 4.2.10 | 4.3.1 |
| lizard | 1.26.0 | 1.26.1 |
| packaging | 26.3 | 26.4 |
| platformdirs | 4.14.5 | 4.14.8 |
| python-discovery | 1.9.5 | 1.9.7 |
| pyyaml | 6.0.3 | 6.0.4 |
| ruff | 0.17.5 | 0.17.6 |
| sqlalchemy | 2.1.8 | 2.1.9 |
| ty | 0.0.104 | 0.0.112 |
| uv | 0.13.8 | 0.13.10 |
| virtualenv | 21.15.6 | 21.15.13 |

`uv lock --upgrade` selected the versions above from PyPI. After `uv sync
--locked --all-groups`, `uv pip list --outdated` was empty and `uv pip check`
verified all 71 installed packages. A second `uv lock` preserved SHA-256
`bdb11086612300b4a4cab1fe0dbe8891dde3accf52de9df4d2a5d7e61db51e53`.
`uv audit --locked` found no known vulnerabilities or adverse project statuses
among 71 registry packages. `pip-audit` corroborated the result from uv's hashed
all-groups requirements export. These results describe the dated audit inputs.

## Project plugins and policy source

The three host declarations now select [gz-skills v0.14.0](https://github.com/tvproductions/gz-skills/releases/tag/v0.14.0)
at `0cbd2359c64b473d6c109e1296118f2475057fbc`. The architecture procedure and
template match their v0.13.0 blobs. The procedure blob is
`aff965b2fe362f96c9ab2193db3aaf051b4041ec`; the template blob is
`9fee6054a4c0f673e82d995644bc36f3d8237a21`.

- Codex 0.172.0 installed from a copy of the tracked repository marketplace in
  scratch. Its fresh app-server resolved 21 skills from the isolated installed
  cache. The first installation hit a Windows path-length error. Enabling Git
  long paths for the child process resolved it.
- Claude Code 2.1.332 registered the exact release marketplace in a scratch
  profile, then installed the project-selected plugin at local scope. The
  marketplace HEAD matched the release SHA, and native details listed 21 skills.
  The Codex and Claude cache copies matched the published ADR skill blob.
- A private OpenCode V2 2.1.4 server observed the exact Superpowers and gz-skills
  release SHAs as active, the released gz-skills maintenance skill from its
  package cache and both Backplane skills from the fixture. The OpenCode
  cache's Superpowers entry point matches release blob
  `069d578445805a28b8dacbf70cdf045e1673def0`. OpenCode selected the competing
  `using-superpowers` entry point from the parent development checkout at
  v7.0.1 (`2ce8aa15d05bd57213e6f746f953aafb7ded7a8b`). Exact v7.0.2 skill
  discovery and model behavior remain unverified for this tuple. Updating
  that independent checkout requires approval of the exact revision change.

All 21 gz-skills `SKILL.md` entry points in each isolated host cache matched
the GitHub-served release tree, for 63 blob matches in total.

Reviewed [GZ Starter v0.13.0](https://github.com/tvproductions/gz-starter/releases/tag/v0.13.0)
at `98acc5aeec3f3b6ad61171a647dbc0ab7a44b7c6`. The review covered the changelog,
baseline and versioning policies, and Python and architectural-decision
guidance. The 3.14 family, minimum-only uv compatibility, finite release
scope and newly written major PRDs remain applicable. The versioned starter
marketplace migration applies to starter adopters. Backplane uses the shared
policy while its own approved ADR and independent dependency channels govern.

## Verification scope

| Engineering contract | Observed result |
| --- | --- |
| A01, A04–A08, A10, A17 | Verified standalone identity and project-scoped configuration, managed Python, stable registry and action selections, exact all-groups sync and repeat lock, Ruff lint/format, ty and 5 unittest checks. Nine native-adapter regressions passed. |
| A09 | All four configured pre-commit hooks ran locally through `pre-commit run --all-files`. The updated CI configuration has no exact-candidate hosted run yet. |
| A02, A03, A11–A16 | Existing non-package applicability remains. The project has no shipped Python runtime, Python distribution, workspace, private runtime source or deployment target. |
| A18 | The changed coverage and Lizard versions were exercised against the prior fixture. Its two helper ASTs match the current guide. All 11 helper tests passed with 42/42 statements and 14/14 branches covered. Lizard measured a maximum cyclomatic complexity of 10 across seven functions. The current locked vulnerability audits passed. Unchanged deeper tools and earlier reviews retain their recorded evidence. |

The only Git commit created by the checks is `ece471e` in the ignored native
fixture. Hosted CI, authenticated model probes and full native lifecycle
acceptance were outside these observations.
