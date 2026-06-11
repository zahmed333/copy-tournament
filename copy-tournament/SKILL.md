---
name: copy-tournament
description: >-
  Pick the single best version of a short, high-stakes line of copy by running a
  structured elimination tournament instead of guessing. Use whenever the user is
  choosing or improving a headline, hero/landing headline, tagline, slogan, CTA
  button, email subject line, push notification, app store title or subtitle, ad
  copy, or one-line value proposition. Trigger on phrases like "which of these is
  better," "help me word this," "is this a good headline," "my headline isn't
  landing," "rewrite this so it converts," or when someone shares one line and a
  story of it falling flat. Prefer this over an off-the-cuff rewrite, since ad-hoc
  suggestions skip the comparison that actually finds the winner.
---

# Copy Tournament

Short copy fails in ways the writer can't feel. A line makes sense to you because you already know what it means. Picking the best version means putting many candidates in front of cold readers and watching which one survives. This skill does that as a single-elimination bracket and returns one winner with the reasoning attached.

Use it for any short line where a reader decides in seconds: a headline, tagline, CTA, subject line, push notification, app store title, one-line value prop. It does not apply to body copy, docs, or specs, where the reader has time to work.

## Before you start

Get these from the user, or infer them and state your assumptions:

- The product, and the one thing it does that competitors don't.
- The audience, specifically, and what makes them act. Fear, relief, status, feeling understood. "Everyone" produces generic copy.
- Hard constraints: length or line limits, brand voice, required words (brand name first), banned words or punctuation (no em dashes, no exclamation marks).
- Failure data, if there is any: the current line and the story of how it landed. "I had to explain it and my cofounder didn't react" usually points at a specific defect.
- Where the line lives: what sits above and below it, what the reader sees first.

If the user hands you a failing line, diagnose why before generating alternatives. Name the mechanism. A common one is a twist or pronoun that binds to the wrong antecedent, so the reader gets a flicker of confusion instead of a click. That diagnosis becomes a constraint every candidate must satisfy.

## The protocol

Run it yourself and show your work compactly. Deliver a decision, do not hand the user a menu.

**1. Seed the bracket.** Generate a power-of-two field, 16 or 32, 32 when the stakes are high. The point is coverage of distinct angles, not near-duplicates. Spread across mechanism (how it works), outcome (the result), enemy (what it beats), identity ("the X that does Y"), fear (the bad thing avoided), and stance (attitude). If there is a current line, include it plus two or three minimal repairs of it, so the bracket can tell you whether the idea survives once the ambiguity is gone. A candidate that breaks a hard constraint is disqualified before it competes.

**2. Judge each matchup through real readers.** For every head to head, score both as a small panel. A strong default is three: the cold target reader seeing it for two seconds with no one to explain it; the conversion copywriter watching clarity, specificity, and rhythm; and the skeptic who didn't react last time. Score each, sum, higher total advances. On a tie, take the clearer line over the cleverer one. Show a one-line verdict per matchup so the bracket stays readable.

**3. Stress-test the finalists.** Run the last two through the say-it-back test: write, in plain words, what a cold reader would say the product does after reading only that line. If the paraphrase is wrong or fuzzy, the line loses no matter how good it sounded. Then check it in place, sitting above the real subhead or on the real button, not in isolation.

**4. Crown one winner.** Return:
- The winner, exact text, with line breaks if multi-line.
- The runner-up, as a ready A/B challenger.
- Two to four sentences on why it won, grounded in the failure data: what it fixes and why it beats the runner-up.
- The say-it-back paraphrase for the winner, as evidence it reads clean.
- The full bracket as a compact list: every candidate and the round it reached.

## Why a bracket and not a rewrite

Your first three ideas cluster around one angle. A large field forces you to write the fear angle and the enemy angle too, and the winner is often one you wouldn't reach by polishing your favorite. You also learn the most from what loses: an incumbent that dies in round one to its own minimal repair tells you the idea was fine and the wording was ambiguous, a different fix than starting from a blank page.

The scoring focuses judgment, it does not replace it. When two finalists are genuinely close, the tie-breaker is almost always which one a tired, distracted, skeptical stranger understands without trying. That stranger is the one who converts.

See `examples/headline-tournament.md` for a full run.
