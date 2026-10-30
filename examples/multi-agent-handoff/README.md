# Worked Example: A Client/API Handoff

**Illustrative scenario, not an executed repository or proof report.** Names, paths and revisions below are fictional. No passing test counts or deployment results are claimed.

## 1. Govern the Outcome

A small application needs a recipient-local unread count. Its accepted contract says the count belongs to the authenticated recipient and must not expose a sender-visible read receipt.

The owner approves one architecture-impact task spanning `server/unread.py`, `client/inbox.ts` and their focused tests. The task cites that contract, forbids changes to message delivery and requires account-isolation, response-shape and persistence checks. The baseline is labeled `BASE-A`, an illustrative revision identifier, not a real commit.

Two dependency-ordered work orders serve the same outcome: establish the API response contract, then consume it in the client. A proposed dashboard redesign is parked because it closes neither a required baseline gap nor an active blocker.

## 2. Delegate Without Surrendering Integration

One executor prepares the API candidate. After its response shape is accepted, another adapts the client. Each uses a separate worktree and disposable test database; neither may merge, deploy or run migrations against shared infrastructure. The integrator owns the final branch.

Each run records its actual model/tool configuration and budget. Changing the parent session's provider is not accepted as evidence that existing workers changed provider.

Suppose the API candidate returns `unread_count` while an earlier client fixture still expects `count`. Each branch's local tests could be consistent with its own fixture. This is a hypothetical failure mode, not a report that tests were run here.

## 3. Reconcile the Combined Module

The reviewer starts from the integrated candidate, the approved contract and actual source. The executor summaries are navigation aids only. The reviewer traces the client request and API response and identifies the mismatch.

Audit mode records a contract defect and the missing combined-path proof. It does not silently edit either branch. The owner authorizes a bounded repair to the client fixture and consumer, followed by the focused contract test and the integrated request path.

The review also checks account ownership, sender visibility and persistence because those are task invariants. It does not add a new analytics subsystem.

## 4. Preserve an Honest Resume Packet

A handoff at the blocked point could say:

```text
Source basis: integrated candidate INTEGRATION-B; actual SHA required in real use.
Accepted contract: recipient-local unread count; no sender-visible receipt.
Observed in this scenario: response-shape mismatch identified by source inspection.
Not claimed: executed tests, live deployment or supported release.
Next authorized action: bounded consumer/fixture repair and declared checks.
Forbidden interpretation: separate executor completion means integration succeeded.
Parked: unrelated dashboard redesign.
```

The agent's dependency map points to the API and consumer. It remains a derived interpretation, not a replacement for the accepted contract. A new executor rereads the changed sources before acting.

## 5. Prove the Right Claim, Then Stop

In a real run, record exact commands, results, revisions, fixtures and environment. A passing integrated check could establish that specific combined path. It would not establish deployed behavior until the target environment was exercised, nor support until the appropriate decision was made.

A later documentation-only commit might permit carrying forward an unaffected code-level claim after a documented comparison. An authentication or schema change would require the relevant proof to be revisited. Neither case is decided by how many days have passed.

Close the campaign only after its required baseline and proof gates are satisfied. The dashboard redesign remains parked. The exercise demonstrates the method's structure, not the correctness of an implementation absent from this repository.

## Templates Used

[Task Spec](../../templates/coding-agent-task.md), [campaign guide](../../templates/campaign-spec-directory.md), [delegation](../../templates/bounded-delegation.md), [reconciliation](../../templates/independent-reconciliation.md), [work brief](../../templates/work-brief.md), [receipt](../../receipts/template.md).
