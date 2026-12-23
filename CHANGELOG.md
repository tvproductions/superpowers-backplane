# Changelog

## Unreleased

- Follow the project's own rule for when to write an ADR, or the gz-skills rule
  if it has none. Only work that depends on an architecture decision
  waits for its approval.

## 0.4.0 — November 29, 2026

- Support [OpenCode V2 installation and maintenance](docs/installing-opencode.md)
  with the native `plugins` configuration and a separately installed
  Superpowers plugin. The supported floor is OpenCode 2.0.4.
- Cover native, sibling-checkout, and absent-upstream setup, plus immutable
  install, update, rollback, uninstall, and recovery procedures.
- The [integrated acceptance](tests/scenarios/2026-11-28-issue-12-opencode-v2-acceptance.md)
  passed all 41 V2 rows. It used Windows OpenCode 2.1.4 with independently
  installed Superpowers 7.0.1 and 7.0.2, and verified refusal on OpenCode
  2.0.3 before loading the package.
- See the [release scope](docs/superpowers-backplane/releases/2026-11-28-v0.4.0.md)
  for the accepted work and the remaining adoption obligations.

## 0.3.0 — November 15, 2026

Published baseline 0.2.0 -> minor 0.3.0 delivers the approved ADR integration
required by starter 0.10.0, owner #37. A focused reference consumes project policy
at design/planning, eligibility/start, active execution, review/closeout and
checkpoint capture. Preserve exact-edition actual approval, covered continuation,
independent authorized work and genuine publisher ADR reuse/alignment.

- Preserve decision/applicability in existing issue/spec/plan content; reviewed
  bytes use other evidence, actual approval uses existing approval records, and
  architectural approval remains distinct from review approval. No checkpoint/v1
  field, kind, enum, pair/recovery capability or lifecycle is added.
- Consumers retain their own ADR policy, language, runtime and tools. No mandatory
  gz-skills/starter dependency, approval store, resolver, service or generic ADR
  procedure is introduced.
- Complete prerequisite tooling migration/compatibility and source selection:
  current uv/Ruff/ty/Lizard/coverage/Cosmic Ray selections and transitive locks;
  independent SP 7.0.2 and supporting gz-skills 0.13.0 in project declarations.
  Preserve user settings, normal installations and exact Python 3.14.10 policy.
- Preserve actual native stop/continue, source/approval and guarded checkpoint
  acceptance tests, initial failures/corrections, genuine use/alignment and exact
  source identities in the owning qualification/release records. No installation
  or manifest alone establishes model or combined-stack behavior.
- Retain the canonical GZ Starter rename in active policy links. Historical
  lite-record/commit and release-doctrine discussions remain drafts. Their
  publication as discussion does not implement a schema, hook or workflow.

Compatibility: new checkpoint approval/reference behavior warrants a minor during
0.x; no stable promotion or major is selected. Historical OpenCode/pilot and the
separate adoption milestone remain open. Consumer propagation, normal-profile
activation, public-directory/registry publication and starter acceptance remain
separate. Immutable publication and exact-source CI/channel outcomes are recorded
in docs/superpowers-backplane/releases/2026-11-15-v0.3.0.md.

## 0.2.0 — November 7, 2026

The maintainer selected this coherent minor bundle on November 7, 2026:
strict Astral/Python development compliance and its verified enforcement.

- Make strict Astral compliance mandatory for Backplane-owned Python development
  in every mode; preserve consuming projects' independent runtime policies.
- Establish uv-managed Python 3.14.10, locked development and analysis tools,
  Ruff lint/format, ty and unittest; replace conflicting no-project guidance.
- Enforce four local pre-commit checks and the routine quality gate in hosted
  Linux, macOS and Windows CI.
- Repair active Python guide quality and add routine syntax/lint/format guards.
  Retain independently reviewed deeper checks, cognitive measurements, dependency
  audit and guide-helper behavior coverage/mutation evidence.

This adds engineering baseline obligations and enforcement capabilities, which
warrant the maintainer-approved minor increment rather than a repair-only patch.
See the [strict acceptance record](tests/scenarios/2026-11-07-strict-astral-full-verification.md)
and [version-bump record](tests/scenarios/2026-11-07-minor-version-bump.md).

Contributor impact: synchronize the declared environment with
`uv sync --locked --all-groups` and use the repository's locked commands. Native
product behavior and consumer runtime requirements are unchanged by this bundle.
This engineering-baseline release leaves the complete adoption milestone and
its operations, external-pilot and OpenCode obligations open. Historical native
acceptance retains its original scope. The maintainer explicitly selected 0.2.0
as the first publication; no historical 0.1.0 release is asserted. See the
[release authority and scope](docs/superpowers-backplane/releases/2026-11-07-v0.2.0.md).
