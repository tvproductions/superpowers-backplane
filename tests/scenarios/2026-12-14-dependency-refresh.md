# Dependency refresh on December 14, 2026

The maintainer invoked dependency update on the clean standalone macOS checkout
of `tvproductions/superpowers-backplane`, `main` at
`787091a145b200086a609e45c07bbe1875e139c3`. See the
[GZ Lite policy review](../../docs/release-policy.md#source-review-on-december-14-2026).

## Selections

| Surface | Previous → selected | Source and decision |
| --- | --- | --- |
| Managed CPython | 3.14.10 → 3.14.11 | Latest patch in the approved 3.14 family. The release index also lists 3.15.3. [Python release](https://www.python.org/downloads/release/python-31411/) |
| uv resolver, dev and CI | 0.13.13 → 0.13.15 | Adds the built-in download metadata for 3.14.11. Compatibility floor remains `>=0.13.5`. [Release](https://github.com/astral-sh/uv/releases/tag/0.13.15) |
| Ruff | 0.17.6 → 0.17.7 | Existing `py314` lint and format rules pass. [Release](https://github.com/astral-sh/ruff/releases/tag/0.17.7) |
| ty | 1.2.0 → 1.4.0 | Its uv integration requires at least uv 0.13.2. Backplane's floor covers it. The configured project check passes with the new diagnostics. [Release](https://github.com/astral-sh/ty/releases/tag/1.4.0) |
| CI actions | Retained checkout v7.0.1 and setup-uv v10.4.2 | GitHub lists both as latest stable. Verified full SHA pins `3d3c42e5aac5ba805825da76410c181273ba90b1` and `36300bab3f61b84e19f32b6bd26b7897f3c7e951`. [Checkout](https://github.com/actions/checkout/releases/tag/v7.0.1) · [setup-uv](https://github.com/astral-sh/setup-uv/releases/tag/v10.4.2) |
| gz-skills | v0.15.1 → v0.16.3 | Tagged plugin source `d61f9805e63b261508f5507802e07bb3b18d658b` and Claude marketplace index `48c49e40ed894ca0e781d2ab8b5b8e9a62cf5c0b`. The new handoff aliases remain subordinate to Backplane's handoff, Git sync, and publication rules. [Release](https://github.com/tvproductions/gz-skills/releases/tag/v0.16.3) · [Claude index](https://github.com/tvproductions/gz-skills/blob/48c49e40ed894ca0e781d2ab8b5b8e9a62cf5c0b/.claude-plugin/marketplace.json) |
| Superpowers | v7.0.2 → v7.1.0 | Official stable source `522986dabe61efd8bee711a6ffe30df679cf6195`. The maintainer directed ongoing adoption of compatible stable releases. The independent checkout and repository OpenCode declaration now select this release. Rollback source is v7.0.2 at `22f0b463e7a5e579904dd6211a520321035526f7`. [Release](https://github.com/obra/superpowers/releases/tag/v7.1.0) |

PyPI still lists pre-commit 4.7.0, Bandit 1.9.4, Cohesion 1.2.0, Cosmic Ray
8.9.0, coverage 7.18.0, interrogate 1.7.0, Lizard 1.26.1, pip-audit 2.10.1,
and Vulture 2.16 as current. uv additionally advanced distlib 0.4.4 → 0.4.5,
filelock 4.3.3 → 4.5.3, idna 3.21 → 3.22, parso 0.8.7 → 0.8.8,
pip 26.3 → 26.3.1, platformdirs 4.14.9 → 4.14.10, python-discovery
1.9.10 → 1.9.12, and virtualenv 21.16.0 → 21.17.5. [PyPI](https://pypi.org/)

The JavaScript adapter declares zero npm dependencies. Host applications,
Node, npm, Git, and gh are operator installations. There is no adopted
starter bundle, container, or secondary package lock in scope. Local hooks
invoke the locked Python tools, and Backplane's product version stays 0.4.0.

## Native verification

- Isolated Codex 0.177.4, Claude Code 2.1.346, and OpenCode 2.2.0 each
  exposed all 21 gz-skills workflows. All 51 skill resources in each
  candidate installation match the tagged source. Codex used a fresh app
  server, Claude used the project-scoped plugin inventory, and OpenCode used
  a private server with isolated home, config, data, cache, and state.
- The same OpenCode check resolved Superpowers v7.0.2 and gz-skills v0.16.3
  together with both Backplane skill IDs. A separate v7.1.0 fixture resolved
  the exact candidate revision in OpenCode and exposed the candidate's skill
  paths alongside Backplane's two paths in a fresh Codex server. An early
  OpenCode catalog query ran before startup completed. The persistent private
  server returned the active packages after initialization.
- Superpowers preflight confirmed the candidate origin, checked all 15
  native issue fields on #45 through gh 2.107.0, and verified the label and
  closure flags. Both Backplane skill entry points passed the structure check.
  The initial isolated CLI profiles lacked model login. Four fresh Codex agent
  contexts read the exact candidate source and ran the four behavioral checks.
  Native intake scored 6/6, language neutrality 5/5, lifecycle 6/6, and
  installation 6/6. [Behavioral evidence](transcripts/2026-12-14-superpowers-compatibility.md)
- After candidate qualification, the clean independent checkout fetched the
  verified stable tag from `obra/superpowers` and selected its exact commit.
  A fresh Codex app server discovered six upstream skills from that checkout
  and both Backplane skills from this repository. The repository OpenCode
  configuration matches the verified v7.1.0 and gz-skills v0.16.3 fixture.
  Normal-profile plugin activation was outside the isolated discovery tests.

## Workflow changes reviewed

- Superpowers 7.1.0 lets an approved small change proceed when the complete
  change can be shown in conversation. Backplane's existing issue, design,
  and plan rules still govern substantive work.
- The execution and worktree changes require a dedicated branch when starting
  a plan on `main` or `master`, absent an explicit selection to execute there.
  The execution workspace must contain the approved starting revision. Backplane
  records both requirements in [AGENTS.md](../../AGENTS.md#workflow).
  Backplane's `.sp-bp/work/` evidence location and workspace preservation rules
  remain its adaptation for the upstream workflow.
- The new stable-release authority is project-scoped. A fresh Codex review
  distinguished stable promotion after verification, explicit edge selection,
  and authorization owned by unrelated consumers. The portable Backplane
  skill retains its existing consumer authorization guidance.

## Engineering acceptance evidence

| Rows | Observation |
| --- | --- |
| A01, A04 | Verified standalone Git root and candidate scope. The root pyproject supplies Ruff 3.14 and ty reported Python 3.14 on macOS. Checked relevant override names and configuration paths. |
| A05 | The root `.venv` uses arm64 Astral CPython 3.14.11 from the December 8 build. The launcher, representative stdlib file, and Mach-O `__TEXT,__text` instructions match the verified archive. uv's installed dylib uses an absolute library ID. The official December 8 archive SHA-256 is `a69f847675d178c7569555ba9d5972eacbc35c537a9dae8cfe659aace7bff657`. A clean isolated install from uv 0.13.15's default December 11 catalog independently passed all four hooks. Its arm64 macOS archive SHA-256 is `fc033ff8bcac2d58601590d86883d681631f3482132c143672e7fc3179954c47`. The catalog also lists Linux x64 and Windows x64 builds. [December 8 artifacts](https://github.com/astral-sh/python-build-standalone/releases/tag/20261208) · [December 11 artifacts](https://github.com/astral-sh/python-build-standalone/releases/tag/20261211) |
| A06, A07, A10, A17 | Selected uv 0.13.15 before resolving. A second `uv lock --upgrade` reproduced lock blob `644e7e16102088791efff4e26cdb360b29c5d3a8`. Exact all-group sync and `uv lock --check` passed. Local uv 0.13.9 also read the lock successfully. The dev and hygiene groups retain their existing roles. |
| A08 | All four pre-commit checks passed. Direct unittest discovery passed 5/5 and the Node adapter passed 9/9. The locally packed npm artifact included both skills and its unpacked adapter loaded. |
| A09 | The existing Git hook ran all four checks against the candidate in a disposable index. Hosted CI on the maintenance candidate remains pending. |
| A18 | A hashed all-group export audited 71 packages with zero skips and zero known vulnerabilities. `uv pip list --outdated` returned an empty list. The two operational guide helpers matched the current guide ASTs and retained fixture SHA-256 values. Their 11 tests passed with 42/42 statements and 14/14 branches. Analysis and mutation evidence outside this refresh retains its prior source and runtime. |
| A02, A03, A11–A16 | The tooling project has no Python runtime distribution, build backend, workspace members, Python API, private dependency source, or Python deployment. The [existing applicability decisions](2026-11-07-strict-astral-full-verification.md#current-a01a18-acceptance) still apply. |

The changes and this receipt are local. The independent candidate repositories,
profiles, and raw local execution records are kept under ignored
`.sp-bp/work/dependency-refresh-20261214/`.
