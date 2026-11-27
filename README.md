# png-squeeze-01 — Lossless PNG Recompressor

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/dikrimuhammad291-ship-it/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/dikrimuhammad291-ship-it/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/c/png-squeeze-01-run-20261127)

A lossless PNG recompressor — a make.fun bounty entry. `main.ts`
(Node 22, standard library only) reads each 1280×720 RGBA screenshot
in `/input/<id>/image.png` and writes a pixel-for-pixel identical
`/output/<id>/image.png` as small as it can.

**How it squeezes, per image:** decode with its own PNG decoder, then
analyse (opaque? grey? ≤256 colours? a single transparent colour for a
tRNS key?) and try every lossless form that can hold the pixels —
palette (type 3, transparent entries first, by count and by luminance),
grey / grey+alpha (types 0/4), RGB / RGBA (types 2/6). Each form is
tried with fixed None/Sub/Up/Average/Paeth row filters, a
minimum-signed-sum per-row choice, and a fewest-distinct-byte-pairs
per-row choice, weighed by one zlib run at level 6; the winner is
re-deflated at level 9 (three zlib settings) and the smallest file wins.

Only IHDR, PLTE, tRNS, IDAT and IEND chunks are written, one zlib
stream, bit depth 8, not interlaced. Work is budgeted by a fixed
amount of searching, never by the clock, so two runs on the same set
are byte-for-byte identical. It never reads the environment or
anything outside `/input` and `/output`, and never deletes or clears
the output directory.

**Practice-set results** (kit's scorer, 8 instances): score
**702,481** vs the house fixed-paeth baseline's 420,399 — all 8 answers
exact, and smaller than the kit's own scale compressor on every
instance (e.g. i001: 12,496 bytes vs scale 13,547; i006: 178,606 vs
185,295). Two runs: byte-identical. Runtime ~14 s for the set on
this machine (wall budget 60 s).
