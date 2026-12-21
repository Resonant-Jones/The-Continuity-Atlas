# The UI Bible: Human-Led, Agent-Implemented Design

Explore cheaply. Preserve decisions. Implement deliberately.

## Workflow

1. Generate interface images from your ideas. Explore several directions before changing application code. Iterate through conversation until the visual interpretation feels right to you.
2. Select a reference and annotate what you like, what must change, and what remains undecided. A generated image is a proposal, not a functional specification.
3. Preserve experiments in Git. Commit experimental work on separate branches, record why it was rejected or accepted, and start new directions from a known-good checkpoint. Never discard uncommitted work or rewrite shared history to do this.
4. Translate the approved direction into a design token library and reusable components.
5. Implement one representative flow, review it in motion and across relevant screen sizes, then extend the approved patterns.

The goal is to reduce the cost of discovering what you like, not to automate away your creative authority.

## Copyable agent prompt

Copy the following sections into your coding agent with your reference images and repository context.

### Mode

Design-system scaffolding. Inspect first, propose, then implement an isolated scaffold. Do not redesign or migrate the production application.

### Inputs

- Repository and existing frontend conventions.
- Approved visual references and annotations.
- Known-good Git checkpoint.
- Target platforms, accessibility requirements and existing component contracts.
- Rejected references, if available, with reasons.

If an input is missing, record the gap. Do not invent approval.

### Rules

1. Inspect existing styling, tokens, components and layout constraints. Reuse the project's existing technology.
2. Establish a minimal three-layer token system:
   - **Primitive:** raw palette, typography, spacing, sizing, radius, opacity, blur, elevation, duration and easing values.
   - **Semantic:** named purposes such as `surface.primary`, `text.secondary`, `action.primary`, `border.subtle` and `motion.enter`.
   - **Component:** scoped aliases such as `button.primary.background`, `dialog.radius` and `card.padding`. Introduce these only where independent control is useful.
3. Establish reusable component contracts for applicable focus, hover, pressed, selected, disabled, loading and error states. Keep layout, responsive behavior and accessibility constraints explicit.
4. Create an isolated visual playground using existing tooling where practical. Show token values, components, themes and interaction states. Do not add a new framework merely for this scaffold.
5. Document approved references, rationale, token ownership, dependencies, usage examples and rejected patterns. Mark inferred values as proposed.
6. Before modifying shared tokens, identify consumers and expected scope of influence. Prefer the narrowest appropriate token. Do not restyle unrelated components or silently change layout or behavior.
7. Preserve experiments on separate Git branches. Do not reset, overwrite or delete existing work. Require human approval for new global conventions and production migration.

### Output Contract

- A token library in the project's native format.
- Reusable component contracts and a small representative preview.
- A concise design-system reference and instructions for future agents.
- A list of approved versus inferred decisions, affected consumers and remaining questions.
- A validation receipt: commands actually run, observed results, preview instructions, and unverified claims. Check representative light/dark themes where applicable, responsive layouts, keyboard/focus behavior, contrast and reduced motion.
- Branch and commit identifiers if committed. No merge or production migration without approval.

Stop after the scaffold and representative preview are ready for review.

## Example: scope of influence

| Layer | Example | Expected scope |
| --- | --- | --- |
| Primitive | `blue.400 = #7298CF` | Every dependent alias |
| Semantic | `action.primary = blue.400` | Components sharing primary-action intent |
| Component | `button.primary.background = action.primary` | Primary button family |

Changing a primitive may affect many semantic roles. Changing a component alias can localize a decision. These are illustrative names and values, not prescribed colors or a tested implementation.

Tokens are the visual vocabulary; component contracts and layout constraints preserve its use. Neither guarantees good design or accessibility on its own. Review real rendered behavior before claiming fidelity.

## Evidence boundary

This is a reusable proposed workflow, not a benchmark or a claim that any model can autonomously produce excellent design. Image generation can reduce exploratory implementation work, but static images cannot prove interaction quality, feasibility or accessibility. Human selection remains the authority for aesthetic direction.
