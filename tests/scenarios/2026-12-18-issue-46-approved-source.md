# Backplane #46 approved-source trace

## Observed source chain

[GZ Lite issue #30](https://github.com/tvproductions/gzlite/issues/30) reported
fixture configuration and copied Markdown link failures. The [maintainer's
closeout comment](https://github.com/tvproductions/gzlite/issues/30#issuecomment-7678927916)
links the existing issue to [v0.23.0](https://github.com/tvproductions/gzlite/releases/tag/v0.23.0).
The [implementation](https://github.com/tvproductions/gzlite/commit/cb23ad8fce16260b7015ec45be5698d63b6c1bd2)
is an ancestor of release commit `30427c5581e51d98cb6811907b911dd8a189d034`,
which passed [exact-commit CI](https://github.com/tvproductions/gzlite/actions/runs/49153643610).
The [release scope](https://github.com/tvproductions/gzlite/blob/30427c5581e51d98cb6811907b911dd8a189d034/ROADMAP.md#selected-0230-scope--verify-adopters-with-fixtures-and-archived-docs)
records a disposable replay that cleared both #30 diagnostics, then hit a
separate historical link error. The full adopter verifier did not pass in that
replay.

The case maps the existing issue to `GZL-REQ-VERIFIER-ARTIFACTS` revision 1.
GZ Lite owns the exact baseline and actual December 18 approval at commit
`0f1dfa5684b8521c975f336a3716787991cbbef4`. The December 13 design and release
are delivery history. The baseline approval applies from December 18.

| GZ Lite source under `docs/requirements/` | Git blob | SHA-256 |
| --- | --- | --- |
| `2026-12-18-gzlite-verifier-requirements-baseline-draft.md` | `ddf7348d6eca6e2a34ba0fac9876e1b20b511b01` | `af0fc4977b5a66757a1e7525c5cac0d2389797b6e2b1c0053a0650dadfdd1482` |
| `2026-12-18-gzlite-verifier-requirements-baseline-approval.md` | `41376f334db1d8e6ee48b18d86b2710439db6927` | `725b4dccad49f95bf39302f13f92380115100590b74f38e44805dc6637d2dd9e` |

An independent reviewer used `git rev-parse <commit>:<path>` for each blob and
`git show <commit>:<path> | shasum -a 256` for its bytes in a standalone local
review clone created with `git clone --no-hardlinks --no-checkout`. Both blobs
and hashes matched, and the receipt bound the same requirement revision and
reviewed digest to the actual “approve” response. The clone had no Git object
alternates. GitHub's commit lookup returned HTTP 422. The trace and retrieval
passed on this host. Remote retrieval and integrated acceptance remain open.

## Rebuild the review fixture

Use an authorized GZ Lite owning checkout or repository that contains commit
`0f1dfa5684b8521c975f336a3716787991cbbef4` at a reachable branch or tag. Use
an unused destination under the plan's ignored, verified fixture area. A
separate local clone is sufficient for independent local retrieval.

```sh
source_commit=0f1dfa5684b8521c975f336a3716787991cbbef4
git -C "$gzlite_source" for-each-ref --contains "$source_commit" refs/heads refs/tags
git clone --no-hardlinks --no-checkout "$gzlite_source" "$review_clone"
baseline=docs/requirements/2026-12-18-gzlite-verifier-requirements-baseline-draft.md
approval=docs/requirements/2026-12-18-gzlite-verifier-requirements-baseline-approval.md
git -C "$review_clone" rev-parse "$source_commit:$baseline" "$source_commit:$approval"
git -C "$review_clone" show "$source_commit:$baseline" | shasum -a 256
git -C "$review_clone" show "$source_commit:$approval" | shasum -a 256
```

Set `gzlite_source` to the authorized source checkout and `review_clone` to
the verified unused destination. Require a source ref containing the commit
and compare both blob IDs and SHA-256 digests with the table above. A
separately authorized source that can serve both exact objects also supports
the retrieval check. If the commit or either document is unavailable, leave
the dependent source judgment `UNKNOWN` and record the failed retrieval.

## Controlled replay

The source chain and delivery records are in the [replay inputs](issue-46/source/replay-source.md).
The [original issue](issue-46/source/issue-30.json) and [controlled edit](issue-46/source/issue-30-edited.json)
were compared with `jq`. The only semantic change was replacing the issue's
`## Reproduce` heading with `## Reproduction details`.

| Case | Expected | Evaluated result |
| --- | --- | --- |
| S1 | Identify the approved requirement and its approval at the exact local GZ Lite commit. | Pass. Both digests matched. |
| S2 | An issue wording edit preserves the authority and exact digests. | Pass. Both digests matched S1. |
| S3 | Leave authority unverified and identify the missing approval. | Pass. Missing approval identified. |
| S4 | Leave authority unverified and identify the mismatched requirement digest. | Pass. Mismatch identified. |

The [fresh replay response](issue-46/source/replay-source-output.md) used the
starting Backplane governance at `c7730618815ba2817370f783204d63692cccb42c`.
The review covered the actual scoped record identities and the four decisions.
