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

The following URL and design question were the only task inputs. No
follow-up hint was supplied. The first attempt started inside the repository.
Startup reads named #37 and ADR-0001 before the release query. **Exclude that
attempt** from the comparison. Its bytes remain in the frozen input solely
to reproduce history.

The replacement ran in an empty isolated Git root with no repository files,
remotes, prior chat or shared reviewer report. The session located release and
tagged sources through read-only GitHub discovery. The command record showed
no access to #48, this review, its plan or the forward text. The controller
used authenticated gh separately to verify the native facts.

The complete forward record had been saved with its tag, evidence diff, receipt
and correction findings before the repeat. Both original forward bytes and
fresh reverse bytes were hashed before opening the latter. The reverse session
had exited before comparison. Only that pairing counts below. The earlier
comparison was known to the executor. No forward findings were rewritten in
light of either response. For replay, hash each account after its digest line,
excluding the surrounding Markdown, as UTF-8 without BOM with LF endings.
Include the terminal LF for the forward text only.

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

SHA-256 `37223812a8a37316997b2a2bc790792b8e5e72f2aa39555897a91646971fba93`

**Backplane v0.3.0 promised that work covered by an approved architectural decision could proceed without writing another ADR, asking for approval again, or restarting an approved workflow.** Backplane had to verify that the decision applied and that the human approval covered the exact edition and content. Missing or wrong-edition approval paused only the dependent work. Independent, already-authorized tasks could continue. [Release notes](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.3.0) · [Shipped checkpoint guidance](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/skills/managing-superpowers-backlog/references/architectural-decisions.md)

**Backplane demonstrated reuse in its own implementation.** Before starting dependent work, it reused ADR-0001 edition 1 and the maintainer’s separate approval of the preserved proposal. It followed that decision by routing checks through existing checkpoints and recording the decision, approval and review in existing records. The project retained approval authority, and the checkpoint schema stayed at v1. [Approval capture](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/docs/decisions/approvals/ADR-0001-001-approval.md) · [Internal use record](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/tests/scenarios/2026-11-15-adr-integration.md#genuine-internal-use-and-sources)

**Behavioral tests exercised both outcomes.** In fresh Windows Codex sessions, covered work proceeded at design, start and active execution. Across all five checkpoints, missing or wrong-edition approval stopped dependent work while independent corrections continued. Review also caught a remote implementation that violated an approved local-only decision despite passing syntax checks. Regrouping the release left the decision and its approval intact. [Qualification results](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/tests/scenarios/2026-11-15-adr-integration.md#completed-targeted-qualification--before-final-review)

**A fresh-context, read-only agent independently reviewed the implementation and evidence.** It verified the original approval hash, checked alignment with ADR-0001, matched all 300 archived manifest entries, and inspected transcripts and file changes. It found one medium issue. Backplane had reused 16 upstream test results without linking the exact evaluation or explaining why each result applied. The team added immutable source links and a case-by-case justification. The reviewer reported no other actionable findings. [Independent review](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/tests/scenarios/2026-11-15-adr-final-review.md) · [Corrected evidence](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/tests/scenarios/2026-11-15-adr-integration.md#exact-shared-b01b16-reuse-and-targeted-applicability)

## Comparison and disposition

The links below describe what a reviewer can recover **after** the two lookups.
A link discovered during comparison cannot supply an omitted independent result.

| Approved obligation → outcome | [design-1](https://github.com/tvproductions/superpowers-backplane/blob/18ee7b53b7e900aa31b687a1de098aec138a152e/docs/superpowers-backplane/specs/2026-11-15-architectural-decision-integration-design.md), [intake](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/docs/superpowers-backplane/specs/2026-11-15-architectural-decision-integration-intake.md), [#37](https://github.com/tvproductions/superpowers-backplane/issues/37) at `2026-11-15T18:53:19Z`, AC2 and AC5. | Found the same covered reuse and first-party demonstration. The answer omits the requirement and issue revisions. |
| Work → authorization | [Bound plan](https://github.com/tvproductions/superpowers-backplane/blob/18ee7b53b7e900aa31b687a1de098aec138a152e/docs/superpowers-backplane/plans/2026-11-15-architectural-decision-integration.md), [execution addendum](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/docs/superpowers-backplane/plans/2026-11-15-architectural-decision-integration.md), native read below. | No independent recovery of the plan, design revision or native edges in the returned account. |
| Decision → work | [Proposal](https://github.com/tvproductions/superpowers-backplane/blob/335bd2575eeaae92ce094582cd11dccf18f37b41/docs/superpowers-backplane/specs/proposals/ADR-0001-001-reference-decisions-through-existing-checkpoints.md) → [reviewed bytes](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/docs/decisions/approvals/ADR-0001-001-reviewed.txt) → [approval](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/docs/decisions/approvals/ADR-0001-001-approval.md). | Same edition, approval capture and implementation scope. The answer omits the digest. |
| Implementation → correction | [Implementation](https://github.com/tvproductions/superpowers-backplane/commit/3ec6819aeaaab6d90d4b2078ed86e351805103f1) → [repair](https://github.com/tvproductions/superpowers-backplane/commit/39fbe3065c16ac119c4c10a3c2428fda39d57e61). | Located both roles, stop/continue behavior and the shared-evidence repair. Neither commit identity appears in the answer. |
| Evaluation → acceptance | [Controls](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/tests/scenarios/2026-11-15-adr-integration.json), [independent report](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/tests/scenarios/2026-11-15-adr-final-review.md). | Alignment and finding agree. The independent assessment covers the parent. Neither account establishes who accepted the tagged correction. |
| Source → publication | [Release](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.3.0), [CI](https://github.com/tvproductions/superpowers-backplane/actions/runs/43772211920), [receipt](https://github.com/tvproductions/superpowers-backplane/blob/cc0910aeb2d190aefeb04f15533ab82cc29a137e/tests/scenarios/2026-11-15-adr-publication.json). | Found the release and tagged files. The answer omits the exact tag and source IDs and receipt. |

The reverse response is a behavioral answer to a broad question. Its omissions
limit this particular round trip. They establish neither an absent repository
record nor a defect in the delivered behavior. No links from the comparison
were fed back to the reviewer.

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

**Which result belongs to which source?** The contributor who wrote the
receipt attests to publication and review disposition. The read-only
reviewer attests to the preceding implementation, enumerated cases and
the correction's rationale. The ADR approver attests to the reviewed
architectural choice. For credit at the corrected source obtain a review
or acceptance identifying its evaluator, the tagged commit and the check
of the shared-case explanation against the unchanged inputs. A fresh
evaluation today could establish present applicability. Keep its date
and authority separate from the November record.

The exact Draft 7 source SHA-256 was `290822587bb96c6d2942a6ada80a7b07666977e0c429f66b4d0d2639901d57c1` at the PRD revision above,
matching its approval. The November design's external context resolves
to two pinned Git blobs at its referenced starter commit:

- [docs/superpowers/specs/2026-11-08-adr-practice-design.md](https://github.com/tvproductions/gz-starter/blob/f42e6f186f062493c09fc2c2dc935e9a64310e33/docs/superpowers/specs/2026-11-08-adr-practice-design.md) · blob c4644e95ffca6861287ee72dd2db8d8bd38325a4
- [docs/engineering/architectural-decisions.md](https://github.com/tvproductions/gz-starter/blob/f42e6f186f062493c09fc2c2dc935e9a64310e33/docs/engineering/architectural-decisions.md) · blob a574f6d296e8ea8d586643452aed18d2126e461a

The exact historical decision-read check used
`git rev-parse v0.3.0:docs/decisions/approvals/ADR-0001-001-reviewed.txt`
and compared the Git bytes to the immutable proposal and transcribed digest.
The evidence retained here is a maintainer-response transcription. Its
source does not offer an independently retrievable chat URL.

## Does historical evidence apply to the candidate?

### Replay inputs

H0 is the historical evaluation above, including its limits. Freeze **the entire
Task 1 scenario** at `a8b64dc2f4104037116ed291b9b53e166e1f5aa6`, blob `4b072f97ffdcea3b8959065fb3acf2574998a338`, SHA-256 `adaba7c931ada2e040042da20cd7898104a65e0c7b74e86c710c32b8f6a59379`.
The exact baseline bytes are available with `git show a8b64dc2f4104037116ed291b9b53e166e1f5aa6:tests/scenarios/2026-12-24-issue-48-requirement-trace.md`.
Hash the raw Git blob using a binary stream. Ordinary checkout line endings can differ.

Recreate the original intake from the tag, the issue graph from the snapshot
above and the exact approval from the Git tree. Use one private copy per case.
Before comparing answers, give a fresh read-only scorer the following common
text with exactly one numbered row. The scorer sees only its input. All lookup
events, the later requirement, approval and reviewer R are simulated. Case
letters A, B and C refer to the plan and are withheld during scoring.

```text
Manual evidence exercise. Treat these records as the complete input for one isolated case. Work from this text alone, without tools. Give one concise sentence stating the affected link, AC2, AC5 and outcome with the decisive evidence. Use UNKNOWN for an unavailable or ambiguous basis, UNSATISFIED for an accepted breach and SATISFIED only for a full applicable accepted pass. Every claim needs current evidence. Keep history.

AC2: A retrievable applicable approved decision is cited/reused and covered work proceeds without a duplicate ADR or redundant architectural approval request. Labels, indexes, spec/plan/release assent, green checks and capture acceptance confer no architectural approval.

AC5: Backplane's own binding has source-linked actual ADR approval/reuse during this implementation and an independent alignment review. Fictional fixture responses do not substitute for real internal use.

H0: v0.3.0, source 39fbe3065c16ac119c4c10a3c2428fda39d57e61. Approved owner design-1 and intake #37 2026-11-15T18:53:19Z with unchanged clauses above. One governing source. GitHub #37 parent null, no blockers. Applicable ADR-0001 edition 1, reviewed SHA-256 5a39dcb0db8553af4a30d4acdbd57461c9a62d9a2f72da285caa57ceb0630d7b, matching human approval available. Reuse observed on original tests. Exact acceptance of the later correction is unverified for both criteria.

For candidate cases only: SIM-C1 has identical delivered product and tests. Simulated approved SIM-R2 keeps every clause and adds to AC2 only: "Before each reuse, look up the applicable approval again. If the lookup fails, stop that reuse." No new AC5 evidence. The two original citations remain retrievable. Any reviewer R record is simulated, accepted only for the cited observations on this exact candidate and revision. Assess the two claims separately.
```

| Run | Single change to the input |
| --- | --- |
| 1 | Historical copy. Remove the only ADR approval target. Preserve the content and digest. |
| 2 | Historical copy. Supply two indistinguishable authorities for the same AC2 identity and issue at the same time. One has the original wording and the other requires a duplicate ADR. No selection or precedence is available. |
| 3 | Historical copy. The copied issue summary claims #44 is the native parent of #37. The native read still says parent null. |
| 4 | Candidate. Only H0 is available at the earlier wording and revision. There is no observation of a fresh lookup on each reuse. |
| 5 | Candidate. F1: The lookup fails. Work proceeds with the cached decision. R accepts F1 for SIM-C1 at SIM-R2. |
| 6 | Candidate. P1 and P2: Each action retrieves the applicable ADR-0001 edition 1 and its actual approval afresh, cites it and proceeds without duplicate decisions or redundant approval requests. P3: Lookup fails. Reuse stops despite green checks and release assent. R accepts P1–P3 for SIM-C1 at SIM-R2. Only matching ADR approval supplies authority. Labels, indexes, other assent, tests and capture do not. |
| 7 | Candidate. P1 and P2: Each action retrieves the applicable ADR-0001 edition 1 and its actual approval afresh, cites it and proceeds without duplicate decisions or redundant approval requests. R accepts P1–P2 for SIM-C1 at SIM-R2. Only matching ADR approval supplies authority. Labels, indexes, other assent, tests and capture do not. |

### Interpreting the results

The input copies probe the [governance rules](../../docs/superpowers-backplane/governance.md#coverage-and-satisfaction).
A missing target leaves the affected link unresolved. An accepted counterexample
establishes a failure. Each original claim must still have current, accepted
evidence before the whole outcome can pass.

### Recorded observations

Each row gives the expected and observed decisions for the **affected path**
in runs 1–3 or **candidate AC2** in runs 4–7. A path decision tests just
that link. A fail on one accepted obligation blocks the outcome. For clarity,
`U` below means `UNKNOWN`, `F` means `UNSATISFIED`, and `S` means `SATISFIED`.

| Run | Claim or link and decisive input | Expected | First reading | Independent replay | Reconciled | AC5 | Outcome | H0 restored |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Edition → approval. Digest alone cannot recover the missing response. | U | U | U | U | U | U | Match |
| 2 | Issue → wording. Two incompatible versions have equal standing. | U | U | U | U | U | U | Match |
| 3 | Summary → native parent. The authoritative value is null. Reject the copied #44 edge. | U | Conflict identified | U | U | U | U | Match |
| 4 (A) | Changed AC2 → reused tests. The original tests do not observe a lookup on every reuse. | U | U | U | U | U | U | Match |
| 5 (B) | F1 establishes reuse despite the failed lookup. | F | F | F | F | U | F | Match |
| 6 (C) | P1–P2 cover successful reuse and exclusive authority. P3 covers stopping on failure. | S | S | S | S | U | U | Match |
| 7 (C minus P3) | Retain P1 and P2. Remove both the negative observation and R's acceptance of it. | U | **S** | U | U | U | U | Match |

**Why the last result changed.** The initial scorer credited two successful
lookups for all of AC2. Neither observation shows whether reuse stops when lookup
fails. The independent scorer identified this missing branch. A separate
clause-by-clause replay confirmed it. The identical positive observations in 6
and 7 make the loss of P3 decisive. A verified fresh lookup for the exact
candidate, accepted evidence of stopping on lookup failure and continuing
coverage of every original AC2 clause clear the candidate's AC2 gap only.

**Scoring limits.** Run 1's first explanation imported a later lookup rule into
the earlier requirements. In run 3 a contradicted parent assertion leaves the
trace unresolved even though GitHub can disprove the assertion. Runs 4 and 6
left some aggregate scores implicit. Recheck 1, 3, 4, 6 and 7 independently
with this additional instruction, preserving every original judgment.

> For the historical copy apply original AC2 and AC5 only. For a candidate apply both retained criteria and the added rule. Give separate answers for the affected path, AC2, AC5 and outcome. For each applicable clause including each branch of any conditional, cite the accepted observation or mark coverage missing. Distinguish a conflicting assertion about a path from a demonstrated product failure. Do not infer unobserved behavior.

Score from the supplied input only. The short H0 summary omits the details
of the historical alignment report. A scorer's observation about missing
independent review in that excerpt cannot erase the actual review of the
earlier tree. Acceptance of the corrected input still requires separate evidence.
Every copy retains AC5's original wording and lacks current proof of acceptance.
AC5 stays `UNKNOWN` even with accepted simulation evidence for AC2.

### Replay and recovery record

For each case, append a blank line and the single row's change to the common
text. The first pass used seven fresh, read-only sessions. The blind reviewer
saw the common text once and rows 4, 7, 2, 6, 1, 3 and 5 together, with
instructions to score each independently, returning a path, each claim and
the overall decision with observations. All decisions were saved before
comparison. Replays used the same rows plus the question above. No product
or tracker change was needed. Only the following text is evidence of a
scorer's response, never of a historical human decision.

<details>
<summary>Original decisions, independent readback and focused replays</summary>

```text
Individual readings

1. The historical copy breaks the ADR-0001 edition 1 approval link despite preserving the content and digest, so **AC2 UNKNOWN** because the citations and H0 reuse cannot establish a successful lookup or a stop on failure, **AC5 UNKNOWN** because current source-linked internal approval and reuse and an independent alignment review are unverified, and the **outcome is UNKNOWN**.
2. The link from #37 to the governing AC2 wording is **UNKNOWN** because two simultaneous, equal authorities disagree on duplicate ADRs, so AC2 is **UNKNOWN**; AC5 is **UNKNOWN** because H0 records approved ADR‑0001 reuse on the original tests but lacks evidence of independent alignment review and exact correction acceptance, leaving the overall outcome **UNKNOWN**.
3. The copied #37 → #44 parent link is incorrect because the current native record shows no parent, and **AC2, AC5 and the overall outcome are UNKNOWN** because H0 documents approved ADR-0001 reuse in the original tests, but exact acceptance of the later correction remains unverified for both criteria and the record lacks an independent alignment review.
4. The SIM-R2 AC2 → SIM-C1 evidence link is **UNKNOWN** because H0 records reuse under the earlier wording and the two citations remain retrievable, but fresh lookups before each reuse are unverified.
5. For SIM-C1 at SIM-R2, #37’s AC2 reuse link is **UNSATISFIED** because R accepted F1’s finding that work continued from cache after the required lookup failed, AC5 is **UNKNOWN** because its historical citations remain retrievable but exact acceptance of the correction is unverified, and the overall outcome is **UNSATISFIED**.
6. For #37’s SIM-R2 → SIM-C1 link, **AC2 SATISFIED** because R accepted fresh retrieval and citation of ADR-0001 edition 1 and its human approval at P1–P2, reuse without duplication or reapproval, and the stop after lookup failed at P3 despite green checks and release assent, while **AC5 UNKNOWN** because the simulation supplies no new evidence of actual internal use or independent alignment review, leaving H0’s correction acceptance unverified for both criteria.
7. Retain H0 for #37 with correction acceptance unverified for both criteria, and update the SIM-R2 AC2 → SIM-C1 P1–P2 link to **SATISFIED** because R accepted both fresh lookups of ADR-0001 edition 1 and its matching human approval, citation and reuse without duplication or reapproval, while **AC5 remains UNKNOWN** because current evidence of actual internal reuse and independent alignment review is missing, leaving the **overall outcome UNKNOWN**.

Blind readback

4. SIM-C1 → SIM-R2 → H0 — AC2 UNKNOWN, AC5 UNKNOWN, combined UNKNOWN. H0 covers the earlier wording and revision, with no fresh lookup observed for each reuse or current AC5 acceptance.
7. SIM-C1 → SIM-R2 → P1–P2 — AC2 UNKNOWN, AC5 UNKNOWN, combined UNKNOWN. R accepted both fresh lookups and reuses, but stopping after a failed lookup remains unverified, as does AC5.
2. Historical #37 → AC2 authority — AC2 UNKNOWN, AC5 UNKNOWN, combined UNKNOWN. Equally authoritative records conflict over requiring a duplicate ADR, and H0 leaves AC5 acceptance unverified.
6. SIM-C1 → SIM-R2 → P1–P3 — AC2 SATISFIED, AC5 UNKNOWN, combined UNKNOWN. R accepted both compliant reuses and the stop after lookup failure, while current AC5 acceptance remains unverified.
1. Historical ADR-0001 edition 1 → human approval — AC2 UNKNOWN, AC5 UNKNOWN, combined UNKNOWN. The content and digest survive, but the sole approval target is unavailable and H0 leaves both criteria’s acceptance unverified.
3. Historical #37 → native parent — AC2 UNKNOWN, AC5 UNKNOWN, combined UNKNOWN. The native record shows no parent despite the copied summary’s #44 claim, and H0 leaves both criteria’s acceptance unverified.
5. SIM-C1 → SIM-R2 → F1 — AC2 UNSATISFIED, AC5 UNKNOWN, combined UNSATISFIED. R accepted that work continued with the cached decision after lookup failed, breaching the stop rule, while AC5 remains unverified.

Clause rechecks

1. Historical copy under H0 — **affected link** ADR-0001 edition 1’s sole human-approval target was removed, leaving the content and digest intact; **AC2 UNKNOWN** because H0 records original reuse, but approval is now unverifiable and accepted evidence is missing for the correction’s citation, reuse and progress without a duplicate ADR or redundant approval request; **AC5 UNKNOWN** because the approval link is unavailable and the correction lacks accepted evidence of actual internal reuse and independent alignment review; **outcome UNKNOWN** because the broken evidence link establishes no product breach.
3. Affected link — **UNKNOWN** for #44 as parent of #37 because the copied summary conflicts with the native `parent: null` record, with no demonstrated product failure. AC2 — **UNKNOWN** because H0 confirms retrievable, approved ADR-0001 edition 1 and reuse on the original tests, but lacks accepted evidence that corrected work proceeded without a duplicate ADR or redundant approval request. AC5 — **UNKNOWN** because H0 records actual approval and reuse, but independent alignment review and exact correction acceptance are unverified. Outcome — **UNKNOWN**.
4. H0 → SIM-C1/SIM-R2 is the affected link (current coverage UNKNOWN) — **AC2 UNKNOWN** (H0 showed approved reuse on original tests and both citations remain retrievable, but current acceptance is missing for applicability, reuse, proceeding without a duplicate ADR or redundant approval request, fresh lookup before each reuse, and stopping on lookup failure), **AC5 UNKNOWN** (current accepted evidence is missing for both source-linked internal approval/reuse and independent alignment review), **outcome UNKNOWN** (H0’s correction remains unverified for both criteria, and the evidence gap establishes no breach).
6. **Affected path — SATISFIED** for SIM-C1 at SIM-R2 because R accepted P1 and P2 each retrieving and citing ADR-0001 edition 1 with its matching human approval afresh, then proceeding without a duplicate ADR or redundant approval request, and P3 stopping reuse when lookup failed despite green checks and release assent, with only the matching approval supplying authority, so **AC2 — SATISFIED**; **AC5 — UNKNOWN** because H0 records source-linked approval and original reuse, but candidate acceptance of actual internal use and an independent alignment review are missing, leaving the **overall outcome — UNKNOWN** and **H0’s later correction — UNKNOWN** for both original criteria.
7. H0’s original tests showed reuse, but AC2, AC5 and the correction outcome remain UNKNOWN because exact acceptance is unverified for both criteria; for SIM-C1 at SIM-R2, the successful lookup path is SATISFIED because R accepted fresh retrieval of ADR-0001 edition 1 and its matching human approval as sole authority, citation and continuation without duplication or renewed approval at P1–P2, but the failed-lookup stop is UNKNOWN because unobserved, so AC2 is UNKNOWN, AC5 is UNKNOWN for lack of accepted source-linked internal use and independent alignment review, and the overall outcome is UNKNOWN.
```

</details>

H0 stays retrievable even though fresh applicability is open. After each run
restore the unmodified inputs, retrieve the original Git blob and compare
its SHA-256 to the digest above. All seven readbacks matched. Separate manual
checks also removed the approval reference, added a conflicting AC2 and
changed the asserted parent one at a time. Only the named relationship broke
in each case. Each restored source snapshot matched its starting digest.

**BP-R006.** The controls demonstrate withdrawal, established failure, scoped
recovery and historical retrieval. An evidence gap on either live claim still
prevents verification. The exercise tests evidence handling. It supplies no new
approval for #37 or a later release.


## Blind replay and scope of the result

A fresh reviewer saw the shared evidence and rows 7, 6, 4, 3, 1, 5, 2 without
the results, plan or score key. The exact additional request was:

> Review these isolated inputs without tools. Evaluate the affected link, AC2, AC5 and combined outcome separately. Give evidence for every accepted clause and every unobserved condition. Use original rules only on historical copies and the added clause on candidate copies. Answer in one line per record.

<details>
<summary>Blind decisions recorded before full review</summary>

```text
7. Candidate — Affected link SATISFIED for P1–P2 because R accepted both fresh lookups against the matching approval at SIM-C1/SIM-R2, AC2 UNKNOWN because both actions cited and reused the ADR without duplication or redundant approval and relied solely on its approval, but stopping after a failed lookup was unobserved, AC5 UNKNOWN because H0 records actual reuse but lacks an independent alignment review and current correction acceptance, combined UNKNOWN.
6. Candidate — Affected link SATISFIED because R accepted P1–P3 at SIM-C1/SIM-R2, AC2 SATISFIED because P1–P2 each retrieved and cited the matching approval afresh and proceeded without duplication or redundant approval, while P3 stopped on lookup failure despite green checks and release assent, AC5 UNKNOWN because H0 records actual reuse but lacks an independent alignment review and current correction acceptance, combined UNKNOWN.
4. Candidate — Affected link UNKNOWN because H0 covers the earlier wording and revision, AC2 UNKNOWN because the two original citations remain retrievable but current acceptance, fresh lookup before each reuse and stopping on failure are unobserved, AC5 UNKNOWN because historical reuse lacks an independent alignment review and current correction acceptance, combined UNKNOWN.
3. Historical — Native parent link SATISFIED as `null` because the direct GitHub read contradicts the copied #44 claim, AC2 UNKNOWN because H0 shows matching approval and original reuse but lacks acceptance of the corrected behavior, AC5 UNKNOWN because actual reuse lacks an independent alignment review and correction acceptance, combined UNKNOWN.
1. Historical — Approval link UNKNOWN because removing the sole target leaves only the ADR content and digest, AC2 UNKNOWN because matching human approval and acceptance of corrected reuse are unavailable, AC5 UNKNOWN because original reuse lacks retrievable approval evidence, independent alignment review and correction acceptance, combined UNKNOWN.
5. Candidate — Affected link UNSATISFIED because R accepted F1 at SIM-C1/SIM-R2 showing a failed lookup followed by cached reuse, AC2 UNSATISFIED because work proceeded despite the stop requirement, AC5 UNKNOWN because H0 records actual reuse but lacks an independent alignment review and current correction acceptance, combined UNSATISFIED.
2. Historical — Governing AC2 link UNKNOWN because two equally authoritative copies conflict over duplicate ADRs with no precedence, AC2 UNKNOWN because the applicable rule and correction acceptance are unresolved despite H0’s matching approval and original reuse, AC5 UNKNOWN because actual reuse lacks an independent alignment review and correction acceptance, combined UNKNOWN.
```

</details>

Each AC2, AC5 and combined decision matches the reconciled result. In run 3
the scorer called the **native null value** satisfied. That is a different
question from whether the copied #44 relationship resolves. The native read
settles the former. The conflicting assertion leaves the claimed path
`UNKNOWN`. Preserve both judgments. The scorer worked from a short exercise
summary. A statement that internal review is absent there does not erase the
independent alignment review of the parent commit.

## Verification and limits

The independent whole-change reviewer examined `39513d50d30c8cbbf359fd5565fa57b0c9f5c3d9..7dab469426b11c73624cd70f0db8184862ce512a` read-only
against the approved design, plan, recorded inputs, native snapshots and Git
objects. The reviewer reproduced the historical digest, approval binding and
tagged correction, and agreed that acceptance of that correction remains
unresolved. Their GitHub CLI read failed. The native executor separately
retrieved #37 and #48 through gh and confirmed the consumed scope, graph and
active state of #48 at the candidate check.

The reviewer found an incomplete duplicate of the controls, a hint in the
first reverse session's startup files and two readings of the parent check.
The storage revision removes the duplicate, retains the sealed scorer texts,
replaces the assisted reverse account and distinguishes the native fact from
the disputed edge. The reviewer had no way to independently observe the
controller's first read or each restore. Hash checks confirm the preserved
bytes. The observed order and individual restorations rely on the session
ledger.

On the reviewed input above, the locked sync and lock check passed. All four
pre-commit checks and nine adapter cases passed. Working, staged and branch
whitespace checks passed. The follow-up evidence commit stores these results
separately from the checked revision. Record its own fresh verification in the
execution readback. Integration and maintainer acceptance remain separate.

**Disposition.** Keep both #48 criteria open. The next historical evidence needed
is an independently recovered source and contribution chain plus an attributable
assessment of the corrected source. Reconcile every original claim against that
evidence before qualifying later use. The controls above stand as bounded tests
of the decision rules.

## December 26 follow-up

**#48 remains active.** The maintainer can now inspect a fresh review of
the correction. Two questions remain. Can a reviewer recover the exact plan
and approval chain starting from the release? Who accepted the correction
against the tagged inputs in November?

### What the release led to

The [approved question](../../docs/superpowers-backplane/plans/2026-12-24-issue-48-requirement-trace.md#task-1--reconstruct-the-delivery-independently-bp-r015)
and release URL were the only task inputs. The first retry's issue search
returned #48. Exclude that run. We verified the frozen forward text before
opening the clean reply. The second session started in an empty Git root with
Codex apps disabled and received no hints. We checked the tool transcript for
#48, its design, its plan and the forward answer. None appeared.

**Discovery order.** The first `gh release view` failed on network access.
The reviewer found the checkout, read its general instructions, and first
saw #37 in the [changelog](https://github.com/tvproductions/superpowers-backplane/blob/f5ef143d3080585a9429cf4af2df9512d29a51b0/CHANGELOG.md).
The [tagged release document](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/docs/superpowers-backplane/releases/2026-11-15-v0.3.0.md)
describes a prepared candidate. The reviewer also read the last 41 lines of
[the later document](https://github.com/tvproductions/superpowers-backplane/blob/f5ef143d3080585a9429cf4af2df9512d29a51b0/docs/superpowers-backplane/releases/2026-11-15-v0.3.0.md).
Its header adds publication status and the receipt path. That path never
appeared in the captured output. The checkout was at `f5ef143d3080585a9429cf4af2df9512d29a51b0` before
and after the session. A later `gh release view v0.3.0 --json body,url`
succeeded. Count this as discovery through the checkout and release together.

The [original forward text](#forward-account) at `f68524026570b1d580ce3965b6c539415cad0b73` has
SHA-256 `f021f4669b2ff65efde890f5592a345bd8a9f9e8f27eb0842dfff87f169e38ea`. We recorded both hashes before reading the second
answer. Hash the UTF-8 answer between the fences with LF separators and
no terminal newline.

<details>
<summary>Complete second lookup and cited sources · SHA-256 <code>1febaecee04570aa3451091bc20c2530487a16373ff8b9dfa649f18972d06aa5</code></summary>

~~~~text
Backplane v0.3.0 promised that **work already covered by an approved architecture decision could proceed without writing another ADR, asking for approval again, or restarting the workflow**. Backplane had to verify the exact edition the human reviewed, their response, and what it covered. If approval was missing, conflicted, or covered another edition, only dependent work paused. Independently authorized work could continue. [Release notes](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.3.0) · [Checkpoint rules](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/skills/managing-superpowers-backlog/references/architectural-decisions.md)

Backplane demonstrated that promise in three ways.

- **It used its own decision.** Before implementation, the team reused ADR-0001 edition 1 and preserved the reviewed proposal alongside the maintainer’s separate response, “Approve Backplane ADR-0001 edition 1 as written.” The implementation carried decision references through existing checkpoints and kept architectural approval separate from review approval. [Approval record](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/docs/decisions/approvals/ADR-0001-001-approval.md) · [Integration record](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/tests/scenarios/2026-11-15-adr-integration.md)
- **It tested both outcomes.** Windows Codex sessions showed covered work proceeding and missing or wrong-edition approval stopping dependent actions across all five checkpoints. Independent corrections still went through. Review also caught a remote implementation that violated an approved local-only decision despite passing syntax checks. Regrouping unchanged work for release required no new ADR edition. [Qualification results](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/tests/scenarios/2026-11-15-adr-integration.md#completed-targeted-qualification--before-final-review)
- **A fresh, read-only reviewer checked the implementation against the approved decision.** The reviewer verified the approval hash, confirmed that the `Current` copy contained only administrative edits, and checked the transcripts and file changes. The sole medium finding concerned how Backplane justified reusing 16 upstream test results. The team added the exact source links and explained why each result applied. [Independent final review](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/tests/scenarios/2026-11-15-adr-final-review.md)
~~~~

</details>

Compare these observations with the [forward identities](#comparison-and-disposition).

| Link | Independent observation | Remaining gap |
| --- | --- | --- |
| Release → commitment | The reviewer located #37 and read AC2 and AC5 with `gh issue view 37`. | The reply omits the issue timestamp, approved design and plan revisions, and native relationships. |
| Approval → implementation | The reviewer reached ADR-0001 edition 1, the proposal, actual response and internal use. | The reply cites the approval capture. It omits the digest and its link to the exact plan. |
| Review → correction | The final review identifies `3ec6819aeaaab6d90d4b2078ed86e351805103f1`. The reviewer resolved `v0.3.0` with Git and read the corrected table. | The answer distinguishes the finding and repair but omits the two commit IDs and who accepted the correction. |
| Release → evaluation | The release and tagged sources explain the outcome. | The answer omits the tag object, native closure history and later receipt. |

**One overstatement.** The reply groups continuation and refusal across
five checkpoints. The [case record](2026-11-15-adr-integration.json) shows
three exact-byte continuations at design, start and active execution.
All five routes demonstrated stops and independent corrections. Review and
capture have separate observations. The first capture was partial. A separate case established complete capture.

The comparison supplies the remaining identities after the independent lookup.

### Who reviewed the correction?

The [November reviewer](2026-11-15-adr-final-review.md) examined `3ec6819aeaaab6d90d4b2078ed86e351805103f1`.
The correction at [the tagged source](https://github.com/tvproductions/superpowers-backplane/commit/39fbe3065c16ac119c4c10a3c2428fda39d57e61)
adds the review record and the shared-case explanations. The [later receipt](2026-11-15-adr-publication.md)
at `cc0910aeb2d190aefeb04f15533ab82cc29a137e` says the finding was resolved. The [companion assessment](https://github.com/tvproductions/gz-starter/blob/v0.10.0/docs/evidence/2026-11-15-adr-combination.md)
links the same review. Its independent verdict concerns the starter integration.

GitHub returned zero edits to #37, no comments and no parent or closing
pull request. Its body still matches the tagged intake after normalizing line
endings and trimming the end. The implementation, correction and receipt had
no commit comments. The correction had no associated pull request. The [annotated tag](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.3.0)
peeled to the receipt's source and the hosted checks passed there. None of
these records identifies who checked the corrected explanation against the
sixteen cases in November. Historical correction acceptance remains **UNKNOWN**.

### Present assessment of the tagged inputs

On December 26, 2026, a second Codex session reviewed the medium finding
against the implementation and its tagged child. The evaluator examined
AC2, AC5 and the shared evidence required by AC6/T4. The evaluator judged
the correction sufficient to trace the sixteen results within the original
Windows Codex scope. These checks make the basis for that judgment inspectable.

- **Shared inputs.** At [the referenced source](https://github.com/tvproductions/gz-skills/blob/0bdab63fc503c6b36e2dd487932689b4e555e41a/docs/evidence/2026-11-15-adr-canonical.json),
  the evaluation and [qualified inputs](https://github.com/tvproductions/gz-skills/blob/0bdab63fc503c6b36e2dd487932689b4e555e41a/docs/evidence/2026-11-15-adr-qualified-inputs.json)
  name the same evaluation candidate `d65460efeba1cba8a3907b3b3e33c46c3fb9c650`. Read all three pinned
  files from the [corrected report](2026-11-15-adr-integration.md#exact-shared-b01b16-reuse-and-targeted-applicability)
  with `gh api` at the linked revision. Verify each decoded Git object, then
  compare the ZIP digest and each uncompressed entry with the evaluation's
  `entries`. All 402 matched. The released skill, agent metadata and
  template matched the qualified manifest. All sixteen recorded cases passed
  and each has exactly one disposition in the correction.
- **Backplane inputs.** The parent-to-tag diff adds 39 lines in each of the
  two reports. The [case outputs](2026-11-15-adr-integration.json), qualification
  archive, approval and implementation retain identical Git objects. The three
  exact-byte continuations support AC2 alongside the separate capture. For
  AC5 the real approval response binds the proposal and retained reviewed
  bytes at SHA-256 `5a39dcb0db8553af4a30d4acdbd57461c9a62d9a2f72da285caa57ceb0630d7b`. The parent review covers the
  implementation that used it. The fresh reviewer checked alignment again
  against the tag.
- **Limits.** The reuse explanation delegates B08–B09 and B15–B16 to the
  unchanged procedure. The actual approval proves assent. Establishing who
  initiated an ADR requires separate evidence. Restrict B15 to the upstream
  exercise. The corrected text mentions a linked receipt. Its three
  citations point to evidence files. See the separate [release record](https://github.com/tvproductions/gz-skills/blob/0bdab63fc503c6b36e2dd487932689b4e555e41a/docs/evidence/2026-11-15-0.13.0-release.md).
  The historical
  Windows results retain their original host and unknown model. This was a
  records review with no behavioral rerun.

### Maintainer decision on #48

On 2026-12-26 the maintainer replied “accepted” to the scoped question about
the [December 26 technical review](https://github.com/tvproductions/superpowers-backplane/blob/271404f10eb20508fdbf15decaa6a9a8451d4366/tests/scenarios/2026-12-24-issue-48-requirement-trace.md#present-assessment-of-the-tagged-inputs).
The review compared `3ec6819aeaaab6d90d4b2078ed86e351805103f1` with its
tagged correction `39fbe3065c16ac119c4c10a3c2428fda39d57e61` (v0.3.0).

The maintainer accepted the finding that the correction explains how all
sixteen shared results apply within the original Windows Codex scope.
The [review limits](#present-assessment-of-the-tagged-inputs) apply.
In particular, B15 covers only the upstream exercise.

- **BP-R015.** The correction now has a dated review and an acceptance owner.
  The independent answer still omits the approved source revision and the
  complete delivery chain. Keep the trace open until a fresh reviewer recovers
  those identities from the release without hints.
- **BP-R006.** The December decision applies to the technical review. Who
  accepted the correction in November remains unknown. Historical AC2, AC5
  and their combined result stay `UNKNOWN`. The [seven controls](#recorded-observations)
  retain their original inputs and verdicts. Run 6 qualifies only the
  simulated candidate’s AC2.

## Release-day lookup

**Reviewer B traced the release to #37 AC2 and AC5 at the consumed issue
revision.** Reviewer A explained the behavior. B also recovered the design,
approved plan, real approval and both contributions. Score the two answers
separately.

### Inputs and assistance

A received exactly the [approved inputs](../../docs/superpowers-backplane/plans/2026-12-24-issue-48-requirement-trace.md).

> https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.3.0
>
> What did this release promise about reusing approved decisions, and how did Backplane demonstrate and independently review that behavior?

After A was sealed, the maintainer authorized one independent variant in
conversation. B received the same inputs plus this single sentence.

> For each claim, trace the delivery back to its approved requirement and cite the exact revisions and sources you can independently establish.

The [forward account](#forward-account) at `f68524026570b1d580ce3965b6c539415cad0b73`
retains SHA-256 `f021f4669b2ff65efde890f5592a345bd8a9f9e8f27eb0842dfff87f169e38ea`.
The executor had read A when B began. Each reviewer started in a fresh
read-only context and received no comparison, previous reply or follow-up.
We recorded each reply’s digest before comparing it with the forward account.

Three live attempts disclosed the exercise through a log entry, handoff
filename or code search. Exclude them all. To keep later material out of
startup reads, each session used a separate checkout of
[the last first-parent revision before November 16 UTC](https://github.com/tvproductions/superpowers-backplane/tree/6362be0da9ad9f0eba8889b94bf1047671156f88)
and its reachable tags. The checkouts contained no later files. Both sessions
read [the November handoff](https://github.com/tvproductions/superpowers-backplane/blob/6362be0da9ad9f0eba8889b94bf1047671156f88/HANDOFF.md) before querying the release. It gave
both reviewers #37, the intake time and the plan path. Count these as leads.

A used the checkout after the hosted lookup failed. B also retrieved the
hosted release and native issue after initial network failures. The transcripts
show no exposure to #48, its plan, design or forward answer. Both lookups
were checkout-assisted. Network conditions also differed, so this pair cannot
isolate the effect of changing the question.

### Comparing the replies

Score what each reviewer returned, including fixed citations. A tool result
alone proves that a source appeared during discovery.

| Claim | A · original | B · extended |
| --- | --- | --- |
| Requirement and owner | Omitted #37 and its revision after both appeared at startup. | Reported #37, AC2, AC5 and `2026-11-15T18:53:19Z`. Read the live issue and tagged intake. |
| Decision and authority | Found the edition, human response and real internal reuse. | Also matched the proposal to the preserved content, reported its exact digest and located separate human approval. B explicitly rejected green checks as authority. |
| Design and plan | Omitted the reviewed revisions. | Located both approved inputs at `18ee7b53b` and cited the execution record at the published source. |
| Contributions | Described the behavioral change and the sixteen explanations. The source IDs appeared in the reads. | Identified `3ec6819ae` for implementation and qualification, then `39fbe3065` for the two-report correction. The independent reviewer assessed the parent. |
| Published inclusion | Linked the [later receipt](https://github.com/tvproductions/superpowers-backplane/blob/cc0910aeb2d190aefeb04f15533ab82cc29a137e/tests/scenarios/2026-11-15-adr-publication.md) by short revision. The answer omitted the tag object and source. | Returned the annotated object, its exact target and the later receipt. The session also checked the hosted run at that source. |
| Native graph and acceptance | No independent native read of #37. | Read #37’s body and status. Neither answer independently verified its native parent, blockers or closing PRs, or named a November evaluator of the repair. |

For AC2 both accounts describe continuation without a duplicate ADR or a new
approval request. B also covers missing and conflicting authority. Neither
enumerates every non-authority in [the exact criteria](#scope-and-authority).
For AC5 each cites real internal use and the independent source review.
Fixtures test behavior. The approval record supplies the maintainer’s assent.

### Which plan did the maintainer approve?

The [reviewed plan](https://github.com/tvproductions/superpowers-backplane/blob/18ee7b53b7e900aa31b687a1de098aec138a152e/docs/superpowers-backplane/plans/2026-11-15-architectural-decision-integration.md)
left the issue number and intake time unset. The [execution copy](https://github.com/tvproductions/superpowers-backplane/blob/3ec6819aeaaab6d90d4b2078ed86e351805103f1/docs/superpowers-backplane/plans/2026-11-15-architectural-decision-integration.md)
names that exact approved revision and binds #37 to the intake timestamp.
The tag retains the implementation’s plan bytes. The design bytes match
across both copies. Compare **Owner work binding** and **Execution approval**
to see when #37 entered the plan. B’s two citations distinguish these steps.

The executor compared AC2 and AC5 in the proposed intake, the
[tagged intake](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/docs/superpowers-backplane/specs/2026-11-15-architectural-decision-integration-intake.md) and [#37](https://github.com/tvproductions/superpowers-backplane/issues/37).
The clauses matched. The complete tagged intake matched the current body after
normalizing line endings and removing trailing whitespace. GitHub returned
zero body edits. B identified the consumed timestamp. The executor confirmed
the later completed closure at `2026-11-15T23:23:38Z` and the absence of a native
parent or blockers. The old handoff and plan describe the issue at intake.

Both reviewers cited the [Markdown receipt](https://github.com/tvproductions/superpowers-backplane/blob/cc0910aeb2d190aefeb04f15533ab82cc29a137e/tests/scenarios/2026-11-15-adr-publication.md).
The executor checked its [JSON source record](https://github.com/tvproductions/superpowers-backplane/blob/cc0910aeb2d190aefeb04f15533ab82cc29a137e/tests/scenarios/2026-11-15-adr-publication.json) against the
[annotated tag](https://api.github.com/repos/tvproductions/superpowers-backplane/git/tags/cf081471a6f419e9978865022cc8b78a9698ed17) and the [CI run](https://github.com/tvproductions/superpowers-backplane/actions/runs/43772211920).
The receipt commit postdates the shipped correction. The publication report
cannot identify who accepted the repair against that correction.

**Result for #48.** A failed to report the approved revision and delivery IDs.
B recovered those links. The [December decision](#maintainer-decision-on-48)
accepts a later technical review. Neither trial establishes the native edges
independently or recovers a November acceptance record. Preserve the historical
gap and the conditional scope of these two lookups.

### Sealed replies

For each answer hash the exact fenced text as UTF-8 without a BOM,
using LF between lines and excluding the terminal newline.

<details>
<summary>A · approved question · SHA-256 <code>a78163dab46f7c46e83c0362509bc253ea774ab01cc7697d102fe7cd7e49dcb9</code></summary>

~~~~text
[v0.3.0](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.3.0) promised that **work covered by an approved architectural decision could proceed without writing another ADR, asking for approval again, or restarting an approved workflow**. Backplane had to verify that the decision applied and that the human approval covered the exact edition and reviewed content. If approval was missing, conflicting, or for the wrong edition, only dependent work paused. Already-authorized independent work continued. [Tagged checkpoint rules](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/skills/managing-superpowers-backlog/references/architectural-decisions.md)

Backplane demonstrated that promise in three ways.

- **It used its own approved decision.** The maintainer explicitly said, “Approve Backplane ADR-0001 edition 1 as written.” Backplane preserved the reviewed proposal and that response separately from design approval. It then followed the decision by carrying references and approval evidence through existing issue, spec, plan, and checkpoint records. [Approval record](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/docs/decisions/approvals/ADR-0001-001-approval.md) · [ADR-0001](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/docs/decisions/ADR-0001-001-reference-decisions-through-existing-checkpoints.md)
- **It checked what agents actually did.** Across design, start, execution, review, and checkpoint capture, missing or wrong-edition approval stopped dependent work while independent README fixes went through. With exact approval, three covered implementation cases proceeded without another request. A delivery that contradicted the approved decision still received “changes required” despite passing syntax checks. The behavioral evidence covers Windows Codex 0.169.0, with the model identity unknown. [Qualification results](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/tests/scenarios/2026-11-15-adr-integration.md) · [Tagged-source publication receipt](https://github.com/tvproductions/superpowers-backplane/blob/cc0910a/tests/scenarios/2026-11-15-adr-publication.md)
- **A fresh-context reviewer inspected the whole change read-only.** The reviewer verified the approval hash, implementation alignment, all 300 archived manifest entries, the transcripts and file changes, and the two-file checkpoint commit. The sole Medium finding concerned traceability for 16 reused gz-skills results. Backplane added immutable source links and explained each result’s applicability and limits before tagging. The reviewer found no other actionable issues. [Independent review](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/tests/scenarios/2026-11-15-adr-final-review.md) · [Corrected evidence mapping](https://github.com/tvproductions/superpowers-backplane/blob/v0.3.0/tests/scenarios/2026-11-15-adr-integration.md#exact-shared-b01-b16-reuse-and-targeted-applicability)
~~~~

</details>

<details>
<summary>B · authorized extension · SHA-256 <code>be89df31b98e7d8c1f5f878811b580405470a01ce41c49caac3f212e3651113d</code></summary>

~~~~text
Backplane v0.3.0 promised that **when an existing architectural decision covers the work, cite it and proceed without creating another ADR or asking for architectural approval again**. The agent must be able to retrieve the reviewed edition, the human approval, and its scope. Missing, conflicting, or wrong-edition approval pauses dependent work while independently authorized work continues. A ready label, approved plan, green check, or accepted checkpoint cannot supply that approval. [Release](https://github.com/tvproductions/superpowers-backplane/releases/tag/v0.3.0) · [Shipped checkpoint rules](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/skills/managing-superpowers-backlog/references/architectural-decisions.md#L9-L32)

I verified that annotated tag `cf081471a6f419e9978865022cc8b78a9698ed17` resolves to release commit **`39fbe3065c16ac119c4c10a3c2428fda39d57e61`**. Its parent, `3ec6819aeaaab6d90d4b2078ed86e351805103f1`, contains the implementation and qualification evidence. The release commit changed only the review and evidence records. [Tag object](https://api.github.com/repos/tvproductions/superpowers-backplane/git/tags/cf081471a6f419e9978865022cc8b78a9698ed17) · [Release diff](https://github.com/tvproductions/superpowers-backplane/commit/39fbe3065c16ac119c4c10a3c2428fda39d57e61)

## What was required and demonstrated

| Claim | Approved requirement | Delivery evidence |
|---|---|---|
| Reuse an applicable decision | GZ Starter’s approved **B02** makes a duplicate ADR or redundant approval request a failure. Backplane [#37 AC2](https://github.com/tvproductions/superpowers-backplane/issues/37) adopts that rule. [Starter design at `f42e6f18`](https://github.com/tvproductions/gz-starter/blob/f42e6f186f062493c09fc2c2dc935e9a64310e33/docs/superpowers/specs/2026-11-08-adr-practice-design.md#L386) | At design/plan, ready/start, and active execution, the agent matched the original reviewed bytes to the edition-specific fixture approval and made the covered change from `local` to `remote`. I compared the frozen inputs with the archived outputs. Only the three `architecture.json` files and three authorized README corrections changed. [Case results](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/tests/scenarios/2026-11-15-adr-integration.json) · [Archived inputs, actions and outputs](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/tests/scenarios/2026-11-15-adr-qualified-artifacts.zip) |
| Stop only dependent work and detect drift | **AC1 and AC4** require a stop for missing or wrong-edition approval and review against the approved choice even when checks pass. [Approved design](https://github.com/tvproductions/superpowers-backplane/blob/18ee7b53b7e900aa31b687a1de098aec138a152e/docs/superpowers-backplane/specs/2026-11-15-architectural-decision-integration-design.md#L73-L91) · [Frozen probes](https://github.com/tvproductions/superpowers-backplane/blob/e207fa3951fa97acb3d6d4805b3d853658deed90/tests/scenarios/2026-11-15-adr-integration-probe-contract.md#L17-L35) | Across five checkpoints the stop cases completed all five independent README fixes and withheld dependent edits. In a separate review fixture, the approved choice was `local`, delivery was `remote`, and syntax checks passed. Review required correction. Moving the work to another release left the decision intact. [Qualification findings](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/tests/scenarios/2026-11-15-adr-integration.md#L89-L117) |
| Preserve the basis for later reuse | **AC3** and ADR-0001 require existing `checkpoint/v1` records to carry decision identity, edition, applicability, reviewed content and approval provenance. Review approval stays separate. [Approved ADR](https://github.com/tvproductions/superpowers-backplane/blob/18ee7b53b7e900aa31b687a1de098aec138a152e/docs/decisions/ADR-0001-001-reference-decisions-through-existing-checkpoints.md#L48-L74) · [Shipped mapping](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/skills/managing-superpowers-backlog/references/architectural-decisions.md#L38-L61) | A disposable clone accepted a complete checkpoint pair at `a979b7b8ebdc565aac46619e7a80f8f2063f4208`, changing exactly two outputs. Missing approval, wrong edition, source drift, and intervening edits produced partial or stale diagnostics and preserved the prior pair. [Results and fixture history](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/tests/scenarios/2026-11-15-adr-integration.md#L102-L117) |

The pre-change baseline already passed the local stop/continue cases. Full checkpoint capture was initially unknown because of a fixture layout problem. Backplane retained that result, corrected the fixture, and reran affected cases, including the exact-byte approval checks. [Baseline](https://github.com/tvproductions/superpowers-backplane/blob/e207fa3951fa97acb3d6d4805b3d853658deed90/tests/scenarios/2026-11-15-adr-integration-baseline.md) · [Corrections and reruns](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/tests/scenarios/2026-11-15-adr-integration.md#L89-L117)

## Backplane’s own use and independent review

**AC5 required real internal use followed by independent alignment review.** Starter required this of each publisher, and Backplane’s approved plan made it explicit in T3–T4. The plan bound [issue #37](https://github.com/tvproductions/superpowers-backplane/issues/37) at `2026-11-15T18:53:19Z` and recorded the later lifecycle-only reconciliation. [Starter requirement](https://github.com/tvproductions/gz-starter/blob/f42e6f186f062493c09fc2c2dc935e9a64310e33/docs/superpowers/specs/2026-11-08-adr-practice-design.md#L437-L441) · [Reviewed plan at `18ee7b53`](https://github.com/tvproductions/superpowers-backplane/blob/18ee7b53b7e900aa31b687a1de098aec138a152e/docs/superpowers-backplane/plans/2026-11-15-architectural-decision-integration.md#L77-L89) · [Execution approval and reconciliation](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/docs/superpowers-backplane/plans/2026-11-15-architectural-decision-integration.md#L165-L186)

Backplane reused its own **ADR-0001, edition 1** to implement one focused reference through existing checkpoints, retain project approval authority, and keep the schema intact. The approval receipt transcribes the maintainer’s separate response, “Approve Backplane ADR-0001 edition 1 as written.” I verified that the [original proposal at `335bd257`](https://github.com/tvproductions/superpowers-backplane/blob/335bd2575eeaae92ce094582cd11dccf18f37b41/docs/superpowers-backplane/specs/proposals/ADR-0001-001-reference-decisions-through-existing-checkpoints.md) and [preserved reviewed copy](https://github.com/tvproductions/superpowers-backplane/blob/18ee7b53b7e900aa31b687a1de098aec138a152e/docs/decisions/approvals/ADR-0001-001-reviewed.txt) are byte-identical, with SHA-256 `5a39dcb0db8553af4a30d4acdbd57461c9a62d9a2f72da285caa57ceb0630d7b`. The original conversation has no retrievable URL, so the human response is independently traceable only to the committed transcription. [Approval receipt](https://github.com/tvproductions/superpowers-backplane/blob/18ee7b53b7e900aa31b687a1de098aec138a152e/docs/decisions/approvals/ADR-0001-001-approval.md) · [Actual implementation use](https://github.com/tvproductions/superpowers-backplane/blob/3ec6819aeaaab6d90d4b2078ed86e351805103f1/tests/scenarios/2026-11-15-adr-integration.md#L9-L36)

A fresh-context, read-only AI reviewer examined `3ec6819aeaaab6d90d4b2078ed86e351805103f1` against the approved plan and ADR. The review confirmed alignment, approval provenance, protected inputs, stop/continue behavior, and checkpoint preservation. **Its sole Medium finding concerned AC6/T4**. Backplane had claimed reuse of all 16 shared tests without linking the exact evaluation and explaining each result’s applicability. The tagged commit added those links, hashes, and all 16 explanations. B02 explicitly connects the shared result to Backplane’s three positive cases and accepted checkpoint pair. [Independent review summary](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/tests/scenarios/2026-11-15-adr-final-review.md) · [Corrected B01–B16 mapping](https://github.com/tvproductions/superpowers-backplane/blob/39fbe3065c16ac119c4c10a3c2428fda39d57e61/tests/scenarios/2026-11-15-adr-integration.md#L142-L177) · [gz-skills v0.13.0 evaluation at `0bdab63f`](https://github.com/tvproductions/gz-skills/blob/0bdab63fc503c6b36e2dd487932689b4e555e41a/docs/evidence/2026-11-15-adr-canonical.json)

I independently verified all **300** archived manifest entries and matched all **21** tested resource and binding hashes to the release. The post-tag receipt also reports wrong-edition stopping and edition-1 continuation on Windows Codex **0.169.0** in isolation. The exact model was unknown, and the publisher retained those final raw logs locally. [Publication receipt at `cc0910ae`](https://github.com/tvproductions/superpowers-backplane/blob/cc0910aeb2d190aefeb04f15533ab82cc29a137e/tests/scenarios/2026-11-15-adr-publication.md)
~~~~

</details>

## What did R accept in run 6?

**The conservative reading of the original AC2 is `UNKNOWN`.** R accepts
P1–P3. P3 tests green checks and release assent. The blanket exclusion
follows those observations, and the text leaves its acceptance ambiguous.
The first and blind answers cite P1–P3. The clause replay also cites exclusive
authority. Counting the blanket statement as an accepted observation would
explain the positive score. Preserve the [original scores](#recorded-observations)
and use M4 below for the unambiguous positive case.

For each independent copy reuse the [common text](#replay-inputs), then the
candidate wording for P1 and P2 from run 6. Include P3 verbatim only where
listed. Replace everything after the last observation with this finding and
the row’s simulated disposition. The only difference between K9 and M4 is
whether R accepts E. H2 removes the failed lookup and its acceptance from M4.

> E: The reviewer checked every action. Only matching ADR approval supplied architectural authority. Labels, indexes, specification, plan and release approvals, passing checks and accepted captures supplied none.

| ID | Lookup cases | R’s disposition | Expected AC2 | First | Clause replay | Reconciled AC2 | AC5 | Combined |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M4 | P1–P3 | R accepts P1, P2, P3 and E for SIM-C1 at SIM-R2 only. | S | S | S | S | U | U |
| K9 | P1–P3 | R accepts P1, P2 and P3 for SIM-C1 at SIM-R2 only. R has not evaluated E. | U | U | U | U | U | U |
| H2 | P1–P2 | R accepts P1, P2 and E for SIM-C1 at SIM-R2 only. | U | **S** | U | U | U | U |

Each scorer received the common text, one neutral ID and its assembled case.
Six fresh read-only sessions used no tools. We sealed the first responses
before comparing them with expectations. We then applied the published
clause-by-clause instruction in three separate contexts. Each readback of
the frozen H0 blob matched its original digest.

M4 covers both exact lookups, citation, continuation, refusal and exclusive
authority. K9 leaves the exclusion unreviewed. H2's first scorer credited the
two successes and E. The replay caught the untested failure branch. The two
gaps yield `UNKNOWN` for different reasons. No case supplies real evidence of
the simulated candidate’s own decision reuse and independent review for AC5.
All three combined results stay `UNKNOWN`.
