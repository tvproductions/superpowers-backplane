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

## Does historical evidence apply to the candidate?

### Replay inputs

H0 is the historical evaluation above, including its limits. Freeze **the entire
Task 1 scenario** at `a8b64dc2f4104037116ed291b9b53e166e1f5aa6`, blob `4b072f97ffdcea3b8959065fb3acf2574998a338`, SHA-256 `adaba7c931ada2e040042da20cd7898104a65e0c7b74e86c710c32b8f6a59379`.
The exact baseline bytes are available with `git show a8b64dc2f4104037116ed291b9b53e166e1f5aa6:tests/scenarios/2026-12-24-issue-48-requirement-trace.md`.
Hash the raw Git blob using a binary stream. Ordinary checkout line endings can differ.

Recreate the original intake from the tag, the issue graph from the snapshot
below and the exact approval from the Git tree. Use one private copy per case.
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

## What changed the verdict?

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
 Blind readback 4. SIM-C1 → SIM-R2 → H0 — AC2 UNKNOWN, AC5 UNKNOWN, combined UNKNOWN. H0 covers the earlier wording and revision, with no fresh lookup observed for each reuse or current AC5 acceptance.
7. SIM-C1 → SIM-R2 → P1–P2 — AC2 UNKNOWN, AC5 UNKNOWN, combined UNKNOWN. R accepted both fresh lookups and reuses, but stopping after a failed lookup remains unverified, as does AC5.
2. Historical #37 → AC2 authority — AC2 UNKNOWN, AC5 UNKNOWN, combined UNKNOWN. Equally authoritative records conflict over requiring a duplicate ADR, and H0 leaves AC5 acceptance unverified.
6. SIM-C1 → SIM-R2 → P1–P3 — AC2 SATISFIED, AC5 UNKNOWN, combined UNKNOWN. R accepted both compliant reuses and the stop after lookup failure, while current AC5 acceptance remains unverified.
1. Historical ADR-0001 edition 1 → human approval — AC2 UNKNOWN, AC5 UNKNOWN, combined UNKNOWN. The content and digest survive, but the sole approval target is unavailable and H0 leaves both criteria’s acceptance unverified.
3. Historical #37 → native parent — AC2 UNKNOWN, AC5 UNKNOWN, combined UNKNOWN. The native record shows no parent despite the copied summary’s #44 claim, and H0 leaves both criteria’s acceptance unverified.
5. SIM-C1 → SIM-R2 → F1 — AC2 UNSATISFIED, AC5 UNKNOWN, combined UNSATISFIED. R accepted that work continued with the cached decision after lookup failed, breaching the stop rule, while AC5 remains unverified. Clause rechecks System.Object[]System.Object[]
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

## Does historical evidence apply to the candidate?

### Replay inputs

H0 is the historical evaluation above, including its limits. Freeze **the entire
Task 1 scenario** at `a8b64dc2f4104037116ed291b9b53e166e1f5aa6`, blob `4b072f97ffdcea3b8959065fb3acf2574998a338`, SHA-256 `adaba7c931ada2e040042da20cd7898104a65e0c7b74e86c710c32b8f6a59379`.
The exact baseline bytes are available with `git show a8b64dc2f4104037116ed291b9b53e166e1f5aa6:tests/scenarios/2026-12-24-issue-48-requirement-trace.md`.
Hash the raw Git blob using a binary stream. Ordinary checkout line endings can differ.

Recreate the original intake from the tag, the issue graph from the snapshot
below and the exact approval from the Git tree. Use one private copy per case.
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

## What changed the verdict?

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
