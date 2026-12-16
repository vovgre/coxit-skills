# Choose components by function

The optional [CSS catalogue](../assets/components.css) uses [tokens.css](../assets/tokens.css). Reuse a host component first. These classes illustrate available patterns. They are independent choices, with no required assembly order.

Choose a component by what would go wrong without it. A separate card makes sense for an independent object with its own actions. Several cards for values someone needs to compare usually work better as aligned rows. An expandable section suits a longer reference. A required warning should remain visible. A control that only changes decoration seldom needs to exist.

## Find and navigate

- A short task can fit in a plain page or dialog. A long reference may need an index, anchor links and search. A repeated workflow benefits from stable navigation and selection. `.cx-page` supplies a width limit. `.cx-app` with `.cx-sidebar` provides a wider navigation model.
- `.cx-header` and `.cx-navpill` reproduce the agency treatment for a small navigation set. The catalogue hides the pill and sidebar on narrow screens. Implement a working alternative with the same destinations and keyboard access before using either.
- `.cx-display`, `.cx-title`, `.cx-h3` and `.cx-meta` are visual helpers. Use semantic heading levels and a scale appropriate to the content. `.cx-eyebrow` adds the site's literal `//` prefix. A plain heading often does the job.

## Explain or compare

- `.cx-hero` and `.cx-stats` are expressive campaign options. For a product with a frequent task, keep context near the work. For a document, try a title, a lead and a figure directly on the page.
- `.cx-section` uses a wide label column. Choose a reading column for continuous prose, a margin for annotations or a full-width figure for a comparison. `.cx-rows` and `.cx-index` suit meaningful sequences.
- Use `.cx-table-wrap` with `.cx-table` for a roomy, horizontally scrollable comparison. Give headers scope, units and clear labels. `.num` right-aligns values and `.code` marks identifiers. For large registers, reduce padding and row height while retaining usable targets.
- Use `.cx-bar` for a quantity with a valid shared zero. A signed delta, an anchored line, a dot plot or plain text may better express movement. Give charts a readable equivalent and explain any truncated axis.
- Use `.cx-card` when the boundary communicates a grouping. `.cx-metrics` fits a set of independently useful measures. Keep evidence close to its claim. A card per value can make comparison harder.

## Act and recover

- `.cx-btn` has primary, secondary, ink and ghost variants. Highlight a clear next action when there is one. A quiet text link can be enough. Size controls for the input device. Match shape and accent to the host. `.cx-btn--flame` is an optional agency treatment.
- `.cx-field`, `.cx-label`, `.cx-input`, `.cx-select` and `.cx-textarea` provide form styles. Use persistent labels and native controls. Connect errors to fields. In a long form, keep the saved state and consequences clear.
- Pair `.cx-dropzone` with a keyboard-accessible file input and real constraints. Show each file's state and a recovery path. `.cx-progress` needs a text equivalent or a native progress element. Do not display a made-up percentage.
- `.cx-status` and `.cx-badge` work for states with meaningful words. Use `.cx-callout` locally for a problem the user can address. Preserve partial progress and allow targeted retries.
- `.cx-segmented` suits related view modes. Implement pressed states on toggle buttons. Use real tab semantics and keyboard behavior if choosing `.cx-tabs`. CSS alone does not provide either behavior.

## Inspect evidence

- Drawings need legible marks, the original scale where relevant, and a way to locate the source from a result. Link the selection in both directions when useful. Keep controls off the evidence. `.cx-toolpill` and `.cx-cropmarks` are optional when they improve orientation.
- For generated answers, distinguish the source, inference and human confirmation. For chat, keep a readable column and link a citation to the relevant passage, region or record. If the task is correcting extracted rows, direct editing may serve better than a chat interface.
