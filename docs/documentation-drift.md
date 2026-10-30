# Documentation Drift

Documentation drifts when its claims no longer match accepted decisions, implementation or applicable evidence. Check the affected claims, not merely the age of the file.

## Document Status Is Not Evidence Type

Use `current`, `stale`, `superseded` or `snapshot` to describe a document's role. A snapshot is a historical record, not automatically incorrect. An unlabeled document has unknown applicability until inspected, not proven falsehood.

For evidence within the document, separately record capture method, fixture type, revision, environment and applicability using the [evidence rubric](../validation/evidence-rubric.md). "Synthetic" describes a fixture or simulation; it is not a freshness state.

## Review the Impacted Surface

After an implementation, new observation, accepted decision or release proposal, identify which claims the change could affect. Check current-state records, relevant ADRs, setup commands, examples, proof artifacts and agent instructions.

For each discrepancy, record the conflicting sources, affected claim, consequence and owner. Update the authorized document, mark it stale with a pointer, or open a bounded follow-up. Do not rewrite historical receipts to imply checks were rerun.

A mismatch between code and an accepted contract may be an implementation defect. Do not normalize it by making the documentation describe the defect as the new rule.

## Avoid Parallel Truth

Generated reports and agent maps should point to the repository's designated current-state and decision sources. They should not each maintain their own competing release verdict. If the project already has an authoritative entrypoint, extend its routing rather than adding a second one.

Before release, reconcile release-relevant claims and required proof. Unrelated archived documentation need not be rewritten to declare a bounded release ready. Keep its historical or stale status visible.

## Closeout

Record the documents checked, drift found, updates made, unresolved differences and safe claims after review. Use [the drift-review template](../templates/documentation-drift-review.md). A small task may capture this in its PR receipt; a separate review document is optional.

The [worked handoff](../examples/multi-agent-handoff/README.md) shows why agent instructions and examples must evolve with the governing methodology.
