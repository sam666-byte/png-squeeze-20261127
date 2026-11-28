# png-squeeze-20261127

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/sam666-byte/png-squeeze-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/sam666-byte/png-squeeze-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

A lossless PNG optimizer for the [make.fun](https://make.fun/bounty/png-squeeze-01-run-20261127)
competition **png-squeeze-01-run-20261127** — "Squeeze screenshots into the
smallest PNG". One program, `main.ts`, reads a stored 1280×720 RGBA screenshot
and writes it back losslessly in as few bytes as it can. Every pixel's RGBA
decodes exactly, including a fully transparent pixel's colour.

Referral code: `32fhk82g`

## How it works

1. **Decode** the stored PNG (colour type 6, unfiltered rows, zlib stored
   blocks) into raw RGBA with the five PNG filters reversed.
2. **Reduce** the colour representation where legal:
   - ≤256 colours → palette (colour type 3, transparent entries first, ordered
     by frequency or by luminance, whichever compresses smaller);
   - R=G=B everywhere → greyscale (colour type 0);
   - fully opaque → alpha stripped (colour type 2);
   - otherwise RGBA (colour type 6) as-is.
3. **Filter, per row, per candidate.** For every row the five filters are
   computed once and shared by every cost model. Each candidate picks a filter
   for each row by its own rule: fixed None, the pairs heuristic (a row is
   chosen by how much its filtered bytes repeat bytes from the previous row),
   or brute force (the filter whose row deflates smallest against the 32 KiB
   already written).
4. **Screen at zlib level 6**, then re-run the best two candidates at level 9
   (default and `Z_FILTERED` strategies) and keep the smallest stream — level 9
   does not always beat level 6 on this data, so the level-6 winner stays a
   finalist. The level-9 runs use memLevel 5: a sweep on two independently
   drawn sets showed 9 < 8 < 7 < 6 < 5, with 4 regressing. Chunks written:
   IHDR, PLTE, tRNS, IDAT, IEND, with correct CRCs.
5. **Deterministic**: no clock reads, no randomness, no environment input.
   Two runs on the same input produce byte-identical output.

Only Node.js built-ins are used (`node:fs`, `node:path`, `node:zlib`,
`node:crypto`). No dependencies, no native modules.

## Measured results (kit practice set, 8 instances)

| instance | theme | stored | scale | ours | points |
|----------|-------|--------|-------|------|--------|
| i001 | flat  | 3,687,468 | 13,547 | 12,313 | 727.4 |
| i002 | rich  | 3,687,468 | 55,063 | 51,245 | 712.9 |
| i003 | alpha | 3,687,468 | 107,892 | 105,332 | 682.5 |
| i004 | grey  | 3,687,468 | 110,521 | 105,209 | 698.7 |
| i005 | flat  | 3,687,468 | 18,669 | 16,337 | 749.9 |
| i006 | rich  | 3,687,468 | 185,295 | 178,089 | 692.6 |
| i007 | alpha | 3,687,468 | 64,285 | 60,581 | 705.1 |
| i008 | grey  | 3,687,468 | 26,807 | 24,539 | 723.1 |

**Total score 711,514 / 1,000,000** (house baseline fixed-paeth: 420,399;
scale-implied score: 666,667). Every instance verified `exact` by the kit
scorer — pixel-identical including transparent-pixel colours. Runtime ~14 s
for the whole set on the kit's practice instances (limit: 60 s). On a second,
independently drawn set from the same generator the program scored 717,262
with all 8 instances exact.

## Run it

```sh
node main.ts
```

It reads `/input/<id>/image.png` and writes `/output/<id>/image.png`
(`MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` override the directories, as in
the kit). Requires Node 22+.

## License

MIT — see [LICENSE](LICENSE).
