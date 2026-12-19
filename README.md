# superpowers-backplane

`superpowers-backplane` supplies backlog-level product continuity for projects
that use upstream Superpowers. It follows native GitHub Issues for identity,
hierarchy, dependencies, lifecycle, and delivery evidence, then binds those
work items to Superpowers specifications and plans.

The project is language-neutral. Its required command-line dependency is
GitHub CLI (`gh`); Git is assumed by the Superpowers workflow. Native GitHub Projects are the normal proposed governance interface, with
explicit Issues-only compatibility; native issues and Backplane labels remain
authoritative. IssueOps is not used.

Read the [governance doctrine](docs/superpowers-backplane/governance.md) for
product decomposition, coverage and satisfaction, PR closeout, and portable
repository checkpoints.

Backplane owns [lite/heavy mode definitions](docs/superpowers-backplane/modes.md):
requirements tracking, classification/lifecycle labels, backlog and release
monitoring, and handoffs belong here. The mode document separates intended
scope from verified capability. The starter refers to these workflows.

For this project's own releases, [the release-policy binding](docs/release-policy.md)
adopts GZ Starter as the authoritative shared policy source,
including SemVer, new major-release PRDs and source consistency checks.
This is policy alignment without circular template adoption.

[Release v0.2.0](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.2.0)
records the verified strict Astral engineering baseline.
[Release v0.4.0](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.4.0)
delivers OpenCode V2 acceptance. The full adoption milestone, adopter operations
and external pilot were open at publication. See the [v0.4.0 scope](docs/superpowers-backplane/releases/2026-11-28-v0.4.0.md).
For development continuity, read `HANDOFF.md`.

Backplane development **MUST** meet the
[strict Python/Astral engineering contract](docs/engineering/python.md).
Locked project configuration, actual verification and applicable acceptance
evidence are required; configuration alone is not compliance. This requirement
does not change consuming projects' runtime or verification policies.

Backplane is licensed under the [MIT license](LICENSE). Start with the
[adopter operations guide](docs/adopter-operations.md) for prerequisites,
verified support limits, recovery and authorization guidance.

For Codex, follow the [installation and setup guide](docs/installing-codex.md).
For Claude Code, follow the [installation and setup guide](docs/installing-claude-code.md).
For OpenCode V2 2.0.4 or later, follow the
[installation and maintenance guide](docs/installing-opencode.md).

Codex and Claude Code have native acceptance at the exact versions, platforms
and source revisions linked in the operations guide. OpenCode V2 setup and
maintenance were verified on Windows with OpenCode V2 2.1.4. See the
[setup evidence](https://github.com/tvproductions/superpowers-backplane/blob/71a75066d2626a7f91025428cf1077a46f6a7be3/tests/scenarios/2026-11-27-issue-23-satisfaction.md)
and [lifecycle evidence](https://github.com/tvproductions/superpowers-backplane/blob/eba4874ab869f19f563234415698aec66f7c8001/tests/scenarios/2026-11-28-issue-24-satisfaction.md)
for the tested upstream versions and source revisions.
The [integrated acceptance record](tests/scenarios/2026-11-28-issue-12-opencode-v2-acceptance.md)
covers the V2 lifecycle. The [v0.4.0 publication receipt](tests/scenarios/2026-11-29-v0.4.0-publication.md)
records the exact release installation and Skill calls on macOS with V2 2.4.2.

OpenCode V1 has historical smoke evidence only and is outside current support.
Other harnesses are outside the current adoption scope. GitHub Projects are
optional; IssueOps is not required, and no consuming-project runtime is imposed.

Upstream Superpowers supplies the development workflow; this Backplane adds
native GitHub backlog and product continuity around that workflow. gz-skills
is a separate, optional companion, installed and configured independently.
The three projects are meant to work together. For development here, this
repository enables the released gz-skills `v0.16.3` plugin through repository
configuration for Codex, Claude Code and OpenCode V2. This is a development
tool choice, not a dependency imposed on Backplane adopters or adoption of the
starter bundle. Superpowers and Backplane retain their workflow authority;
gz-skills procedures support that workflow. Skill trees are not vendored.
This repository obtains the stable upstream Superpowers release
independently under the ignored `.agents/superpowers` checkout and records that resolved
revision in `SUPERPOWERS.md`.

For repository-scoped OpenCode V2 use, `opencode.jsonc` pins the native
Superpowers plugin to `v7.1.0`, gz-skills to `v0.16.3`, and exposes this
repository's own `./skills`. Codex uses `.agents/plugins/marketplace.json`
with `.codex/config.toml`, which disables the inherited `gz-skills@gz-skills`
entry for this checkout so the repository pin is the active source. Codex also
disables the inherited `superpowers@superpowers-dev` plugin here so it loads
Superpowers from `.agents/superpowers`.

For development in this checkout, Claude Code uses three repository-local plugins.
Register their marketplaces from the repository root after the independent
Superpowers checkout is present. Claude records the checkout paths and
enablement in local settings at the Git root so fresh sessions started in
subdirectories see the same providers. The development marketplace selects the
exact gz-skills v0.16.3 commit and the shared `gz-skills` marketplace remains
available to other projects.

```sh
claude plugin marketplace add .claude/development --scope local
claude plugin marketplace add .agents/superpowers --scope local
claude plugin marketplace add . --scope local
claude plugin install gz-skills@superpowers-backplane-dev --scope local
claude plugin install superpowers@superpowers-dev --scope local
claude plugin install superpowers-backplane@superpowers-backplane --scope local
```

Start a fresh session to verify the sources. For a relocated checkout, inspect
the marketplace paths and project registrations before reinstalling. Update the
affected registration through Claude's native manager and preserve any other
projects that use its marketplace.
