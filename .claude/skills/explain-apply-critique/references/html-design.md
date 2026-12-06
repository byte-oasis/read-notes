# Design standard for the page

Adapted from the Read-mode and craft-floor rules of the **Impeccable** design skill
(github.com/pbakaus/impeccable, Apache 2.0). If Impeccable is installed, run it on the page
(`/impeccable critique`, then `/impeccable polish`) instead of relying on this summary alone.

## Mode: Read

The visitor came to understand something. The page is first a document of its kind, framed by a
visual world. Comprehension and wayfinding stay intact at every step.

- **The world owns the frame; the column stays calm.** The masthead, section openers, the way
  diagrams, tables, quotes and callouts are set: there the world's palette, type and one signature
  move commit fully. The reading column inside stays plain: a reading face, real contrast, a real
  measure, nothing moving behind the text.
- **The world never supplies the reading order** or replaces navigation with something to learn.

## Choose a world from the piece's own subject

1. Name the piece's mechanism in a sentence, and the rut: the page this kind of explainer always gets
   (dark "tech" page with neon; cream paper, serif and rust; a grid of identical icon cards).
2. List candidates from the subject's own graphic and publishing traditions (its manuals, notation,
   publications, reference books, how its practitioners mark up and annotate) rather than the tools
   its audience operates (a terminal or IDE rendered as a costume).
3. Pick the one that can carry *explain / apply / critique* as one system. Record the choice in a
   five-line comment at the top of `<style>`: VOICE, IDEA, PICTURE, COLOUR and TYPE, LAYOUT.

## Craft floor (check on the rendered page)

- **Contrast**: body text ≥ 4.5:1, large text ≥ 3:1, in light and dark.
- **Type**: body 16 to 18px, measure 60 to 75ch, headings balanced (`text-wrap: balance`), an obvious
  scale with few steps; monospace only for code and data.
- **Spacing**: tight within groups, generous between them; more space above a heading than below.
- **Motion**: at most one authored moment; ease-out; none under `prefers-reduced-motion`.
- **States**: hover, focus-visible, pressed and disabled on every control; 44px targets; Copy
  confirms in place.
- **Browser surfaces**: theme `::selection`, focus rings, link underline offset, `accent-color`, and
  use tabular numerals in tables.
- **Responsive**: nothing widens a 360px screen; tables stack; diagrams scale by `viewBox`.
- **Themes**: `color-scheme: light dark` with `light-dark()` tokens; honour a `data-theme` attribute
  on the root if the host sets one. The dark theme is the same idea at night, not an inversion.

## Refuse (unless the piece's own world asks for it)

- Same-size icon-plus-heading cards as the page structure; nested cards.
- An eyebrow or kicker label above a heading (the heading carries its own weight).
- Section numbers (01 / 02 / 03) unless the sequence carries meaning.
- Gradient text; decorative glass and blur; a coloured bar down one side of a box.
- Emoji or Unicode glyphs as icons; draw a small SVG.
- Big-number hero metrics with nothing behind them; invented data.
- Monospace or terminal styling as a costume for "technical".

## Diagrams

Hand-author inline SVG. Draw the mechanism, not its name; label arrows with verbs; one figure, one
claim, in a `<figure>` with a `<figcaption>` and `role="img"` plus `aria-label` on the SVG. Use
`currentColor` for strokes and text so both themes work; reserve a literal hue for the element that
carries the point.

## Self-check

- Squint: are the first idea, the picture and the sections readable in order with detail blurred?
- Cover the title: could this page belong to any other article? If so, push the frame further into
  the piece's world.
- If the page reads as an art object before it reads as a document, pull the world back to the frame.
