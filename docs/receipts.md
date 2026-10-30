# Receipts

A receipt is not success. It is a durable record of what was attempted, what happened and what remains uncertain.

## What to Record

Use the [receipt template](../receipts/template.md): bounded claim, revision, environment, exact actions, observed results, evidence references, limits and applicability. Include failures, skipped checks and blocked proof. Distinguish executor statements from independently observed results.

A failure receipt prevents repeated work. A regression receipt records the tested case and result; it does not promise that a bug can never recur. An audit receipt describes the inspected scope rather than claiming the absence of defects everywhere.

## Keep the Cost Proportionate

For a small task, the PR description or a structured closeout can be the receipt. Create a separate file when evidence must outlive the thread, support a release decision or coordinate a campaign. Do not maintain identical receipts in multiple locations.

Capture the claim before execution, record results while checking, and finish with the safe claim and unresolved boundary. A planned command is not an executed check.

## Historical Integrity

Keep original revision and capture details. Later applicability assessments should link to the original receipt, describe relevant changes and say whether checks were rerun. Do not overwrite yesterday's observation with today's date.

Use the [evidence rubric](../validation/evidence-rubric.md). Capture method, fixture type and freshness are separate dimensions. Redact secrets and personal data before publishing evidence; describe any resulting verification limit.
