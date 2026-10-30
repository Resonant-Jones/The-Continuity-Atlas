# AI-Assisted Coding

The Continuity Atlas treats the environment around a coding agent as part of the engineering method. Bounded authority, inspectable sources, useful checks and durable handoffs matter more than an impressive completion summary.

## Before Work

Distinguish exploration, proposal and execution. Define the outcome, exact file boundary, non-goals, acceptance criteria, proof and allowed operations. Use the [Task Spec](../templates/coding-agent-task.md) rather than rebuilding the instructions from memory.

Inspect existing repository instructions and relevant code before describing how the system works. Consult authorized external sources when needed. Incomplete evidence is an uncertainty to resolve, not permission to invent behavior.

## During Work

Use the model for interpretation and judgment, and procedural tools for repeatable operations. Scripts still need bounded inputs, permissions, failure behavior and verification; automation does not make context or oversight irrelevant.

Prefer the smallest coherent change. Preserve unrelated work. Mark proposed components as new and do not claim validation before running it. Delegate only a bounded question or candidate change, with a named integrator and shared-resource rules.

## After Work

Inspect the diff and actual check results. Confirm that tests address the acceptance criteria rather than merely agreeing with the new code. For integrated changes, verify the combined result and important consumers. Record limitations and revalidate affected documentation.

A PR receipt is enough for many small tasks. Use a campaign or independent review only when coordination and risk justify the additional structure.

## Separate the Surfaces

Intent, accepted specification, implementation, tests, runtime observations, deployment and support are related but not interchangeable. They are not a universal numbered ranking: an accepted contract governs intended behavior even when implementation violates it. Derived summaries do not become another authority.

Read [methodology](methodology.md), [multi-agent development](multi-agent-development.md) and [proof and convergence](proof-and-convergence.md) for the complete workflow. The [worked example](../examples/multi-agent-handoff/README.md) shows why separate agent completion reports cannot substitute for integration evidence.
