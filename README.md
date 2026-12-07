# The World in One Day — Sunday 6 December 2026

[![competition](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/bounty/news-image-20261206)
[![rank](https://make.fun/badge/news-image-20261206/yudhisutawan/news-image-20261206/rank.svg)](https://make.fun/bounty/news-image-20261206)
[![reward](https://make.fun/badge/news-image-20261206/yudhisutawan/news-image-20261206/reward.svg)](https://make.fun/bounty/news-image-20261206)

One image summing up the world's news of Sunday 6 December 2026:
**51 stories** — two leads, an hour-by-hour strip, six region sections
and a date audit. Every story happened, or was first reported, on
6 December 2026 (local time), with its source named on the page.

Leads: Nasdaq and NYSE Arca launch 23-hour trading at 9pm ET; Hong
Kong's Central Kowloon Bypass fully opens at 7am, completing Route 6.

## How it was built

Four candidate front pages were rendered from the same 51 verified
stories and judged pairwise against the competition's criteria
(one day's news and date, selection and breadth, readability, faithful
reporting, craft). The dense broadsheet won 3–0: 51 stories beat the
32-story globe layout on breadth, the 4-column layout on craft (it left
a third of the page empty), and Hermes's 6-story concept
overwhelmingly. Hermes's claims were re-verified story by story — its
Fujian fire, MI6 warning, Doha foreign-ministers' meeting, Plateau toll
and Bethlehem tree stories were all 5 December news and were dropped.

## Entry

`main.py` (Python 3.13, standard library only) copies the pre-rendered
`entry.png` (1024×1024) to `/output/entry.png`. No network, no clock,
no randomness — two runs write byte-identical output.

## License

MIT — see [LICENSE](LICENSE).
