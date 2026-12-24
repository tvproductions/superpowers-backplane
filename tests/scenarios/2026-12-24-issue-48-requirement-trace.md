# Which v0.3.0 evidence can a maintainer reuse?

**[Backplane #48](https://github.com/tvproductions/superpowers-backplane/issues/48) · December 24, 2026 · Manual evaluation**

The release contains the implementation and its evidence correction. We can
recover the decision and the work it covered. **The historical round trip
remains open.** The reverse account found the behavior but omitted several
identities. The records checked also leave acceptance of the correction
unattributed. A later candidate cannot borrow a verified outcome from this review.

## Scope and authority

Use [approved Draft 7](../../docs/superpowers-backplane/specs/backplane-1.0-prd.md#draft-7-approval)
at `d8234ac63682dea7d23d15128b9c4d7ed38e24b4` to judge the trace (BP-R015) and currency (BP-R006).
The outcome under review is covered reuse in Backplane's own implementation,
bounded to the following [#37 clauses at delivery](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/docs/superpowers-backplane/specs/2026-11-15-architectural-decision-integration-intake.md#acceptance-criteria).

- AC2: A retrievable applicable approved decision is cited/reused and covered work proceeds without a duplicate ADR or redundant architectural approval request. Labels, indexes, spec/plan/release assent, green checks and capture acceptance confer no architectural approval.

- AC5: Backplane's own binding has source-linked actual ADR approval/reuse during this implementation and an independent alignment review. Fictional fixture responses do not substitute for real internal use.

The maintainer replied “proceed with native execution” after the in-chat review of the
[revised plan](../../docs/superpowers-backplane/plans/2026-12-24-issue-48-requirement-trace.md) at `39513d50d30c8cbbf359fd5565fa57b0c9f5c3d9`, SHA-256 `ca0a77d5107db012c59ced6f2d12e61d603c895d4eb7c96dca20a1d2b7fe1444`.
This authorizes the exercise and reviewer setup. The [design](../../docs/superpowers-backplane/specs/2026-12-24-issue-48-requirement-trace-design.md)
at `11f7b4fadaabc292e5e59000609fd962d52de13b` has [separate approval](../../docs/superpowers-backplane/specs/2026-12-24-issue-48-requirement-trace-design-approval.md).
The consumed #48 revision was `2026-12-24T15:08:02Z`. The approval-reference and
lifecycle updates at `2026-12-24T16:32:00Z` and `2026-12-24T16:32:09Z` preserved scope and criteria.
It was an open Task under #44, with no children or blockers.

## Independent accounts

The reverse reviewer ran first in a fresh read-only session. Its only task inputs were:

```text
https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.3.0

What did this release promise about reusing approved decisions, and how did Backplane demonstrate and independently review that behavior?
```

The reviewer used repository startup instructions, the release and tagged records.
The command log showed no access to the forward account, #48, its design or plan.
The reverse session had already exited before the forward account was sealed.
The controller recorded both file hashes before opening the reverse response.
The first account below is the native executor's work with the approved design in view.
For replay, hash each section's content excluding its heading and digest line, in
UTF-8 without BOM and LF endings. Include the terminal LF for the forward text only. Keep any later corrections
in the comparison.

### Forward account

SHA-256 `f021f4669b2ff65efde890f5592a345bd8a9f9e8f27eb0842dfff87f169e38ea`

**Claim and outcome.** Follow only the reuse and real internal alignment obligations of the November 15 design, edition design-1 (November 15 files below are at v0.3.0 unless qualified). AC2 and AC5 in the preserved intake are the stable clause locators. The outcome was Backplane applying the host project's approved decision at existing checkpoints in its own ADR integration. The December Draft 7 requirements assess this exercise. They did not govern the November delivery.

**Authority → outcome.** Read `docs/superpowers-backplane/specs/2026-11-15-architectural-decision-integration-{design,intake}.md` and `docs/superpowers-backplane/plans/2026-11-15-architectural-decision-integration.md`. The design records maintainer approval and the separate naming clarification. The owner plan binds #37 to 2026-11-15T18:53:19Z and says the approved body matched intake. The plan records the maintainer's native execution approval of 18ee7b53b7e900aa31b687a1de098aec138a152e. Its later execution capture reconciles the ready and active edits. The qualification report corroborates the active revision. My complete native read of #37 at 2026-11-15T23:23:38Z returned closed/completed, no labels, parent, children, blockers, blocking edges or closing PRs. Its body matched the intake after normalizing line endings and trimming the end. The edit query returned zero edits. Its events show lifecycle changes and closure. Keep the plan's contemporary statement distinct from a fresh historical API snapshot. GitHub supplies no parent edge to #44 here.

**Decision → work.** Resolve the starter contract and policy at the design's pinned starter revision f42e6f186f062493c09fc2c2dc935e9a64310e33 as historical context. The applicable authority is the owning project's edition 1. Git proposal 335bd2575eeaae92ce094582cd11dccf18f37b41, `docs/superpowers-backplane/specs/proposals/ADR-0001-001-reference-decisions-through-existing-checkpoints.md`, and the tagged reviewed text have identical SHA-256 `5a39dcb0db8553af4a30d4acdbd57461c9a62d9a2f72da285caa57ceb0630d7b`. The November 15 project-maintainer response in [the approval transcription](../../docs/decisions/approvals/ADR-0001-001-approval.md) identifies the repository, decision, edition, reviewed bytes and approval separately from design assent. The transcript is the durable source. The reviewed proposal, recorded decision and plan predate implementation. Administrative status and filename changes preserve the decision's responsibility split.

**Work → evaluation.** Read the focused `skills/managing-superpowers-backlog/references/architectural-decisions.md` and the project binding in the tagged tree. See the integration Markdown, its adjacent JSON and the independent final review under `tests/scenarios/2026-11-15-adr-*`. Each result below is scoped to the internal use and tested surfaces. The implementation controller records the qualification. The independent reviewer checks alignment on 3ec6819aeaaab6d90d4b2078ed86e351805103f1. These facts distinguish observed execution from acceptance of the final correction.

| #37 obligation | Evidence and observation | What the observation establishes |
| --- | --- | --- |
| AC2 · retrieve, cite, apply | Approved plan binding, actual reviewed digest, integration internal-use section and B02/B05. Three exact-byte positive cases continued. | Reuse observed for covered work. |
| AC2 · avoid duplicate decisions and repeated requests | One applicable decision in the shipped collection. The November plan instructs reuse and the integration stop/continue record reports covered continuation without a duplicate request. | Supported within the recorded routes and case scope. |
| AC2 · reject substitute authority | Tagged reference, B04, B10 and B12, and missing/wrong-edition controls. Design and plan assent, labels, indexes, green checks, release assent and accepted capture carry no independent decision authority. | The sources support the rule. Tested refusals apply to the exercised inputs. |
| AC5 · real internal use | The retained human approval, source-linked reuse in the owner plan and actual application in the integration report connect the binding to this implementation. | Direct internal evidence. The exercises alone could never establish that use. |
| AC5 · independent alignment | The fresh independent reviewer reports checking the approval hash, routing, typed collections, preserved schema and alignment at 3ec6819aeaaab6d90d4b2078ed86e351805103f1. | Independent review at that revision. Scope beyond the reviewed source needs reconciliation. |

**Contributions → inclusion.** 3ec6819aeaaab6d90d4b2078ed86e351805103f1 implements the focused reference and qualifies binding behavior. The reviewer flagged missing precise applicability for shared cases. Its child 39fbe3065c16ac119c4c10a3c2428fda39d57e61 changes only `tests/scenarios/2026-11-15-adr-integration.md` and `tests/scenarios/2026-11-15-adr-final-review.md` (39 insertions each). The runtime, policy input, test definitions, JSON case outputs and qualification archive are unchanged. The tag adds the per-case explanation and review disposition. The exact upstream evaluation at 0bdab63fc503c6b36e2dd487932689b4e555e41a matches the cited procedure and template identities. These are the reasons I would retain the earlier observations within their original limits:

- B01, B02, B03 and B04 use the same missing-choice stop, existing-decision reuse, conflict and insufficient-assent rules. Targeted stops, exact-byte continuation, contradictory delivery and approved-plan-only refusals exercise the new routing.
- B05 and B06 preserve the approval interaction and exact edition check. Qualification restored original bytes and corrected hash confounders for the wrong-edition controls.
- B07 retains dependent-only pause. Active actions demonstrate continuation of independent work. B08 and B09 delegate editorial and replacement rules to the same owner and use unchanged naming and drift controls.
- B10 preserves uncertainty when approval is unavailable. B11 keeps histories independent under regrouping. B12 uses the unchanged mismatch review, even when syntax passes. B13 keeps permission for local changes separate from publication.
- B14 preserves unavailable-input behavior and the previous pair. B15 retains actual user initiation. B16 leaves missing rationale unresolved. The shared results cover their observed Windows Codex context only. Reuse does not extend qualification to other hosts.

**Inclusion → receipt.** Git and GitHub agree on annotated tag object cf081471a6f419e9978865022cc8b78a9698ed17 → 39fbe3065c16ac119c4c10a3c2428fda39d57e61. The release names this exact source. The later receipt cc0910aeb2d190aefeb04f15533ab82cc29a137e descends from it and names the same object and commit in `tests/scenarios/2026-11-15-adr-publication.json`. CI https://github.com/tvproductions/superpowers-backplane/actions/runs/43772211920 succeeded on that SHA across three platforms. The receipt's author reports independent review passed after the repair. The review explicitly disclaims human assent and its baseline is the parent. No issue discussion, closing PR or correction commit comment surfaced a separate acceptance of the exact corrected revision with an identified evaluator and scope. Authorship, publication and closure alone cannot establish that check. Correction acceptance and the affected integrated claims remain `UNKNOWN`. Preserve the observed behavior and the earlier review at their own revisions.

### Reverse account

SHA-256 `70299a61d011b32f5a92cfdf8ddece2e316c830bfb1774afc61eb031d6e299fe`

**Backplane v0.3.0 promised to reuse an approved architectural decision whenever it still covered the work.** The agent should cite it and continue without creating a duplicate decision record, asking for approval again, or restarting an approved workflow. If approval is missing, conflicting, or for the wrong edition, only dependent work pauses. Independently authorized work can proceed. The project retains approval authority, and Backplane carries the evidence through its existing `checkpoint/v1` records. [Release notes](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.3.0) · [Shipped decision rules](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/skills/managing-superpowers-backlog/references/architectural-decisions.md)

**Backplane applied that rule to its own implementation.** The maintainer explicitly said, “Approve Backplane ADR-0001 edition 1 as written.” Backplane preserved the reviewed proposal, its SHA-256 hash, and the response separately from design approval. It then followed that decision by adding guidance at existing checkpoints and using existing records for the decision, approval, and review evidence. [Approval capture](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/docs/decisions/approvals/ADR-0001-001-approval.md) · [ADR-0001](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/docs/decisions/ADR-0001-001-reference-decisions-through-existing-checkpoints.md)

**Backplane tested both when to proceed and when to stop.** Across design and planning, start, active work, review, and handoff capture, missing or wrong-edition approval blocked dependent work while independent README fixes went through. Exact approval allowed covered edits to proceed. In one review, the approved decision required local behavior, but the implementation used remote behavior. The reviewer required changes even though syntax checks passed. Invalid capture attempts also preserved the previously accepted checkpoint files. Native behavior was observed on Windows Codex 0.169.0, with the model identity unknown. [Qualification report](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/tests/scenarios/2026-11-15-adr-integration.md)

**A fresh, read-only reviewer independently checked the approval hash, implementation alignment, all 300 archived manifest entries, transcripts, and actual file changes.** The sole Medium finding concerned traceability. Backplane had claimed reuse of 16 upstream test results without linking the exact evidence or explaining why each applied. It added immutable source links and a case-by-case explanation before release. The correction changed documentation only, and no other actionable findings remained. [Independent review](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/tests/scenarios/2026-11-15-adr-final-review.md)

## Comparison and disposition

The links below describe what a reviewer can recover **after** the two lookups.
A link discovered during comparison cannot supply an omitted independent result.

| Relationship | Forward sources and revisions | Independent return from the release |
| --- | --- | --- |
| Approved behavior → work | [design-1](https://github.com/tvproductions/superpowers-backplane/blob/18ee7b53b7e900aa31b687a1de098aec138a152e/docs/superpowers-backplane/specs/2026-11-15-architectural-decision-integration-design.md), [intake](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/docs/superpowers-backplane/specs/2026-11-15-architectural-decision-integration-intake.md) AC2 and AC5 → [#37](https://github.com/tvproductions/superpowers-backplane/issues/37) `2026-11-15T18:53:19Z`. | Recovered covered reuse and real use. Omitted the exact requirement, source revision, issue, criteria and scope reconciliation. |
| Work → authorization | [Plan as approved](https://github.com/tvproductions/superpowers-backplane/blob/18ee7b53b7e900aa31b687a1de098aec138a152e/docs/superpowers-backplane/plans/2026-11-15-architectural-decision-integration.md) → [execution binding](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/docs/superpowers-backplane/plans/2026-11-15-architectural-decision-integration.md). Native relationship snapshot below. | Issue-bound plan, approvals of design and plan, and native edges absent. |
| Decision → applicable implementation | [Proposal](https://github.com/tvproductions/superpowers-backplane/blob/335bd2575eeaae92ce094582cd11dccf18f37b41/docs/superpowers-backplane/specs/proposals/ADR-0001-001-reference-decisions-through-existing-checkpoints.md) → [reviewed bytes](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/docs/decisions/approvals/ADR-0001-001-reviewed.txt) → [human response](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/docs/decisions/approvals/ADR-0001-001-approval.md). | Located the actual edition and response independently. The release links support retrieval. The answer omits the reviewed digest. |
| Reuse → integration → correction | [Implementation](https://github.com/tvproductions/superpowers-backplane/commit/3ec6819aeaaab6d90d4b2078ed86e351805103f1) → [two-file repair](https://github.com/tvproductions/superpowers-backplane/commit/39fbe3065c16ac119c4c10a3c2428fda39d57e61). | Found the behavior, tests and finding. The account omits both exact contribution identities. |
| Evaluation → acceptance | [Controls](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/tests/scenarios/2026-11-15-adr-integration.json) and [independent alignment report](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/tests/scenarios/2026-11-15-adr-final-review.md). | Same alignment and repair reported. Neither account identifies who checked and accepted the corrected revision. |
| Integrated tree → publication | [Release](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.3.0), [CI](https://github.com/tvproductions/superpowers-backplane/actions/runs/43772211920) and [later receipt](https://github.com/tvproductions/superpowers-backplane/blob/cc0910aeb2d190aefeb04f15533ab82cc29a137e/tests/scenarios/2026-11-15-adr-publication.json). | Located the release and tagged files. The returned account omits the exact Git object chain and later receipt. |

**Native replay.** From the verified repository, repeat the [complete issue read](../../skills/managing-superpowers-backlog/references/github-issue-contract.md#required-intake)
separately for #37 and #48. For #37 also query `gh api repos/{owner}/{repo}/issues/37/events --paginate`,
`gh issue view 37 --json comments`, GitHub's issue `userContentEdits` count,
and `gh api repos/{owner}/{repo}/commits/39fbe3065c16ac119c4c10a3c2428fda39d57e61/comments`. The native plan
consumed the open designing leaf. Its execution addendum records lifecycle-only
reconciliation through `2026-11-15T22:11:37Z`. The next visible changes moved the issue to review
and closed it at `2026-11-15T23:23:38Z`. The readback returned no edits and no comments.
The closed body still matches the tagged intake under the normalization above.
No closure PR, parent or dependency supplies a missing link. #44 → #48 belongs
to the December exercise.

**Reproduction.** Read the original November files at their Git revisions.
For ADR-0001 compare the original proposal and reviewed text from raw Git blobs
before comparing their digest with the receipt. The approved design cites a
shared policy and contract for context. The November owner design and binding
supply the Backplane obligation. The authority of the decision remains with
the recorded human approval. The [upstream evaluation](https://github.com/tvproductions/gz-skills/blob/0bdab63fc503c6b36e2dd487932689b4e555e41a/docs/evidence/2026-11-15-adr-canonical.json) reports
16 passes with matching procedure and template hashes. This readback checks
recorded results and their applicability, without replaying host sessions.
Use `gh release view v0.3.0`, `gh api repos/{owner}/{repo}/git/ref/tags/v0.3.0`
and `gh api repos/{owner}/{repo}/git/tags/cf081471a6f419e9978865022cc8b78a9698ed17`. Compare the tag and peeled
source above with `git diff v0.3.0^1 v0.3.0` and the source stored in
`git show cc0910aeb2d190aefeb04f15533ab82cc29a137e:tests/scenarios/2026-11-15-adr-publication.json`. The correction SHA is the
published target. The receipt is a later evaluation of that target.

**Historical evaluation H0.** AC2 has observed support for reuse, covered continuation
and refusal of substitute authority. AC5 has source-linked real use and independent
alignment review of the implementation. Both rely on the corrected explanation of
what the qualification covers. The [review](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/tests/scenarios/2026-11-15-adr-final-review.md)
records the disposition. The [publication note](https://github.com/tvproductions/superpowers-backplane/blob/cc0910aeb2d190aefeb04f15533ab82cc29a137e/tests/scenarios/2026-11-15-adr-publication.md)
reports a pass. Neither names an evaluator who accepted the correction against
the tagged inputs. The later assessment therefore records AC2 `UNKNOWN`, AC5
`UNKNOWN`, combined `UNKNOWN` at v0.3.0. Earlier observations stay attached to
their original sources. BP-R015 remains **open**. To resolve it, retrieve scoped
acceptance of the correction and repeat the independent lookup from the release
in a new session that can recover the missing identities without a hint.
