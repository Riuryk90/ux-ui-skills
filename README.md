# UX/UI Skills

**Design with context.**

Design digital experiences with a workflow grounded in user goals, project constraints, and verifiable UX/UI criteria. Build an interface, or ask for an expert review that turns observations into findings you can act on.

Community edition · **v1.0.1** · **MIT**

## What is UX/UI Skills?

UX/UI Skills gives Claude two independent Skills for the design and evaluation of digital interfaces. They bring structure to decisions about hierarchy, interaction, accessibility, and consistency across screens and states.

Start with the intended user, the task, and the constraints. Design decisions can then be explained in context. Review findings can cite the evidence, explain the impact, and identify what still needs validation.

## Two complementary Skills

### Build · ux-ui-build

Use Build to understand a project, propose a design direction, or design and improve an interface. It can work through information structure, layout, components, and interaction states. Implementation requires explicit authorization and stays within the requested scope.

### Review · ux-ui-review

Use Review to evaluate an existing interface, flow, screenshot, or frontend code. It reports findings, the evidence behind them, and recommendations. Severity and confidence are assessed separately. **Read-only** · `MAY_MODIFY_CODE = FALSE`.

## How they work together

**Context → Build → Review → Human decision → Authorized improvement**

This is a workflow you direct. Provide the context, choose a Skill for the task, and decide which findings to act on before authorizing any change. Each Skill also works independently.

## Core principles

- **Semantic fidelity.** Use the product’s language and domain conventions. Preserve the meaning of content and the behavior people rely on.
- **Contextual design.** Base decisions on the user’s task, goals, and constraints.
- **Visual excellence.** Use hierarchy, typography, spacing, and consistency to make the experience easier to navigate and understand.
- **Context over personal aesthetic preference.** Judge a visual choice by how it serves the task.
- **Existing stack over personal stack preference.** Work within the project’s technology and conventions unless the user asks for a change.
- **Explicit authorization before modification.** Advice and review findings support a decision. They grant no permission to edit.

## Example use cases

- **UX/UI review.** “Review this checkout flow. Identify the main obstacles and cite the evidence for each finding.”
- **Visual direction.** “Propose a clearer hierarchy for this dashboard. Preserve its data and actions.”
- **Contextual design.** “Design a booking screen for mobile users choosing a class and time slot.”
- **Accessibility review.** “Inspect keyboard flow, focus visibility, labels, and error messages. Identify what needs manual validation.”
- **Authorized implementation.** “Update the booking form’s empty and error states in the component I’ve identified. Preserve its fields and submission behavior.”

## Documentation

- **Build and its criteria.** `skills/ux-ui-build/SKILL.md`
- **Review and its reporting approach.** `skills/ux-ui-review/SKILL.md`

Both Skill folders contain their own reference guides.

### En español

UX/UI Skills ayuda a diseñar interfaces según el contexto y a revisarlas con criterios explícitos. Build puede implementar cambios con autorización. Review entrega hallazgos en solo lectura. En los dos documentos indicados arriba encontrarás el flujo de cada Skill y el índice de sus guías. Parte de las referencias está en español.

## Compatibility and limitations

Package structure has been validated with Claude Code 2.1.327. The host determines the available tools and permissions. The Skills use the material you provide for the current task and, for authorized edits, the project files needed to make them. The package contains written guidance and reference material. It declares no external services.

An expert review can identify usability and accessibility risks. User testing, formal accessibility certification, legal review, and security audits require separate validation.

## License

MIT · `LICENSE`
