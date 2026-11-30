# RESUME reconciliation and bearing

RESUME is an evidence-first assessment of what an earlier handoff means now.
The handoff preserves useful context, but it is not current merely because it
parses, is recent, or confidently recommends an action. Reconstruct current
state from the authorities and probes available to the incoming session before
recommending where to start.

## Inputs and authority

Read `handoff-contract.md` before using this procedure. The contract defines
the artifact format, the project-owned storage location, claim forms, and
containment expectations.

The selected handoff is advisory context. It is not design authority, execution
authority, backlog authority, or an authorization gate. Current project
instructions, operator direction, the active issue, specification, plan, and
applicable Superpowers workflow guidance govern their own layers. The verdict
is advice and neither grants nor removes authorization to mutate Git, GitHub,
or the project.

Keep the artifact-content claim distinct from the underlying claim. Inspecting
a handoff may confirm only that the handoff **reported or recorded** a statement.
It cannot by itself confirm that the reported event or fact occurred, that work
took the reported duration, that work was completed, or that authorization
existed. Put the attributed artifact-content observation in `Confirmed claims`
when useful; without current supporting evidence, put the load-bearing
underlying claim in `Unverified claims` with its required probe. Never say that
a handoff authorized an action, even historically or for an earlier revision:
say only that it **asserted** authorization, then identify the current source
that could actually supply authority.

Before relying on this procedure, read current upstream Superpowers installation
documentation through its active documentation surface, then use its current
expectations to validate the harness's observed active Superpowers discovery and
invocation behavior. Do not infer this from a remembered installation, a
handoff, or a guessed checkout. A project-local dependency or version record can
evidence observed project state, but it is not current upstream installation
documentation. If the upstream installation documentation is unavailable, or
the operational installation is absent, misconfigured, or unconfirmable, report
`UNMET SUPERPOWERS PREREQUISITE`, name the failed observation, direct the
operator to the current upstream installation documentation, and return
`VERIFY`. Do not install or repair Superpowers. A successful observation is not
a compatibility guarantee.

## Candidate validation and selection

An explicitly supplied handoff path is the candidate to assess; it is not a
waiver of validation. Record that the selection reason was the explicit path,
then validate it under the first reconciliation probe. Require containment for
an explicitly supplied project-local candidate: canonically resolve both its
path and the repository root before the containment comparison, retaining the
supplied path and observed resolution. An escaping, unresolved, symlink,
junction, or traversal-sensitive path remains visible and normally produces
`VERIFY`. An explicitly supplied external
candidate is eligible only when its contract-required external and ephemeral
status, exact location, and operator request are established from the artifact
together with its associated outgoing report and/or a current explicit operator
request. Preserve that external/ephemeral status visibly in `Selected handoff`
and `Current anchors`; verify provenance, repository identity, and accessibility
before relying on it. If its status, provenance, identity, or accessibility is
unestablished, keep that failure visible and normally return `VERIFY` rather
than substituting another file. External location alone is not a validation
failure.

Without an explicit path:

1. Derive the project-owned handoff location from `handoff-contract.md`; do
   not guess another root or search arbitrary repository files. Before listing
   or reading any candidate, canonically resolve the repository root and derived
   storage root, accounting for symlink, junction, reparse-point, and traversal
   effects. Require canonical containment; textual containment is insufficient.
   If resolution cannot be established or escapes the repository, do not
   enumerate or read that storage and return `VERIFY` with the exact probe.
   Otherwise discover only candidate artifacts under that canonical location;
   never discover an external or ephemeral candidate automatically.
2. For every candidate that can be inspected, compare its repository identity,
   branch, work item and consumed revision, specification identity, plan
   identity, and predecessor lineage with current evidence. Mark each anchor
   `VERIFIED`, `INFERRED`, or `UNVERIFIED` using the claim form from the
   contract.
3. Select a candidate only if the available repository, branch, work-item,
   plan, and lineage anchors establish one continuing thread and clearly
   exclude all other candidates. A missing, dangling, or unresolved lineage
   link is not evidence that a candidate is the current successor.
4. Treat creation time and recency as drift signals only. They can help explain
   a choice already supported by the anchors; they never make a candidate
   authoritative and must never select the newest file by themselves.

If zero candidates qualify, or two or more remain plausibly compatible, report
the candidate paths, matching and conflicting anchors, and unresolved lineage.
Ask the operator to choose the handoff path and, when needed, identify the
intended live thread or successor. Do not silently discard unsafe candidates or
choose the newest candidate. An ambiguous selection normally produces
`VERIFY`.

## Ordered reconciliation probes

Run these probes in this order. Do not use a later conclusion to bypass an
earlier unavailable or contradictory probe.

1. **Validate the artifact.** Check the format identifier, required sections,
   timestamps, repository identity, and every predecessor path that can be
   inspected. Canonically resolve the repository root and every project-local
   candidate or predecessor before containment decisions, including link,
   junction, and traversal effects; preserve each supplied path and resolution.
   Escaping or unresolved paths remain visible and normally produce `VERIFY`.
   For an explicitly supplied external/ephemeral candidate, verify
   external status, exact location, and operator request from the artifact
   together with its associated outgoing report and/or a current explicit
   operator request; then verify provenance, repository identity, and
   accessibility. Report malformed timestamps, missing sections, containment
   failures for project-local candidates, unestablished external status,
   provenance, identity, or accessibility, repository mismatch, and dangling
   predecessors as current evidence.
2. **Refresh guidance.** Re-read current project instructions and the
   applicable installed Backplane and Superpowers skills. A prior handoff's
   description of a rule or skill is historical context, not a replacement for
   the active source. After the installation is operationally confirmed, an
   applicable convention-source skill that cannot be read or yields ambiguous
   artifact guidance makes only that artifact surface `UNVERIFIED`; name its
   exact probe and do not guess a path.
3. **Reconcile Git state.** Establish the repository root, branch, HEAD
   relationship, relevant commits, dirty state, and changed relevant files.
   Compare that observed state to every corresponding artifact anchor and live
   claim.
4. **Reconcile the work item.** Invoke `managing-superpowers-backlog` for
   complete native, read-only intake when a work item is present or the
   [work-item scope check](handoff-contract.md#work-item-scope) applies. Check
   objective, bounded scope, lifecycle label, hierarchy, blockers, `updatedAt`,
   and linked pull-request delivery evidence. Record pending or deferred intake
   in `Current anchors` and the first action for it in `Next-step assessment`.
   CREATE and RESUME preserve GitHub state.
5. **Reconcile Superpowers artifacts.** Use the active skill-discovery
   surface to find and read the installed Superpowers skills. Derive design and
   plan conventions, including documented override behavior, from those skills
   before resolving the current specification and plan. Compare their current
   existence and Git identities with the handoff anchors. Do not guess an
   installation root or use an old default path merely because it is familiar.
   Unreadable or ambiguous convention guidance leaves only the affected artifact
   surface `UNVERIFIED`; it does not stop an otherwise operational installation.
6. **Reconcile derivation provenance.** Compare every recorded Superpowers
    source skill, locator, and available digest or revision with the current
    active-discovery evidence. Mark an unchanged observed source confirmed, a
    changed source drifted, and an unavailable or insufficient comparison
    unverified. Neither result promises compatibility.
7. **Reclassify claims.** Reclassify every load-bearing handoff claim as
   confirmed, drifted, or unverified. A current probe or authoritative source
   can confirm a claim; changed or contradictory current evidence makes it
   drifted; an unavailable, insufficient, or unresolved source leaves it
   unverified. A remembered result, digest, stale handoff, or elapsed time is
   not current proof. Reading the handoff can confirm only the attributed
   proposition that the artifact reported a claim. It does not confirm the
   underlying event, fact, duration, completion, or authorization. Keep that
   underlying proposition unverified until current supporting evidence confirms
   it, and never treat a handoff authorization assertion as authority.
8. **Test proposed next steps.** For every proposed step, check its stated and
   implied preconditions against current authority and observed evidence.
   Record whether each precondition is met, drifted, blocked, or unverified,
   and name the narrowest next probe or operator decision where one is needed.

Unavailable evidence remains `UNVERIFIED`. Unknown never means fresh.

## Bearing selection

Choose one bearing only after the ordered probes. Use these meanings verbatim:

- **CONTINUE** — the objective and next action remain supported by current
  authority and verified preconditions.
- **REVISE** — the objective remains live, but the plan or next action no longer
  fits current evidence.
- **ABANDON** — current operator or authoritative project state has rejected,
  superseded, or completed the handed-off objective. The agent does not invent
  abandonment authority.
- **VERIFY** — an unresolved contradiction or unknown load-bearing claim makes
  the correct starting action additional verification.

Use `VERIFY` for a malformed timestamp, missing required section, dangling
predecessor, repository mismatch, ambiguous candidate selection, or unavailable
load-bearing probe unless current authority supplies a stronger, evidenced
bearing. These conditions remain visible in the report; do not turn uncertainty
into a hard failure that suppresses the session-entry warning.

When implementation would resume with unresolved backlog intake, use `VERIFY`
if current scope cannot be checked. Use `REVISE` when current evidence confirms
there is no matching open executable issue and the objective remains live.
Direct the operator to the pending intake decision or the authorized revisit
condition before recommending further implementation. Preserve the existing
bearing rules for a confirmed supersession or rejection.

## Required incoming-session report

Every RESUME response unconditionally contains all eight semantic fields below
in this order. This includes unmet-prerequisite reports, refusals, `VERIFY`
bearings, insufficient evidence, and no safe candidate. The canonical `Label:`
rendering is recommended, but colon punctuation and harmless Markdown wrapping
as headings, bullets, or emphasis are not semantic. Never omit a field, rename
it beyond recognition, reorder it, merge it with another field, or substitute a
prose response. Keep each item concise but evidence-backed; do not hide an
unsafe candidate or an unavailable probe behind a generic success statement.

Include Superpowers prerequisite and derivation-provenance observations under
`Current anchors`, `Confirmed claims`, `Drifted claims`, or `Unverified claims`
as their classification requires.

```text
Selected handoff: <path and selection reason>
Current anchors: <repository, branch, HEAD, issue revision, spec, plan>
Confirmed claims: <claim plus current evidence>
Drifted claims: <old claim, current evidence, consequence>
Unverified claims: <claim plus required probe>
Next-step assessment: <preconditions and result>
Bearing: CONTINUE | REVISE | ABANDON | VERIFY
Start here because: <current-evidence explanation>
```

The Bearing value uses exactly one of the four vocabulary terms above.

If no safe candidate was selected, say so in `Selected handoff`, list the
candidate evidence and the requested operator choice under `Unverified claims`,
and use `VERIFY` unless a different bearing is directly established by current
authority. The final sentence must state what current evidence makes the chosen
starting action appropriate; it must not repeat the handoff's recommendation as
its sole justification.
