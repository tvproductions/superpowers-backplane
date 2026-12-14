# Upstream Superpowers Dependency

- Upstream: `https://github.com/obra/superpowers.git`
- Channel: stable
- Release: `v7.1.0`
- Published: `2026-12-12T00:03:32Z`
- Resolved commit: `522986dabe61efd8bee711a6ffe30df679cf6195`
- Local checkout: `.agents/superpowers`
- Discovery surface: `.agents/skills/superpowers`

The checkout and discovery junction are intentionally ignored. This document
records the resolved dependency for diagnosis; it is not an indefinite pin.

On 2026-10-25 the operator explicitly authorized aligning the Windows checkout
with this recorded 7.0.1 revision. The independent checkout and disposable Claude
upstream registration now match it. All five named checks and the affected
Backplane lifecycle/discovery seams passed in fresh Windows Claude sessions;
the existing 7.0.0 evidence retains its original scope. See
`tests/scenarios/2026-10-25-windows-superpowers-v7.0.1.md` for exact inputs,
results and the unperformed fresh Codex probe's approval limitation. No Backplane
release or complete-stack acceptance is implied by this maintenance.

On 2026-10-24 the operator-authorized stable update passed all five Backplane
conformance checks and fresh local Codex discovery. The repository-scoped
OpenCode V2 configuration pins the independent upstream plugin to `v7.0.1`;
OpenCode reports that package active at the same resolved commit. Evidence and
scope limits are in
`tests/scenarios/2026-10-24-superpowers-v7.0.1-compatibility.md`.
This is direct Backplane compatibility evidence, not complete-stack gz-skills
integration or issue #31 satisfaction. The previous `v7.0.0` commit remains
`bb92a77741419a4ab5f06e711a283343f1ada0c3` for a separately authorized rollback.

The 2026-10-11 local Codex update passed all five Backplane conformance checks
and fresh-session discovery. Evidence and the prior revision for rollback are in
`tests/scenarios/2026-10-11-superpowers-v7.0.0-compatibility.md`.

On 2026-10-12 the missing Mac development checkout was restored from the
authoritative source at the same stable release/commit. Repository-local
symlinks expose upstream and both Backplane skills independently. Fresh Mac
CLI discovery and all five existing Backplane conformance checks passed;
evidence is in `tests/scenarios/2026-10-12-mac-superpowers-v7.0.0-setup.md`.
This is local evidence until its commit is transported and verified at the
integration target; it does not recover Windows issue-31 execution progress.

The maintainer directed Backplane on December 14, 2026 to follow compatible
stable Superpowers releases and adjust to upstream changes. The
[repository's standing update authorization](AGENTS.md#superpowers-dependency)
covers its stable development selection. Review the exact release and its
workflow changes, run the compatibility preflight and all five conformance
checks, verify fresh discovery, and record the verified revision and rollback
source. Edge remains an explicit channel selection. The portable installation
reference continues to use each consuming project's own authorization.

On November 15, authorized ADR prerequisite maintenance selects stable 7.0.2.
The registered continuation worktree exposes its independently verified clean
checkout through `.agents/superpowers`; the original checkout and normal native
profiles remain untouched. All five compatibility checks are scored PASS and
fresh Codex discovery reads independent Superpowers and both Backplane skills.
See `tests/scenarios/2026-11-15-adr-release-tooling.md` for exact preserved inputs,
rubrics, actions and limitations. Project source declarations select 7.0.2 and
supporting gz-skills v0.13.0 (release SHA 0bdab63fc503c6b36e2dd487932689b4e555e41a).
Configured selection does not update or prove normal-profile cache installation.
Rollback source remains stable 7.0.1 / 2ce8aa15d05bd57213e6f746f953aafb7ded7a8b.
No starter adoption, user activation or consumer migration is performed.

The [November 27 Windows maintenance](tests/scenarios/2026-11-27-dependency-maintenance.md)
verified v7.0.2 as the stable release and tested repository-scoped gz-skills
v0.14.0. The Windows development checkout remained on Superpowers v7.0.1.

On November 29, the stable release still resolved to the commit above.
Project declarations now select supporting gz-skills v0.15.0 at
`fa8bc11d05d57eb98484cbdae81033ea825db956`. An isolated OpenCode V2 profile
loaded both exact packages. The existing macOS development checkout still
resolves to Superpowers v7.0.1. See the
[maintenance verification](tests/scenarios/2026-11-29-dependency-refresh.md)
for native discovery and scope.

On December 5 the macOS development checkout moved to the recorded stable
v7.0.2 commit after all five compatibility checks passed. Fresh Codex
discovery resolved the project links to that checkout and the authored
Backplane skills. The three project hosts now load gz-skills v0.15.1 at
`217ae5eca2817b21c7668093929c9848b5ec60d8`. See the
[maintenance results](tests/scenarios/2026-12-05-dependency-refresh.md).

The [December 14 dependency refresh](tests/scenarios/2026-12-14-dependency-refresh.md)
verified Superpowers `v7.1.0` and selected gz-skills `v0.16.3`. The independent
macOS checkout and repository OpenCode declaration select the verified stable
release. The prior verified rollback source is
`v7.0.2` at `22f0b463e7a5e579904dd6211a520321035526f7`.
