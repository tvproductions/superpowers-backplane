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

## Normal-profile discovery recheck

The maintainer closed the GZ Lite producer–consumer appraisal and requested a
fresh readback of the existing Backplane development registrations. The
authorized upstream sources for this checkout remain `obra/superpowers`
v7.1.0 at `522986dabe61efd8bee711a6ffe30df679cf6195` and
`tvproductions/gz-skills` v0.16.3 at
`d61f9805e63b261508f5507802e07bb3b18d658b`. The two Backplane skills come from
this checkout at `e8e103375b98f5cf4164ac24323f9102b04e03e2`.

- **Codex 0.179.0.** The repository enables `gz-skills@superpowers-backplane`
  and suppresses the inherited gz-skills and Superpowers providers. Fresh
  normal-profile `skills/list` inventories at the root and `docs/engineering`
  each exposed 21 gz-skills skills at v0.16.3, 15 Superpowers skills from the
  verified independent checkout and both authored Backplane skills. The
  parent directory still sees its inherited gz-skills v0.15.1 and Superpowers
  v7.0.2 sources. The duplicate fix is scoped to Backplane.
- **Claude Code 2.1.353.** The project enables `gz-skills@gz-skills` through
  index `48c49e40ed894ca0e781d2ab8b5b8e9a62cf5c0b`. The normal marketplace
  advertises v0.15.1 at `217ae5eca2817b21c7668093929c9848b5ec60d8`. Its
  v0.15.1 project install belongs to the former checkout path. A fresh native
  initialization at this root reported the enabled gz-skills plugin missing.
  Root and nested startup returned zero plugin skills and no Backplane stack
  commands. A session-only control with the two verified checkouts and the
  previously qualified v0.16.3 plugin directory exposed all 38 target skills.
  Normal-profile installation and discovery still need reconciliation.
- **OpenCode V2 2.2.0.** `debug config` reports both repository Git pins and
  `./skills` as the authored source. In a fresh private server using the normal
  profile, the earliest inventory had no active package entries for either pin.
  After activation, `/api/plugin` reported both authorized revisions active at
  the root and `docs/engineering`. At each location `/api/skill` exposed 21
  gz-skills entries, the 15 Superpowers entries resolving to the independent
  checkout, and both authored Backplane skills, with unique target skill IDs.
  The active Superpowers package and the callable skill paths are separate
  observations. The earlier isolated qualification also remains valid for its
  exact profile and revision.

At this readback, Claude's normal-profile registration remained the outstanding
development maintenance. The separate architectural decision is recorded in the
[appraisal disposition](../../docs/release-policy.md#gz-lite-producerconsumer-appraisal-disposition--december-19-2026).

## Claude Code registration repair

The shared `gz-skills` marketplace advertised v0.15.1 from index
`ad277c088e422f3da7b99dafdae60ffe2562e705`. COB Reports declares this same
alias and had an older project install record. Refreshing the shared index
would change the source offered to that consumer, so the repair leaves the
index in place. GZ Lite disables the shared alias and selects its own catalog.
MBA Microsite also declares a separate GZ Lite catalog.

Backplane's [development marketplace](../../.claude/development/.claude-plugin/marketplace.json)
registers gz-skills at its exact v0.16.3 commit. The existing Backplane
marketplace supplies its authored skills, and Superpowers' existing
`superpowers-dev` marketplace resolves directly to the independent v7.1.0
checkout. Registration uses Claude's local scope at the current Git root.
The initial project-scope trial loaded all 38 skills at the root and zero in
`docs/engineering`. Claude 2.1.353 loads the root local settings from nested
launches. The temporary project-scope registrations were removed with the
native manager after moving the selections to local scope. The old v0.15.1
Backplane record at the former checkout path was removed through
`claude plugin uninstall` at that scope with `--keep-data`. No checkout was
moved and the temporary empty path used to address the native registration
was removed.
[Claude settings behavior](https://github.com/anthropics/claude-code/issues/86187)

| Backplane location | Before | After native local registration |
| --- | --- | --- |
| Repository root | Zero target skills. gz-skills was enabled and reported missing. | 21 gz-skills, 15 Superpowers and 2 Backplane commands. |
| `docs/engineering` | Zero target skills. | The same 38 commands and effective source paths. |

Both results came from fresh normal-profile Claude Code 2.1.353 startup with
no session plugin flags. Native startup logged the gz-skills cache for
`gz-skills@superpowers-backplane-dev`; all 51 skill resources matched
`d61f9805e63b261508f5507802e07bb3b18d658b`. It logged the clean independent
checkout at `522986dabe61efd8bee711a6ffe30df679cf6195` for
`superpowers@superpowers-dev`, and this repository's unchanged `skills/` tree
for `superpowers-backplane@superpowers-backplane`. Both inventories had unique
callable names and no active GZ Lite bundle. The native registry recorded a
local row for each plugin at each probed working directory, with the same
version and install path per plugin. The former checkout has no entry.

| Outside control | Intended selection | Fresh discovery before and after |
| --- | --- | --- |
| Parent directory | No Backplane project registrations | No Backplane stack commands or package-loading errors for the stack. |
| COB Reports | Shared gz-skills and official Superpowers plus its local skills | The same eight local commands loaded. The two project plugins were already reported as missing and remained so. |
| GZ Lite | Its own `gzlite-0-16-0` catalog, with packaged Backplane disabled | The same three enabled catalog entries were reported as missing from the current checkout. |
| MBA Microsite | Its own `gzlite-0-19-0` catalog, with packaged Backplane disabled | The same three enabled catalog entries were reported as missing from the current checkout. |

The outside settings, plugin registrations and marketplaces, shared index
revision and independent Superpowers checkout matched their pre-maintenance
snapshots. Existing outside registration gaps are separate from the Backplane
repair. `npm pack --dry-run` preserved both Backplane skills and excluded the
Claude development marketplace from the v0.4.0 package contents.
