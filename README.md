# png-squeeze-01-run-20261127-v2

[![Event](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/fuziolee/png-squeeze-01-run-20261127-v2/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/fuziolee/png-squeeze-01-run-20261127-v2/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Lossless PNG recompressor for make.fun's [png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127) — squeeze screenshots into the smallest PNG.

## How it works

`main.ts` (Node 22, standard library only) reads each screenshot at
`/input/<id>/image.png` (1280×720 RGBA) and writes the smallest lossless PNG it
can to `/output/<id>/image.png`:

- **Colour-type reduction** — a palette (type 3) when the image has at most 256
  colours, tried in four orders (by count, by luminance, by first appearance,
  and a greedy nearest-colour chain through RGB space, transparent entries
  first); grey (type 0) or grey+alpha (type 4) when every pixel is grey; RGB
  (type 2) or RGBA (type 6) otherwise; a single transparent value is keyed by
  tRNS instead of an alpha channel when the image allows it.
- **Per-row filter screening** — every row unfiltered, one fixed filter, or each
  row its own: minimum-sum, fewest distinct byte pairs, or brute force (each of
  the five filters weighed by level-4 deflate after the 32 KiB written before
  the row).
- **Weighing** — every form × filter choice is compressed by zlib at level 6
  (plus its PLTE/tRNS chunk bytes); the smallest wins.
- **Final pass** — the winner is re-compressed at level 9 under three settings
  (default, Z_FILTERED, memLevel 9); the smallest stream is kept.

Deterministic (two runs write byte-identical files), no network, no clock, no
randomness. One bad image never sinks the set: a per-image failure falls back
to the input's own stored PNG.

## Practice-set score

| instance | theme | bytes | points |
|----------|-------|-------|--------|
| i001 | flat | 12,496 | 718.37 |
| i002 | rich | 51,852 | 705.54 |
| i003 | alpha | 106,644 | 674.38 |
| i004 | grey | 105,605 | 696.32 |
| i005 | flat | 16,553 | 742.22 |
| i006 | rich | 178,606 | 690.73 |
| i007 | alpha | 60,890 | 701.87 |
| i008 | grey | 24,897 | 714.16 |

**Total: 705,448** — house baseline fixed-paeth 1.0.0 scores 420,399 on the
same set. Runtime ~16 s per set (limit 60 s, 1 CPU).

## How to run

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Kit

- Event: https://make.fun/bounty/png-squeeze-01-run-20261127
- Kit: https://make.fun/c/png-squeeze-01-run-20261127/kit
