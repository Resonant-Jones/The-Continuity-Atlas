# Graph-Based Execution

Status: Current guidance. Examples are illustrative, not runtime proof.

Stop thinking of campaigns as long lists of instructions. Start thinking of them as graphs of dependencies.

A campaign describes an objective that persists beyond any individual agent, conversation, or execution session. Its dependency graph describes what must become true for that objective to be achieved.

The human governs the objective. The graph governs dependency order. The agent performs authorized work.

## 1. From sequential instructions to dependency graphs

```mermaid
graph TD
 A[Task A] --> B[Task B]
 B --> C[Task C]
 C --> D[Task D]
 D --> E[Task E]
```

A linear sequence can impose artificial ordering. Instead, represent actual prerequisites:

```mermaid
graph TD
 A[Establish architecture] --> B[Implement backend]
 A --> C[Implement interface]
 A --> D[Prepare test fixtures]
 B --> E[Integration]
 C --> E
 D --> F[Qualification]
 E --> F
 F --> G[Release approval]
```

Once architecture is established, three independent branches become available. They may be executed sequentially or distributed across executors, subject to resource and ownership constraints. The graph defines what must precede what, not necessarily what happens next.

## 2. Anatomy of a campaign graph

Nodes represent bounded work orders; directed edges represent prerequisites. The existing campaign template already expresses edges through **Depends on**.

| Property | Purpose |
|---|---|
| Objective | What must become true |
| Dependencies | What must already be true |
| Context | Authoritative sources and decisions |
| Scope | What the executor may change |
| Acceptance criteria | How success is established |
| Evidence | What demonstrates completion |
| State | Where the work currently stands |
| Authority | Who may approve or advance it |

A work order is a contract for a bounded state transition. Keep stable identifiers and explicit dependencies; distinguish priority from dependency. A task can be urgent yet blocked.

## 3. The execution frontier

The execution frontier is the set of unfinished, unclaimed work orders whose prerequisites have been satisfied by current accepted evidence. Authorization and resource availability further restrict which can actually execute.

```mermaid
graph TD
 A[Architecture] --> B[Backend]
 A --> C[Interface]
 A --> D[Test fixtures]
 B --> E[Integration]
 C --> E
 D --> F[Qualification]
 E --> F
 F --> G[Release approval]
 classDef done fill:#21966c,color:#fff,stroke:#176b4d
 classDef ready fill:#3276d5,color:#fff,stroke:#2357a0
 classDef blocked fill:#e5e7eb,color:#222,stroke:#999
 class A done
 class B,C,D ready
 class E,F,G blocked
```

Green is accepted, blue is ready, gray is blocked. This static example replaces the interactive chat simulation.

| Accepted work | Frontier |
|---|---|
| Architecture | Backend, interface, fixtures |
| Architecture, backend | Interface, fixtures |
| Architecture, backend, interface | Integration, fixtures |
| Architecture, backend, interface, integration | Fixtures |
| All above plus fixtures | Qualification |
| All above plus qualification | Release approval (human gate) |
| All accepted including release approval | Empty; campaign complete if all campaign criteria hold |

Completing the backend alone does not authorize integration. Fixtures may remain unfinished while integration proceeds, but qualification requires both. An empty frontier is not necessarily success: unresolved dependencies, failed checks, or pending approvals may prevent further work.

## 4. Persistent execution

```mermaid
graph TD
 A[Read campaign state] --> B[Identify eligible tasks]
 B --> C{Authorized work available?}
 C -->|Yes| D[Claim and execute bounded task]
 D --> E[Validate and record receipt]
 E --> F[Reconcile campaign state]
 F --> A
 C -->|No| G{Campaign criteria satisfied?}
 G -->|Yes| H[Report outcome]
 G -->|No| I[Report blockers or await approval]
```

A blocked task does not necessarily mean a blocked campaign. Record the blocker and continue along independent branches where authorized. Never bypass an approval gate. A receipt records what happened, not automatic success; only accepted evidence satisfies a dependency.

For concurrent executors, use explicit task ownership and isolated write scopes. Prevent duplicate claims and conflicting changes through a shared register or transactional scheduler. Reconcile abandoned claims before retrying; do not assume a stopped agent made no changes. Respect budgets, permissions, shared resources and stop conditions. Persistent execution means continuing within a mandate, not unlimited autonomy or guaranteed background availability.

## 5. Graphs make continuity portable

```mermaid
graph TD
 A[Agent A] --> P[Persistent campaign]
 B[Agent B] --> P
 C[Agent C] --> P
 P --> O[Objectives and dependencies]
 P --> D[Decisions and authority]
 P --> E[Task state and evidence]
 P --> R[Blockers and recovery context]
```

Traditional agent workflows often keep operational state in the conversation. When a context window fills, a session expires, or a model changes, the next executor must reconstruct that state.

Externalize it using the existing campaign directory: brief, scope, domain model, work orders, validation, proof, rollout and receipts. A task register, decision register and recovery journal may be separate files or views over those artifacts; they need not be new infrastructure.

An incoming executor reads governing context, checks current repository reality against the register, and identifies the next eligible task. This reduces reconstruction cost without pretending reconstruction disappears.

## 6. Letting the graph evolve

At any revision, hard prerequisite edges should form a directed acyclic graph (DAG). Check for missing IDs and cycles before execution. Real engineering still involves iteration: a failed qualification can introduce a corrective work order and a new qualification attempt. Preserve the failed receipt and revise the graph rather than creating a circular prerequisite or rewriting history.

When new information invalidates a prerequisite, mark dependent evidence stale where affected and reassess eligibility. Record new dependencies, proposed tasks and impacts. Obtain approval for changes outside the mandate. A graph may evolve; its history should remain inspectable.

## 7. Practical instruction for your agent

Maintain a campaign document or register outside transient agent context. Adapt this instruction to your existing task contracts:

> Operate against the campaign as a dependency graph rather than a sequential checklist.
>
> Read governing context, work orders, decisions, receipts and recovery information before beginning execution.
>
> Identify unfinished tasks whose dependencies have been satisfied. Select eligible work within your authorized scope and continue until the campaign is complete or no authorized work remains available.
>
> Validate each task against its acceptance criteria and record supporting evidence before advancing dependent work.
>
> Record blockers and continue along independent branches where possible. Do not bypass approval gates or unresolved dependencies.
>
> If new work is discovered, record the proposed task, dependencies and impact. Obtain approval where the change exceeds your authority.
>
> Maintain sufficient external state for another agent to resume without relying on your conversational history.

## 8. From prompt engineering to execution architecture

| Prompt-centric execution | Graph-based execution |
|---|---|
| Repeated instructions | Persistent objectives |
| Predetermined sequence | Dependency-aware selection |
| Conversational state | External campaign state |
| Manual coordination | Bounded autonomous coordination |
| Session-bound progress | Resumable progress |
| Agent-reported completion | Evidence-backed completion |

We are not trying to anticipate every decision in an elaborate prompt. We are constructing an environment where agents can make bounded decisions using persistent, inspectable state. Shorter objectives can reduce coordination overhead and token consumption, depending on the campaign and executor; this is not a benchmark claim.

## 9. The mental model

A conversational persona is an interface, not an execution architecture. You can name an agent and work with it conversationally while reasoning about its operational behavior in terms of context, inference, tools, state, permissions and evidence. Do not assume a model remembers, observes or possesses authority merely because its language suggests it does.

The Atlas can be read as a condensed curriculum for AI-assisted development: learn the continuity loop first, then expand into task contracts, architecture, proof, drift, campaigns and recovery. This complements rather than replaces computer science education.

## Practice

Take a small multi-step project and write its work orders. Draw prerequisite edges, identify the initial frontier, and explain which tasks can safely run concurrently. Simulate a failed qualification and revise the graph while preserving its receipt. Hand the campaign to a fresh agent and ask it to identify eligible work without the original chat. Compare its answer with the recorded evidence before authorizing execution.

## The principle of continuity

**Continuity belongs to the campaign, not the executor.**

Preserve objectives, dependencies, decisions, evidence and current state independently of the intelligence performing the work. An agent becomes a participant in an ongoing process rather than the sole custodian of that process.

## Related reading

- [Methodology](methodology.md)
- [Campaigns](../campaigns/README.md)
- [Campaign/spec directory](../templates/campaign-spec-directory.md)
- [Proof surfaces](proof-surfaces.md)
- [Receipts](receipts.md)
- [Documentation drift](documentation-drift.md)
