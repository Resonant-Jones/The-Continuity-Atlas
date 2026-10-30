# Methodology

Edition Two's definition: **engineering continuity is the ability to reconstruct a project's current actionable reality from authoritative evidence, across changes in agents, sessions, environments, and time.**

This file defines the shared loop. It does not turn every conversation into engineering work or every small fix into a campaign.

## The Core Loop

```text
Intent -> Task -> Spec -> Execution -> Receipt -> Drift Review -> Continuity
```

1. **Intent:** distinguish exploration, proposal, decision and execution authorization. An interesting idea does not silently become an approved change.
2. **Task:** choose one bounded outcome, including its owner, allowed operations and stop conditions. Split independent outcomes into prerequisite-ordered tasks.
3. **Spec:** name exact authorized files, accepted contracts, requirements, non-goals and the narrowest sufficient proof. Task and Spec usually share one document.
4. **Execution:** inspect the baseline, make the authorized change, validate it and preserve unrelated work. Integration is an explicit responsibility, not an assumed consequence of a branch passing tests.
5. **Receipt:** record what actually changed and what was checked, including failures, omissions, revision, environment and limits. A PR description can be the receipt.
6. **Drift Review:** reconcile implementation and evidence with accepted intent, then revalidate affected documentation and claims. For concurrent or high-impact work, independently inspect the integrated module, not only each agent's diff.
7. **Continuity:** carry forward current source pointers, accepted decisions, unresolved constraints and the next authorized action. Update the receipt if reconciliation changes the result.

Validation is not deferred until the end. Reconciliation can reject a candidate and return it to a bounded repair task. The loop closes only when the stated outcome is satisfied or the unresolved boundary is honestly recorded.

## Scale the Discipline

A minimal task needs an outcome, file boundary, meaningful check, inspected diff and short receipt. Add an architecture-impact lane when contracts, authority, persistence, routing, operator truth or support meaning may change. Add campaign governance only for a genuinely coordinated sequence. Add a second reviewer when risk justifies it, not because another model is available.

Use the model for judgment and procedural tools for repetition. Repeated workflows may graduate into templates or scripts after their inputs, failure behavior and ownership are understood. Automation inherits neither approval nor additional authority.

## Authority and Understanding

Use the repository's declared sources for each question. Accepted decisions govern intended architecture; code establishes inspected implementation; recorded execution establishes what happened in a named environment; support policy defines the promised envelope. Conflicts are findings to resolve, not a license to pick the convenient source.

Agent maps, daily reports and resume summaries are derived views. Keep their evidence references, uncertainty and invalidation triggers. They may help another model orient, but they do not replace the sources or guarantee identical understanding.

## Four Operating Methods

- [Governed execution](governed-execution.md): task lanes, dependency order, intake gates and stopping conditions.
- [Multi-agent development](multi-agent-development.md): roles, delegation, shared-resource boundaries and independent reconciliation.
- [Operational continuity](operational-continuity.md): evidence-backed working maps and compact handoffs.
- [Proof and convergence](proof-and-convergence.md): claim-specific evidence, applicability and closure.

See [source grounding](source-grounding.md) and the [worked example](../examples/multi-agent-handoff/README.md). No method grants permission to modify a repository merely because it recommends a next task.
