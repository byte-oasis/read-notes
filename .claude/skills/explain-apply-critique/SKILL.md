---
name: explain-apply-critique
description: Turn an article, essay, talk, paper or post into one self-contained HTML page that explains it simply, applies it to the reader's real work, and critiques it fairly. Use when someone shares a link or text and says "explain this", "help me understand", "is this right?", "how would I use this?", "break this down", "critique this", or invokes /explain-apply-critique. Produces a readable, shareable, interactive page, not a wall of Markdown.
argument-hint: "<url | file | pasted text> [who it's for] [what they want to use it for]"
user-invocable: true
---

# Explain, apply, critique

Understanding is the bottleneck. A reader who has only *read* a piece can repeat it; a reader who
understands it can say it simply, use it on their own problem, and say where it is wrong. This skill
produces all three, in that order, as **one HTML page**, because a page can hold what prose alone
cannot: a diagram of the mechanism, a side-by-side, a control to try the idea, a check that answers
back, and a button that turns the reader's choices into a prompt for their next step.

The three passes depend on each other. You cannot critique what you have not explained, and an
application built on a misreading spreads the mistake. Do them in order and keep them separate on the
page, so the reader can always tell the author's claim from your explanation and from your judgement.

## 0. Get the source, faithfully

- Read the whole piece. If a fetch fails (blocked host, redirect, paywall, X/Twitter), try a public
  mirror, an archive, a syndicated copy, or ask the user to paste it. **Never fill gaps from memory.**
  If you only have part of it, say which part on the page.
- Record: title, author and role, date, where it was published, and the canonical URL.
- Pull 6 to 10 **verbatim** quotes you will lean on, each short. Every quote on the page must match the
  source exactly; paraphrase is labelled as paraphrase.
- Note what the author concedes (their FAQ, caveats, "the downside is…"). Critique that ignores the
  author's own concessions is unfair; critique that only repeats them is lazy.

## 1. Explain it simply

Read [references/explain.md](references/explain.md). Produce:

1. **The core shift, in one sentence** a smart 14-year-old would follow: "Before, people did X. This
   says do Y, because Z." No jargon the piece didn't force on you.
2. **One picture of the mechanism.** Not the topic's name in a box: the thing moving, changing or
   breaking. Usually a before/after.
3. **Three ideas, no more.** Each gets a plain-words heading that states its point, two or three
   sentences, the author's best evidence as a quote, and a small diagram or interactive demo when the
   idea is spatial, comparative or numeric.
4. **One analogy** from ordinary life, with the place it stops working named.
5. **What it is *not* saying**: the two most likely misreadings, corrected.

Test before moving on: could the reader explain the piece to a colleague in 60 seconds using only
what's on the page? If not, simplify again, don't add.

## 2. Apply it

Read [references/apply.md](references/apply.md). Find the reader's context (from the conversation, the
repository, or ask one question if nothing tells you). Produce:

- **A decision rule**: when to use the idea and when not to, in one or two lines each.
- **Worked applications**: 3 to 5 concrete situations the reader actually has, each with what to do,
  a ready-to-copy prompt or step list, and what "it worked" looks like.
- **A first step under 15 minutes.** Something they can try today.
- **A round-trip**: a small form or picker on the page that turns the reader's choices into text they
  can copy back into their tool (a prompt, a checklist, a config). The page should end in action.

## 3. Critique it

Read [references/critique.md](references/critique.md). Be fair first, then hard. Produce:

- **Steelman**: the strongest version of the argument, stronger than the author wrote it if you can.
- **Claims ledger**: each load-bearing claim, the evidence actually offered, its kind (data, mechanism,
  experience, assertion), and a strength rating with one line of reasoning.
- **Hidden assumptions**: what has to be true about the reader, setting or tools for the advice to hold.
- **Where it breaks**: specific situations where following the advice makes things worse.
- **What would change the verdict**: the observation or test that would settle the open question.
- **Verdict**: one sentence, with your confidence, scoped ("adopt for X, not for Y").
- **Self-critique**: if this skill, or your page, is in tension with the piece, say so.

Critique the argument, never the author. No invented counter-evidence: if you cite something, it is
real and named; otherwise phrase it as reasoning or as a question.

## 4. Check understanding

End with 4 to 6 questions that test *understanding*, not recall: predict, apply, find the flaw,
explain why. Each reveals a model answer on demand. At least one question should have a tempting
wrong answer that the explanation addressed.

## 5. Build the page

Read [references/page.md](references/page.md) for the anatomy and
[references/html-design.md](references/html-design.md) for the design standard (adapted from the
Impeccable design skill's Read-mode rules). In short:

- One self-contained `.html` file: inline CSS, JS and SVG; fonts from Google Fonts only; no other
  network calls. Works offline apart from fonts, at 360px wide, and in light and dark.
- It is a **reading** surface: a calm column at 60 to 75 characters, a frame that carries one visual
  idea drawn from the piece's own world, and navigation that never needs learning.
- The three passes are visibly distinct (colour, label and position), so the reader always knows
  whose voice they are in: the author's, the explainer's, or the critic's.
- Interactivity earns its place: toggles that compare, a picker that applies, reveals that check, a
  copy button that exports. No decoration that moves.

Save it where the user can open it (the working directory, e.g. `explainers/<slug>.html`). If an
artifact or page-publishing tool is available, publish it and give the link.

## 6. Verify, then hand over

- Open the page in a headless browser at 1280, 720 and 375px, light and dark. Fix overflow, clipped
  labels, contrast, and any console error. Click every control once.
- Re-check every quote against the source and every number against where it came from.
- Reply with: the link or path, the one-sentence core shift, the verdict, and anything you could not
  verify. Keep the reply short; the page is the deliverable.

## Don'ts

- Don't summarise section by section. Explain the idea; the article already exists.
- Don't pad. If the piece has two ideas, explain two.
- Don't grade on vibes. Every strength rating has a reason a reader could disagree with.
- Don't make the page prettier than it is true. Polish makes claims look settled; label uncertainty
  where it lives.
