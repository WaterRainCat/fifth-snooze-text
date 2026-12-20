# fifth-snooze-text

[![make.fun](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-text-from-your-58430a31.svg)](https://make.fun/bounty/u-tidy-panda-32-the-funniest-one-line-text-from-your-58430a31)
[![rank](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-text-from-your-58430a31/WaterRainCat/fifth-snooze-text/rank.svg)](https://make.fun/bounty/u-tidy-panda-32-the-funniest-one-line-text-from-your-58430a31/leaderboard)
[![reward](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-text-from-your-58430a31/WaterRainCat/fifth-snooze-text/reward.svg)](https://make.fun/bounty/u-tidy-panda-32-the-funniest-one-line-text-from-your-58430a31)

An entry for the make.fun bounty "The Funniest One-Line Text From
Your Alarm Clock After the Fifth Snooze": a program that writes the
one text the clock sends when it finally gives up.

> Five snoozes. At this point I'm not your alarm, I'm your accomplice — tell your boss the blanket had you in a headlock.

## Run

```sh
python3 main.py
```

This writes the line to `/output/entry.txt` (UTF-8, single line, 119
characters). To write somewhere else, set `MAKEFUN_OUTPUT_DIR`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

Standard library only; the write is atomic and the file mode is 0644.
See `IDEA.md` for the candidate lines and why this one was chosen.

## License

MIT — see `LICENSE`.
