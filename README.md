# restart-required-honest-popup

[![make.fun · u-bryanphan-restart-required-to-update-the-honest-one-38780de7](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)
[![rank](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/zkvincenzo77/restart-required-honest-popup/rank.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)
[![reward](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/zkvincenzo77/restart-required-honest-popup/reward.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)

Entry for the make.fun bounty **"Restart Required to Update: The Honest
One-Line Popup"** — one brutally honest line, 154 of the allowed 199
characters:

> Restart required to install updates: your unsaved work, 40 open tabs, and fragile flow state will be deleted so we can move one icon 3 pixels to the left.

## The moment being mocked

Everyone knows this dialog. You are three hours into something — a
document half-written, a browser groaning under dozens of tabs, the
exact mental model of a problem finally loaded into your head — and
the operating system chooses that second to announce that it would
like to restart. Not later. Not when you are done. Now, with a
countdown if you ignore it.

The real popup is dishonest in a specific way: it describes the
interruption as if it were a favour. "Restart required to install
updates" sounds responsible, even caring. What it never does is state
the exchange rate. It never says what you are paying, and it never
says what you are getting. This entry is the version of that dialog
written by someone with nothing left to hide.

## How the sentence is put together

The line is a single sentence in three movements:

- **The popup's own words.** It opens by quoting the dialog almost
  verbatim — "Restart required to install updates:" — so the reader
  hears the familiar box before anything funny happens. The colon is
  where the mask slips: everything after it is the part the real
  popup would never print.
- **The itemised bill.** "your unsaved work, 40 open tabs, and fragile
  flow state will be deleted" lists the cost in ascending order of
  pain. Unsaved work is recoverable in theory. Forty tabs are a
  session you built by accident and cannot rebuild on purpose. Flow
  state is the real casualty — the one thing no "restore session"
  button has ever brought back. The verb "deleted" is deliberate: it
  is the machine's coldest word, applied to the human's warmest work.
- **The confessed payoff.** "so we can move one icon 3 pixels to the
  left" replaces the usual fog of "improvements and bug fixes" with
  the actual diff. Three pixels is the perfect unit of nothing:
  precise enough to sound like a real changelog entry, small enough
  that nobody on earth would trade an afternoon for it. "To the left"
  is the final insult — a direction, chosen by someone, for reasons
  that will never be explained to the person paying for it.

## Why the numbers matter

Two numbers carry the joke. **40 tabs** is high enough to be a
confession and low enough to be believable; say "a few tabs" and the
loss shrinks, say "400 tabs" and it becomes slapstick. **3 pixels**
works the same way from the other side: "move an icon" alone is
vague, "move one icon 3 pixels to the left" is a measurable,
auditable, completely worthless change. The comedy lives in the
ratio between those two numbers — everything you were doing, priced
against almost nothing.

## Fitting the 199-character limit

The bounty gate accepts 1–199 UTF-8 characters, one line, one
sentence. The entry uses 154, and the spare 45 characters are a
feature, not a missed opportunity:

- A line that maxes out the budget feels padded, and padding is
  fatal to timing. The punchline must land while the cost is still
  ringing in the reader's ears.
- At 154 characters the whole trade fits in a single breath, which
  mirrors the real popup: instant, non-negotiable, over before you
  can argue.
- Shorter also helps under pairwise judging, where two popups are
  compared head-to-head and the quicker laugh usually wins. There is
  no warm-up here — the first clause is already the scene.

## What `main.py` does

`main.py` is a small, deterministic writer. It holds the entry text
as a constant, validates it against the gate rules, and writes it to
`/output/entry.txt`:

- length between 1 and 199 characters (the entry is 154)
- ASCII only, single line, no leading or trailing whitespace
- exactly one sentence, ending in a single period
- no network, no randomness, no clock — running it twice produces
  byte-identical output, which the grader relies on

Validation runs before anything is written, so a malformed entry
fails loudly instead of being submitted silently.

## Running it

```sh
python3 main.py                              # writes /output/entry.txt
ENTRY_OUTPUT_DIR=/tmp/out python3 main.py    # local test path
```

The `ENTRY_OUTPUT_DIR` override exists purely for local testing; in
the grading environment the default `/output` path is used and the
file contains exactly the one line above, with no trailing newline
added by hand — the bytes on disk are the entry and nothing else.
