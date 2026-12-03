# Motion and interaction

These are proposed defaults, not measured ChatGPT animation parameters.

| Interaction | Suggested duration | Behavior |
|---|---:|---|
| Press feedback | 100 ms | Small opacity or scale (0.98), no layout shift |
| Tab transition | 180–220 ms | Preserve shell, fade or short slide content |
| Drawer / sheet | 240–320 ms | Spatially consistent transform with fading backdrop |
| Context menu | 120–180 ms | Appear near origin; no page reflow |

Use `cubic-bezier(.2,.8,.2,1)` as an initial ease-out. Only use springs when the existing motion stack supports them and device testing confirms good behavior. Cancel or reverse animations promptly on input. Avoid animating layout properties in scroll paths. Respect `prefers-reduced-motion`: disable nonessential movement, smooth scrolling, parallax, and spring effects; maintain state changes and focus.

## Gesture contracts

- Long press is an optional shortcut, never the only means of pinning. Offer context menu/explicit action accessible by keyboard and touch; do not fire card navigation after a consumed long press. Cancel on movement, scroll, pointercancel, or lost capture. Do not block normal browser scrolling or selection globally.
- Swipe-to-dismiss is optional for sheets/drawers; keep a visible close control and Escape support. Do not conflict with iOS edge-back, horizontal scrolling or text selection. Confirm destructive changes. Use existing gesture primitives if available.
- Preserve scroll position on tabs and history where sensible; route back restores prior screen, not an unrelated home. Close transient overlays before navigating away, consistent with app architecture.
- Account for iOS safe-area insets, dynamic viewport, virtual keyboard, orientation changes, and standalone PWA behavior. Test in real Safari/PWA when available. Do not promise native haptics or use vibration as a critical feedback channel.
- Floating controls must have enough contrast over scrolling content, solid-color fallback if backdrop-filter is absent, and no content obscured beneath. Avoid full-screen continuous blur; verify scroll smoothness on representative hardware.
