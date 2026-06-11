# copy-tournament

A Claude skill that picks the best version of a short line of copy by running it as a bracket instead of guessing.

You give it a headline, tagline, CTA, subject line, push notification, app store title, anything that has to land in two seconds. It generates a field of genuinely different candidates, runs single elimination, judges each matchup as a few real readers (a cold first-time reader, a conversion copywriter, a skeptic), stress-tests the last two by writing out what a cold reader would say the product does, and returns one winner with the bracket attached.

The reason it works: you can't feel how your own line reads, because you already know what it means. The line that quietly confuses everyone but you survives every solo rewrite. Forcing each candidate past cold readers is the only reliable way to catch it. It also gives you a decision you can defend. "I like this one" loses arguments with a cofounder. "This won the bracket, here is the paraphrase a cold reader gave back" does not.

## Install

```bash
git clone https://github.com/zahmed333/copy-tournament.git
cp -r copy-tournament/copy-tournament ~/.claude/skills/copy-tournament
```

For one project instead of globally, copy it to `.claude/skills/copy-tournament/` inside the repo.

Then ask Claude to help with a headline and it picks up the skill on its own.

## What it needs from you

The product and the one thing it does that competitors don't. The audience and what actually makes them act. Any hard constraints (length, brand voice, banned words). And if you have a line that's already failing, the line plus the story of how it landed. "I had to explain it and my cofounder didn't react" is the most useful thing you can give it, because it points at the exact defect to design against.

## What it gives back

The winner, the runner-up (a ready A/B challenger), a short reason it won grounded in what was broken before, the cold reader's paraphrase as proof it reads clean, and the full bracket so you can see the angles that lost.

There is a worked run in [copy-tournament/examples/headline-tournament.md](copy-tournament/examples/headline-tournament.md).

## License

MIT
