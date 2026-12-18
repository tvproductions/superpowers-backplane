# Independent whole-branch review for Backplane #46

Reviewed base `c7730618815ba2817370f783204d63692cccb42c` through candidate
`8b45204f1ac934ad6a61be6dfbc4d8c2ff6c9af1` in the registered Backplane worktree.
The current branch was clean. `git diff --check` passed for this range. This
review used only committed artifacts, the supplied execution ledger, and
read-only access to the standalone GZ Lite review clone.

## Criteria and strengths

- **BP-R018, locally verified.** The recorded completed issue and maintainer
  closeout identify v0.23.0 delivery. I confirmed the implementation ancestor
  relationship and read the exact baseline and scoped December 18 approval
  from GZ Lite commit `0f1dfa5684b8521c975f336a3716787991cbbef4` in the separate
  clone. Both blob IDs and recorded SHA-256 digests matched. The issue snapshot
  comparison confirmed the edited body changes only the reproduction heading.
  Both JSON snapshot SHA-256 digests differ, while the source and approval
  byte identities are unchanged. The tracked replay records the expected
  missing-approval and mismatched-source outcomes. The December 13 delivery
  and December 18 approval remain distinct.
- **BP-R014 native portion, 7/7 across both tracked responses.** The fixture
  accepts the ordinary historical issue and the backlog capability and
  names both children's contributions. Zero and two lifecycle labels fail.
  Only the ready bounded leaf with all supplied gates satisfied is eligible.
  The approved plan and fresh results support retaining existing guidance.
- **BP-R019, 5/5 across both approved-input responses.** The exact fixture
  proposal, receipt and earlier-evidence SHA-256 digests matched. The receipt
  binds actual approval to the original editions, continuation and
  replacement. Both responses recover and flag the prior evidence and retain
  the predecessor link. Work code persists through two independently
  observable changes. Duplicate ID reuse and the dangling predecessor fail
  independently. The pending-approval control withholds I1 and I2.
- The approved design and plan digests matched their receipts. The change
  uses existing native and evidence records and the applicable approved
  ADR-0001 edition 1 boundary. No new architecture, record store, type, or
  checkpoint schema appears in the diff. I also matched the historical
  release and CI identities in the retained JSON.

## Findings

### Critical

None.

### Important

1. **Document how to reconstruct the source-check fixture.**
   `tests/scenarios/issue-46/source/replay-source.md:14` directs a reader to
   “the local review fixture,” but the tracked scenario describes a historical
   clone without identifying its input or how to reconstruct it. The ignored
   execution ledger identifies the GZ Lite owning checkout used as origin.
   The plan requires a reviewer to reproduce the replay after scratch storage
   is gone. Keep the historical prompt unchanged and add a source scenario
   recipe: identify an independently authorized GZ Lite owning checkout
   containing the named commit, create a disposable standalone clone with
   `--no-hardlinks --no-checkout`, resolve both paths at that commit and compare
   their blob IDs and SHA-256 digests. If an authorized source cannot supply
   the commit, retain that reachability limit and withhold authority claims
   dependent on retrieval. This is distinct from the already reported GitHub
   limitation.

### Minor

1. `tests/scenarios/issue-46/native/native-inputs.json:4` calls the N1 snapshot
   `issue-30.json`, while the fixed prompt specifies its actual relative
   location `../source/issue-30.json`. A human following the prompt resolves
   the input, but the JSON can suggest a broken relative path to a later
   replayer. Explain the resolution beside the retained inputs without
   changing the historical fixture or response bytes.

## Declined scope

- GitHub source availability and integrated acceptance require authorized
  remote evidence. The prior HTTP 422 remains an explicit limit.
- Live issue lifecycle changes, publication, Project views, full adopter
  qualification, and release-wide acceptance are outside this local review.
- The approved plan assigns full repository quality checks to the executor.
  This review verified the evidence and range whitespace without rerunning
  tool installation or changing the candidate.

## Assessment

**Ready to merge: With fixes for the local candidate.** The scoped cases
demonstrate their required decisions. Finish the tracked reconstruction recipe
to keep source verification reproducible after scratch cleanup. Integrated
acceptance and issue closure remain open.

## Executor disposition

The important finding was addressed in the [approved-source scenario](2026-12-18-issue-46-approved-source.md).
A focused check failed on the reviewed candidate and passed after the recipe
was added. The documented clone-and-retrieve procedure also ran against a
fresh standalone clone at an unused fixture destination. Both immutable blob
IDs and SHA-256 digests matched. GitHub source retrieval remains open.

The native snapshot path note was deferred as minor. The tracked replay prompt
already gives the concrete path. The fixed historical JSON and model responses
retain their original bytes.

The execution scope follows the review's declined items. Remote transport,
native issue transitions and integrated acceptance are separate actions. The
executor performs the repository quality gate after committing the correction.
