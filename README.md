# BearKart Coin Rush

[![make.fun competition](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

Entered in the make.fun bounty: https://make.fun/bounty/best-kart-racer-game-20261222-1600

A top-down kart racer with two modes that plays offline in a desktop or mobile browser from
static files — no network requests, no build step, no external assets. Open `game/index.html`,
then tap/click a mode (or press **1** = Grand Prix, **2** = Coin Rush, ENTER = repeat last mode).

You are the bear in the yellow kart. Foxy, Panda and Bunny race the same looping forest circuit.

- **Grand Prix** — a 3-lap race from a staggered grid with lap counter, position, live standings,
  final-lap call, chequered finish line and a race-result table (finish times). Coins are a turbo
  boost here, so a clean line plus coin pickups wins races. The rivals get mild rubber-banding.
- **Coin Rush** — 60 seconds, most coins wins. Small coins are worth 1, big star coins 5; item orbs
  give a coin magnet (6 s) or double coins (8 s).
- Both modes: blue pads boost, oil slicks spin you out, traffic cones knock your speed away, grass
  slows you down. Every coin/item spawn is validated onto the reachable road.

- Drive: ↑/W, steer ←→/A/D, brake ↓/S, M or the 🔊 button mutes, Esc returns to the title. On touch
  screens the four on-screen buttons work with a sliding thumb (slide from ◀ to ▶ without lifting).
- Layout adapts from 360 px phones (portrait and landscape) to desktop; the minimap shows on desktop only.
- Everything is drawn in code on one Canvas: spline track with kerbs and chequered start, 2.5D
  top-down karts with animal drivers, particles, minimap, countdown lights, confetti podium.
- Sound is synthesised with WebAudio (engine, coin chimes, boost, oil, fanfare).

Difficulty was tuned with a headless simulator that plays the real `update()` loop with four bot
skill levels over many seeded runs (the simulator is not shipped). Measured on the final build, 20 runs per bot:
Grand Prix win rate — expert bot ~100%, good ~95%, average ~45%, sloppy 0% (a 3-lap race takes
about 65 s for an expert). Coin Rush — expert 100%, good ~75%, average ~15%, sloppy 0%. These are scripted
bots, not human playtests; real players have not been measured.

Screenshots are real: `?mode=race|rush&shot=play|lap|cone|final|coins|boost|chase` plays the unmodified
game loop from the start line with a simple autopilot and freezes at the first real event of that kind.
The title-screen shot is simply the title screen. Nothing is placed by hand.

Hand-in: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` stages `game/` and
`screenshots/` and writes `out/dossier.json` via the vendored make.fun library.
Serve locally with `node serve.ts`, then open http://localhost:8080.
