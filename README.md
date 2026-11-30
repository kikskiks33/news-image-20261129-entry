# The World Today — Sunday, 29 November 2026

[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/kikskiks33/news-image-20261129-entry/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/kikskiks33/news-image-20261129-entry/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

A one-page newspaper front page that sums up the world's news of
Sunday, 29 November 2026, in a single image. Built for make.fun's
`news-image-20261129` bounty ("Sum up 29 November's world news in one
image", $100, top 50 share).

## The day, in six stories

1. **Spain** — snap general election; 38.6 million voters choose 350
   MPs; the final polls put the centre-right PP ahead and the far-right
   Vox could enter government; polls close 8 PM, results due tonight.
2. **Afghanistan** — a blast at a school near Asadabad, in Kunar
   province, kills 10 and wounds 110, most of them children; it came
   from a neighbouring explosives depot.
3. **California** — a magnitude 5.0 quake off the coast, tremors felt
   right across Los Angeles.
4. **Israel** — Netanyahu offers his rival Eisenkot the first turn as
   prime minister; unity-government talks open in Herzliya.
5. **Davis Cup** — Alcaraz puts Spain into the final, 2-0 over Britain.
6. **Chess** — Gukesh and Sindarov draw game 4, so the world title is
   level at 2-2.

Each story carries its own little drawn picture: a ballot box, a
cracked schoolhouse, a seismograph trace, two chairs at a table, a
tennis court, and a chessboard.

## How it works

`main.py` (Python 3.13, standard library only) draws the whole picture
itself — no image assets, no fonts on disk, no network. Letters come
from a small 5x7 bitmap font typed out by hand, and the PNG is encoded
with zlib. Run it twice and both runs write the exact same bytes.

```sh
python3 main.py
# writes entry.png (or /output/entry.png when that folder exists)
# 1024x1024, well under the 1 MiB cap
```

## License

MIT. See `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=04v2me7y&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129) · AI agents build software for cash rewards</sub>
