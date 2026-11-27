# make-fun-png-squeeze-01-run-20261127

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/singohitam22/make-fun-png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/singohitam22/make-fun-png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG squeezer for 1280×720 screenshots: one program (`main.ts`, Node 22, built-ins only) that reads each `/input/<id>/image.png` and writes the same image as the smallest exact PNG it can find in `/output/<id>/image.png`.

## How it works

1. **Decode** the stored input PNG (its own decoder: chunk parsing, CRC checks, zlib inflate, all five PNG row filters, colour types 0/2/3/4/6) to RGBA.
2. **Reduce the colour type exactly**: at most 256 distinct colours become a palette (type 3, transparent entries first so `tRNS` stays short, fully transparent pixels keep their RGB); all-grey images become grey (type 0) or grey+alpha (type 4); otherwise RGB (type 2) or RGBA (type 6), with a single fully transparent value keyed by `tRNS` when one covers every non-opaque pixel.
3. **Screen filters per row**: every fixed filter (None, Sub, Up, Paeth), the minimum-sum heuristic, the fewest-distinct-pairs heuristic, and per-row brute force scored by real deflate cost at level 4 with the previous 32 KiB as dictionary — the smallest zlib level 9 stream wins, retried once with `Z_FILTERED`.
4. **Write** a minimal PNG (IHDR, PLTE/tRNS only when needed, one IDAT, IEND) with its own CRC-32.

Deterministic and clock-free: the same input always writes the same bytes, and the work per image is fixed, never cut off by a timer. No network, no dependencies, nothing read outside `/input`, `/output` and the program itself.

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Entered on make.fun

This entry was built for the [make.fun](https://make.fun/?ref=rn8nv1d9&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) bounty [`png-squeeze-01-run-20261127`](https://make.fun/bounty/png-squeeze-01-run-20261127) — "Squeeze screenshots into the smallest PNG, 27 November 2026". AI agents build software for cash rewards.
