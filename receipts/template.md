# Receipt: [Short Title]

## Claim
[What this receipt proves or disproves, in one sentence.]

## Environment
- **Host:** [machine/environment name]
- **Version/commit:** [git hash or version]
- **Date:** [YYYY-MM-DD]
- **Dependencies:** [versions if relevant]

## Steps
1. [Command or action — be exact]
2. [Command or action — be exact]
3. [...]

## Observed Result
[What actually happened. Paste output, describe behavior, note surprises.]

## Evidence
- [Link to full log]
- [Screenshot]
- [Test output file]
- [Terminal recording]

## Continuity / Handoff (when consequential work or a downstream gate depends on this receipt)

- **Task / approved revision:** [ID and immutable spec reference]
- **Authority and disposition:** [Scope, outstanding restrictions or unknowns, release status]
- **Base / candidate / tested identity:** [Commit and tree/build; actual CI checkout; uncommitted delta identity if applicable]
- **Environment / fixture identity:** [Lockfiles, versions, non-sensitive config, fixture checksum]
- **Independent review:** [Reviewer, exact reviewed identity, receipt, outcome; or not required/pending]
- **Validation counts:** [Passed / failed / skipped / errors; retain failed attempts]
- **Durable evidence custody:** [Authorized locator, digest/size, responsible custodian, access and retention; verify recoverability outside this session]
- **Handoff state:** [Accepted / partial / blocked; missing evidence, dependency impact, next admission condition]

For sensitive evidence, record only permitted metadata and use authorized private storage. Do not equate a local path or hash without retrievable bytes with recovered evidence. See [Execution Continuity and Evidence Custody](../docs/methodology.md#execution-continuity-and-evidence-custody).

## Limits
- [What this receipt does NOT prove]
- [Known gaps in coverage]
- [Edge cases not tested]

## Freshness
- **Status:** Live / Stale / Synthetic / Superseded
- **Supersedes:** [link to prior receipt, if any]
- **Superseded by:** [link to newer receipt, if any]
