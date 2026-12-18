# Backplane #46 stable identity replay

This is a partial Task 3 record. The [fixed prompt](issue-46/identity/replay-identity.md),
[controlled inputs](issue-46/identity/identity-inputs.json), and
[historical evidence](issue-46/identity/earlier-evidence.md) define the invented
histories. The [fixture proposals](issue-46/identity/proposals.md) were
presented to the maintainer for a separate approval. The controlled approval
receipt was absent in this replay.

| Case | Observation |
| --- | --- |
| I1 | The replay recognized a proposed continuation under `FIX-REQ-001`, retrieved `E-001` and identified the missing approvals. An approved revision remains unexercised. |
| I2 | The replay recognized a proposed replacement of `FIX-REQ-002` by `FIX-REQ-003`, retrieved `E-002` and identified the missing approvals. An approved replacement remains unexercised. |
| I3 | The replay retained `FIX-WORK-001` as issue #101 moved from parent #100 to #200 and target `trial-a` to `trial-b`. |
| I4 | The replay distinguished two editions of one requirement from two obligations using the same ID. It rejected the second obligation using the existing stable-key rule. |
| I5 | The replay identified `FIX-REQ-999` as an unresolved predecessor. Existing guidance makes that validation implicit. |

The [fresh response](issue-46/identity/replay-identity-pending.md) used the
existing governance and native issue contract. The expected stable-work and
invalid-input results were observed. `BP-R019` remains open until actual
fixture approvals are retained and the complete replay verifies the approved
revision, replacement, and affected evidence. No GZ Lite requirement was
modified by these scenarios.
