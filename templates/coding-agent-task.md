# Atomic Coding-Agent Task Spec

Fill every required field before execution. Replace placeholders with verified paths and commands. Use the architecture-impact additions only when needed. Keep the complete agent handoff inside one fenced Markdown block; do not append hidden instructions outside it.

```markdown
# Title: [One imperative outcome]

## Workflow Classification
- Lane: standard | architecture-impact
- Kind: implementation | repair | verification | documentation
- Mode and authorization: [Allowed operations and approving authority]
- Evidence posture: [Documented contract, inspected code, tests, runtime observation, hypothesis, aspiration or unknown; attach sources]

## Files and Baseline
- Repository, base revision, branch and isolated worktree:
- Authorized files, listed explicitly; mark new files as new:
- This change belongs in /path/to/owning-file.ext.
- Relevant repository instructions and existing current-state entrypoint:
- Unrelated dirty state to preserve:

## Context
[Why this slice is next; what is proven, assumed and uncertain.]

## Goal and Requirements
[One bounded outcome, prerequisites and required behavior.]

## Acceptance Criteria
[Observable conditions, including relevant failure and boundary cases.]

## Non-Goals
[Nearby work that must remain untouched.]

## Architecture-Impact Additions
[Omit this section for standard work.]
- Pre-read: current-state authority, canonical ADR index, KB entrypoint and governing contracts.
- ADR impact: no impact | aligned with named ADRs | new ADR required | named ADR superseded; explain.
- Current-truth anchors and evidence limits:
- Non-negotiable invariants and affected consumers:
- Blast radius, rollback/recovery boundary and exact proof surface:
- Documentation follow-through; whether current-state or support claims may change:

## Validation
[Exact executable commands, working directory and environment/fixture prerequisites. Use the narrowest check that proves the seam. For docs-only work, name documentation checks; do not claim runtime tests apply.]
[Report pass/fail/skip/block and actual output. Do not silently substitute a weaker check.]

## Git
[Replace every path below with the exact authorized files.]
    git status --short --branch
    git diff --check
    git add -- path/to/authorized-file.ext path/to/authorized-test.ext
    git diff --cached --check
    git diff --cached --stat
    git diff --cached
    git commit -m "[bounded outcome]"
[Push, merge and deployment require explicit authorization. Never stage unrelated files.]

## Stop Conditions
[Missing authority, conflicting contract, unsafe shared state, required scope expansion, failed gate or unavailable proof. Preserve work and report the affected blocker.]

## Closeout
[Summary, files changed, actual validation and limits, commit hash, deferred work and next authorized action. For architecture-impact work: ADR impact, invariant check, proof results and documentation follow-through.]
```
