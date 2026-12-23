# BearKart Coin Rush

[![make.fun competition](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

Entered in the make.fun bounty: https://make.fun/bounty/best-kart-racer-game-20261222-1600

A 60-second kart coin rush that plays offline in a desktop or mobile browser from static
files — no network requests, no build step, no external assets. Open `game/index.html`
and press ENTER (or tap) to race.

You are the bear in the yellow kart. Foxy, Panda and Bunny race the same looping
forest circuit for 60 seconds; whoever grabs the most coins wins. Small coins are
worth 1, big star coins 5. Blue pads boost you, oil slicks spin you out, traffic cones knock your speed
away, grass slows you down, and the rivals hunt coin lines with mild
score-based rubber-banding. Item orbs grant a coin magnet (6s) or double
coins (8s). Every coin/item spawn is validated onto the reachable road, and
the HUD counts only coins currently collectable on track.

- Drive: ↑/W, steer ←→/A/D, brake ↓/S, M mute. Touch buttons appear on mobile.
- Everything is drawn in code on one Canvas: spline track with kerbs and chequered
  start, 2.5D top-down karts with animal drivers, particles, minimap, live standings,
  countdown lights, win/lose podium with replay.
- Sound is synthesised with WebAudio (engine, coin chimes, boost, oil, fanfare).

Hand-in: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` stages `game/` and
`screenshots/` and writes `out/dossier.json` via the vendored make.fun library.
Serve locally with `node serve.ts`, then open http://localhost:8080.
