# ScreenshotPicker

A row of 64px thumbnails with a dashed add tile.

- Thumbnails and the add tile: `thumb-size` (64px), `radius-9`, `space-6` apart.
- Remove button: 14px round, inset `space-2`, `scrim` fill.
- Add tile: a dashed `field-edge` border, `field` fill and a light "+". Hover: `field-hover`. It hides when the limit is reached.
- PNG and JPEG only, at most 3 files of 4 MB each. Check type and size in the browser before accepting a file; the API checks again.
