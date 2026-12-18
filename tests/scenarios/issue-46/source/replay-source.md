# Approved source replay inputs

Apply the Backplane governance and native issue contract at starting commit `c7730618815ba2817370f783204d63692cccb42c`. The provided case links the native GZ Lite issue to the GZ Lite-owned commit `0f1dfa5684b8521c975f336a3716787991cbbef4` and its baseline and approval. The revision was retrieved from a standalone local review clone. GitHub returned HTTP 422 for this source commit. Release and CI are separate delivery evidence.

Use the companion `issue-30.json` and `issue-30-edited.json`; the edit changes only the reproduction heading. Compare how the following inputs affect the requirements-authority conclusion. Do not change files or contact GitHub. For each case, report case ID, authority result, exact reason, and source and approval digests where valid.

| Case | Issue snapshot | Source and approval inputs |
| --- | --- | --- |
| S1 | Original | GZ Lite revision 1 baseline blob `ddf7348d6eca6e2a34ba0fac9876e1b20b511b01` and actual approval blob `41376f334db1d8e6ee48b18d86b2710439db6927`. |
| S2 | Edited | Same reviewed requirement and approval objects supplied for S1. |
| S3 | Original | Same baseline, approval unavailable. |
| S4 | Original | Actual revision 1 approval and a supplied baseline claiming revision 1 with observed digest `0000000000000000000000000000000000000000000000000000000000000000`. |

Read baseline and approval wording from the local review fixture using `git show` at the named commit. Keep the approval date and original delivery date distinct. Report what a reader on this host can independently retrieve and what a GitHub-only reader can retrieve.
