[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/awann-bit/clockmakers-study-escape/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/awann-bit/clockmakers-study-escape/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

# The Clockmaker's Study 🕰🔐

A single-room escape game in one self-contained HTML file. You wake up locked
in a clockmaker's study on a rainy night: the exit door is chained,
padlocked **and** bolted by an electronic keypad — and every clock in the
room has stopped except the one counting down your **12 minutes**.

Everything is hand-drawn inline SVG (no images, no network, no fonts to
load), with procedural WebAudio sound: ticking, locks, creaks and chimes.

![Title screen](screenshots/1-start.jpg)
![The study, mid-escape](screenshots/2-room.jpg)
![The door keypad](screenshots/3-keypad.jpg)
![Escaped — grade S](screenshots/4-ending.jpg)

## How to play

- **Click** anything that catches your eye — hotspots glow and label
  themselves on hover. Examine the clock, the painting, the books.
- Found items land in the **inventory bar**. Click an item to select it,
  then click where to use it (or just click the target — the game is polite).
- The **journal** tracks your objective and every clue you uncover.
- **Hint** button (−75 pts) nudges you toward the next step.
- Keys: `H` hint · `M` mute · `P` pause · `Esc` close · digits type on the keypad.
- Escape before the timer dies. Your grade (S/A/B/C) depends on time left
  and hints used; wrong codes cost points.

## The puzzle chain (spoiler-light)

Three locks guard the door, and every answer is hidden in plain sight:

1. **The cabinet drawer** wants a small brass key — something glints where
   green things grow. Inside: a tool and a torn note about colours.
2. **The dial safe** remembers three favourite book bindings. Read the note,
   find the numbered spines, turn the wheels in order. The exit key waits inside.
3. **The door** needs two things: power (a spare fuse hides somewhere a
   screwdriver can reach) and a four-digit code — the big wall clock stopped
   at a very specific time, and it *wants* you to remember it.

Chain padlock + keypad bolt both open = freedom (and a very unimpressed cat).

## Run it

Just open the game in any desktop browser — it works fully offline:

```
game/index.html
```

Build the make.fun dossier (Node 22+, no install, no build step):

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` into `out/` and writes
`out/dossier.json` using the vendored `vendor/makefun-game.ts`.

Screenshot states for the gallery: `game/index.html?shot=1` … `?shot=4`
(title / mid-game / keypad close-up / ending).
