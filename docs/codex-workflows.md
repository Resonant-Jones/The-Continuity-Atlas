# Coding-Agent Workflows

This guide applies to repo-aware coding agents regardless of provider. The filename remains compatible with earlier Atlas editions.

## Start with a Bounded Task

Use the [Task Spec](../templates/coding-agent-task.md) rather than maintaining a second prompt schema here. Inspect repository instructions, current branch/worktree, HEAD, dirty state and relevant contracts. Separate exploration, proposal and authorized execution.

A precise, approved task can proceed without a redundant confirmation ceremony. An exploratory request does not authorize implementation. Ask only for authority or information that cannot safely be resolved from the available evidence.

## Execute and Verify

Make the smallest coherent change within the exact file boundary. Inspect the diff, run the declared checks and report actual results. If a prerequisite is missing, record the limitation; do not replace the test with a weaker check and keep the original claim.

Review both the staged diff and the intended commit paths. Never stage unrelated work. Do not print secrets while checking for accidental disclosure. Use the repository's established secret-scanning process when one exists; absence of a regex match is not proof that the diff contains no secrets.

For a localized fix, an inspected diff, relevant test and short PR receipt may be sufficient. For architecture-impacting work, include governing decisions, invariants, dependency checks and documentation follow-through.

## Delegate Deliberately

Use [bounded delegation](../templates/bounded-delegation.md) for a separate question or candidate implementation. Assign mutable work to an isolated checkout and inspect shared-resource risks. The parent integrator remains responsible for acceptance and verification.

After integration, apply [independent reconciliation](../templates/independent-reconciliation.md) when the risk warrants it. Do not accept a module solely because every executor completed its individual checklist.

## Stop Conditions

Stop the affected action for unresolved authority, unsafe shared state, conflicting contracts or a required proof that cannot be gathered. Preserve the work and report the blocker. Do not widen scope, weaken a gate or start an unrelated refactor to produce a cleaner completion summary.

Use [operational continuity](operational-continuity.md) for the handoff and [proof and convergence](proof-and-convergence.md) to decide which claims the result supports.
