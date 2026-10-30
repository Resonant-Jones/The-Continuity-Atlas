# Evidence-Backed Work Brief

Use for a handoff, daily review or context reset. One Markdown file is enough; do not create four competing authorities. Reporting is read-only unless separately authorized.

```markdown
# Work Brief: [Date and bounded scope]

## Orientation
- Repository, branch/worktree, HEAD and dirty state:
- Source capture time; relevant source revisions:
- Existing current-state authority and accepted decision index:
- Objective, protected boundaries and active owner:
- Collection failures or unavailable sources:

## Truth Ledger
| Claim | Source/revision | Evidence class and surface | Applicability and limits |
| --- | --- | --- | --- |
| [Claim] | [Inspectable reference] | [Observed/tested/documented/inferred/unknown] | [Reason and missing proof] |

## Decision Log
| Decision | Proposed or accepted | Authority and rationale | Rejected paths / revisit trigger |
| --- | --- | --- | --- |
| [Decision] | [Status] | [Approver and source] | [Preserved constraints] |

## Derived Working Map
[Optional: dependency or architecture summary. Name sources, inferred links, coverage gaps and invalidation triggers. This is not a new architecture or release authority.]

## Resume Packet
- Next authorized action, or approval still needed:
- Exact task scope and source pointers:
- Blockers and required proof:
- Forbidden interpretations and operations:
- What changed since the last applicable brief:
- What was omitted during compression:

## Reporting Boundary
[State what the generator actually collected. Do not imply that tests, migrations, queues, providers, deployment or runtime health were checked merely because this report exists.]
```
