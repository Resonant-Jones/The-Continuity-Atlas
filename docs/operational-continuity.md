# Operational Continuity

The goal is to resume useful work without reconstructing the project from scattered conversations. This chapter concerns the development environment around agents, not a product's user-memory or identity system.

## Keep Authority and Derived Views Separate

Maintain pointers to the project's accepted decisions, current-state authority, repository revision and execution evidence. Do not create another canonical project-state file when the repository already has one.

An agent may construct a dependency map, architecture summary or working model from those sources. That map is a derived interpretation. Record its source revisions, generation time, observed versus inferred relationships, known gaps and invalidation triggers. It must be correctable and replaceable without changing the accepted architecture.

A map can be useful without being complete. "Not inspected" is not "does not exist." A generated relationship is not a new contract. Repeated agreement between summaries is not independent corroboration when they share the same source.

## A Compact Work Brief

Use [the work-brief template](../templates/work-brief.md) when a handoff, daily review or context reset warrants it. It has four views that can live in one Markdown file:

- **Orientation:** repository, branch/worktree, HEAD, dirty state, relevant contracts and current objective.
- **Truth ledger:** claims with source pointers, evidence class, scope, applicability and missing proof.
- **Decision log:** proposed versus accepted decisions, approver, rationale, rejected paths and revisit conditions.
- **Resume packet:** the next authorized action, protected boundaries, blockers and the minimum useful context.

A generator may collect Git state and evidence references. It must not repair branches, run migrations, approve tasks or infer runtime health as a hidden reporting side effect. Capture failures and unavailable sources explicitly. Do not export secrets, private transcript content or machine details unnecessarily.

## Compile Context for the Task

Start with a small orientation index and follow source links as needed. Include a deeper module map only when it materially improves the next decision. On-demand summaries can be reused while their source basis remains applicable; source changes require review or regeneration, not automatic trust because the summary has a recent timestamp.

Compression must preserve source references, exclusions, uncertainty, unresolved conflicts and forbidden interpretations. A short model-specific brief can reduce instruction load, but it must not weaken file scope, authority, validation, Git or stop boundaries.

Keep original evidence available. A reduced summary cannot recover details that were discarded, and switching models does not guarantee the same interpretation. Portability comes from inspectable artifacts, not an assertion of shared memory.

## Re-entry Procedure

Inspect the current checkout and current-state record. Compare their revisions with the brief. Recheck changed dependencies and unresolved claims. Distinguish branch-only, integrated, deployed and supported work. Then select one authorized next action or report that approval is still missing.

Do not treat a reporting artifact's existence as proof that its proposed action ran. The [worked handoff](../examples/multi-agent-handoff/README.md) shows a brief preserving a blocked integration without turning it into a success story.
