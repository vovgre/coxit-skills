# Interpreting the COXIT Brandbook

The page references identify the 21-page COXIT Brandbook. You can apply the guidance without the PDF. The book documents the identity, stationery and website. Recommendations about controls, charts and printing are applications of that identity.

## Mark and palette (pp. 3–6)

Use the original artwork where COXIT is the owner or approved publisher. Preserve the wordmark proportions and the space around it. The book illustrates four combinations.

| Background | Artwork |
|---|---|
| Warm Sand `#EEE8E5` or Pure White `#FFFFFF` | [Ink wordmark with orange dot](../assets/logo-on-light.svg) |
| Midnight Code `#0D0D0D` | [White wordmark with orange dot](../assets/logo-on-dark.svg) |
| Flame Orange `#E66B01` | [White wordmark with white dot](../assets/logo-on-orange.svg) |

The white-on-orange logo treatment applies to the mark. Test all interface text independently. Silicon Cloud `#C2B7B0` is useful for warm secondary type on ink. Keep operational colors, focus indicators and data scales legible on the actual background. Pair color with text, shape or position.

The brand also has two gradient families. Their stops are listed in order. Fit the gradient to the surface or object it describes.

| Gradient | Colors |
|---|---|
| Sunset Ember | `#CCBCA2` → `#F08B21` → `#CC3C20` → `#0D0D0D` |
| Molten Glow | `#121212` → `#2F1814` → `#CC3C20` → `#F08B21` |

The last printed Molten Glow swatch on page 6 has an incomplete hex code. The underlying PDF gradient ends at RGB (240, 139, 33), used here. The angles and sizes in [tokens.css](../assets/tokens.css) are adjustable examples.

## Typography and composition (pp. 7–9)

Mona Sans carries headlines, text and figures. The examples rely on a sharp change in scale, restrained weights, a strong edge and space around a few important things. The type specimen itself becomes the image on page 8. Give the subject of the work that kind of presence. Reserve PP Neue Montreal Mono for short tags, compact technical notation or code.

- Let a headline end on a useful word. Check line endings again on a narrow device. Match the size to how the page will be viewed. A short cover title can be enormous, while a daily-use screen may need a small heading and more rows.
- Align text and figures to a few clear edges. Try a deliberate empty space before adding a divider or panel. Let a figure use the full width when the comparison needs it.
- The [portable type sheet](../assets/type.css) loads the original [Mona Sans variable font](../assets/fonts/MonaSans.ttf) with its [OFL license](../assets/fonts/OFL.txt). Preserve the license when redistributing it. Keep the project's PP Neue Montreal Mono files where licensed. The kit includes a system monospace fallback. Check language coverage on the actual copy, especially Cyrillic and technical symbols.
- Keep an existing application's type pipeline. For a one-file artifact, embed the selected type where allowed or use available system fonts. Check the rendered result for fallback line breaks.

## Orange, the dot and imagery (pp. 10–15)

The orange dot on the i is the origin of the circular motif. The brand also uses saturated orange and orange light. A business card carries light along its edge. The site examples show an eclipse, a photographic setting and mobile work. The chapter covers use large lettering on a flat sand field. Each is a different expression.

For a new design, ask what the visual can explain. Let a point mark a location, a gradient describe depth or a few circles stand for counted items. The meaning must remain visible through labels and position. Avoid an arbitrary orange ball, repeated status dots with no status, a glow behind every heading or an empty diagram pretending to be evidence.

When photography fits, prefer relevant material, strong cropping, tactile detail and a tonal treatment that leaves the subject clear. If there is no useful photograph, a carefully drawn original diagram or an excellent typographic composition can carry the page. A technical drawing must have coherent scale, details and labels. Test the final image at reading size.

For a digital product, use an actual input and a saved result when available. Show the relationship at a readable scale before adding interaction. A visitor checking a door needs the marked opening and its record. Someone debugging a parser may need the bounding boxes for each text fragment. Show the difference between a sheet with no text layer and a failed request. Preserve confidential inputs. Use only material authorized for the requested audience.

## Selecting assets

| Situation | Suggested starting point |
|---|---|
| Existing product | Keep the local theme, navigation and density. Map only missing roles. |
| New HTML | Pick the relevant values from [tokens.css](../assets/tokens.css). It includes base styles. [components.css](../assets/components.css) is a separate optional catalogue. |
| Tailwind | Use tokens with the [v4 theme](../assets/tailwind-v4.css) or [v3 preset](../assets/tailwind-v3-preset.js) when creating a COXIT theme. |
| shadcn/ui | Map [shadcn-theme.css](../assets/shadcn-theme.css) into the app. Its names overlap with tokens.css. Use one system. |
| Standalone file | Include only the styles, scripts, fonts and logos the file uses. Check that it opens away from the skill folder. |
| Client demo | Use the client's approved assets. When none are available, mark proposed visuals as illustrative and keep attribution out unless requested. |

## Look at a decision, then design your own

| Question | Example |
|---|---|
| How can a reader check what the API counted? | [Drawing SDK](../assets/example-sdk.html) shows a sample count before interaction. Reveal the numbers to check it against the illustration. An integration guide could instead put code and troubleshooting first. |
| How can an engineer distinguish model change from hand annotations? | [CaseV-Bench](../assets/example-benchmark.html) uses a common zero for change and separate maps for the source labels. The dated public snapshots link to the original results. |
| Which cause deserves next week's attention? | [Decision memo](../assets/example-report.html) uses a circle per returned quote. A continuous quantity would call for a different figure. |
| Where did this count come from? | [Takeoff workspace](../assets/example.html) synchronizes a selection across an elevation and a list. |
| How should a prototype feel like its client? | [File import](../assets/example-upload.html) uses an invented workshop identity throughout. |
| How can a campaign demonstrate the work? | [Agency example](../assets/example-campaign.html) lets someone take an assembly apart. |
