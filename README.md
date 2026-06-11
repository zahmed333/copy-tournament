# copy-tournament

A [Claude](https://claude.com/claude-code) skill for picking the single best version of a short, high-stakes line of copy: a headline, tagline, CTA, email subject line, push notification, app store title, or any line that has to win a reader in a couple of seconds.

Instead of producing one rewrite and hoping, the skill runs a structured elimination **tournament**: it generates many genuinely different candidates, pits them head to head under the eyes of the people who actually decide whether copy works (a cold reader, a conversion copywriter, a skeptic), stress-tests the finalists with a "say-it-back" check, and crowns one winner with the reasoning attached.

## Why

Short copy fails in ways the writer can't feel from the inside. A line makes perfect sense to *you* because you already know what it means. The tournament forces every candidate through cold readers and adversarial checks, which is the only reliable way to catch the line that quietly confuses everyone but you.

It also gives you a **defensible** decision. "I like this one" loses arguments. "This won a bracket and here's the paraphrase a cold reader gave back" wins them.

## Install

Drop the `copy-tournament/` folder into your skills directory:

- **Claude Code:** `~/.claude/skills/copy-tournament/`
- **Project-scoped:** `.claude/skills/copy-tournament/` inside your repo

```bash
git clone https://github.com/zahmed333/copy-tournament.git
cp -r copy-tournament/copy-tournament ~/.claude/skills/copy-tournament
```

Then just ask Claude to help with a headline (see triggers below) and it will pick up the skill.

## When it triggers

Choosing or improving a headline, hero headline, tagline, slogan, CTA button, email subject line, push notification, app store title/subtitle, ad copy, or value proposition. Phrases like "which of these is better," "help me word this," "is this a good headline," "my headline isn't landing," or sharing one line with a story of it falling flat.

## What you give it

- The product and its real differentiator
- The audience and what actually makes them act
- Hard constraints (length, brand voice, banned words/punctuation)
- Failure data, if any (the current line and how it landed)

## What you get back

- The **winner** (exact text)
- The **runner-up** (a ready-made A/B challenger)
- A short **rationale** grounded in why the old line was failing
- The **say-it-back transcript** for the winner, as proof it reads unambiguously
- The **full bracket** so you can see the road not taken

## License

MIT
