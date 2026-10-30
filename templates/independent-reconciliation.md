# Independent Module Reconciliation

Use after a meaningful integration or execution batch. Review the module against the approved task and authoritative contracts, not merely the executor's checklist. Another model is optional; independent inspection is the method.

```markdown
# Reconcile: [Module and bounded outcome]

## Mode and Authority
- Default: read-only audit. No edits, staging, commits, merges or deployment.
- Finish mode only when explicitly authorized; name exact repair files and limits.
- Approver and acceptance owner:

## Baseline
- Repository, integrated revision and working-tree state:
- Approved Task Spec, current-state authority and accepted ADRs/contracts:
- Executor reports: [Leads to inspect, not proof]

## Inspection
1. Establish current truth independently from source and evidence.
2. Compare each acceptance criterion and invariant with the integrated module.
3. Trace important callers, consumers, state ownership and dependency boundaries.
4. Check failure handling, permissions, persistence/readback and operator truth where relevant.
5. Run the exact authorized checks and identify blocked or missing proof.
6. Classify findings without widening scope or silently changing architecture.

## Findings
[For each: severity, affected contract, source location, observed evidence, impact, bounded repair and required proof. Separate confirmed defect, hypothesis, missing proof and out-of-scope refinement.]

## Verdict
- Outcome: satisfied | bounded defects | blocked | evidence insufficient
- What is proven and what is not:
- Relevant documentation drift:
- Next authorized action:

## Authorized Finish Addendum
[Only in explicit finish mode: exact edits, narrow git add and git commit commands, post-repair validation and closeout. Otherwise propose a separate bounded repair task.]
```
