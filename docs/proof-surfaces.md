# Proof Surfaces

A proof surface is the inspectable evidence supporting a specific claim. Evidence narrows uncertainty; it does not make an unlimited statement true.

## The Contract

State the claim, tested surface, revision, environment, dependencies/configuration, steps, actual result, evidence references and limits. Record present applicability separately from capture method and fixture type. Use the [evidence rubric](../validation/evidence-rubric.md).

A log may establish a server-side event without establishing client receipt. A persisted row may establish durability without proving the correct account can retrieve it. A health check may establish reachability without proving the user's workflow. Choose proof surfaces that match the claim.

## Useful Evidence, Bounded Meaning

| Evidence | What it can establish | What it does not establish alone |
| --- | --- | --- |
| Inspected diff | A code change at a revision | Successful execution |
| Focused test | The tested contract under its fixtures | Every dependency or deployment |
| Integration test | Interaction of the exercised components | Production rollout or support |
| Live runtime observation | Named behavior in that environment | All users, profiles or future revisions |
| Deployment record | Which build/configuration is serving | Complete feature qualification |
| Documentation review | Alignment of inspected claims and sources | Runtime correctness |

Synthetic data and automation are not evidence failures. Identify what was real, mocked or unexercised. An assertion without supporting output remains unverified.

## Capture Safely

Use a reproducible helper when a proof requires several steps. Keep it bounded to verification rather than redesigning behavior. Do not print access tokens, cookies, connection strings or raw private data into logs. Use purpose-bound fixtures and redact evidence before publication without hiding a relevant failure.

Never count a skipped test, a failed harness launch or a reconstructed expected output as a passing execution. Report the narrow result and the blocked surface.

## Reuse and Revalidation

Historical proof remains a record of its original run. Before relying on it now, compare relevant code, contracts, dependencies, configuration and environment. Record why it is `applicable`, `needs-revalidation`, `superseded` or `unknown`. A date alone cannot make that decision.

Use the [receipt template](../receipts/template.md) and [proof checklist](../templates/proof-surface-checklist.md). [Proof and convergence](proof-and-convergence.md) explains how evidence informs qualification, support and campaign closure.
