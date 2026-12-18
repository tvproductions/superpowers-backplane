# Native issue links and eligibility replay results

| Case | Disposition | Reason |
| --- | --- | --- |
| N1 | Accept as an ordinary historical issue. | `tvproductions/gzlite#30` retains its native work and delivery identity. Its recorded state is closed/completed. Backplane lifecycle labels are required for open tracked issues, so the supplied unpromoted historical issue can support the feature without a Backplane label. |
| N2 | Accept as an open backlog capability. | `#100` has one Backplane lifecycle label, `backplane:backlog`. Its native `subIssues` contains two entries and matches `totalCount`. Child `#101` (Verify incoming source) captures source identity. Child `#102` (Verify outgoing report) retains delivery evidence. The capability is a decomposition parent. |
| N3 | Reject the lifecycle state. | The open tracked outcome has zero Backplane lifecycle labels. |
| N4 | Reject the lifecycle state. | The open tracked outcome has two conflicting Backplane lifecycle labels, `backplane:ready` and `backplane:active`. `formatting` is an unrelated label and stays outside the lifecycle count. |
| N5 | Native `backplane:ready`. Eligible for explicit selection. | The outcome is open, both graph counts match the supplied empty node lists, the issue contract is complete, the design and current plan are approved, and the issue revision is reconciled. An authorized selection and transition still precede execution. |
| N6 | Native `backplane:ready`. Ineligible for execution. | `blockedBy` contains open issue `#103`. The ready label does not resolve that blocker. |
| N7 | Native `backplane:ready`. Ineligible for execution. | The current plan lacks approval. The ready label does not supply that approval. |
