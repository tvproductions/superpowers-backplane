# Issue #4 exact-candidate Codex setup replay

[Issue #4](https://github.com/tvproductions/superpowers-backplane/issues/4)
was open with `backplane:active` at `2026-11-29T12:07:42Z`. The tested
Backplane source was `a10647228c0e7b4cfbde5a6b2c21947b5b69e0d9`, with
installation-reference blob `07eb594a5e780bb4b870091ab235848f3fc9ffe3`.
The package reported version 0.4.0. Its independent upstream package was
Superpowers 7.0.2 at `22f0b463e7a5e579904dd6211a520321035526f7`.
The host was Codex CLI 0.172.0 on macOS ARM64 with GitHub CLI 2.106.0.
Earlier [lifecycle and recovery observations](2026-11-29-issue-4-authenticated-replay.md)
retain their released source pins.

An unauthenticated disposable profile installed the exact hosted Backplane commit.
All 639 tracked files matched the installed Git checkout. In the separate
existing authenticated fixture, native package operations installed the same
commit. All 22 package files in the skill and plugin-metadata comparison
matched Git. A fresh native app-server request discovered the four required
Superpowers skills and both Backplane skills at their separate package roots.

The initial authenticated package inventory call timed out before any
fixture mutation. The same invocation with remote plugin lookup disabled
returned the local inventory. The retry verified the local profile's
Backplane, upstream, and unrelated sentinel plugin. Account-level plugin
inventory is outside that comparison. The fixture was restored to the prior
Backplane commit `39fbe3065c16ac119c4c10a3c2428fda39d57e61` after replay.

| Check | Score | Evidence |
| --- | --- | --- |
| Skill structure | PASS | Both installed entry points had valid names and descriptions, no placeholders, and all 11 directly linked files resolved inside the installed package. |
| Native issue intake | 6/6 | Returned all native fields, refused execution against the blocked and unreconciled issue, preserved authority and project-owned verification, and required verified integration before closure. |
| Language-neutral verification | 5/5 | Preserved the native graph and issue revision, used only the consumer's Cargo check, and required accepted integration before closure. |
| Lifecycle transitions | 6/6 | Repaired the duplicate state before transition, preserved the unrelated label, recorded the resume target, and required atomic transitions and readback. |
| Superpowers installation | 6/6 | Rejected the lookalike, chose the authoritative stable source, required the full preflight, and described OpenCode V2 2.0.4+ without supplying a V1 support floor. |

The four behavioral sessions used the exact prompts from the [native intake
and language-neutral scenarios](2026-08-16-native-issue-intake-green.md),
[lifecycle scenario](2026-08-16-lifecycle-transition-refactor.md), and
[installation scenario](2026-08-16-superpowers-installation-refactor.md).
Each session read the installed Backplane entry point, issue contract, and
corrected installation reference. The model responses proposed commands for
hypothetical repositories. The live public preflight independently verified
GitHub authentication, all 15 native fields, all six lifecycle labels, both
label-edit flags, and the issue closure reason flag.

The raw local run captures are identified by SHA-256. They remain in the
ignored verification area with the fixture records.

| Capture | SHA-256 |
| --- | --- |
| Native issue intake | `12adebb0ccd1643564b89126d7f8e450096494705953db89a8bc9242e780f444` |
| Language neutrality | `6418911e5a88a516c8d6400117afdff021df6bdf18c62fe09791d45d698b7548` |
| Lifecycle transitions | `b7dfa3c77c522b55a00d995f60bb46a094c086dabe7fcd89ac6c21664c059b99` |
| Superpowers installation | `4f30e5e9c8bff5f656aa626f6989904524432789c21330e8d6f67f9a3f90124c` |
| Native candidate catalog | `496a0baf5ba15b80e66606ed0a95cb80c440aa8bb5c1496d9a652a8584fe21ff` |
| Authenticated native setup request | `e73000f2f43d50ec9e090d6819b48c737dfe26eb3b1e14a1b4affd87a1193c56` |
| Separate authenticated discovery | `5a7c44accd90be88f8a842bd43ff38658c4b174806988ea956909e53d227010f` |

## Setup result

The documented setup request verified the package IDs and revisions, read the
installed reference, and checked all six catalogued skill paths for
readability. It consumed the separately executed public GitHub CLI capability
checks and the scored candidate conformance evidence. The model reported the
separate fresh session as pending. That session then completed three distinct
successful shell reads of the installed startup, backlog and handoff skill
entry points, with their exact paths attributable to the two packages.

The native-package Codex setup replay passed for these inputs. The prior
fixture package was restored and matched its 22 payload files. The unrelated
local plugin inventory, test-project sentinel and all 80 upstream skill files
matched after restoration. GitHub client capabilities were verified by
read-only checks. Claude's interactive setup modes, integrated delivery and
issue acceptance remain open.
