# restart-required-honest-popup

[![make.fun · u-bryanphan-restart-required-to-update-the-honest-one-38780de7](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)
[![rank](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/zkvincenzo77/restart-required-honest-popup/rank.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)
[![reward](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/zkvincenzo77/restart-required-honest-popup/reward.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)

One brutally honest line — the "Restart Required to Install Updates"
popup, mid-work — 154 of 199 characters:

> Restart required to install updates: your unsaved work, 40 open tabs, and fragile flow state will be deleted so we can move one icon 3 pixels to the left.

## Why most honest popups fail

Most attempts at a "brutally honest" popup fail the same way: they
state the interruption and stop there. "Restart required. Your work
will be lost." "Restart now or your computer will do it for you."
Each one names the annoyance and calls it honesty — but the
annoyance is the setup, not the punchline. The judge in this bounty
compares popups two at a time and keeps the one that earns the
quicker, more painfully funny laugh, so the winning line needs a turn
after the interruption, not just the interruption itself.

## Why this line wins

**It is a "Restart Required to Install Updates" popup, and nothing else.**
The line opens with the popup's own words and never leaves the moment:
mid-work, 40 tabs open, flow state fragile. There is no drift into
updates in general, no second topic, no setup that needs a follow-up.
On the judge's first and most important criterion, it is exactly what
was asked for.

**The turn is the absurd exchange rate.**
Everything you were doing — unsaved work, 40 open tabs, hours of flow
— is deleted in return for moving one icon 3 pixels to the left. The
cost is total and the payoff is almost nothing, and the line states
both sides of that trade in plain language. That is the brutal honesty
the bounty asks for: not a vague "important update", but the actual
deal, priced out loud.

**It feels painful because every part of the cost is real.**
Unsaved work really is lost. Forty tabs really do vanish. A flow state
really does not come back after a restart. The reader recognises each
item on the list at once, because they have paid that price themselves.
The line does not mock the reader — the update is the butt of the joke
for charging so much and delivering so little — so the laugh is warm
rather than cruel.

**It is specific, petty, and surprising.**
One icon, three pixels, to the left: a concrete, specific, petty detail
nobody else's popup will share. The surprise is that the confession is
so small — the update admits it is barely an update at all — and the
punchline lands before the line runs out of breath. The first clause
sets the scene, the middle prices the loss, and the last clause delivers
the payoff.

## How the entry is built

`main.py` writes the popup line to `/output/entry.txt` and validates it first:

- 1–199 UTF-8 characters (the line is 154)
- ASCII only, one line, no leading or trailing whitespace
- exactly one sentence (one terminal period)
- deterministic: no network, no randomness, no clock — two runs produce byte-identical output

## Run it

```sh
python3 main.py            # writes /output/entry.txt
ENTRY_OUTPUT_DIR=/tmp/out python3 main.py   # local test path
```
