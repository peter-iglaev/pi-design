# Visual evidence and interpretation

Source: user's 77.33-second iPhone screen recording dated 2026-12-02, 512 × 1108 encoded pixels, 30 fps. A three-second interval contact sheet and selected full-resolution frames were inspected. The following cropped references omit the status bar and do not include private chats or account details. Do not redistribute outside the user's projects without permission.

- Module launcher, around 19 s (original archive: assets/more-reference.png): black canvas, two-column module grid, generous padding, surface cards with title at upper left and small colorful icon near lower left, pill search, compact bottom tab bar, selected tab pill, round header actions. The screen explicitly says long-press pins an item to the tab bar. The recording does not establish exact pinning persistence behavior.
- Settings, around 40 s (original archive: assets/settings-reference.png): grouped settings rows, thin dividers, monochrome iconography, trailing chevrons, rounded container, overlaid header with close and info controls, destructive action separated from ordinary settings.
- Around 6–12 s and 21–33 s: drawer/history and main content change with overlapping transitional states; drawer includes top-level destinations, pinned items, history and bottom actions. No private drawer image is bundled.
- Around 45–72 s: messages and long content with bottom composer/navigation and top contextual controls; content changes while controls retain their anchors. No chat image is bundled.

The two original PNG files are in the original ZIP distribution. If unavailable in this checkout, use the documented geometry and ask for the original reference images when needed.

## Encoded-pixel measurements (launcher)

Approximate card bounding boxes: x=26–245 and 267–486; y=188–343, 365–519, 540–695, 717–871. Outer margin 26 px, gap 22 px, card size ~219 × 155 px, corner radius visually ~32 px. Search surface ~460 × 60 px. These are encoded recording pixels, not iOS points, CSS pixels, or official design specifications. For a 390 CSS-pixel viewport, use a relative scale of 390/512 as a starting point, then test actual touch targets and text. Video compression and anti-aliasing affect sampling.

## What the recording does not establish

Light theme, exact font family, internal source code, actual material/blur implementation, exact easing curves, spring constants, haptics, and accessibility behavior. Recommended values in this skill are independent implementation choices. Do not assume ChatGPT uses React, SwiftUI, Motion, or any particular library from appearance alone.
