# Evidence Rubric

Edition Two replaces the old universal tier ladder and age-only freshness table. Evidence must be adequate for the specific claim; its properties are not one linear score.

## Record These Dimensions

| Dimension | Record |
| --- | --- |
| Claim and scope | Exact behavior or assertion; included and excluded cases |
| Evidence class | Documented contract, inspected code path, automated test, live-runtime observation, or unverified assertion |
| Capture method | Manual inspection, automated execution, recorded runtime probe, or report only |
| Surface | Unit, integration, browser, deployed service, persistence readback, documentation, or another named boundary |
| Basis | Commit/build, relevant contracts, configuration, dependency/schema versions and environment |
| Fixtures | Synthetic, production, mocked, mixed or unknown; identify which dependencies were real |
| Result | Passed, failed, skipped, blocked, partial or not run, with actual output/reference |
| Applicability | `applicable`, `needs-revalidation`, `superseded` or `unknown`, with a reason |
| Authority | Who may accept the result or make the corresponding release/support decision |

Hypotheses and aspirations are useful planning labels, not executed evidence. A documented contract establishes intended behavior, not implementation. A copied report is not an independent observation of the original run.

## Match Evidence to the Claim

| Claim | Required basis |
| --- | --- |
| A design is accepted | Accepted decision and responsible approver |
| Code was changed | Inspected diff at a named revision |
| A test passed | Actual execution result and fixture/environment basis |
| Components work together | Relevant integrated-path execution at the combined revision |
| A deployment serves this build | Serving-build/configuration observation |
| This user path works here | Observed target-environment behavior, including relevant failure and ownership boundaries |
| This envelope is supported | Explicit support decision plus applicable qualification evidence for that envelope |

No checklist guarantees correctness. State what was not exercised. Synthetic accounts against a real deployment can provide bounded runtime evidence; mock-only tests cannot establish the unexercised deployment path.

## Applicability Assessment

Compare the evidence basis with the current code, contracts, configuration, dependencies, schema, topology and external state. Calendar age can trigger a review, but is not a verdict.

- `applicable`: the bounded claim still has a documented, relevant basis; record any unchanged-source comparison and assumptions.
- `needs-revalidation`: a relevant change or coverage gap requires another check before relying on the claim.
- `superseded`: a newer decision or evidence record replaces its use for the present question; retain historical provenance.
- `unknown`: the necessary basis or comparison is unavailable.

A carried-forward result is not a rerun. Record the original capture date and revision, the later assessment date, and which checks were actually repeated. See [proof and convergence](../docs/proof-and-convergence.md).

## Earlier Receipts

Older records may use `Live / Stale / Synthetic / Superseded` as one field. Preserve the original historical record, but assess its capture method, fixture type and applicability separately before reuse. Do not mechanically convert `Synthetic` into a freshness verdict or treat an old `Live` label as current qualification.
