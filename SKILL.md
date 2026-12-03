---
name: pi-design
description: Design, implement, redesign, or audit polished mobile-first app and PWA interfaces inspired by the recorded ChatGPT iOS experience. Use for UI/UX, navigation, app shells, dashboards, settings, design systems, responsive layouts, interaction and animation, visual QA, and Pi Pocket frontend work. Preserve product functionality and accessibility.
---

# Pi Design

Build calm, content-first interfaces that feel like one coherent application, not a collection of web pages. Prefer native-feeling interaction, clear hierarchy, and restraint over decoration. This is an independent design language, not an official OpenAI design system.

## Workflow

1. Inspect the existing application, routes, components, tokens, supported devices, and repository instructions. Identify the user's primary action and current navigation. Do not silently remove features or rewrite the stack.
2. Read [visual reference](references/visual-reference.md) and [design system](references/design-system.md). For animation, drawers, or navigation read [interaction](references/interaction.md). Inspect the supplied screenshots when image tools are available. For React or CSS use [implementation](references/implementation.md) as a starting point, not a mandated framework.
3. Make the smallest coherent plan: information hierarchy, app shell, primary actions, screen states, reusable components, and responsive behavior. Implement rather than merely recommend when asked to build. Reuse existing primitives and merge tokens instead of layering competing systems.
4. Implement mobile first, then adapt tablet and desktop. Include loading, empty, error, disabled, long text and populated states where relevant. Retain deep links, permissions, data, and existing functionality. Use real or representative content rather than filler.
5. Run the existing lint, type, and test commands. Launch the app when possible. Capture screenshots and exercise gestures, keyboard, dialogs and navigation. Compare with [QA checklist](references/qa.md); fix defects before calling the design done. If a browser or device is unavailable, state exactly what was not verified. Do not claim pixel parity or performance without measurement.

## Non-negotiables

- Content first. One dominant action per screen; secondary actions quiet and contextual. Avoid marketing-style hero sections in everyday productivity interfaces.
- Neutral canvas and surfaces; reserve color for meaning, state, and module identity. Dark and light themes must both work. Avoid decorative gradients, excessive glass, shadows, badges, cards within cards, and ornamental borders.
- App shell: stable navigation, clear active state, contextual header and search/actions; floating controls only when useful. Never cover final content or obscure keyboard focus. Preserve scroll position and use safe areas.
- Module launcher: simple responsive grid, label at upper left and distinct icon toward lower left. Keep cards large enough for touch. Offer both direct pinning and an accessible alternative to long press. Use grouped lists for settings; do not make every setting a separate card.
- Prefer native HTML elements or accessible existing primitives. Every control works, has a meaningful name, and supports keyboard and touch. Provide visible focus, semantic status, adequate contrast, reduced motion and a non-gesture alternative.
- Motion explains state and preserves spatial continuity. Animate opacity and transforms, avoid gratuitous entrances and bouncing. Treat blur as enhancement, never a dependency. Do not add a heavy library if the existing stack suffices.
- Use system typography, semantic tokens, consistent icon family, and a small set of radii. Do not copy OpenAI branding or product-specific icons. Do not introduce new dependencies, migrations, or destructive changes without a task-specific reason.
- Visual QA is part of implementation: compare actual screenshots at phone and desktop sizes and record what was tested. Never describe a mockup as a shipped feature.

## Deliverable

Provide a concise summary of implemented changes, files/components affected, validation results, screenshots if available, and remaining gaps. For design-only requests, provide a concrete screen/component specification and interaction states. For an audit, prioritize problems by severity and give actionable fixes.
