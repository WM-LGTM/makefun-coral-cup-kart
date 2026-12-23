[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/WM-LGTM/makefun-coral-cup-kart/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/WM-LGTM/makefun-coral-cup-kart/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

# Coral Cup Kart — Neon Reef Grand Prix

An original top-down kart racer built for the make.fun bounty
"Make the best kart racer game"
(https://make.fun/bounty/best-kart-racer-game-20261222-1600).

Race 7 rival karts (Mango, Pico, Sable, Juno, Taffy, Orca, Basil) over
3 laps of a reef-island circuit. Grab `?` item crates for a Starfruit
Turbo, a Bubble Shield or an Ink Slick, hit the cyan boost pads, drift
the hairpins, and cross the chequered finish first.

## Play

Open `game/index.html` in a desktop browser — fully offline, no build
step, no network requests. Or serve it: `node serve.ts`.

- Drive: WASD / arrow keys
- Drift: hold SHIFT in corners
- Use item: SPACE or click

## Entry hand-in

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to `/output` and writes `/output/dossier.json` with the
vendored `vendor/makefun-game.ts`, exactly as the kit starter does.
Locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.

All art, names and sounds are original and generated in code
(canvas drawing + WebAudio synth); there are no external assets.
