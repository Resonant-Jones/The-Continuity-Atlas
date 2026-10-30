<img width="1774" height="887" alt="The-Continuity-Atlas" src="https://github.com/user-attachments/assets/670aadb7-d23c-4cd1-812b-71e958df4128" />

# The Continuity Atlas

## Field Notes for AI-Assisted Engineering

The Continuity Atlas is a practical field manual for developers building with AI coding agents.

It exists for a simple reason: capable models still produce weak engineering when the surrounding system is vague, unbounded, poorly documented, or impossible to verify.

The Atlas focuses on the operational layer around the model: task design, repository scaffolding, specification discipline, automation, validation, context preservation, architectural memory, and evidence.

Its purpose is not to make AI sound like a senior engineer. Its purpose is to build an environment where an AI-assisted workflow can behave with more of the discipline we expect from one.

**Engineering continuity is the ability to reconstruct a project's current actionable reality from authoritative evidence, across changes in agents, sessions, environments, and time.**

Bring your own repo. The candles remain optional. The git commits do not.

## Edition Two: Governed Multi-Agent Engineering

Edition Two extends the original task-and-receipt discipline into the development environment surrounding agents. It is a methodology update, not a software release or a claim that any particular product implements these workflows.

The foundation remains: **do not allow one truth surface to impersonate another.** A plan is not implementation. Implementation is not validation. A successful deployment is not automatically a supported release. An agent's project map is an interpretation, not a new authority.

| Chapter | What it teaches | Reusable starting point |
| --- | --- | --- |
| [Governed execution](docs/governed-execution.md) | Atomic tasks, architecture-impact lanes, campaign intake and stopping conditions | [Task Spec](templates/coding-agent-task.md) and [campaign guide](templates/campaign-spec-directory.md) |
| [Multi-agent development](docs/multi-agent-development.md) | Role boundaries, isolated work, bounded delegation and integration ownership | [Delegation packet](templates/bounded-delegation.md) and [independent reconciliation](templates/independent-reconciliation.md) |
| [Operational continuity](docs/operational-continuity.md) | Source-grounded maps, work briefs, decision logs, truth ledgers and resume context | [Work brief](templates/work-brief.md) |
| [Proof and convergence](docs/proof-and-convergence.md) | Evidence applicability, integrated proof, release boundaries and campaign closure | [Evidence rubric](validation/evidence-rubric.md) and [proof checklist](templates/proof-surface-checklist.md) |

Read the [worked multi-agent handoff example](examples/multi-agent-handoff/README.md) to see the four methods used together. It is explicitly fictional and does not claim executed tests.

## Start Small

For a localized fix, use one [Task Spec](templates/coding-agent-task.md), inspect the diff, run the relevant checks, and leave a short receipt in the PR. A campaign, a second model and a separate reporting directory are not prerequisites.

For architecture changes or concurrent work, add the relevant contracts, ownership boundaries, integration checks and approval gates. Scale the process to the consequence of a mistake, not to the number of agents available.

Start with [00 - Start Here](docs/00-start-here.md), then [Methodology](docs/methodology.md).

## The Continuity Loop

```text
Intent -> Task -> Spec -> Execution -> Receipt -> Drift Review -> Continuity
```

These are responsibilities, not seven mandatory files. A single Task Spec can capture intent, task and specification. Validation happens during execution; integration reconciliation checks the combined result; drift review revalidates the relevant documentation and claims. A receipt can live in the PR.

Carry forward the smallest useful set of truths: accepted decisions, source revisions, constraints, unresolved failures, rejected paths, evidence and the next authorized action. Keeping every conversation is not the same as preserving continuity.

## What Must Remain Separate

| Surface | Question |
| --- | --- |
| Intent and authorization | What was requested, and what may the actor do? |
| Accepted specification | What should the system do, and which invariants apply? |
| Implementation and integration | What exists on which branch or integrated revision? |
| Validation | What was actually checked, under which conditions? |
| Deployment and support | What is serving, and what is deliberately supported? |
| Derived understanding | What does a map or summary infer from those sources? |

These are not a universal ranking. Code describes implementation; an accepted contract describes intended behavior. A conflict between them is a finding, not permission to silently rewrite either. See [source grounding](docs/source-grounding.md).

## The Continuity Steward

The Steward is a repo-local process role. It begins read-only, inspects existing sources before asking the developer to reconstruct them, and helps determine the next bounded action. It does not acquire permissions merely by being given a name.

Use the [Steward guide](docs/promptnomicon-steward.md), [agent instructions](agents/promptnomicon-steward.md), [invocation](templates/promptnomicon-steward-invocation.md), and [session template](templates/promptnomicon-steward-session.md).

Existing `promptnomicon-*` filenames and `.promptnomicon/` installation paths remain compatible. Historical names preserve lineage; they do not define a second methodology.

## Reference Shelf

- Planning: [architecture planning](docs/architecture-planning.md), [ADR template](adr/template.md), [research-to-spec packet](templates/research-to-spec-packet.md).
- Execution: [coding-agent workflows](docs/codex-workflows.md), [campaign scaffold](campaigns/TEMPLATE/), [tiny CLI example](examples/tiny-cli-refactor/).
- Evidence: [proof surfaces](docs/proof-surfaces.md), [receipts](docs/receipts.md), [receipt template](receipts/template.md), [documentation drift](docs/documentation-drift.md).
- Orientation: [glossary](docs/glossary.md), [contributing](CONTRIBUTING.md).

## The Original Prompt-nomicon

The Atlas began as The Prompt-nomicon, a collection of patterns for working with AI coding tools. The useful methods increasingly lived outside the prompt: task boundaries, architectural memory, receipts, integration and reconstructing project state. The name changed; the underlying commitment to evidence did not.

Edition Two preserves that foundation while making the coordination methods explicit. It aims to make work finish reliably, not to create an indefinitely expanding reporting system.

## Project Links

- [Resonant Constructs](https://ResonantConstructs.ai)
- [Codexify](https://Codexify.Space)
- [Community](https://reddit.com/r/ResonantConstructs)
- [Discord](https://discord.gg/C6AvyWpd)
