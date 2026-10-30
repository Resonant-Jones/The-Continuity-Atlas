# Campaign/Spec Directory

Use a campaign only when a bounded objective requires dependency-ordered tasks. Small fixes use a Task Spec and receipt. This guide adds Edition Two governance to the compatible scaffold under `campaigns/TEMPLATE/`.

## Scaffold

```text
CAMPAIGN_NAME/
  00-brief.md
  01-scope.md
  02-domain-model.md
  03-work-orders.md
  04-validation.md
  05-proof.md
  06-rollout.md
  receipts/
```

## Required Contents

| File | Record |
| --- | --- |
| `00-brief.md` | Bounded objective, baseline, sponsor/approver, success criteria and stopping condition |
| `01-scope.md` | In/out of scope, protected boundaries, dependencies, deferred work and admission rule |
| `02-domain-model.md` | Existing concepts, state ownership, accepted contracts and invariants; distinguish proposals |
| `03-work-orders.md` | Prerequisite-ordered atomic Task Specs, exact owners/files, proof gates and integration owner |
| `04-validation.md` | Task checks, integrated proof, environment/fixture isolation and revalidation triggers |
| `05-proof.md` | Bounded campaign claim, evidence basis, applicability, limitations and closure verdict |
| `06-rollout.md` | Authorized deployment/rollback steps when relevant; explicit not-applicable for docs-only campaigns |
| `receipts/` | Evidence that needs durable files; link PR receipts instead of duplicating them |

## Freeze and Intake

Record the approved sweep and its decision reference before execution. Admit a discovery only if it closes a baseline gap, resolves an architectural inconsistency, removes an active blocker, materially simplifies planned work or proves the dependency order wrong.

For an admitted change, record the reason, approver, affected order, scope and proof gate. Otherwise park it with a category and revisit trigger. Interesting capability is not automatically a dependency.

## Revalidate and Close

Assess the integrated result, not the sum of executor reports. Confirm the required baseline, invariant checks and proof gates. Do not weaken acceptance to close, or retain an open campaign solely for refinement. Record accepted limitations, deferred work and reopening triggers.

Use [governed execution](../docs/governed-execution.md), [Task Spec](coding-agent-task.md), [independent reconciliation](independent-reconciliation.md) and [proof and convergence](../docs/proof-and-convergence.md).
