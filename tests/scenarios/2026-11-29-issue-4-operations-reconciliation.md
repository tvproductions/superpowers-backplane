# Issue #4 Task 2 operations evidence reconciliation

This assessment maps the original [99-row inventory](2026-11-01-issue-4-license-and-operations.json)
to the current guides and evidence. The candidate at `a106472` and the
reviewed documentation branch have the same guide, skill and package bytes.
The [literal-block inventory](2026-11-29-issue-4-operations-continuation.json)
records the three current guide blobs and all 25 fenced blocks, including the
historical OpenCode V1 example. The earlier assessments retain their original
sources, hosts, versions and results.

Evidence used below:

- [Command replay](2026-11-29-issue-4-operations-continuation.md) records exact
  guide commands, published MIT recognition and candidate package comparisons.
- [Authenticated replay](2026-11-29-issue-4-authenticated-replay.md) records
  release-pin lifecycle, skill discovery and recovery for Codex 0.172.0 and
  Claude 2.1.332 on macOS ARM64.
- [Codex candidate setup](2026-11-29-issue-4-codex-setup-replay.md) and
  [Claude candidate setup](2026-11-29-issue-4-claude-setup-replay.md) cover
  their named setup paths at `a106472` with independent Superpowers 7.0.2.
  The [Claude conformance receipt](2026-11-29-issue-4-claude-conformance.md)
  covers the four exact behavioral prompts.
- [Codex Windows acceptance](2026-09-19-codex-installation.md) records
  sibling and absent-upstream setup at its original inputs. Its
  [branch review](transcripts/2026-09-19-codex-branch-review.md) distinguishes
  the same-marketplace sentinel control from the separate-marketplace
  pinned Git lifecycle replay.
- [Claude Windows acceptance](2026-10-26-issue-11-claude-integrated-acceptance.md#matrix)
  covers actual failure controls at Claude 2.1.311. The guide's setup and
  recovery instructions through line 163 match the current guide. The later
  Python runner and formatted code blocks have their separate command replay.
- [OpenCode V2 acceptance](2026-11-28-issue-12-opencode-v2-acceptance.json)
  scores the named setup, recovery and maintenance rows on Windows 2.1.4.
  The [v0.4.0 publication receipt](2026-11-29-v0.4.0-publication.md)
  adds installation and native Skill evidence on macOS 2.4.2.

## Fenced commands and session requests

“Observed” identifies a positive or expected-refusal test of the named
operation at the receipt's inputs. “Inspected” identifies documentation,
static comparison or equivalent host evidence with the remaining literal
steps named explicitly. “Historical” preserves a prior observation or a
retired example.

| Inventory IDs | Disposition and applicable evidence |
| --- | --- |
| `codex-block-01`, `codex-block-02`, `codex-block-03`, `codex-block-04`, `codex-block-05` | Observed. All five literal blocks, candidate lookup refusal and stage-by-stage native catalog were verified in command replay. Authenticated lifecycle adds actual installed skill reads, removal, injected verification failure and rollback. |
| `codex-session-56` | Observed in Codex candidate setup with actual `gh` capabilities, independently scored conformance and a separate fresh session with three successful installed skill reads. |
| `claude-block-01`, `claude-block-02`, `claude-block-03` | Observed in command replay using the exact PowerShell clone/validation, local-directory install and read-only issue intake. Occupied destination refusal preserved the fixture. |
| `claude-block-04`, `claude-session-99` | Observed sibling setup through the documented `--plugin-dir` launch and the exact setup request in the three modes. The PowerShell wrapper parsed. The host operator ran the native inventory and capability checks and, after approval was requested, the official acquisition commands. Startup inventory and separate actual Skill results supply discovery. |
| `claude-block-05`, `claude-block-06`, `claude-block-07`, `claude-block-08`, `claude-block-09`, `claude-block-10`, `claude-block-11`, `claude-block-12`, `claude-block-13` | Observed. Command replay ran all nine exact Python blocks, including unavailable-source refusal before mutation. Authenticated replay supplies actual installed Skill results or expected absence after the applicable stages, immediate protected-state comparisons and restoration after an injected verification failure. |
| `opencode-block-01`, `opencode-block-03` | Observed in V2 acceptance rows `L-install` and `S-native` and v0.4.0 installation. The package pin and plural `plugins` configuration identify the exact sources. |
| `opencode-block-02` | Historical. The guide labels the singular `plugin` example as unsupported V1 syntax and instructs adopters to use V2. The current canonical reference refuses V1 before setup changes. |
| `opencode-block-04`, `opencode-session-95` | Observed. V2 fresh discovery and v0.4.0 installation record three actual native Skill results with separate sources. |
| `opencode-block-05` | Added since the original inventory. Observed in current-guide setup evidence for `S-native`, `S-sibling`, and `S-absent`, including read-only issue/capability checks. |
| `opencode-block-06` | Added since the original inventory. Observed exact-candidate lookup and unavailable-candidate preservation in `L-update` and `L-unavailable-source`. |
| `opencode-block-07` | Added since the original inventory. Observed the pinned V2 configuration operations in `L-repeat`, `L-update`, `L-rollback`, `L-failed-verification-recovery`, `L-uninstall` and `L-test-restore`. |

## Codex guide prose

| Inventory IDs | Current location and disposition |
| --- | --- |
| `codex-prose-003`, `codex-prose-007` | Introduction and Requirements. Inspected project-runtime neutrality and separate upstream ownership. Command replay and candidate setup verify host, package provenance and `gh`. |
| `codex-prose-013`, `codex-prose-052` | Install the Backplane package. Command replay verifies the reviewed source, package metadata, requested pin and protected plugin inventory. Candidate setup verifies one effective fixture installation and prior-package restoration. |
| `codex-prose-056`, `codex-prose-058`, `codex-prose-060`, `codex-prose-062` | Request setup in a new Codex session. Candidate setup verifies the existing-native path with the exact prompt, one effective Backplane, separate upstream, the full issue-capability surface, and three separately attributed fresh skill reads. The sibling and absent paths retain their Windows acceptance evidence. |
| `codex-prose-066`, `codex-prose-068`, `codex-prose-093`, `codex-prose-114`, `codex-prose-138`, `codex-prose-140` | Change or restore a pinned Backplane revision. Command replay verifies pin lookup, update, rollback and remove-only behavior. Authenticated replay compares exact payloads, fresh reads or expected absence, unrelated local plugins, upstream and consumer files. Account-level plugin inventory is outside the local-preservation assertion. |

## Claude guide prose and recovery

| Inventory IDs | Current location and disposition |
| --- | --- |
| `claude-prose-003`, `claude-prose-007` | Introduction and Requirements. Reviewed with the native Claude installation, separate upstream provenance and `gh` checks in candidate setup. |
| `claude-prose-014`, `claude-prose-061` | Clone and inspect the reviewed Backplane revision. Command replay verifies exact source, strict package validation, and occupied destination refusal. |
| `claude-prose-065`, `claude-prose-076`, `claude-prose-080` | Install the Backplane plugin. Command and authenticated replays distinguish a directory marketplace loading in place from the hosted immutable package. Preserve the prior install/catalog and record its source before replacement. |
| `claude-prose-084`, `claude-prose-095`, `claude-prose-097`, `claude-prose-099`, `claude-prose-103`, `claude-prose-105` | Check the target issue and request setup. Command replay verifies the literal read-only preflight. Candidate setup records the exact request, public help capabilities and native inventory replies with unchanged full issue intake. |
| `claude-prose-113`, `claude-prose-115`, `claude-prose-140`, `claude-prose-142` | Select the upstream source. Candidate setup independently observes native, sibling and absent inputs. The absent agent requested the exact official commands, verified the host operator's acquisition after resumption, and completed separate fresh discovery. |
| `claude-prose-146` | Stop and recovery rules. Command and authenticated replays check prior, unrelated, consumer, upstream and issue state at their exercised failure and restoration stages. The named Windows controls below retain their original identities. |
| `claude-recovery-150` | Historical Windows controls `lookalike-source` and `versionless-package`. Corrected-candidate Claude conformance separately exercises the lookalike decision as a simulation. |
| `claude-recovery-151` | Historical Windows control `duplicate-backplane`. The current one-package candidate comparison is a positive control. |
| `claude-recovery-152` | Historical Windows controls `dirty-adoption` and `dirty-update-refusal`. Current installation simulation refuses the dirty lookalike without changing it. |
| `claude-recovery-153` | Observed occupied-checkout refusal with the literal clone block on macOS, and in Windows `occupied-destination`. |
| `claude-recovery-154` | Historical Windows controls `gh-auth-failure`, `gh-intake-failure`, `gh-label-failure` and `gh-closure-failure`. Current candidate preflight verifies the positive capability paths. |
| `claude-recovery-155` | Historical Windows control `missing-upstream-skill` and current hypothetical incomplete checkout refusal. No distinct native incompatible-Claude-host or incompatible-source replay was observed in the current candidate runs. The recorded recovery is to select a documented compatible source while preserving the prior installation and repeat preflight. |
| `claude-recovery-156` | Windows `unauthenticated-host` control verifies sign-out refusal with no model execution. macOS command replay ran signed out and the subsequent authenticated replay verified the recovered profile. |
| `claude-prose-158`, `claude-prose-160`, `claude-prose-162` | Stop and recovery rules. Candidate setup reports effective identities and read-only checks, and three attributed fresh Skill calls exercise discovery. The replay used the native startup inventory for the Custom commands listing. The literal interactive `/help` display was not separately captured. |
| `claude-prose-166`, `claude-prose-172`, `claude-prose-177`, `claude-prose-263`, `claude-prose-267`, `claude-prose-275` | Pinned hosted-source lifecycle. The former runner line now uses the consuming project's approved Python execution policy. Command replay used Backplane's locked Python, and the child-scoped hosted catalog and exact prior payload were checked. Authenticated replay verifies installed identities and unrelated state. |
| `claude-prose-288`, `claude-prose-298`, `claude-prose-305`, `claude-prose-315`, `claude-prose-321`, `claude-prose-334`, `claude-prose-345`, `claude-prose-354` | Repeat install and update, Rollback and failed candidate preflight, and Backplane-only uninstall and test restoration. Command and authenticated replays retain the tested release pins and stage-specific native observations, including expected absence, unavailable source and restoration after injected discovery failure. |

## OpenCode guide prose

| Inventory IDs | Current location and disposition |
| --- | --- |
| `opencode-prose-003`, `opencode-prose-009`, `opencode-prose-012` | Guide introduction replaces smoke-only status with V2 ownership and evidence from #12. The prior V1/V2 smoke remains historical. |
| `opencode-prose-017`, `opencode-prose-026` | Prerequisites. V2 floor 2.0.4 and `F-below-floor`; no runtime is required in the adopter project. V1 support is deprecated. |
| `opencode-prose-032`, `opencode-prose-036`, `opencode-prose-042`, `opencode-prose-048` | Choose an immutable source. V2 `L-install` and exact release discovery support the public Git pin. The local Git spelling is fixture guidance, distinct from the hosted-source installation used for release acceptance. |
| `opencode-prose-056`, `opencode-prose-061`, `opencode-prose-072`, `opencode-prose-083` | Configure the package. `S-native`, `S-sibling`, and `S-absent` exercise the independent entries and preservation. The singular V1 form is historical and the plural V2 form is current. |
| `opencode-prose-091`, `opencode-prose-098`, `opencode-prose-105`, `opencode-prose-110` | Start a fresh session and verify, followed by Verify V2 setup. Current V2 acceptance and the v0.4.0 installation identify the correct project and wait for the intended inventory and three actual Skill results. The macOS initial working-directory mismatch and successful bounded retry remain in the release receipt. |
| `opencode-prose-118` | Maintain OpenCode V2. `L-update`, `L-rollback`, `L-uninstall` and recovery tests supply the observations missing from the old guide. No inference from V1 smoke or macOS package discovery is needed. |

The current OpenCode setup prose also adds three upstream modes and five
recovery categories. The V2 matrix covers the modes and maps recovery to
`F-lookalike`, `F-versionless`, `F-missing-skill`, `F-duplicate`,
`F-collision`, `F-dirty-adopt`, `F-dirty-update`, `F-incompatible`,
`F-gh-auth`, `F-gh-intake`, `F-gh-label`, `F-gh-close`, and
`F-unauthenticated`. Its maintenance prose is mapped to the `L-*`
operations above. A later macOS release verified readiness and discovery only
for the operations in its receipt.

## Issue criteria

| Criterion | Current assessment |
| --- | --- |
| AC1. GitHub recognizes the approved license. | SATISFIED. Hosted SPDX MIT and root blob `a87a7d852be1ddbc40ef23d1639b802bf09a90f0` match the approved license and current tree. |
| AC2. Accurate supported, experimental and out-of-scope wording. | Local review evidence. The README and adopter operations guide match the V2-only scope and keep evidence limited to its tested host and source. Integrated verification remains pending. |
| AC3. Independently followable setup, update, rollback and removal. | UNKNOWN for completed acceptance. The table links the exact command and runtime observations and identifies where only historical control, static wrapper parsing, native inventory equivalent, or a simulation is available. Current-host negative Claude compatibility and the literal interactive Help display are not established. Integrated replay is pending. |
| AC4. No required Projects, IssueOps or consuming-project runtime. | Local review evidence. README and adopter operations say this explicitly. The language-neutral scenarios independently exercise consumer-owned verification. Integrated verification remains pending. |

This assessment preserves #4 as open and active, and #6 remains its blocked
pilot. The work branch and its evidence have not been integrated.
