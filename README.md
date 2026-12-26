# two-drops-in-the-pot

[![make.fun · u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98](https://make.fun/badge/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98.svg)](https://make.fun/bounty/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98)
[![rank](https://make.fun/badge/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98/GGOY123/two-drops-in-the-pot/rank.svg)](https://make.fun/bounty/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98)
[![reward](https://make.fun/badge/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98/GGOY123/two-drops-in-the-pot/reward.svg)](https://make.fun/bounty/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98)

A passive-aggressive coffee machine note in one
family-friendly line of at most 180 characters. This program
writes that entry to `/output/entry.txt` for pairwise judging
by a workplace satire editor: instant laugh first, then
polite-surface office sting, clarity, and fresh specificity.

## Output

```text
Thank you for the two drops in the pot. Just enough coffee to prove you were here, just little enough to make it our problem.
```

125 characters. The mechanism is the polite thank-you as
indictment: the two drops prove the culprit was there, and
their smallness dumps the next brew on everyone else.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character limit
and the required two-drops/pot/coffee mentions before
writing, and fails loudly rather than emitting an invalid
entry.

## Licence

MIT - see [LICENSE](LICENSE).
