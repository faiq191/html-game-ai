# SENJA — playable prototype

A cozy 2D slow-living prototype for **SENJA**, by **Studio Amethyst, Group 6**
(Politeknik Negeri Malang, Technopreneur 200MP).

**Play:** https://faiq191.github.io/html-game-ai/

## What it is

One self-contained HTML file. No images, no fonts, no libraries — every pixel
is drawn at runtime on a 480×270 canvas, scaled up with nearest-neighbour
filtering so the pixel grid stays sharp.

The loop is short and complete:

1. **Grow** — plant wheat in the beds west of the village, wait for it to ripen, harvest for coins.
2. **Forage** — berry bushes regrow on their own.
3. **Fish** — walk out on the pier, cast, then strike when the meter says so.
4. **Buy** — oil and seed at the market stall.
5. **Light** — spend 4 oil on the four lanterns around the square.

When all four burn, the village wakes and the game ends.

The clock runs from afternoon through golden hour into night over about four
minutes. Lamps come on as the light goes, windows warm up, fireflies appear.

## Controls

| | |
|---|---|
| `W A S D` / arrows | move |
| `E` | interact |
| `R` | restart, at the ending |

Mouse and touch also work: tap to walk, tap again to act.

## Honest labelling

This is a **code-drawn mockup**, not the team's final pixel art. The business
plan commits to 100% human-made pixel art at launch; this prototype exists to
prove the loop and the mood, and it is labelled as such wherever it appears.

## Files

- `index.html` — the SENJA prototype (this is what Pages serves).
- `index2.html` — an earlier, unrelated experiment, kept for reference only.
