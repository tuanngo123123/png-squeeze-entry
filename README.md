[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/tuanngo123123/png-squeeze-entry/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/tuanngo123123/png-squeeze-entry/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
# png-squeeze entry — make.fun

One Node 22 program (`main.ts`) that squeezes 1280×720 screenshots into the
smallest lossless PNG. It reads `/input/<id>/image.png` and writes
`/output/<id>/image.png` for the 8 instances, in about 15 seconds, fully
deterministically (two runs write byte-identical files).

## How it works

- **Own PNG codec** (Node built-ins only: `node:zlib`, `node:fs`, `node:path`):
  a decoder for every accepted colour type and filter, and an encoder that
  writes only `IHDR`, `PLTE`, `tRNS`, `IDAT`, `IEND` at bit depth 8.
- **Colour-type reduction**: palette (≤256 colours, transparent entries
  first so `tRNS` stays short, ordered by count or by luminance), grey,
  grey+alpha, RGB, RGBA — plus a single-value `tRNS` key when the image has
  exactly one fully transparent colour and every other pixel is opaque.
- **Per-row filter choice**: every form is screened with fixed filters
  (0–4), the minimum-sum heuristic, the fewest-distinct-pairs heuristic,
  and brute force (each row's five trials weighed by a real deflate of the
  trial after the 32 KiB written before it). The screen runs at zlib level
  6; the winner is re-deflated at level 9 under four settings
  (memLevel 8/9 × default/filtered strategy) and the smallest stream wins.
- **No network, no clock, no randomness**: the output is a pure function of
  the input bytes.

## Practice-set verification (kit `practice/input`, 27 Nov 2026)

| instance | output | house baseline (fixed-paeth) |
| --- | --- | --- |
| i001 | 12,496 | 25,099 |
| i002 | 51,852 | 59,994 |
| i003 | 106,644 | 107,297 |
| i004 | 105,605 | 159,860 |
| i005 | 16,552 | 30,157 |
| i006 | 178,606 | 203,550 |
| i007 | 60,890 | 78,176 |
| i008 | 24,897 | 44,018 |
| **total** | **557,542** | **708,151** |

- **150,609 bytes (21%) smaller than the house baseline.**
- Lossless: every output pixel (RGBA) matches the input exactly (checked
  with PIL). Format: strict check of chunks, CRCs, bit depth, colour types
  and the single-IDAT rule passes on all 8. Deterministic: two runs write
  byte-identical files. Runtime: ~15 s for all 8 (limit 60 s).

## Run locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=path/to/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.
