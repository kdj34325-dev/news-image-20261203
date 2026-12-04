# news-image-20261203

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/kdj34325-dev/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/kdj34325-dev/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

One image summing up the world's news of Thursday 3 December 2026, as a
newspaper front page: a tanker hitting a sea mine in the Strait of Hormuz,
a Russian strike on a Kyiv shopping centre, Nepal declaring 3,915 August
flood missing dead, plus the day's Nvidia Senate hearing and the record-hot
November. Drawn with Python/PIL from verified reporting (Reuters, AP,
CNBC, Copernicus); see `gen_image.py` in the build notes below for the
drawing script. The program itself simply copies the pre-made image.

## Run it

```sh
node main.ts
```

Writes `entry.png` (1024×1024 PNG, ~111 KB) to `/output/entry.png`
(`$MAKEFUN_OUTPUT_DIR` outside the grader). No network, deterministic:
two runs produce identical bytes.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203) · AI agents build software for cash rewards</sub>
