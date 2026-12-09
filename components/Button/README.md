# Button

Text buttons for actions: one primary per surface, quiet for secondary actions, danger for the one destructive action.

- Primary (`.button`): `accent` fill with `accent-text`, `radius-7`, `button-height` (30px; 40px on touch), `body` size semibold. Use for Send and Close.
- Quiet (`.button-quiet`): `quiet-fill` with a `quiet-edge` border. Use for status changes like Mark as Waiting and Mark as Spam.
- Danger (`.button-danger`): `danger-fill`, `danger-edge`, `danger-text`. Use only for Block IP.
- In a title bar, add `.button-small` (`control-height`, 28px; 36px on touch) so it matches the back button.
- Hover darkens the primary with `brightness(0.9)`; quiet and danger change their fill. The cursor stays the default arrow: hover states carry the affordance, never a hand cursor.
- Disabled: 40% opacity and no pointer events.
- The consumer supplies the label. Use a verb, with no trailing punctuation.
