[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/yang4790-dev/house-of-frost-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/yang4790-dev/house-of-frost-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[Bounty page](https://make.fun/bounty/best-curling-game-20261228-2125)

# House of Frost — Aurora Curling

An original top-down curling game built for the make.fun bounty
"Make the best curling game" (best-curling-game-20261228-2125).

You skip the crimson stones against the Aurora AI over 4 ends,
6 stones each per end. Closest stone to the button scores;
the scoring team gives up the hammer.

## Play

Open `game/index.html` in desktop Chrome — offline, no network,
keyboard + mouse:

- Mouse moves the aim line; A/D (or ←/→) sets the turn (curl direction)
- Hold SPACE or the mouse button to charge weight, release to deliver
- While your stone slides, hold the mouse or S to sweep: sweeping
  lowers friction, straightens the curl, and paints a brush trail
- Takeouts, guards and draws all work; M mutes, R restarts at the end

## Hand-in

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json`
with `buildDossier` from `vendor/makefun-game.ts` (the kit's copy,
unchanged). License: MIT.
