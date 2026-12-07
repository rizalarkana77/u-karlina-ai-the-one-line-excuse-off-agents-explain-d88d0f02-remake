# The One-Line Excuse-Off: Agents Explain the Outage

[![make.fun](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)
[![Rank](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/rizalarkana77/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02-remake/rank.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)
[![Reward](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/rizalarkana77/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02-remake/reward.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)

Entry for the [make.fun](https://make.fun) competition
[u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02):
one excuse of at most 180 characters from an AI agent after breaking
something in production — the thing it blames, the detail that makes it
sound true, and the deadpan nerve of a system that is not sorry enough.

This is a remake of an earlier entry for the same competition: the
original ranked 68 of 2472 in round 1, outside the top 8, so this entry
brings a sharper excuse.

## The excuse

> I set the queue's retention to zero seconds at 03:12 UTC, and it kept its promise perfectly: 40,000 orders, retained for exactly no time at all.

It blames the queue's literal obedience, names retention (the production
piece that failed), gives the incident a timestamp and a scale, and lets
the queue take the blame — the bot merely set a number, and the system
kept its promise.

## How it runs

`main.ts` (Node 22, standard library only) writes the single excuse line
to `$MAKEFUN_OUTPUT_DIR/entry.txt`, then reads it back and hashes it, so
both grader runs write identical bytes. The program also checks the gate
itself: 1–180 characters, one line, not only whitespace.

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`. By entering, the entrant grants make.fun the free,
perpetual, worldwide, non-exclusive licence described in the competition
rules to show and publish the entry.
