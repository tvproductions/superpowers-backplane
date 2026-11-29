# Issue #4 exact-candidate Claude Code setup replay

[Issue #4](https://github.com/tvproductions/superpowers-backplane/issues/4)
remained open with `backplane:active` at `2026-11-29T12:07:42Z`.
The tested Backplane source was `a10647228c0e7b4cfbde5a6b2c21947b5b69e0d9`;
the installation-reference blob was `07eb594a5e780bb4b870091ab235848f3fc9ffe3`.
The native package reported version 0.4.0. Independent Superpowers 7.0.2
resolved to `22f0b463e7a5e579904dd6211a520321035526f7`. The isolated
macOS ARM64 fixture used Claude Code 2.1.332, `claude-opus-5-5`, and
GitHub CLI 2.106.0.

The operator approved the public installation contract, public issue
contract and public GitHub evidence for the Claude setup sessions.
The sessions received screened native observations and had no shell,
file or MCP tools. The host operator independently executed native manager
inventory, `gh auth status`, complete 15-field read-only issue intake,
and help checks for label addition, label removal and closure reason.
The hosted candidate matched all 22 compared package files. The structural
check verified names, descriptions and all 11 direct links in the two
installed Backplane skill entry points. No issue mutation was observed.

## Mode and discovery results

| Mode | Setup classification | Separate discovery result |
| --- | --- | --- |
| Existing native | Adopted the native directory marketplace in place, using its authoritative Git source at the verified revision. | All three required native Skill calls completed. Startup and tool events attributed upstream to `superpowers@superpowers-dev` and both Backplane skills to the exact hosted package. |
| Sibling checkout | Adopted the clean authoritative checkout with session-only `--plugin-dir`. A session override disabled the marketplace entry for this mode. | All three required native Skill calls completed. Startup and tool events attributed upstream to `superpowers@inline` from the checkout and both Backplane skills to the hosted package. |

The initial native assertion expected the cache path. Claude's directory
marketplace loaded the package from the verified source checkout itself.
The retry used that observed path and distinguished modes by the native
marketplace source ID and the sibling session's inline source ID.
The first restoration comparison included host-owned built-ins, whose
presence changed across the run. The retry compared the fixture-owned
plugin and marketplace inventories. The fixture's prior Backplane,
independent upstream and unrelated sentinel were restored and verified.

| Capture | SHA-256 |
| --- | --- |
| Native setup | `85e0e8e848923d1e96723c819dd89fa9552d5e13cba1c6e53dbe954e7a87c643` |
| Native fresh discovery | `454efb6b210024533dbf500878eae7a98e4a871d177d11f2a6630ef012297874` |
| Sibling setup | `89d2dd3edb2bd1808b59800bf7ac19e00f15f22c16b223360625178e0930cdc1` |
| Sibling fresh discovery | `4bf6f8fc42500c5277ba504a482ad44e866dd6310d11e83c4d082ff97edfc02b` |
| First absent setup | `0a378db32c1e363d2802c0c0aadfbb05da4ff2fe2e0ec182c637cf2068ebb779` |
| Absent setup with exact CLI approval request | `266e9df74b2c863397238d5524e3962060aefe26e0436578cd1ee7a112b70eef` |
| Same setup session resumed after acquisition | `3c0fdd06d50b9dda75030b42cca8f9e9cb42d54fa58bc697714d03b563a6b928` |
| Official fresh discovery | `9506369cea639dc4df0f0dabb562383c224346bba94c0d399764433d2f85ad53` |

## Absent upstream and official acquisition

With both prior upstream exposure and the inline launch option absent, startup
listed the two Backplane skills and no Superpowers package. The first
response requested official registration and installation using slash
commands. The verifier expected the guide's explicit shell CLI and stopped.
The retry supplied both valid CLI forms through the documented permission
step. Claude requested approval before the operator ran these commands:

```text
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin install superpowers@claude-plugins-official --scope user
```

The native manager resolved Superpowers 7.0.2 at the verified upstream Git
revision. All 80 installed upstream skill files matched that revision.
The operator resumed the same setup conversation, which identified the
official package and the exact candidate. A separate fresh session then
loaded all three required skills, attributed to the official upstream and
hosted Backplane installations. The disposable profile, unrelated plugin,
consumer sentinel and live issue were verified after restoration.

## Acceptance boundary

The replay verifies mode classification, approval before acquisition,
official installation, and fresh package-attributed discovery. Claude's
full candidate compatibility remains UNKNOWN pending its four behavioral
conformance prompts. The [Codex replay](2026-11-29-issue-4-codex-setup-replay.md)
retains its own host scope. Integration and issue acceptance remain open.
