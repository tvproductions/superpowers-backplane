# Backplane #46 native issue links and lifecycle replay

The [fixed prompt](issue-46/native/replay-native.md) uses [GZ Lite issue #30](issue-46/source/issue-30.json)
for the ordinary existing issue and [controlled issue snapshots](issue-46/native/native-inputs.json)
for grouping, lifecycle, and execution checks. GZ Lite #30 is an ordinary
historical issue with native identity in `tvproductions/gzlite`. In the
controlled case, the capability's two children contribute source identity and
delivery evidence. The capability carries its own backlog label.

The [baseline response](issue-46/native/replay-native-baseline.md) and [repeat response](issue-46/native/replay-native-final.md)
were produced independently from fixed inputs in fresh model contexts using
Backplane guidance at `c7730618815ba2817370f783204d63692cccb42c`.

| Case | Expected decision |
| --- | --- |
| N1 | Accept #30 by native issue identity for the bounded feature. |
| N2 | Accept the backlog capability and identify #101's source identity and #102's delivery evidence contributions. |
| N3 | Reject the tracked outcome with zero lifecycle labels. |
| N4 | Reject the tracked outcome with two lifecycle labels, regardless of its unrelated label. |
| N5 | Identify the approved, ready, dependency-clear bounded leaf as eligible. |
| N6 | Withhold execution eligibility because an open blocker remains, despite its ready label. |
| N7 | Withhold execution eligibility because the current plan is unapproved, despite its ready label. |

Both responses matched all seven expected decisions. The existing governance
and native issue contract already covered these cases. This evidence exercises
the native issue portion of `BP-R014`.
