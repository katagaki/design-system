# KTGK

KTGK is a monochrome, app-sized interface language for small web tools that sit beside native Apple-platform apps: a public support portal and the helpdesk behind it. It should feel like a native Mac or iPhone app rendered in a browser: dense, flush and quiet. Colour comes only from app icons and the occasional warning.

## Principles

- **Monochrome by default, tintable by one knob.** Out of the box the UI is black and white with alpha tints and no colour cast: `tint` aliases `fg`, so `accent` is white in dark mode and black in light. To give a product its own colour, change three tokens and nothing else (see Tinting). The only other hues are the app icons, `warn-*` notices and the `danger`/`spam` reds.
- **UI-sized, not web-sized.** Use 13px body text, 28px controls and radii from `radius-4` to `radius-10`. If something looks like a marketing page, shrink it.
- **A step bigger under a finger.** On touch screens the type and hit targets grow one step (15px body, 36px controls) so the UI stays app-sized but easy to tap. Spacing, radii and icons don't change.
- **Flush, not carded.** Columns and sections sit edge to edge, divided by `hairline`. Hierarchy comes from three background tints (`surface-sidebar` > `surface-list` > `ground`), not from boxes. The `Sheet` is the one rounded container.
- **Even insets.** Every title bar pads `space-10` on all four sides, so back buttons and Home always land at (10, 10).
- **Concentric corners.** An inner radius equals the outer radius minus the inset (`radius-7` track, `space-2` inset, `radius-5` segment).
- **Hover, not hands.** Every interactive element has a hover fill. The cursor stays the default arrow, never a pointer hand.
- **Still.** No entrance or exit animations. Use 70–120ms transitions for colour changes only.

## Content

- Japanese first, English second. The page follows the browser language. Japanese lists use ・ bullets.
- Short and plain: "Open", not "Open, needs a reply"; "Yes" or "No", not a sentence; "Accept Submissions", not "Form open".
- The site title is exactly サポートポータル, with no app name.
- Buttons are verbs, with no full stops: 送信, Close, Mark as Spam, Block IP.
- Notices state facts in the customer's language, with no "Note:" prefix: "DJDXは、コナミや外部データソースとは一切関係ありません。"
- Ask only for what is needed. Contact details are opt-in, behind a checkbox, and accept "email or X username".
- No emoji in UI copy.

## Colour

- **Grounds:** use `ground` for the page. Use `surface-sidebar` and `surface-list` for the helpdesk's first two columns; the detail column shows `ground`. Use `sheet` for the form sheet over a `scrim`.
- **Bars:** sticky title bars use `bar-top` on the page and sheet, `bar-list` over the ticket list and `bar-detail` over a ticket. Always pair them with a 24px backdrop blur and a `hairline` below.
- **Text:** use `text` for primary copy, `text-2` for secondary and `text-3` for hints and timestamps. In the light theme `text-3` measures about 3.9:1 on `ground`, so keep it to 12px+ supporting text.
- **Controls:** fills are `field`, `field-hover` and `field-edge`. Checked or primary controls use `accent` with `accent-text`, which follow the tint.
- **Rows:** use `row-hover` and `row-selected` for sidebar rows, `ticket-hover` and `ticket-selected` for tickets.
- **Status:** use `warn-fill`, `warn-edge` and `warn-text` for notices. Use `danger` for errors, `danger-fill`, `danger-edge` and `danger-text` for Block IP, and `spam` for the spam dot.
- **Themes:** Dark and Light follow `prefers-color-scheme`. Dark is the primary theme. Light mirrors it by swapping the ink, so tints darken instead of lighten. Each has a tinted twin that changes only `tint`, `on-tint` and `tint-wash`.
- **Brand pink:** `brand-pink` belongs to the Kei halo mark only.

## Tinting

- `tint` is the system's one hue. `accent` and `accent-text` always alias `tint` and `on-tint`, so every primary and checked control follows the tint. That covers Send and Close, platform tiles, type pills, the checkbox, the selected filter segment, badges, the toggle and the open-status dot.
- `tint-wash` is the same hue at low alpha. It is layered over every surface (`ground`, `surface-sidebar`, `surface-list`, `sheet`, the `bar-*` title bars) as `linear-gradient(var(--tint-wash), var(--tint-wash)), var(--surface)`. This makes the neutrals lean toward the hue without new surface tokens.
- To tint a product, set `tint` to a hue that holds 4.5:1 against `on-tint`, and set `on-tint` (white for mid-to-dark hues, black for pale ones). Then set `tint-wash` to the tint at 0.05–0.1 alpha (lower in light).
- Never tint text, `hairline`, `field-*`, the `warn-*` notices, `danger` or focus rings. Hierarchy and legibility stay neutral; only emphasis takes the hue.
- Monochrome is the default: the Dark and Light themes keep `tint` on `fg` and `tint-wash` transparent. The Dark, tinted and Light, tinted themes show the same UI tinted blue (#0064e0).

## Type

- Use the system font stack (`sans`), with no web fonts: San Francisco on Apple platforms, Segoe UI on Windows.
- **Titles:** `title` (15px, 600) for sheet and column titles, and `section` (13px, 600) for group headings.
- **Body:** `body` (13px, 400) is the default. Use `body-strong` for row subjects and `control` (500) for pills and rows.
- **Small text:** `label` (12px, 600, +0.2px) goes above fields, `caption` (12px) for hints and details, and `tile-label` under icons.
- **Counts:** `count` (11px, 700, tabular) is for badges.
- **Mobile inputs:** text inputs switch to `input-mobile` (16px) at 640px and below, and on touch screens.
- **Touch:** each style has a touch size (`title` 17px, `body`/`section`/`control` 15px, `label`/`caption`/`tile-label` 13px, `count` 12px). See Density.

## Space and size

- **Spacing:** steps are `space-2` to `space-32`. Use `space-10` for every edge inset, `space-6` between sibling controls and `space-14` between form fields.
- **Sizes:** `control-height` is 28px, `button-height` 30px, `tile-height` 60px and `thumb-size` 64px. App icons are `icon-app` (48px) in the springboard, 28px in title bars, 24px in ticket rows and `icon-row` (20px) in the sidebar.
- **Radii:** use `radius-4` for the checkbox and toggle, `radius-6` for inputs, pills and rows, and `radius-7` for buttons and notices. `radius-8` is for tiles, `radius-9` for thumbnails and `radius-10` for the sheet only.
- **Shadows:** `shadow-sheet` is the only cast shadow. `shadow-icon` is a drop-shadow on app icons.

## Density

- Two densities: **Compact** (the default, for mouse and trackpad) and **Touch**. Touch applies automatically under `@media (pointer: coarse)`, so phones and iPads get it at any width; a narrow desktop window stays compact.
- Touch raises the type one step and the hit targets to 36–40px: `control-height` 36, `button-height` 40, `tile-height` 68, `thumb-size` 72, `icon-row` 24, the checkbox 20, the toggle 36×20, filter segments 32 and the screenshot remove button 22. Inputs get 16px text and 9px 12px padding.
- Spacing tokens, radii, hairlines and `icon-app` stay the same in both, so layouts and concentric corners hold.
- Set `data-density="touch"` on any element to force Touch inside it (useful for previews), or `data-density="compact"` on the root to opt a touch device out.
- Components read sizes only through tokens (`--text-title`, `--text-body`, `--text-small`, `--text-count`, `--control-height` …). Never hard-code a font size or control height, or it won't scale.

## Layout

- **Support portal:** the page has a sticky top bar with Home, an intro line, then flush springboard sections. The form opens as a centred `Sheet` with no animation. At 640px and below it fills the screen. The sheet never scrolls as a whole: its body scrolls and its title bar stays pinned. Send lives at the right of the sheet's title bar.
- **Helpdesk:** three flush columns: a docked sidebar (220px), the ticket list (300–380px) and the detail. At 1100px the detail replaces the list, with a back button. At 720px it becomes an Apps → Tickets → Ticket drill-down, one screen at a time.
- **Text selection:** off everywhere except text inputs and the ticket meta values.

## Iconography

- **App icons:** each is its App Store artwork, clipped to the squircle mask (Icons/squircle.svg) and given `shadow-icon`. Never draw a stand-in.
- **Platforms:** six 24px line glyphs with a 1.6 stroke (Platforms group), masked in `currentColor` at 22px.
- **Chevron:** the back chevron (Icons/back.svg), masked in `currentColor` at 14px.
- **Glyphs:** "+" for add and "×" for remove are typed characters, not icons. There is no icon font.

## Using this repository

- **`tokens.json`:** the source of truth for colour (Dark, Light and their tinted twins), type, spacing, radius, shadow, size and density. Type styles carry a `touchFontSize` and size tokens a `touch` value.
- **`tokens.css`:** compiled from `tokens.json` as CSS custom properties. Themes are selected with `data-theme`. With no `data-theme`, the root follows `prefers-color-scheme`. Density follows `pointer: coarse`, or `data-density`.
- **`components/bundle.css`:** the component styles, built only on those variables. Load it after `tokens.css`.
- **`components/<Name>/`:** each component has a `README.md` with usage rules and a `preview.html` that opens directly in a browser.
- **`assets/`:** the logo, the platform glyphs, the back chevron, the squircle icon mask and sample app icons.

Components: BackButton, Badge, Button, Checkbox, MetaList, Notice, PlatformPicker, ScreenshotPicker, SegmentedFilter, Sheet, SidebarRow, Springboard, StatusDot, TextField, TicketRow, TitleBar, Toggle, TypePills.
