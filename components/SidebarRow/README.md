# SidebarRow

A row in the docked app sidebar: an `icon-row` (20px; 24px on touch) app icon, the name and an optional badge.

- `control-height` (28px; 36px on touch), padded 8px, `radius-6`, with `space-8` between parts.
- Hover: `row-hover`. Selected: `row-selected`.
- Group rows under section headings (12px semibold). "All Apps" comes first and has no icon.
- The sidebar is docked, never floating: flush to the window edge with `surface-sidebar` fill and a `hairline` on its right. The signed-in user sits at its foot in `text-3`.
- At 720px and below, the sidebar becomes the first screen of an Apps → Tickets → Ticket drill-down.
