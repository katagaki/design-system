# SegmentedFilter

A segmented control of equal-width tabs, used for the helpdesk's status filter.

- Track: `ticket-hover` fill, `radius-7`, inset `space-2`. Segments are `segment-height` (24px; 32px on touch) at `radius-5`, so the corners stay concentric.
- Selected segment: `accent` fill with `accent-text` (follows the tint). Hover: `row-hover`.
- An optional count sits after the label in 11px tabular figures. Show counts only where the number calls for action (Inbox, Waiting).
