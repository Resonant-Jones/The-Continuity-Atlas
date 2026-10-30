# Proof and Convergence

A useful proof establishes a bounded claim. A useful process recognizes when that claim is satisfied and stops expanding the work.

## Describe Evidence on Separate Axes

Use the [evidence rubric](../validation/evidence-rubric.md). Record the claim, capture method, tested surface, revision, environment, dependency/configuration basis, fixture type, observed result, limits and present applicability.

Automated versus manual, synthetic versus production data, and current versus stale are different properties. An automated test using synthetic accounts against a real deployed service can be live-runtime evidence for that bounded case. It does not prove production data coverage or every deployment profile.

Likewise, a mock test can strongly establish a unit's behavior while saying nothing about network compatibility. There is no universal evidence ladder on which one screenshot outranks every automated test.

## Freshness Is About Applicability

Dates matter, but age alone neither proves nor invalidates a claim. Ask what relevant code, contracts, configuration, dependencies, schema, topology or external service behavior has changed since the observation.

Use `applicable`, `needs-revalidation`, `superseded` or `unknown`, with a reason. Historical evidence remains evidence of the historical run. A changed README may leave an unchanged unit-test claim applicable; a changed dependency or authorization rule may invalidate a recent runtime claim.

When carrying proof forward through an unaffected change, record the comparison basis and assumptions. Say "source equivalence checked; tests not rerun" rather than quietly relabeling old results as a new execution. External state may still require a fresh probe.

## Integration, Deployment, Qualification and Support

Branch implementation establishes neither merge nor deployment. Integration proof belongs to the combined revision. Deployment evidence identifies the serving build and relevant configuration. Qualification exercises a declared target envelope. Support is an explicit product or operator decision backed by applicable evidence, not a synonym for "the code exists."

A feature flag, route, catalog entry or green health check is insufficient by itself to establish end-to-end support. Compare code, tests, data/readback, operator visibility and the intended user path where the claim requires them. Never replace missing executed-path evidence with a reconstructed diagnostic view without labeling the limitation.

## Revalidate and Close

At a campaign gate, compare the integrated system with the bounded objective and invariants. Resolve the required defects and missing proof; classify nearby improvements separately. Close when the expected baseline and proof gates are satisfied and remaining work is refinement or an explicitly accepted limitation.

Do not weaken acceptance criteria merely to close a campaign. Do not keep it open merely because more features are imaginable. Record the final evidence, residual risks, deferred work and triggers that would justify reopening it.

The [worked handoff](../examples/multi-agent-handoff/README.md) distinguishes a repaired integration candidate from a qualified deployment. Use the [proof checklist](../templates/proof-surface-checklist.md) before making the corresponding claim.
