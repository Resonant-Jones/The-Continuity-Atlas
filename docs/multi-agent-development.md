# Multi-Agent Development

More agents create more execution capacity and more coordination boundaries. Use delegation only when its benefit exceeds the cost of scoping, reviewing and integrating the result.

## Separate the Concepts

In this methodology, an **agent role** has a responsibility, permitted operations and an acceptance boundary. A **model** is the inference engine; a **thread** is a conversation context; a **run** is an execution attempt; a **worktree** is a checkout. These are different things.

The label "reviewer" does not enforce read-only access. The harness and tools must enforce permissions where possible. A new thread does not prove a new permission boundary, worktree or model configuration.

A useful arrangement has an executor, an independent reviewer and an integrator. One person can own several responsibilities on small tasks. Name who may accept, merge or deploy the result; do not infer that authority from who produced it.

## Bounded Delegation

Delegate a specific question or candidate change with exact inputs, output, read/edit scope, resource budget and stop conditions. Use [the delegation packet](../templates/bounded-delegation.md).

Record resolved model/provider, tool permissions, network posture and budget for each run when those affect the task. Do not assume changing a parent session changes existing children. Missing configuration evidence is an uncertainty to inspect, not a default to invent.

Send only authorized context. Exclude secrets and unrelated personal or customer data. A delegated worker may not expand its own authority, delegate again, merge or deploy unless the parent authorization explicitly permits that operation.

## Isolation Is More Than a Branch

Concurrent writers need separate mutable checkouts and declared file ownership. Record the base commit and assign one integration owner. Worktrees do not isolate databases, containers, ports, caches, credentials or external services. Shared resources need separate fixtures, serialized access or an explicit lease/ownership rule.

Use disposable environments for destructive tests. Do not run competing migrations against a shared database or clean up another run's resources. When assignments overlap, resolve ownership before both implementations become integration candidates.

## Reconcile the Integrated Module

A review of an executor's patch asks whether that patch is reasonable. Independent reconciliation asks whether the combined module now satisfies the approved Task Spec and authoritative architecture.

The reviewer should establish the baseline independently, inspect the actual integrated revision, trace important consumers and dependencies, and run the relevant checks. An executor's summary is a lead, not proof. A second model agreeing is not an independent runtime observation.

Use [the reconciliation template](../templates/independent-reconciliation.md). Default to read-only audit. A finish/repair pass requires explicit authorization, exact edit boundaries and revalidation. Report defects by severity and evidence; do not silently repair unrelated debt or redefine the requirement.

## Integration and Stop

The integrator reviews candidate diffs, combines them deliberately and reruns checks at the integrated revision. Passing branch-local tests is not proof of integration correctness. Record rejected candidates and why they were rejected so later agents do not reopen the same path without new evidence.

Stop delegation when the question is answered or the budget is exhausted. Stop the work when acceptance is satisfied. Use the [worked handoff](../examples/multi-agent-handoff/README.md) for a contract mismatch that branch-local checks can miss.
