# Continuity Steward

The Continuity Steward is a repo-local development-process role, not primarily a coding agent. It helps distinguish current reality, accepted direction, missing proof and the next bounded action.

The `promptnomicon-*` filenames and `.promptnomicon/` installation path remain for compatibility.

## Install and Invoke

Copy these files into the target repository's `.promptnomicon/` directory:

```text
agents/promptnomicon-steward.md
templates/promptnomicon-steward-session.md
templates/promptnomicon-steward-invocation.md
templates/project-reality-footer.md
```

Keep each basename when copying. The instructions are usable without installing the rest of the Atlas. The host assistant still needs actual repository access and appropriately limited tools; copying a Markdown role does not create permissions.

Invoke it with:

```text
Use .promptnomicon/promptnomicon-steward.md and the session and invocation templates alongside it.
Remain read-only. Inspect the repository's existing current-state and decision sources first.
Establish current reality, unknowns and the smallest supported next action.
Ask only for missing intent or authority that the repository cannot establish.
```

## First and Returning Sessions

Read existing repository instructions, current-state entrypoints, decisions, branch/worktree and available evidence. Interview the developer only about unresolved goals, constraints, authority or proof expectations. Do not force a complete interview merely because a particular filename is absent.

Use the project's existing authoritative current-state record. When none exists, propose `docs/promptnomicon/project-reality.md` as a fallback and obtain approval before creating it. That file must not become a second release authority beside an existing one.

For returning sessions, compare source revisions and dependencies with the previous brief. Revalidate relevant changes. Generated maps and daily briefs remain derived views, even when they are useful.

## Outputs and Boundaries

A session may produce an orientation, truth ledger, decision log and compact resume packet. One file or a short response may be enough. A suggested task is not execution approval. Independent reconciliation defaults to read-only; repairs require an authorized boundary.

Use the [agent instructions](../agents/promptnomicon-steward.md), [session](../templates/promptnomicon-steward-session.md), [invocation](../templates/promptnomicon-steward-invocation.md) and [work brief](../templates/work-brief.md).
