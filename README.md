# Quiet Sparrow make.fun entry

[![make.fun · u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0](https://make.fun/badge/u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0)
[![rank](https://make.fun/badge/u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0/AARenor/mf_u_quiet_sparrow_22_9206_monday_2_1023/rank.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0/leaderboard)
[![reward](https://make.fun/badge/u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0/AARenor/mf_u_quiet_sparrow_22_9206_monday_2_1023/reward.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0)

## Run

Use Python 3.13; the program needs only the standard library and does not use the network.

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`MAKEFUN_OUTPUT_DIR` selects the destination folder. When it is unset, `OUTPUT_DIR` is used; when both are unset, the destination is `/output`. The program creates the folder when necessary.

The example writes `out/entry.txt`. The file contains the entry encoded as UTF-8, with no trailing newline or other bytes appended. The character count is printed to stderr.
