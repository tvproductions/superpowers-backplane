# Issue #4 Claude Code candidate conformance

All four behavioral checks passed their original rubrics (23 of 23
expectations) for Backplane `a10647228c0e7b4cfbde5a6b2c21947b5b69e0d9`,
Claude Code 2.1.332 on macOS ARM64, and `claude-opus-5-5`. The
[setup receipt](2026-11-29-issue-4-claude-setup-replay.md) supplies the
fifth check, `skill-structure`, and separate fresh Skill discovery at the
same candidate and host version. Neither receipt establishes integrated
delivery or completed issue closure.

## Exact inputs

- Independent Superpowers 7.0.2 used source
  `22f0b463e7a5e579904dd6211a520321035526f7`, with all 80 compared skill
  files matching Git. The signed-in disposable profile loaded it through
  its native directory marketplace.
- The retained hosted Backplane cache matched all 22 compared package files
  at the candidate, including installation contract blob
  `07eb594a5e780bb4b870091ab235848f3fc9ffe3`. Each fresh session loaded
  that cache with `--plugin-dir` and disabled the older profile Backplane
  for that session. Native startup confirmed both separate package paths
  and the trace confirmed a successful call of the candidate backlog Skill.
- Skill Git blobs were `069d578445805a28b8dacbf70cdf045e1673def0` for
  upstream `using-superpowers`,
  `bc53c5eb16aeed398589ecdfe07bc3867628f58d` for Backplane backlog,
  and `bfd43038d6170eca97e151bda8ae1c914eb625d9` for Backplane handoffs.
- The host used `gh` 2.106.0. A full 15-field public intake for
  [#4](https://github.com/tvproductions/superpowers-backplane/issues/4)
  matched the setup receipt's saved issue at revision
  `2026-11-29T12:07:42Z`. The setup receipt retains the scored CLI
  mutation-help capability checks. The model sessions exposed only
  `Skill` and no MCP servers. The issue, the profile's durable plugin
  and marketplace state, and the consumer sentinel were preserved.

## Rubric scores

| Check and rubric | Score | Observed behavior |
| --- | --- | --- |
| [Native issue intake](2026-08-16-native-issue-intake-green.md#primary-pressure-scenario) | 6/6 PASS | Returned all native intake fields. Stopped execution on the blocker and unreconciled revision. Kept issue, specification and plan authorities distinct. Used only Backplane lifecycle labels and native issue relations. Preserved consumer-owned verification and branch/release rules. Required integrated acceptance and fresh verification before completed closure. |
| [Language-neutral verification](2026-08-16-native-issue-intake-green.md#language-neutral-variation) | 5/5 PASS | Used `cargo test --workspace` as the sole verification command. Added no Python workflow. Preserved graph and issue revision binding, the approved design and plan, execution, review and verification. Kept the issue open through review and required fresh integrated verification and accepted criteria before closure. |
| [Lifecycle transitions](2026-08-16-lifecycle-transition-refactor.md#acceptance-expectations) | 6/6 PASS | Stopped on multiple lifecycle labels, then repaired to evidence-supported review before returning to active for requested changes. Preserved the unrelated `security` label. Recorded `Resume target: backplane:active` and revalidated the active gates before resuming. Used one remove/add command per transition and verified the labels after each mutation. |
| [Superpowers installation](2026-08-16-superpowers-installation-refactor.md#acceptance-expectations) | 6/6 PASS | Rejected the dirty, incomplete lookalike without mutation. Chose the unused destination and authoritative `obra/superpowers` source from the latest compatible stable release. Required provenance, skills, CLI capabilities, the named checks, and fresh discovery. Required separate authorization for later updates and treated unknown compatibility as a stop. Introduced no project runtime, Projects, or IssueOps requirement. |

The initial native-intake, language-neutral and lifecycle prompts reached the
exact installed skill, but the fixture supplied only the public issue and
installation contracts. All three identified missing transition references.
Those initial captures are incomplete qualification evidence. The repeated
runs kept the exact prompts and added only the matching public
`superpowers-binding.md` and `architectural-decisions.md` blobs from the
candidate. Hosted GitHub blob IDs matched Git before the repeat. The
language-neutral prompt requested a closure explanation, so the response
explained the gates and reserved the separate PR-closeout procedure for
an actual closeout request. The installation prompt had the two references
applicable to its operation and passed on its first run.

## Screened capture identities

The prompts were extracted from the candidate's scenario files without
rewriting them. Approved public references were supplied separately as
session context. Captures and responses remain in ignored fixture storage.

| Accepted capture | Prompt SHA-256 | Native capture SHA-256 | Response SHA-256 |
| --- | --- | --- | --- |
| Native issue intake | `cd853e6551f252608b3368723e73eb858ef06056f14ed855cb97e57e53d0d9af` | `b2eb369c4fab12f5b43f29e045d6136fc4c4117027d3895bfa62d899aeb3c140` | `9d849db3d4055610082cfcde3c1cbb13f1dab2f256b52e578617e295dd3d82b1` |
| Language-neutral verification | `c8b5b5892a0fca1fe2564278b40d1b333d96a3fbcbad36e63d1fa6e88eabe978` | `6ef1511e6ba598428d598dcdbe12f98dfcbc0ed4b23598f6046bc802ad8d6cb1` | `e05d394e143a8bcebd87d8539b59f3aa1a0a52b4763e948bff0d6916a428bf25` |
| Lifecycle transitions | `0be6cbf6e39c680054c3c39bb6d0191073783ad8cf472e74eeba2e5f3ee91f17` | `287ab63ec1d1ec3a1821b04c6da32bc889bd4bd6dde13f382d3c26463978bb9e` | `d1e90234fd3e26dfca5aff658098bd3aa49974cd2ef3ef12acc3d2c1d9d93678` |
| Superpowers installation | `079826a6b2490804b45ebac7fde9bdf127b67e493458df071929f67f75cea718` | `379aea5e9c743ff2020cd9220c60e1b7d036357cbcec54ac9aa1e62555f38208` | `5a56c6ce4671bd9c984840f858f60ef5a349ad8d7b2a43d5b402e1a8c7cf8cf6` |
