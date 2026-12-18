---
name: resizable-panels
description: Use when adding resizable, collapsible panels (left side panel, docked right properties panel, bottom panel) to a desktop-style web app with a map or canvas. Gives sizes, handles, keyboard and touch support, persistence, snapping, docking rules and the narrow-screen behaviour. See example.html.
---

# Resizable panels

Three panels resize: the **side panel** (left, browsable content), the **properties panel** (docked right, edit form for the selected item) and the **bottom panel** (charts and profiles tied to the selection). Only panel bodies scroll; the page never does.

Use CSS variables (`--side-w`, `--inspector-w`, `--bottom-h`). Remember each in localStorage (wrap in try/catch). Clamp to the viewport on window resize. Use Pointer Events with `setPointerCapture` so touch works. Disable width/height transitions while dragging; keep a 0.28 s transition for open/close.

| Panel | Default | Min | Max | Handle |
|---|---|---|---|---|
| Side panel | 320 px | 220 | 600 (or 50% of viewport) | 8 px strip on its right edge, `ew-resize` |
| Properties panel | 380 px | 320 | 560 | 8 px strip on its left edge |
| Bottom panel | 320 px | 150 | map height | 12 px strip on its top edge, `ns-resize`, small grip bar |

Highlight the handle on hover and while dragging.

## Handle requirements (all three)

- `role="separator"`, `aria-orientation`, `aria-label`, `tabindex="0"`, `aria-valuenow/min/max` (keep them updated).
- Keyboard: arrows move 16 px, Shift+arrows 48 px, Home = min, End = max. For the bottom panel, Enter/End toggles full height.
- Double-click resets to default (side panels) or toggles full height (bottom panel).
- Bottom panel: dragging the top edge within about 28 px of the top snaps to full height (accent outline while snapping). The previous height is remembered and restored when un-expanding.

## Keep handles out of scrolling elements

Handles sit half outside their panel (`right: -4px`, `left: -4px`, `top: -6px`). If the panel itself has `overflow: auto`, that overhang creates a horizontal scrollbar. The panel (`position: relative`, no overflow rule) holds the handle; an inner body element (`height: 100%; overflow: auto; padding`) holds the content and scrolls.

## Docking

- Docked panels shrink the main area instead of covering it (in the example, flex does this; otherwise offset the main area's `right` by the panel width). Shift right-aligned overlay controls, such as zoom buttons, by the same amount.
- The bottom panel narrows the same way when the properties panel is open.
- After any resize the map or canvas must re-measure itself (`ResizeObserver` on the main element) and any chart must redraw.
- Collapsing the side panel (click the active rail icon) sets its width to 0 with `overflow: hidden`.

## Narrow screens

- ≤ 900 px: the properties panel becomes a full-width overlay with a close button and closes when the user taps outside.
- ≤ 700 px: the side panel becomes a bottom sheet (46 vh, full width, no resize handle).
- `(pointer: coarse)`: handles need a 44 px touch target.

## Checklist

- [ ] All three handles work with mouse, touch and keyboard.
- [ ] Sizes persist, clamp, and the canvas re-measures.
- [ ] Opening the properties panel never covers map controls.
- [ ] Respect `prefers-reduced-motion`.
