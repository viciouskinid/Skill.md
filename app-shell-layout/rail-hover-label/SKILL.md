---
name: rail-hover-label
description: Use when building the icon rail (section navigation) of a desktop-style web app with a side panel. Gives the rail's contents, the hover/focus label that grows out of an icon without moving it, the timing that prevents flicker, and the phone tab-bar fallback. See example.html.
---

# Rail with hover labels

The rail is the app's section navigation: one icon per section (Places/Items, Draw, Links/Analysis, Terrain/Data, Layers), with Settings last and pinned to the bottom. It holds navigation only, never actions or permanent text labels. Hide icons for sections that have nothing to show.

- Clicking an icon opens that section in the side panel. Clicking the **active** icon collapses the side panel (width 0, `overflow: hidden`); the main area expands.
- Mark the active section with `aria-current="true"` and the accent colour.

## Hover label behaviour

The rail stays 58 px wide at all times. Buttons show only icons until one is hovered or keyboard-focused. That one button then grows to the right and reveals its name, floating over the side panel. The icon never moves.

- **Markup:** `<button class="ib" data-s="…" aria-label="Name"><svg/><span class="nm">Name</span></button>`. Build the buttons once and update `aria-current` in place afterwards. Rebuilding on click loses the open label and keyboard focus.
- **Layout:** rail uses `align-items: flex-start` with 8 px left padding (not `center`) so a widening button grows rightward. Buttons are 42 × 42 px, `display: inline-flex`, `white-space: nowrap`, with a 1 px transparent border (so the expanded border does not shift the icon) and 11 px side margins on an 18 px icon.
- **Expanded state:** class `.ext` sets `width: auto`, `z-index: 5`, surface background, `--border` border and shadow `0 2px 10px rgba(0,0,0,.28)`, and shows `.nm` (`padding-right: 14px`, weight 500). The active section keeps its accent colour. Do not animate the width.
- **Stacking:** the rail is `position: relative; z-index: 6` so the label overlays the side panel and never pushes it.
- **Triggers:** delegated `pointerover` (ignore `pointerType === 'touch'`) and `focusin` only when the element matches `:focus-visible`, so a mouse click does not leave a label stuck open.
- **Leaving:** on `pointerout` (when the pointer has left the button) and on `focusout`, remove `.ext` after a 90 ms delay. Entering another button within that time cancels the delay and clears the previous one, so moving down the rail does not flicker.
- **No `title` attribute** on rail buttons; the revealed name replaces the browser tooltip.
- Every button keeps an `aria-label`, so the name is available even when hidden.

## Phones (≤ 700 px)

The rail becomes a 56 px bottom tab bar (`align-items: center`). Hover labels are disabled: `.nm` stays `display: none` and the JS returns early. The side panel becomes a bottom sheet above the bar.

## Checklist

- [ ] Label grows rightward over the side panel; icon does not move.
- [ ] No flicker moving between buttons; no stuck label after a mouse click.
- [ ] Keyboard focus (Tab) shows the label; touch and ≤ 700 px do not.
- [ ] Clicking the active icon collapses the side panel.
- [ ] Every button has `aria-label`; none has `title`.
