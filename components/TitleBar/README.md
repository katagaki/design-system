# TitleBar

The sticky bar at the top of every pane: the page top bar, the sheet header, the ticket list header and the ticket header.

- Even padding: `space-10` on all four sides, with `space-10` between items.
- Fill: `bar-top` on the page and sheet, `bar-list` over the ticket list, `bar-detail` over a ticket. Each fill matches the surface below once blurred: always a 24px backdrop blur, and a `hairline` below.
- Order: back button, app icon (28px), title in `title` style (flexes), then at most one trailing control: Send in the sheet, the Accept Submissions toggle in the list.
- No subtitle in the sheet. In the ticket header, the title may wrap. The back button then stays pinned to the top, not centred against the title.
