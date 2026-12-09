# Notice

A yellow-tinted strip for per-app disclaimers and warnings. It is the only colour in the UI.

- `warn-fill` background, `warn-edge` border, `warn-text`, `radius-7`, `row-pad` by `space-10` padding (8px 10px; 10px 10px on touch).
- Place it directly under the sheet's title bar, before the first field.
- Use it for one-off facts the customer must read: unaffiliated-with statements (DJDX, CiRCLES). Do not use it for form errors; those go in the status line in `danger`.
- One notice per sheet. Write it in the customer's language, as a statement, with no "Note:" prefix.
