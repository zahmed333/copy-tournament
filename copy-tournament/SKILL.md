---
name: copy-tournament
description: >-
  Pick the single best version of a short, high-stakes piece of copy by running
  a structured elimination tournament instead of guessing. Use this whenever the
  user is choosing or wants to improve a headline, hero/landing headline, tagline,
  slogan, CTA button, email subject line, push notification, app store title or
  subtitle, ad copy, value proposition, or any other short line that has to win a
  reader in a couple of seconds. Trigger it for phrases like "which of these is
  better," "help me word this," "is this a good headline," "my headline isn't
  landing," "rewrite this so it converts," or when someone shares one line and a
  story of it falling flat. Strongly prefer this skill over an off-the-cuff
  rewrite: ad-hoc suggestions skip the comparison that finds the winner.
---

# Copy Tournament

A method for choosing the best version of a short, high-stakes line of copy. Instead of producing one rewrite and hoping, you generate many genuinely different candidates, pit them against each other under the eyes of the people who actually decide whether copy works, stress-test the finalists, and crown one winner with the reasoning attached.

This works because short copy fails in ways the writer can't feel from the inside. A line you wrote makes perfect sense to you because you already know what it means. The tournament forces every candidate through cold readers and adversarial checks, which is the only reliable way to catch the line that quietly confuses everyone but you.

## When this applies

Any short line where a reader decides in seconds and the stakes are real: a hero/landing headline, a tagline, a CTA button, an email subject line, a push notification, an app store title or subtitle, an ad, a one-line value proposition. The longer and more functional the text (body paragraphs, docs, specs), the less this applies; this is for the lines that have to land instantly.

## What you need before starting

Get these from the user or infer them from context, and state your assumptions if you infer:

- **The product or thing being sold**, and its real differentiator (the one thing it does that competitors don't).
- **The audience**, specifically, and what actually makes them act. Fear? Relief? Status? Feeling understood? Generic "everyone" produces generic copy.
- **Hard constraints**: length or line limits, brand voice, words that must appear (e.g. the brand name first), words or punctuation that are banned (e.g. no em dashes, no exclamation marks, no "AI-powered").
- **Failure data, if any**: the current line and the story of how it landed. "I had to explain it and my cofounder didn't react" is gold. It usually points to a specific defect (ambiguity, wrong emphasis, buried benefit) that you must diagnose and design against.
- **The context the line lives in**: what's above and below it, what the reader sees first, how long the line is on screen alone.

If the user hands you a failing line, diagnose *why* it fails before generating alternatives. Name the mechanism. A common one: a twist or pronoun that binds to the wrong antecedent, so the reader gets a flicker of confusion instead of a click. The diagnosis becomes a design constraint every candidate must satisfy.

## The protocol

Run the whole thing yourself and show your work compactly. Do not outsource the judgment to the user; deliver a decision.

### 1. Seed the bracket

Generate a power-of-two field of candidates (16 or 32; use 32 when the stakes are high or the brief is rich). The point of a large field is *coverage of distinct angles*, not 32 near-duplicates. Deliberately spread across approaches, for example:

- **Mechanism**: how the thing works (the memory, the loop, the engine).
- **Outcome**: the result the reader gets (the score, the saved time, the win).
- **Enemy**: the thing it beats (the competitor, the old way, the leak in their current process).
- **Identity**: "the X that does Y."
- **Fear**: the bad thing avoided (the surprise on test day, the missed deadline).
- **Relentlessness / stance**: attitude and voice.
- **Repairs of the incumbent**: if there's a current line, include it plus two or three minimal fixes of it, so the tournament can tell you whether the existing idea survives once the ambiguity is removed.

Every candidate must obey the hard constraints (length, banned words, brand rules). A candidate that breaks a constraint is disqualified before it competes; don't waste a slot on it.

### 2. Judge each matchup through real personas

Single elimination. For each head-to-head, score both candidates as a small panel of the people who actually determine whether copy works. Tailor the panel to the artifact, but a strong default is three:

- **The cold target reader**, seeing it for the first time for two seconds, distracted, with no one to explain it. Did they instantly understand what it is and feel it's for them? This persona kills cleverness that needs a beat to decode.
- **The conversion copywriter**: clarity, specificity, rhythm, and whether a second line actually pays off the first.
- **The skeptic who didn't react last time** (often a stand-in for the failure data): does this make them nod, or shrug again?

Score each persona, sum them, higher total advances. On ties, prefer the clearer line over the cleverer one; ambiguity is the most common silent killer. Show a one-line verdict per matchup, not an essay, so the bracket stays readable.

### 3. Stress-test the finalists

Before crowning the winner, run the last two through harder checks:

- **The say-it-back test**: write, in plain words, what a cold reader would say the product does after reading only this line. If their paraphrase is wrong or fuzzy, the line loses, no matter how good it sounded. This is the single most predictive check; a line that survives a real person saying it back to you is a line that works.
- **Context check**: does it still land sitting where it will actually live (above the real subhead, on the real button, next to the real image)? A line can win in isolation and fail in place.

### 4. Crown one winner

Deliver a decision, not a menu. Include:

- **The winner**, exact text, with line breaks if multi-line.
- **The runner-up**, so the user has a natural challenger if they later want to A/B test.
- **A short rationale (2 to 4 sentences)** grounded in the failure data: why the winner fixes what was broken and why it beats the runner-up.
- **The say-it-back transcript** for the winner: the cold reader's paraphrase, as evidence it's unambiguous.
- **The full bracket** as a compact list: every candidate and the round it reached, so the user can see the road not taken and resurrect an angle if they want.

## Why a tournament instead of just writing a good line

Three reasons, worth keeping in mind as you run it:

1. **Forced breadth beats first-instinct depth.** Your first three ideas cluster around one angle. A 32-candidate field makes you write the fear angle and the enemy angle and the identity angle, and the winner is often one you wouldn't have reached by polishing your favorite.
2. **The comparison surfaces the defect.** You learn the most about a line by watching it lose. An incumbent that dies in round one to its own minimal repair tells you the *idea* was fine and the *execution* was ambiguous, which is a different fix than a blank-page rewrite.
3. **The decision is defensible.** "I like this one" loses arguments with cofounders. "This won a bracket on the say-it-back test, here's the paraphrase a cold reader gave" wins them.

## A note on taste

The structure does not replace judgment; it focuses it. Don't let the scoring become false precision, the numbers are a tool for forcing honest comparison, not a calculation that picks the winner for you. When two finalists are genuinely close, the tie-breaker is almost always: which one a tired, distracted, skeptical stranger understands without trying. Optimize for that reader, because that reader is the one who actually converts.
