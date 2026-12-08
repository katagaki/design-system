# Sheet

The form opens as a centred sheet over the app list. It is the only rounded container in the system.

- Width up to `sheet-width` (560px), `radius-10`, a 1px `hairline` border, `sheet` fill and `shadow-sheet`.
- It sits over a `scrim` with an 8px blur, inset `space-32` from the viewport top and bottom.
- The sheet never grows past the window. Only its body scrolls; the title bar stays pinned.
- At 640px and below it fills the screen: no radius, no border, no scrim inset.
- No open or close animation. Escape (outside a text field) and a click on the scrim both close it.
- The body pads `space-10` at the sides; fields stack `space-14` apart.
