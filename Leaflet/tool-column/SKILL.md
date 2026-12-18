---
name: tool-column
description: Use when building the on-canvas tool column (drawing, measuring, analysis and import tools) at the top-left of a map or canvas in a desktop-style web app. Gives the grouping, why it is always a vertical column, and the hover label where only the hovered icon and its name expand. See example.html.
---

# Tool column

An icon-only column of tools on the canvas, top-left. It holds tools that act on the canvas, never settings or navigation.

## Contents and grouping

Group tools with thin separators, in this order: **create** (select, point, line, area), **measure**, **analyse**, **import**. Use `role="toolbar"` with `aria-orientation="vertical"`, `aria-pressed` on the active tool, and an `aria-label` on every button.

## Always vertical

The column stays vertical at every window width. Do not turn it into a row or let it wrap on small screens: wrapping breaks the groups and the order.

## Hover label

Buttons show only icons until one is hovered or keyboard-focused. Then **only that button** grows to the right and reveals its name, floating over the canvas. The icon does not move. The column itself does not change size.

- **Markup:** `<button class="btn" aria-label="Name"><svg/><span class="nm">Name</span></button>`. Build the buttons once and update `aria-pressed` in place; rebuilding on click loses focus and the open label.
- **Fixed column width:** the column is `position: absolute; z-index: 6` with a fixed width equal to button + padding + border (40 px; 54 px for `pointer: coarse`). If it sizes itself to its content, the whole column widens when one label opens. The expanded button overflows the column instead.
- **Layout:** `align-items: flex-start`. Buttons are `inline-flex`, `white-space: nowrap`, 30 px wide with a 1 px transparent border (so the expanded border does not shift the icon) and 5 px margins around an 18 px icon (about 12 px with `pointer: coarse`, where buttons are 44 px).
- **Expanded state:** `.ext` sets `width: auto`, `z-index: 5`, surface background, border and shadow `0 2px 10px rgba(0,0,0,.28)`, and shows `.nm` (`padding-right: 12px`, weight 500). Do not animate the width. The active tool keeps its accent colour.
- **Triggers:** delegated `pointerover` (ignore `pointerType === 'touch'`) and `focusin` only when the element matches `:focus-visible`, so a mouse click does not leave a label open.
- **Leaving:** `pointerout` (when the pointer has left the button) and `focusout` remove `.ext` after 90 ms. Entering another button within that time cancels the delay and clears the previous one, so moving down the column does not flicker.
- **No `title` attribute and no CSS tooltip.** The revealed name replaces them.
- **Touch and ≤ 700 px:** no hover label; `.nm` stays hidden and the JS returns early. Buttons keep their `aria-label`.

## Checklist

- [ ] Vertical at 1200 px and at 400 px.
- [ ] Hovering or Tab-focusing a tool expands only that button; the column keeps its width and the icon does not move.
- [ ] No flicker moving between tools; no stuck label after a mouse click.
- [ ] No label on touch or at ≤ 700 px.
- [ ] Every button has `aria-label`; none has `title`.
