---
name: coxit-design
description: Design, build, restyle or review COXIT interfaces, client demos, SDK sites and docs, research and benchmark pages, HTML reports, artifacts and apps. Use for front-end work in COXIT projects (React, Next.js, Vite, Tailwind or plain HTML), “polish the UI”, “fix the UX”, “make this look less like AI”, “зроби в нашому стилі”, “як у COXIT”, “прибери слоп” or “переведи в наш дизайн”. Fit the Brandbook to the task. Respect product and client identities.
---

# COXIT design

## Start with the task

Before choosing components, read the brief and inspect the existing flow, real content and available evidence. For an existing product, follow [restyle.md](references/restyle.md). A review calls for findings. A small fix can stay small.

Write one sentence in your working notes. **Who comes here, what do they need to do or decide, and what would let them know they succeeded?** Use a concrete example. For a new interface or a substantial redesign, use [ux.md](references/ux.md) before styling.

1. **Walk through one case in plain text.** Name the starting point, the evidence the reader needs, the next action if any, and what visibly changes. Keep the same object across steps. Put prerequisites where they first matter. What happens when the most likely thing goes wrong?
2. **Choose the hierarchy with real content.** Try two different ways to arrange the information before looking at examples. Prefer the one that makes the hardest comparison or decision easiest. Put related things together. Use scale, alignment and space to show order. Give a clear next action priority when there is one. A memo can end in a decision.
3. **Make the first view explain itself.** Show enough to understand the page before a click or hover. For example, a visitor evaluating a drawing API can see one marked door and its matching JSON field. A developer integrating that API needs a runnable first step with the expected output. Those are different pages.

If a design feels generic or confusing, find the missing answer first. Replace a claim with evidence, expose a hidden result, simplify a choice or repair the order of steps. A new color or a second headline rarely fixes a missing explanation.

## Choose the identity

- **COXIT publishes the work.** Use the Brandbook below. Let the material determine layout, scale and interaction.
- **An established product or a client owns it.** Keep its type, colors, navigation, vocabulary and attribution agreement. Leave COXIT branding out of a white-label product.
- **A direct extension of coxit.co or an explicit visual match.** Inspect the requested reference. Its navigation pill, eclipse or illuminated buttons may belong here. “Our style” alone leaves the layout open.

## Give the work a form

| Reader's goal | What deserves space |
|---|---|
| Evaluate a product | A recognizable input and one useful output. Let the reader trace the result to its source. Identify samples and simulations. |
| Integrate an SDK | One short path from a sample file or request to a result the reader can check. Reveal alternative runtimes and advanced options as needed. |
| Investigate a benchmark | Comparable runs with the correct baseline, units and scale. Give a discrepancy a source example. Distinguish an observation from its possible cause. |
| Decide from a report | A recommendation and a visual argument the reader can check. Keep limitations beside the finding and preserve both in print. |
| Correct work in an app | A stable work area, selection tied to its source, compact repeated actions and recovery from mistakes. |
| Understand a service | One credible demonstration, documented case or original illustration of the process. |

Start a standalone artifact with its substance. A masthead earns space through navigation or attribution. A small source line may be enough. Keep genuine product navigation consistent across screens. Use the current brief’s language and objects. Never import a sample project, industry or metric just because the kit includes it.

## Apply the COXIT Brandbook

- **Type.** Use Mona Sans for the reading voice, with regular and medium weights. Set confident display type where the content warrants scale. Check line breaks. Reserve PP Neue Montreal Mono for short technical labels or code where licensed. A quiet monospace works as fallback. Use `//LABEL` sparingly.
- **Space and color.** Work with broad fields of Midnight Code `#0D0D0D`, Warm Sand `#EEE8E5`, Pure White `#FFFFFF` and Silicon Cloud `#C2B7B0`. Try ink on sand for a publication, warm gray on ink for an illuminated object or ink on white for fine comparison. Group related content by proximity before adding panels.
- **Orange.** Flame Orange `#E66B01`, orange gradients and the circular dot above the logo's i are defining details. The dot could be the unit in a plot or the location of a finding. Light could reveal a selected part. Let a wordmark suffice on a quiet surface. For small orange text on light backgrounds, use a darker tested color such as `#A44000`.
- **Voice.** Calm, open, knowledgeable and human. Name the object, the action, its consequence and any limit that matters. Use the reader's terms. Cut stock claims, invented certainty and text that repeats its heading. See [copy.md](references/copy.md).

## Build and verify

- Consult [brand.md](references/brand.md) for assets and examples **after** choosing the idea. Borrow the reasoning. Each example's layout belongs to its own brief. Reuse host components. The [component catalogue](references/components.md) is optional. Pair [type.css](assets/type.css) and its `fonts/` directory with [tokens.css](assets/tokens.css) for portable HTML when useful. Inline permitted assets for a single-file handoff. Never redraw a substitute mark.
- Follow [review.md](references/review.md). Inspect the first screen without the brief. Point to the purpose, evidence and next step. Do the task with the keyboard, check the changed state, then test a likely failure and recovery. Verify real links, numbers, fonts, visible focus and contrast (at least 4.5:1 for ordinary text). Test at desktop and narrow widths, including 320 px with long content. Check the last line of a one-page printout.
- Compare unrelated pieces at thumbnail size. If each starts with an identical masthead, title and row of cards, reconsider what the reader came to find. Keep familiar patterns where the same task repeats.
- Fix and retest what fails. Say what you actually checked, which data is illustrative and which assumptions still need users. Keep design notes out of the product.
