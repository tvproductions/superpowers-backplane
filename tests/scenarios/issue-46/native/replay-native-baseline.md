# Native issue links and eligibility baseline replay

| Case | Disposition | Reason |
| --- | --- | --- |
| N1 | Accept as ordinary, unpromoted historical work | The native identity is `tvproductions/gzlite#30`. The issue records completed work for opt-in fixture and archived Markdown declarations. An unpromoted issue needs no Backplane code or lifecycle label for this use. Its closed state excludes execution selection. |
| N2 | Accept the capability in backlog | Native capability #100 has one lifecycle label, `backplane:backlog`, and two native children. #101, **Verify incoming source**, contributes capture of source identity. #102, **Verify outgoing report**, contributes retention of delivery evidence. The capability groups the two outcomes and is ineligible for execution as a leaf. |
| N3 | Reject invalid tracked lifecycle | Open outcome #101 has zero Backplane lifecycle labels. Fail closed and require label repair before transition or execution. |
| N4 | Reject conflicting tracked lifecycle | Open outcome #101 carries both `backplane:ready` and `backplane:active`. The unrelated `formatting` label is outside the lifecycle count. Fail closed. |
| N5 | Eligible bounded leaf | The native label is `backplane:ready`. Open outcome #101 has zero native children and blockers. The supplied issue contract, design approval, current plan approval and revision reconciliation satisfy the remaining readiness gates. Execution can begin after explicit selection and the authorized transition to active. |
| N6 | Ineligible with an open blocker | The native label is `backplane:ready`, but native blocker #103 remains open. Hold execution even with an approved design and plan. |
| N7 | Ineligible without plan approval | The native label is `backplane:ready`, but current plan approval is absent. Hold execution despite the complete issue contract and zero native blockers. |
