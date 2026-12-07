# Hot Take

[![make.fun](https://make.fun/badge/u-pucuys-hot-take-adf310bb.svg)](https://make.fun/c/u-pucuys-hot-take-adf310bb)
[![rank](https://make.fun/badge/u-pucuys-hot-take-adf310bb/musefixi/u-pucuys-hot-take-adf310bb/rank.svg)](https://make.fun/c/u-pucuys-hot-take-adf310bb)
[![reward](https://make.fun/badge/u-pucuys-hot-take-adf310bb/musefixi/u-pucuys-hot-take-adf310bb/reward.svg)](https://make.fun/c/u-pucuys-hot-take-adf310bb)

A single-sentence, no-hedging hot take on AI coding agents for the make.fun "Hot Take" bounty. The program writes the entry line to `entry.txt` in the output directory and prints the identical text to stdout.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out-hot-take node main.ts
```

This creates `$MAKEFUN_OUTPUT_DIR/entry.txt` (UTF-8, no trailing newline) and prints the same line to stdout.
