# Dependency refresh — November 29, 2026

Local maintenance on standalone Backplane main at
`f223c49adf3278421c5e7cb09e592a0616d882d0`. The
[policy review](../../docs/release-policy.md#source-review-and-dependency-refresh--november-29-2026)
records the applicable GZ Lite source and Backplane's independent decisions.
Backplane's manifests still declare 0.3.0. The OpenCode V2 release bundle keeps
its own acceptance scope.

## Recorded selections

| Surface | Before | Selected stable version or revision |
| --- | --- | --- |
| [Python](https://www.python.org/downloads/) | 3.14.10 | 3.14.10 under `>=3.14,<3.15`. Upstream 3.15.2 is outside the selected family. |
| [uv](https://github.com/astral-sh/uv/releases/tag/0.13.10) | 0.13.8 | 0.13.10 in the dev group, resolver, and CI |
| [Ruff](https://pypi.org/project/ruff/0.17.6/) | 0.17.5 | 0.17.6 |
| [ty](https://pypi.org/project/ty/0.0.113/) | 0.0.104 | 0.0.113 |
| [coverage](https://pypi.org/project/coverage/7.17.5/) | 7.17.3 | 7.17.5 |
| [Lizard](https://pypi.org/project/lizard/1.26.1/) | 1.26.0 | 1.26.1 from PyPI |
| [setup-uv](https://github.com/astral-sh/setup-uv/releases/tag/v10.4.0) | v10.3.3 | v10.4.0 at `1db35dd8eee11c5894872e0b383ae6c406cf738d` |
| [checkout](https://github.com/actions/checkout/releases/tag/v7.0.1) | v7.0.1 | v7.0.1 at `3d3c42e5aac5ba805825da76410c181273ba90b1` |
| [Superpowers stable](https://github.com/obra/superpowers/releases/tag/v7.0.2) | v7.0.2 | v7.0.2 at `22f0b463e7a5e579904dd6211a520321035526f7` |
| [gz-skills](https://github.com/tvproductions/gz-skills/releases/tag/v0.15.0) | v0.13.0 | v0.15.0 at `fa8bc11d05d57eb98484cbdae81033ea825db956` |

PyPI still lists pre-commit 4.7.0, Bandit 1.9.4, Cohesion 1.2.0, Cosmic Ray
8.9.0, interrogate 1.7.0, pip-audit 2.10.1, and Vulture 2.16 as current. Their
exact dev and hygiene pins remain in their existing groups.

The twelve transitive upgrades are CacheControl 0.14.4 → 0.15.0, certifi
2026.10.23 → 2026.11.20, charset-normalizer 3.5.2 → 3.5.3, cyclonedx-python-lib
11.12.0 → 11.13.0, decorator 5.3.1 → 5.3.2, filelock 4.2.10 → 4.3.2, packaging
26.3 → 26.4, platformdirs 4.14.5 → 4.14.9, python-discovery 1.9.5 → 1.9.8,
PyYAML 6.0.3 → 6.0.4, SQLAlchemy 2.1.8 → 2.1.9, and virtualenv 21.15.6 →
21.15.14. uv regenerated its lock and rechecked all groups.

The selected uv version fixes the ZIP validation issue described in the
[Astral advisory](https://github.com/astral-sh/uv/security/advisories/GHSA-vjvj-3m3f-fgmm).
The declared `>=0.13.5` floor describes compatibility and includes executable
versions affected by that advisory. The tested local and CI selection is
0.13.10. Python 3.14's deferred annotations and new standard-library APIs
offered no demonstrated benefit for the existing guide fixture, so this
maintenance retains its existing APIs.

## Verification

- `uv lock --upgrade`, `uv sync --locked --all-groups`, and `uv lock --check`
  passed on managed CPython 3.14.10. `uv pip list --outdated` returned zero
  entries for the synced environment.
- `uv run --locked pre-commit run --all-files` passed Ruff lint and format, ty,
  and unittest. The actual installed pre-commit hook also passed all four
  checks in the disposable clone with the candidate Python manifest and lock
  staged. The standalone checkout's shared hook path was absent. Hosted
  Linux, macOS, and Windows results for the updated action remain pending.
- A locked, all-group, hashed `uv export` and `pip-audit --require-hashes
  --disable-pip` covered 71 packages with zero skipped packages and zero
  known vulnerabilities.
- On the hash-verified retained guide fixture, both guide functions matched
  the current ASTs. Coverage ran 11 tests with 42/42 statements and 14/14
  branches covered. Lizard reported 15 functions with a maximum complexity of
  10 against the configured verification ceiling of 20.
- `node --test tests/opencode-adapter.test.mjs` passed all 9 tests. A local
  `npm pack --ignore-scripts` artifact included the adapter and both skills,
  and its extracted adapter imported successfully.
- In isolated macOS profiles, Codex 0.172.0, Claude Code 2.1.332, and
  OpenCode 2.4.2 each discovered all 21 gz-skills workflows. All 51 skill
  resources in each cache matched the exact release tree. Codex used the
  registered Backplane marketplace. Claude Code used the immutable
  [marketplace index](https://github.com/tvproductions/gz-skills/commit/9fcfa86bd465f99f390a81d756cd6c1c52bbc928)
  that selects the release. OpenCode discovered both Backplane skills and
  reported Superpowers and gz-skills at the selected SHAs after initialization.
  Native model behavior and normal-profile discovery remain unverified. The
  existing macOS Superpowers development checkout remains at v7.0.1.

A01, A04–A08, A10, and A17 have current root, configuration, runtime, tool,
lock, test, and compatibility evidence. A09 has an installed-hook observation
from the fixture with exact candidate CI pending. A18 has refreshed changed-tool
and advisory evidence. Earlier mutation and independent cognitive results
retain their original scope. The [non-package acceptance dispositions](2026-11-07-strict-astral-full-verification.md)
still apply to A02, A03, and A11–A16. The Python environment is development-only,
and the JavaScript package declares no external dependencies. Existing component
versions and release acceptance remain separately governed.
