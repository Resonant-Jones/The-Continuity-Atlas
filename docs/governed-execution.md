# Governed Execution

Use this method when an engineering request needs an executable boundary. It is not a reason to convert brainstorming into a backlog.

## One Task, One Outcome

A Task Spec carries the outcome, workflow lane, evidence posture, exact authorized files, invariants, non-goals, acceptance criteria, validation, Git handling and closeout. Put all agent-readable instructions in one self-contained fenced block when handing the task through chat. References must be accessible; hidden conversation context is not a dependency contract.

Use [the Task Spec template](../templates/coding-agent-task.md). A new file must be explicitly labeled as new; do not imply a proposed path already exists. Inspect the baseline and repository instructions before changing anything.

## Select the Lane

**Standard:** localized work that preserves accepted system meaning, such as a focused bug fix, test, UI adjustment or documentation correction.

**Architecture-impact:** work changing contracts, persistence, identity, authority, provenance, routing, queue/worker semantics, operator truth or release meaning. Also use this lane when the decision would be dangerous to forget in three months. Small diffs can have large architectural impact.

For architecture-impact work, read the project's current-state entrypoint, accepted decision index and only the governing contracts relevant to the task. Record one ADR posture: no impact, aligned with named decisions, new decision required, or a named decision superseded. Do not silently reinterpret an accepted contract to make a patch appear compliant.

## Campaigns Have an End

A campaign has a bounded objective, baseline, dependency order, atomic tasks, proof gates, deferred work and a stopping condition. Freeze the agreed sweep before execution. The capability map provides orientation; it does not authorize every item on the map.

Admit a discovery into active work only when it closes a baseline gap, resolves an architectural inconsistency, removes an active blocker, materially simplifies planned work or proves the dependency order wrong. Record the reason and the resulting scope change. Otherwise classify and park it with a revisit trigger.

External systems are reference specimens, not design authorities. Distinguish expected baseline capability, mature UX, advanced capability and genuine differentiation. A competitor having a feature is not itself an admission criterion.

Use [the campaign guide](../templates/campaign-spec-directory.md). Stop when the approved baseline and proof gates are satisfied. Remaining refinement is not a reason to keep the campaign open indefinitely.

## Git and Recovery Boundaries

Name the repository, base revision, branch and worktree. Preserve unrelated changes. Stage only explicit task files and inspect the staged diff before committing. A commit does not authorize push, merge or deployment; those actions need their own authority.

Declare rerun behavior rather than demanding universal idempotency. A migration, message send or release action may have side effects that require guards or rollback. When a required prerequisite is unavailable, record the blocked proof rather than inventing a successful substitute.

## Example

In the [worked handoff](../examples/multi-agent-handoff/README.md), a client and API change serve one accepted contract. An unrelated dashboard improvement is parked. The campaign ends when the combined behavior is proven, not when every nearby improvement is implemented.
