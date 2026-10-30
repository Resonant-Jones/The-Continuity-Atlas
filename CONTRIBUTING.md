# Contributing to The Continuity Atlas

## What Belongs Here

Teach a reusable engineering method, not a model-specific trick. Explain the problem, the smallest useful workflow, its failure modes and when the method is unnecessary. Separate recommendations, accepted decisions, observed implementation, evidence and release claims.

The Atlas documents the development environment around agents. Product-specific runtime architecture belongs in the product's repository. Generalize examples without publishing private paths, credentials, personal context or customer data.

## Contribution Shape

- Put explanations in `docs/` and reusable prompts in `templates/`. Templates state mode, inputs, authority, edit boundaries, validation and output.
- Link a new method from the README and Start Here guide. Pair it with a worked example. Label invented repositories, commands, revisions and results as illustrative.
- Keep old paths working unless an explicit migration justifies removing them. `promptnomicon-*` names are compatibility paths.
- Prefer improving an existing method over adding another overlapping authority or checklist.

For an execution change, use the [Task Spec](templates/coding-agent-task.md). For a larger dependency-ordered effort, use the [campaign guide](templates/campaign-spec-directory.md). Do not require a campaign for a small documentation correction.

## Review and Validation

Inspect every changed link, heading and fenced example. Check that target paths exist and that templates agree with their explanatory chapters. Record the exact checks performed and their limits in the PR or a [receipt](receipts/template.md). A Markdown check does not validate the engineering behavior described by the prose.

This repository does not currently prescribe a universal documentation test command. Do not report a linter, link checker or CI job as passing unless it was actually run. New tooling should have a bounded purpose, documented invocation and tests appropriate to its behavior.

The [methodology](docs/methodology.md) defines the shared loop; the [evidence rubric](validation/evidence-rubric.md) defines evidence applicability. Update dependent templates together when changing those meanings.

## Style and Conduct

Be clear, practical and evidence-bound. Slightly literary is welcome; hype is not. Keep personality out of commands, acceptance criteria, safety instructions and recorded results. Be direct with ideas and considerate with contributors.
