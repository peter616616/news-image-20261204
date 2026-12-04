# news-image-20261204

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/aetherdrifter/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard)
[![reward](https://make.fun/badge/news-image-20261204/aetherdrifter/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204)

One picture that sums up the world's news of **Friday, 4 December 2026**, entered in the [make.fun bounty of the same name](https://make.fun/bounty/news-image-20261204).

## The picture

A newspaper front page in a single square frame. The masthead names the day; below it, the lead story — Nvidia's chief telling the US Senate that computers carrying its AI chips were being smuggled to China — then four more stories from four other corners of the world: Russian strikes on a Kyiv shopping mall, India's women's-reservation bills, the UAE leaving the Sudan peace group, and the UN's famine warning for the Horn of Africa. An "Also today" strip at the foot carries the day's smaller headlines. Every event in the image was reported on 4 December 2026.

## The program

`main.ts` (Node 22, standard library only) copies `entry.png` into the output directory, after checking it against the gate: a real PNG, no more than 1 MiB, no more than 1024×1024 pixels. A plain copy, so two runs write identical bytes:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Files

- `main.ts` — the entry program.
- `entry.png` — the image, a 1024×1024 PNG.
- `LICENSE` — MIT.
