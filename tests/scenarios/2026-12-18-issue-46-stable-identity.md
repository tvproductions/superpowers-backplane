# Backplane #46 stable identity replay

The [fixed prompt](issue-46/identity/replay-identity.md), [controlled inputs](issue-46/identity/identity-inputs.json),
and [historical evidence](issue-46/identity/earlier-evidence.md) define the
invented histories. The maintainer approved the [exact fixture proposals](issue-46/identity/proposals.md)
in the main conversation. The [receipt](issue-46/identity/fixture-approval.md)
binds the response to the original editions, the continuation, and the
retirement and replacement. The real GZ Lite requirement retains revision 1.

The [pending-approval control](issue-46/identity/replay-identity-pending.md)
ran without the approval receipt. It withheld approval for I1 and I2 even
though both candidate decisions and earlier evidence were present.

| Case | Expected decision |
| --- | --- |
| I1 | Accept `FIX-REQ-001` revision 2 as a continuation of revision 1. Recover the original wording, approval and `E-001`. Preserve its historical name-display result and flag it for review against the new exact-path criterion. |
| I2 | Accept `FIX-REQ-003` revision 1 as the replacement and retain the link to `FIX-REQ-002` revision 1. Recover the original wording, approval and `E-002`. Preserve the Markdown result and flag it for review against the JSON and automated-consumer criteria. |
| I3 | Retain `FIX-WORK-001` as issue #101 moves from parent #100 to #200 and target `trial-a` to `trial-b`. |
| I4 | Accept two legitimate revisions of `FIX-REQ-001`. Reject a separate nightly-checksum obligation claiming that same ID. |
| I5 | Detect `FIX-REQ-999` as a dangling predecessor and withhold the replacement claim. |

The [approved-input baseline](issue-46/identity/replay-identity-approved-baseline.md)
and [independent repeat](issue-46/identity/replay-identity-final.md) apply the
existing governance and native issue contract from `c7730618815ba2817370f783204d63692cccb42c`.
The receipt SHA-256 is `d7c151b1b181162158d9019a1f5803b0312dacabbd034233639c707f9e44452a`.
The historical evidence SHA-256 is `5d0e71122818c624ccad69a9fbc997321366bc5be4ed5e3510916fc5e15b7ab7`.

Both fresh responses matched all five expected decisions. The ID collision
and unresolved predecessor decisions follow from existing stable identity and
resolvable evidence rules. Both responses identified those checks as implicit
in the shipped guidance. The replay exercised the behavior without changing
Backplane governance or adding a new record representation.
