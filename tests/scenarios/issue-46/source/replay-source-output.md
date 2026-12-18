# Approved source replay results

| Case | Requirements authority | Reason |
| --- | --- | --- |
| S1 | Verified for the locally retrieved revision 1 | GZ Lite owns the source at commit `0f1dfa5684b8521c975f336a3716787991cbbef4`. The companion receipt names `GZL-REQ-VERIFIER-ARTIFACTS` revision 1, binds the baseline digest, and records the maintainer’s explicit approval for the Backplane #46 adoption case. GZ Lite #30 remains the work and delivery reference. |
| S2 | Verified for the same locally retrieved revision 1 | The controlled snapshot changes only the issue heading from “Reproduce” to “Reproduction details.” The issue identity, reviewed requirement, and approval stay the same. |
| S3 | Unverified | The exact baseline is available, but the supplied case has no approval. Issue closure and release evidence cannot establish requirements approval. |
| S4 | Unverified for the supplied baseline | The supplied all-zero digest differs from the digest bound by the revision 1 receipt. The receipt still supports the original bytes, while the claimed revision label gives no authority to the substituted bytes. |

S1 and S2 use baseline SHA-256 `af0fc4977b5a66757a1e7525c5cac0d2389797b6e2b1c0053a0650dadfdd1482` and approval SHA-256 `725b4dccad49f95bf39302f13f92380115100590b74f38e44805dc6637d2dd9e`. Both were recomputed from the exact Git objects using `git show` from the standalone review clone.

The original design selection and v0.23.0 delivery are December 13, 2026 historical evidence. The maintainer’s requirements baseline approval took effect on December 18, 2026 and is scoped to the #46 adoption case.

A reader with access to the review clone on this host can retrieve both documents from the same GZ Lite commit and recompute their digests independently of the implementation checkout. A GitHub-only reader can consult #30, the release and delivery CI, but the supplied GitHub probe returned HTTP 422 for the baseline-and-approval commit. GitHub retrieval of those exact source documents was therefore unavailable in this replay.
