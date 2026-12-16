# Review the result

Check the rendered artifact against its brief. Prioritize a wrong conclusion, a blocked action or lost work over cosmetic preferences. Skip checks that do not apply.

## Start with a task, without hints

Before inspecting styling, choose one real task and define success in terms the reader could observe. Use the same task and data for both versions of a redesign. Keep these notes out of the interface. Examples of prompts for a walkthrough follow.

| Give the person a goal | Look for |
|---|---|
| “You have a set of PDFs. Find out what information this product can give you.” | They can connect one useful field to a sheet and tell which part is an example. |
| “Try the smallest working example before you decide whether to sign up.” | They can locate the prerequisites, run the example when supported and recognize the output or a real blocker. |
| “Which result would you investigate first this week? What changed?” | They can identify the relevant comparison, its direction and its limits, without guessing from a color. |
| “One of your files failed. Finish with the usable files and come back to this one.” | They can see what succeeded, recover without unnecessary repetition and tell what is still missing. |
| “You have one improvement slot next week. Where would you use it, and why?” | They can state the recommendation, the reason and the caveat using the document alone. |

Give the goal without naming the control, path or correct answer. Inspect the first screen without interaction, then follow the path. On a real usability test, observe the first choice, hesitations, errors and recovery without steering. In a self-review record the visible evidence and uncertainties. A walkthrough, a passing test or a model's opinion cannot establish what an unaided user understood.

## First impression

- Cover the logo. Can someone tell what they can learn or do, and what kind of product this is?
- Point to the most prominent element. Does its importance to the reader justify its space?
- Try moving the layout unchanged to an unrelated brief. If it still seems equally plausible, look for a more specific structure. Keep navigation consistent between related screens of the same product.
- Compare unrelated deliverables in the same batch. Look past the colors. A repeated title block, row of statistics or sidebar can become a template even on a white page. Keep it only when each reader benefits.
- Remove any site motif in doubt. Keep it when it clarifies the task, serves a deliberate brand purpose or matches the requested reference. Simplicity is a valid result.

## Check the identity

- On COXIT work, point to the typography, treatment of space and a brand detail that fits this particular subject. If the logo is doing all the work, refine those decisions before adding decoration. Check that the mark uses the right dot on its background.
- Check the actual font face, weights, missing glyphs, awkward line endings and the contrast of small text. Keep headings and figure labels readable at the intended viewing distance. Give deliberate empty space a purpose.
- On client work, check the client's first screen and internal pages. A logo swap on the agency’s layout leaves the job unfinished.

## Check the intended use

| Artifact | Try this |
|---|---|
| SDK or docs | Identify the input, locate prerequisites and reproduce the first result. Distinguish real commands from a clearly marked simulation. |
| Benchmark | Read the unit, sample, method, period and baseline. Recalculate a change. Check whether comparisons or rankings are justified. |
| Memo or report | State the conclusion and trace it to evidence. Inspect print preview at the requested paper size for clipped charts, stranded headings, missing units and hidden caveats. |
| Operational UI | Complete the frequent task with realistic data. Check long names, repeated edits, focus, selection, and useful loading, empty, partial or failure states. |
| Client demo | Check the client's language and identity. Can someone follow the result back to its source, recover from a problem and tell what is simulated? |
| Campaign | Can a visitor explain the offer and its proof? Follow any promised action. For an explicit match, compare with the supplied reference. |

## When the brief says “one page”

Check the actual print or PDF output, including the last line and footer. If paper size is unspecified and both are plausible, test A4 and US Letter. A long line can wrap on A4, while a footer can spill onto a second sheet on Letter. Keep screen-only breakpoints out of print. Trim repeated copy, oversized figures and excess vertical space before reducing type. Leave room for font fallback. Avoid hardcoded page counts and never crop overflow to claim a fit. If printing is unavailable, state that the page count is unverified.

A useful first pass for a print memo is to reserve space for the footer and size the page against the shorter sheet. With 14 mm margins, US Letter leaves about 251 mm of printable height. Use physical units for print gaps and let the headline span the available width. A working screen layout can still spend a page on one extra line. Check both page count and text on the final sheet after fonts load.

## Repair the first breakdown

If the purpose is unclear, change the promise or show a concrete example sooner. If the example is clear but the next step is hidden, fix the label or hierarchy. If the step works but the person cannot tell, show the resulting state beside it. If trust is missing, expose the source, assumption or limitation. Repeat the same task after each material change.

## Finish

- Check contrast on actual surfaces, focus order and visibility, keyboard access, labels, reduced motion and non-color signals. Check numbers, sources, terminology and limitations.
- Test at the target size and a narrow width, for example 1440, 390 and 320 CSS pixels. In a one-column grid, a long code line can force an entire page wider than the phone. Try `minmax(0, 1fr)` on tracks and `min-width: 0` on children, then allow the code itself to wrap or scroll. Check the document width before and after the main action. Inspect actual screenshots if possible. Avoid page-wide horizontal scroll, hidden controls and clipped content. Try reaching the last column or end of a long code line with the keyboard.
- When implementing, fix problems in scope and retest. For a review request, give the location, consequence, evidence and smallest useful fix. Distinguish observed behavior from source-only findings. Name checks you could not run.
