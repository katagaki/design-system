# BackButton

A `control-height` (28px; 36px on touch) square chevron button that goes up one level; its labelled sibling, Home, leaves the portal.

- `.back-button`: `control-height` square, `field` fill, `field-edge` border, `radius-7`. Its only content is the chevron, masked in `currentColor`. Give it a visually hidden label ("Back", "Apps", "Tickets").
- `.home-button`: the same chrome with the chevron plus a word, padded 6px before and 10px after the text so the glyph's built-in whitespace balances.
- Always the first item in a title bar, at exactly (`space-10`, `space-10`) from the bar's corner. The page's Home button, the sheet's back button and the helpdesk back buttons all land on that same point.
- Hover: `field-hover`. Focus: a 2px `fg` ring at a 2px offset.
