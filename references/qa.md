# Visual and interaction QA

Run repository lint/typecheck/unit/e2e commands where available. Use real browser screenshots (Playwright or existing browser tooling) at 320×568, 390×844, 430×932, 768×1024, 1440×900 CSS px. Check light/dark, 200% zoom or enlarged text, long localized labels, safe areas, keyboard and reduced motion. View screenshots, do not merely create them. Emulation is not a substitute for real iOS testing; report which device/browser was actually used.

## Acceptance checklist

- No clipping, overlap, unintended horizontal scroll, hidden final item, or inaccessible focus at tested widths. Check populated, empty, loading, error and long-content states.
- Clear hierarchy and consistent spacing, typography, radius, iconography and colors; no accidental border/shadow/gradient clutter. Compare launcher and settings against bundled visual references when applicable, not arbitrary screenshot pixel equality.
- Touch targets approximately 44 CSS px or larger where practical; WCAG 2.2 AA contrast (4.5:1 normal text, 3:1 large text; relevant non-text controls 3:1). Check keyboard order, visible focus, names, active tab, dialog focus management, screen-reader status, and non-gesture paths. Do not claim formal compliance from screenshots.
- All routes and actions actually work, including back/forward, modal dismissal, keyboard submission, errors and retry; no regressions to existing functions. If pinning is implemented, test pin/unpin/reorder, refresh, long-press cancellation and explicit menu alternative.
- Motion is interruptible, no jump or unnecessary animation; reduced motion still communicates state. Test on hardware before claiming smoothness or frame rate.
- Review actual screenshots, fix obvious defects, rerun affected tests, and record results. Store screenshots only in authorized locations; redact personal data and avoid publishing references.

## Suggested skill evaluation prompts

1. Redesign an existing task app for iPhone without removing any features. Expect route inventory, tokens, shell, functional UI, real screenshot checks and reported gaps.
2. Build a settings page and module launcher with pinning. Expect grouped rows, accessible pin controls, persistence if supported, clear active state, keyboard and reduced-motion behavior.
3. Audit an existing desktop/mobile dashboard. Expect prioritized findings, restrained density, concrete changes, not a generic card-based redesign.
4. Fix a PWA composer hidden by the iOS keyboard. Expect safe-area and keyboard investigation, real Safari verification or explicit limitation, no blanket scroll-blocking.

The skill package itself can be validated structurally; agent behavioral effectiveness requires actual runs and comparison against baseline outputs. Do not call these prompts passed until executed.
