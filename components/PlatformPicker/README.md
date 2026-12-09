# PlatformPicker

A visual radio group of platform tiles: icon above, name below.

- Tiles are `tile-height` (60px; 68px on touch), at least 12px wider than tall in an auto-fill grid with a `space-6` gap, `radius-8`, `field` fill and a `field-edge` border.
- The icon is a `glyph-platform` (22px; 24px on touch) line glyph from the Platforms asset group, masked in `currentColor`. The name uses the `tile-label` style.
- Checked: `accent` fill with `accent-text`. Hover: `field-hover`.
- Show only the platforms the app ships on. Hide the whole field when there is just one.
- Pre-select from `?platform=` or the user agent when it is unambiguous.
