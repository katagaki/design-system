# TicketRow

A three-line row in the ticket list.

- Grid: 8px status dot, 24px app icon, then the text, `space-8` apart. Padded `row-pad` (8px; 10px on touch) with 6px on the left, `radius-6`.
- Line 1: feature and type in `body-strong`, with the relative time right-aligned in 11px `text-3`.
- Line 2: the details (app in All Apps view, platform, version, OS, screenshot count) in `caption`, `text-2`, joined with " · ".
- Line 3: a one-line message preview in `caption`, `text-3`.
- Never show the customer's contact details in the list.
- Hover: `ticket-hover`. Open in the detail pane: `ticket-selected`.
