# Page anatomy

One HTML file, read top to bottom, that a reader can also jump around. The order below is the
reading order; keep it.

## Frame

- **Masthead**: the piece's title as the page's subject, a plain-words subtitle ("explained, applied
  and critiqued"), and a source line: author, role, date, where published, link.
- **Section row**: one unwrapped row of links to the sections (horizontal scroll on phones, sticky
  above 900px). Plain names: Explain · Apply · Critique · Check · Take it back.
- **Voice key**: a one-line legend for the three voices (see below), shown once near the top.

## First screen

The core shift in one sentence, large, and the mechanism picture beside or below it. Nothing else
competes. A reader who stops here should still leave with the idea.

## Explain

The three ideas, each: a heading that states the point, two or three sentences, the author's best
quote, and a diagram or demo where it helps. Then the analogy (with its limit) and "what it's not
saying".

## Apply

The decision rule (use when / don't when), then worked applications as a picker or tabs, one visible
at a time, each with its copyable prompt. Then the 15-minute first step.

## Critique

Steelman, then the claims ledger as a real table (it must work on a phone: stack the cells), then
assumptions, where it breaks, what would change the verdict, the verdict, and the self-critique.

## Check

4 to 6 questions with a reveal per question. Optionally let the reader pick an answer before
revealing.

## Take it back

The round-trip: a small form that builds a prompt or checklist from the reader's choices, shown live,
with a Copy button. This is the page's last word: understanding turned into the next action.

## Footer

Source with link, how the text was obtained if it wasn't the canonical page, the date you made the
page, and credits.

## Three voices

The page speaks in three voices. Keep them visibly distinct everywhere:

| Voice | What it is | How to mark it |
|---|---|---|
| **Author** | Verbatim quotes and the author's own claims | quotation styling, attributed |
| **Explainer** | Plain restatement, diagrams, applications | the main reading column |
| **Critic** | Ratings, objections, verdict | its own colour and label, never mixed into explanation |

A reader should never wonder whether a sentence is the author's claim or your judgement.

## Interactions worth building

| Interaction | Use for |
|---|---|
| Toggle between two renderings of the same content | before / after, A vs B |
| Tabs or a picker | worked applications, one at a time |
| Reveal | self-check answers, "more detail" |
| Live-built text + Copy | the round-trip export |
| Hover or focus on a diagram part | naming a part without cluttering the drawing |

Each must work by keyboard, with visible focus, and degrade to readable static content if script
fails (put the content in the HTML; use script to show and hide it).
