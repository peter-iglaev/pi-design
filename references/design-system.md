# Pi Design system v0.1

Use semantic tokens. The companion [CSS starter](../assets/tokens.css) contains proposed defaults, not official ChatGPT tokens. Adapt to existing branding and platform conventions; use consistent roles, not hardcoded hex values across screens.

| Role | Dark | Light (proposed) |
|---|---|---|
| Canvas | #000000 | #FFFFFF |
| Surface | #1E1E1E | #F3F4F6 |
| Elevated/selected | #272727 | #E8EAED |
| Primary text | #F5F5F5 | #171717 |
| Secondary text | #A3A3A3 | #5F6368 |
| Border | #3C3C3C | #D9DCE0 |
| Action | #00A8EF | #006DA8 |

Text on bright dark-theme action backgrounds must be dark if needed for contrast. Do not assume white on bright cyan passes. Use status colors with textual labels/icons. Use visible focus with adequate contrast. Dark mode draws on sampled video; light mode and accent choices are proposed.

## Geometry and type

4px base grid; spacing 4, 8, 12, 16, 20, 24, 32, 40. Typical phone gutter 20; grid gap 16; card padding 20; card radius 24; control radius 999; sheet radius 28. Use 44×44 CSS px touch target as a product target (larger where needed), not a claim about WCAG's minimum. Body 16px/1.5, card label 16px/1.35, supporting 13–14px/1.45, page title 24–28px/1.2. Use system UI stack, 400/500/600 weight hierarchy; let text wrap and grow. No fixed-height text containers that clip at zoom.

## Patterns

- App shell: canvas, scrolling main region, contextual header, bottom navigation/search if appropriate. Fixed overlays need reserved padding; avoid duplicate nav on nested screens. Desktop can use a sidebar and content column rather than stretching phone screens.
- Launcher: two columns on typical phones, one if content cannot fit; desktop may use 3–4. Cards are single-purpose buttons/links; labels first, icons second. Use min-height around 116px, not fixed height; allow long titles. Keep accent colors small and meaningful. Pin/unpin via explicit menu and optional long press.
- Bottom nav: 3–5 destinations, active pill with an identifiable label, accessible name and active route state. Overflow through More. Stable ordering; persist user pins when the product supports it. Do not hijack browser history.
- Drawer: top-level navigation, pinned group, recent items, primary bottom action. Empty history must not create filler. Keep destructive actions separate. On desktop keep persistent sidebar if beneficial.
- Search/composer: pill or rounded surface, clear input label, contextual leading/trailing buttons, proper enter/submit behavior, readable placeholders; expand when multiline. Avoid keyboard overlap.
- Settings: section headings where useful, grouped rows with leading icon, label, optional detail, trailing indicator. Use switches for toggles, not chevrons. Separate destructive actions and require confirmation where appropriate.
- Sheets/dialogs: consistent close/back behavior, focus trap for modal only, escape, backdrop semantics, return focus to trigger, prevent background interaction. Use sheet for bounded actions; full screen for long flows.
- Data views: prefer meaningful density, aligned numbers, simple charts, restrained row separators; do not force launcher cards on every screen. Respect user-defined content and permissions.
