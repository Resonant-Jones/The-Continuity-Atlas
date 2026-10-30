# Bounded Delegation Packet

Use for an independent question or candidate change. Delegation is optional. Fill all boundaries before dispatch; a model name or role label does not enforce them.

```markdown
# Delegated Task: [Outcome or question]

## Parent Contract
- Approved Task Spec and governing decisions:
- Integrator and acceptance authority:
- Mode: read-only analysis | isolated candidate implementation
- Forbidden operations: [Include merge, deployment, additional delegation and live writes unless explicitly authorized]

## Baseline and Inputs
- Repository and exact base revision:
- Worktree/branch; shared resources and ownership rules:
- Authorized source files and minimum necessary context:
- Data classification; context that must not leave the parent environment:

## Execution Boundary
- Allowed reads and exact edits, if any:
- Resolved provider/model, tool permissions, network posture and resource budget:
- How these settings were verified; unknown settings:
- Time/cost/iteration limits and stop conditions:
- No authority expansion or inherited configuration assumptions:

## Output and Proof
- Required answer, patch or artifact:
- Exact checks and fixtures:
- Observed facts versus hypotheses:
- Evidence references, failures, limits and unresolved questions:
- Candidate commit/branch, when applicable:

## Integration Gate
[The integrator inspects the result, resolves overlap, combines changes deliberately and verifies the integrated revision. Worker completion is not acceptance.]
```
