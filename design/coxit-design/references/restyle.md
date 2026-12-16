# Work on an existing interface

## Establish the scope

- For a **review**, inspect the requested flow, cite the most consequential problems, and explain how to verify the fix. Leave the implementation alone.
- For a **UX or copy fix**, keep the existing identity and work on the issue named in the brief.
- For a **visual refresh**, keep the product recognizable and preserve its workflows. Choose visual changes that solve a particular problem.
- For an **explicit brand change or site match**, use the named reference within the requested surface. Check any conflicts with product ownership or client rules before changing marks.

## Inspect, then change

1. Read [ux.md](ux.md) for a substantial change. Reproduce the main task. Find the parts people rely on, including shortcuts, permissions, saved state, data sources and error recovery. Capture the relevant existing screen if possible.
2. Locate shared styles, tokens, components, accessibility behavior and responsive rules. Identify which changes would affect other screens. Check whether a local variant can cover the brief.
3. Identify the first point where the person has to guess, wait without feedback, compare from memory or find an action by trial and error. Use that finding to choose the hierarchy. If the user mentions COXIT, apply [brand.md](brand.md) in the context of this product. A request to polish a table can be resolved through alignment, density and readability alone.
4. Implement the smallest coherent change. Map roles such as text, surface, selection and warning to the existing system. Preserve the domain vocabulary, control behavior and data contracts. Avoid importing global resets, substituting navigation or adding decorative sections by default.
5. Where appropriate, use [ux.md](ux.md) and [copy.md](copy.md) for the affected surface. Flag changes that would materially expand the brief.

## Verify

Repeat the same task on the same data and viewport. Compare it with the original, including the narrow layout and keyboard path. Run relevant project checks and [review.md](review.md). Explain what got easier, what was preserved and what remains unverified. Follow the repository's normal delivery process.
