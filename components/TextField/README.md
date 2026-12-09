# TextField

A label, a text input or textarea, and an optional hint.

- Label: `label` style (12px semibold), `space-6` above the control. Mark optional fields with a lighter "(任意)" in `text-3`.
- Control: `field` fill, `field-edge` border, `radius-6`, 6px 9px padding, 13px text (9px 12px padding on touch). At 640px and below and on touch screens the text is 16px so iOS doesn't zoom.
- Focus: the border turns `fg`, the fill becomes `field-hover`, plus a 2px soft ring.
- Hint: `caption` in `text-3`, `space-4` below the control.
- Error: the border turns `danger`; the message appears in the form status line in `danger`.
- Text inputs are the only selectable text on the page (`user-select: text`); everything else is unselectable.
