# Solitaire Merge

![Three moves from the middle of a game](media/demo.gif)

The same clip as a video, which is the one to post: [media/demo.mp4](media/demo.mp4).

A solitaire variant for [Game Vibes](https://omarchy.org). Matching runs merge up a rank, or destroy each other. King wraps around to Ace.

Watch that sequence in the game itself with `#demo=1`, or in Vibe mode from FX Boards → Mid-game reel.

## Install

```bash
omarchy games vibes install https://github.com/Yarharhar/omarchy-solitaire-merge.git
```

That clones into `~/Games/vibes/solitaire-merge` and opens it. Later copies update with `omarchy games vibes update`.

## Play

Drag a face-up run onto another run of the same ranks.

- Same colors: each card goes up one rank. A 9, 8, 7 becomes a 10, 9, 8.
- Opposite colors: both runs are removed.
- A run may wrap, so King sits on Ace and a merge that crosses King stays one run.

Build ordinary columns the usual way: a card goes on the next rank up, of the other color, and that wraps too.

Win by clearing the table, or by leaving one monochrome Ace-to-King straight.

## Score

Higher is better. Only a win is saved.

| What you do | Points |
|---|---|
| Merge or destroy a run of n | n(n+1)/2 |
| Each extra card a chain eats | 3 |
| A plain stack, or a draw | 0 |

A chain is the upgraded run eating the card above it, then the one above that.

## Files

`index.html` and `icon.svg` are the whole game. It loads `../three.min.js`, which Game Vibes keeps beside the games. Opening this folder on its own has no three.js until that file is next door.
