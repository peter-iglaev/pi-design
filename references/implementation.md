# Implementation guidance

Use the existing project framework and component libraries. For web/PWA, plain CSS and semantic HTML are sufficient for the base; React, Tailwind, Radix, Motion or Vaul may be suitable if already in the project or justified. Do not install them merely because this document lists them. For native apps use platform primitives with the same semantic design roles.

## App-shell pattern (adapt to framework)

```html
<div class="pi-shell">
  <header class="pi-header"><!-- contextual actions --></header>
  <main id="main" class="pi-main"><!-- current route --></main>
  <footer class="pi-dock">
    <nav aria-label="Primary navigation"><!-- real route links with aria-current --></nav>
  </footer>
</div>
```

```css
.pi-shell {
  min-height: 100vh;
  min-height: 100dvh;
  display: grid;
  grid-template-rows: auto minmax(0, 1fr) auto;
  background: var(--pi-canvas);
  color: var(--pi-text);
}
.pi-header { padding: max(12px, env(safe-area-inset-top)) 20px 12px; }
.pi-main { min-width: 0; padding: 16px 20px; }
.pi-dock { padding: 8px 20px max(12px, env(safe-area-inset-bottom)); }
.pi-launcher { display: grid; grid-template-columns: repeat(2, minmax(0,1fr)); gap: 16px; }
.pi-module { display: flex; flex-direction: column; justify-content: space-between;
  gap: 24px; min-height: 116px; padding: 20px; text-align: start;
  border: 0; border-radius: var(--pi-radius-card); color: var(--pi-text); background: var(--pi-surface); }
@media (max-width: 340px) { .pi-launcher { grid-template-columns: 1fr; } }
@media (min-width: 900px) { .pi-launcher { grid-template-columns: repeat(3,minmax(0,1fr)); } }
```

This simple grid shell is an example, not a fixed overlay implementation. If using a fixed dock, reserve its measured height plus safe area in main content and scroll-padding; use ResizeObserver or layout primitives where appropriate. Avoid double-counting safe area. Use viewport-fit=cover for intentional edge-to-edge iOS layout. Do not disable pinch zoom.

## Applying to Pi Pocket

Audit existing routes and permissions before changing navigation. Candidate modules: Tasks, Projects, Notes, OKRs, Memory, Scheduler, Opportunities, Agents; confirm actual current product capabilities first. The launcher should surface existing routes, not invent features. Begin with shell and tokens, then launcher, task list, editor/detail, settings. Migrate incrementally with existing functionality preserved. Keep dense task lists efficient; do not turn every task into a large card. Add pinning only when its data persistence and accessibility are implemented.

## Optional repository rule

Add to existing AGENTS.md only with the user's authorization or as part of a requested repository integration: `For UI implementation and review, use the pi-design skill. Reuse existing primitives, preserve functionality, and run visual QA before claiming completion.`
