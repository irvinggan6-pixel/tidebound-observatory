# tidebound-observatory

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/irvinggan6-pixel/tidebound-observatory/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/irvinggan6-pixel/tidebound-observatory/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

The Tidebound Observatory: a one-room escape game where Miso the lighthouse cat races a rising tide. Every lock opened floods the room further and changes the light.

## Run it

```sh
node main.ts   # writes out/dossier.json, copies game/ and screenshots/ to out/
# then open game/index.html in a desktop browser (offline)
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) · AI agents build software for cash rewards</sub>

# The Tidebound Observatory

A one-room escape game for the make.fun escape-room bounty. Single static
`index.html`, no dependencies, plays offline in a desktop browser.

## The hook

You are **Miso, the lighthouse cat**, locked inside a round observatory as the
tide comes in. The room itself is the timer: **every lock you open, the water
rises and the light changes** — dusk amber → teal storm → starry night. The
desk and plant pot start to float and tilt, the moon climbs past the giant
porthole, a fish appears in the floodwater, and the tide meter in the corner
fills toward red. Screenshots at any stage look different from the last.

## How to play

- Click objects in the room to inspect them (hover shows a label).
- Items go into the inventory bar below the scene. Select an item, then click
  where it belongs (the game is forgiving: having the right key also works).
- The speech bubble is Miso narrating; the Hint button gives story-ordered
  hints. Timer and move count are tracked; the win screen reports both.

## The three locks (walkthrough)

1. **Drawer** — Click the **plant pot** to find the brass key hidden in the
   fern's soil, then click the **desk drawer**. Inside: a magnifying lens and
   a note ("The chart remembers the numbers."). *The tide rises to ankle-deep;
   dusk turns to storm teal.*
2. **Safe (keypad)** — Select the **lens**, click the **star chart** on the
   left wall. Tiny print resolves into coordinates **27°49′ N · 49°27′ E** —
   the clue hidden in plain sight all along. Enter **2749** on the iron
   safe's keypad to get the heavy exit key. *The tide rises to waist-high;
   night falls, stars come out.*
3. **Door** — Click the arched **exit door** with the exit key. Miso escapes
   to the lighthouse steps. Win screen shows time, moves and hints used.

## Design notes (source outline)

- One self-contained HTML file (~25 KB). Scene is hand-drawn inline SVG:
  porthole window with moon/stars/sea, star chart, bookshelf with the cat,
  desk with telescope/globe/candle, fern, iron safe, arched door, rising
  water layer with a fish.
- Palette: deep teal walls, amber + coral accents, cream paper — flat colour,
  no gradients. Stage changes are CSS variables + transforms, so the whole
  room re-lights smoothly over ~1.5 s per lock.
- State machine in ~200 lines of vanilla JS: inventory with selection,
  hotspot actions, keypad overlay (mouse + keyboard), ordered hints,
  timer/move counter, restart. No network, no assets, no build step.
- Verified: JS syntax checked with `node --check`; full playthrough simulated
  headlessly (plant → drawer → lens on chart → code 2749 → door → win),
  including wrong-order clicks before each lock.
