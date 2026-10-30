# 00 - Start Here

The Continuity Atlas helps preserve intent, architecture and evidence across AI-assisted development. Edition Two adds coordination between agents and the operational context needed to resume work.

## Choose the Smallest Useful Workflow

**A localized fix:** fill in the [Task Spec](../templates/coding-agent-task.md), authorize the edit, inspect the diff, run the narrow checks and write a receipt in the PR. One person can own all roles. No campaign or second model is required.

**An architecture-impacting change:** add the accepted contracts, invariants, decision record, proof surface and rollback boundaries. Use [governed execution](governed-execution.md).

**Concurrent or delegated work:** identify an integrator, isolate mutable work, declare shared resources and recheck the integrated result. Use [multi-agent development](multi-agent-development.md).

**Returning after a break:** inspect the current revision and authoritative records, then build a small [work brief](../templates/work-brief.md). Do not replay all chat history or ask a person to restate facts that are available in the repository.

## The Shared Loop

```text
Intent -> Task -> Spec -> Execution -> Receipt -> Drift Review -> Continuity
```

The stages can share one artifact. They describe responsibilities, not a paperwork quota. [Methodology](methodology.md) explains where validation, integration reconciliation and revalidation fit.

## Reading Routes

| Need | Read |
| --- | --- |
| Bound a task or campaign | [Governed execution](governed-execution.md) |
| Coordinate agents safely | [Multi-agent development](multi-agent-development.md) |
| Preserve working understanding | [Operational continuity](operational-continuity.md) |
| Decide what is proven and when to stop | [Proof and convergence](proof-and-convergence.md) |
| Verify a source or resolve a contradiction | [Source grounding](source-grounding.md) |
| Install the process role | [Continuity Steward](promptnomicon-steward.md) |
| See the methods together | [Worked handoff](../examples/multi-agent-handoff/README.md) |

## One Rule to Carry Forward

A plan is not implementation. A passing test is not automatically deployment evidence. A deployed feature is not automatically supported for every environment. A derived summary is not authority. Keep each statement attached to the source, revision, scope and conditions that support it.
