# UX for technical products

## Before visual design

Use the smallest useful slice of the real task. Read existing labels, look at input and output examples and inspect what the product can actually do. Keep unsupported guesses out of the interface. In your working notes, finish this sentence with a specific object and observable result.

> A developer with a sample PDF wants to see whether its door labels are readable locally. Success means seeing the same three labels in the terminal and on the sheet.

A visitor deciding whether to adopt the product has a different question. They might want to see which room a particular door opens into. A matching room and label answer it. A count of hundreds of text fragments can be accurate and still leave this person guessing. That count belongs in a diagnostic view if someone needs it there.

For a new layout, sketch the path using actual words, values and labels. Try removing every panel, icon and decorative line. Can you still follow it? Choose an arrangement for what people need to do with the information.

| Need | Useful relationship | What to check |
|---|---|---|
| Verify a value | Source and result side by side or close together, with the same identifier | Can someone point to the source before clicking? Does selecting another item update the relevant fields together? |
| Learn a sequence | One example, each step immediately followed by its check | Can someone reproduce it with the file and commands provided? Does the first step really need an account? |
| Detect a change | Aligned rows on a common scale with a baseline | Can someone find what got worse, by how much and on which sample? |
| Decide what to do | Decision, supporting evidence and the material caveat in reading order | Can someone name the choice and the fact that would change it? |
| Repeat an operation | Stable controls beside a persistent work area | Can someone correct the fifth item without losing selection, context or previous edits? |

These are alternatives. Choose what fits. A single clear sentence can carry a small task.

## What belongs on the first screen

- **Give a useful default.** Show an identifiable result or the first required input. For an exploratory example, preselect something meaningful and make the selection visible in the source and result. For a real empty account, clearly distinguish sample data from the person's records.
- **Separate the essential from the occasional.** Put required context beside the action. Keep alternate methods, rare options and reference detail available without making people read them to finish the common case. Show cost, irreversible effects, data sharing and other material constraints before commitment.
- **Match attention to importance.** First look at the page from a distance. Is the largest object the useful one? Then check at reading size. A full-size drawing with illegible labels may need a detail view. A large illustration that only repeats the headline may need to go.
- **Make interaction discoverable.** Make controls look interactive. Give unfamiliar actions a visible label. Never require hovering over an unmarked region to understand the page. A control implies an outcome. Make it work or remove it.
- **Carry the example across pages.** If the overview demonstrates sheet A-101, offer that sheet in the guide. Make clear which result comes from local text, which would need an API call and which is an illustration. Promise only what the next page can deliver.

## Navigation, actions and states

- Choose navigation by the number and relationship of destinations. Mark the current location. Keep a repeated action in the same place across related screens. A standalone artifact can start directly with its content.
- When a clear next action exists, give it priority and name its consequence. Examples include `Upload drawings`, `Export CSV` and `Approve 12 items`. Give feedback immediately. Explain disabled states close to their cause.
- For destructive changes, explain what would be lost and offer undo where possible. Confirm an irreversible action with the object and consequence visible.
- **Loading.** Avoid flicker on short waits. Reserve space for expected results. Show real stages or counts when available, such as `Reading sheet 14 of 37`. Use an indeterminate state when progress is unknown. Let people return to long jobs when supported.
- **Empty.** For first use, show what goes here and how to add it. For a search with no matches, keep the query and offer to clear it.
- **Error.** Keep inputs and give a specific recovery path. For example, `A-301.pdf is password-protected. Upload an unlocked copy.` Keep diagnostics available to the appropriate audience.
- **Partial.** Show what succeeded and what needs attention. Allow retry of the affected items. Make the consequences of continuing with incomplete data explicit.
- **Success.** Prefer showing the saved state directly. Announce off-screen or background changes without stealing focus.

## Forms and data

- Keep labels visible. Use placeholders only to illustrate format. Ask for the minimum, prefill trustworthy values and group related fields.
- Validate at a useful moment, usually on blur or submit. Describe what to fix at the field. Preserve users' work on failure. Keep the tab order logical and restore focus after closing a dialog.
- Give tables semantic headers and units. Right-align comparable numbers, use tabular figures and preserve meaningful precision. Keep text scannable. A quantity may benefit from a bar, a change from a signed delta, an outlier from an annotation.
- Large lists may warrant sticky headers, sort direction, row counts, a filter, pagination or compact rows. Keep horizontal overflow local. A scrolling table or code sample needs a keyboard path too. Give the scroll region a visible focus style, accessible name and keyboard focus when needed. Expose relevant bulk actions on selection and state whether they affect the current page or every match.
- A before/after comparison needs the same scope, inputs and metric. Label any mismatch. Show the denominator and date range when omission could change the conclusion.

## AI and evidence

- Show where an answer came from, such as a sheet region, source passage or record. Make source and result easy to cross-check. When the evidence is missing, say so.
- Separate a detection from a human confirmation. Use review flags or confidence levels only when supported by the system. Keep correction cheap through direct editing or targeted accept and reject actions. Preserve human corrections and permissions.
- Name material limits before people invest effort. For slow operations, describe the actual step. Stream intermediate results only when usable and clearly provisional.
- For a chat, keep a readable line length and tie citations to specific claims. Suggested questions should reflect the user's vocabulary. Keep attention on the task.

## When something feels generic

Find an observable problem before changing the visual style.

| Symptom | A useful repair |
|---|---|
| A visitor has to scroll past the pitch to discover the product | Move the smallest legible example next to the specific promise. Use the actual work as the visual. |
| A row of feature cards is equally plausible for another business | Replace it with the customer's actual question and a worked result, or remove it. |
| Everything has the same emphasis | Establish a clear starting point. Use a shared edge for related items. Reduce competing headings, borders and repeated calls to action. |
| There is a clever interactive illustration but no clear reason to touch it | Show its useful state first. Let interaction answer a real follow-up question. |
| A beautiful desktop layout loses the answer on a phone | Keep the item and its result adjacent. Preserve identifiers, units and selection when stacking or switching panes. |
| The reader knows what happened but cannot continue | Put a working, specific action at the point of need. Check the destination and preserve relevant input. |

Avoid treating a style, a color or a component as automatically good or bad. Test whether removing it loses meaning, orientation or a deliberate part of the identity.

## Demos and documents

- Let a buyer try the critical step, such as locating a disputed count on the drawing. Use representative, authorized material or clearly identified samples. Distinguish a local simulation from a live service. Omit dead controls.
- For a document, order the evidence to support the reader's decision. Keep source notes readable. Check page breaks and preserve conclusions, units and limitations in print. Provide a static representation of important interactive findings.

## Accessibility and fit

- Aim for at least 4.5:1 contrast for ordinary text and 3:1 for large text and meaningful visual controls. Check the actual colors including gradient extremes. Avoid relying on color alone. Pair status with words and distinguish series with visible labels or shapes.
- Use semantic elements and persistent labels. Name icon-only controls. Make all interactions keyboard reachable, with visible focus and a logical reading order. Give non-text content an equivalent and support reduced motion.
- Use comfortable targets, especially on touch devices. Test at the device and zoom people will use. A narrow layout can stack panes, keep a key label visible or put a large drawing in a dedicated view. Preserve access to actions and source material.
