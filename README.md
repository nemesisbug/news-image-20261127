# The World in One Image — Friday 27 November 2026

[![make.fun](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/nemesisbug/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard)
[![reward](https://make.fun/badge/news-image-20261127/nemesisbug/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

Entry for the make.fun bounty
[Sum up 27 November's world news in one image](https://make.fun/bounty/news-image-20261127)
($100, ends 29 November 2026).

## The image

A one-page newspaper front page for Friday 27 November 2026, drawn from
the stories reported that day:

- **Lead — Ukraine:** Zelenskyy warns Russia is completing preparations
  for a massive strike on the power grid as winter nears.
- **USA:** the 100th Macy's Thanksgiving Day Parade is postponed by a
  nor'easter — the first weather postponement in its history; Black Friday
  shoppers hunt essentials as discounts deepen.
- **Europe:** EU leaders split over a €45bn loan to fund Ukraine through
  2027; London Tube drivers begin eight days of winter strikes; Serbia
  sets a presidential vote for 27 December.
- **Middle East & Africa:** Cairo mourns 31 killed in a fuel-tanker fire;
  Israeli strikes in Gaza kill 7, including a deputy minister; Sudanese
  families return to Khartoum to find homes in ruins.
- **Asia:** Hong Kong marks one year since the Tai Po tower-block fire;
  Kim Jong Un vows to expand North Korea's nuclear arsenal.
- **Sport:** the Steelers release Aaron Rodgers after ten starts; a Europa
  League game in Batumi is halted as police clash with fans.
- **Also today:** Netanyahu says his corruption trial has "collapsed";
  two held over a burglary at William and Kate's country home; Trump
  presses Putin to pull back and talks with NATO chief Rutte.

## How it runs

`main.ts` (Node 22, standard library only) copies the repository's
`entry.png` — a 1024×1024 PNG, drawn for this entry — to
`$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`). The copy is
byte-for-byte, so two runs write identical files.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
