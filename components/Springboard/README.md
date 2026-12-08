# Springboard

The app picker: a home-screen grid of app icons under flush section headings.

- Icons: `icon-app` (48px; 44px at 640px and below), clipped to the squircle mask, with `shadow-icon`.
- Labels in the `tile-label` style, on one line, truncated with an ellipsis.
- Grid cells are at least 80px wide (68px on phones).
- Sections are flush, with no cards. A `hairline` runs above each section; the heading is in the `section` style in `text-2`. Order: Atelier Suite, Circles, Media, Productivity, Other. Apps within a section are sorted by their localised name.
- Pressing an icon dims it (`brightness(0.75)`) and opens the form sheet.
