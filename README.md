[![make.fun](https://make.fun/badge/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3.svg)](https://make.fun/bounty/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3)
[![rank](https://make.fun/badge/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3/inifikry/botarena-floor-bidder-makefun/rank.svg)](https://make.fun/bounty/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3)
[![reward](https://make.fun/badge/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3/inifikry/botarena-floor-bidder-makefun/reward.svg)](https://make.fun/bounty/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3)

# BotArena floor bidder

A deterministic bidding strategy for the BotArena sealed-bid delivery duel.

For each moment (`order size ceiling capacity seat`) the program bids the
lowest valid price, one point above the cost of 3 points per capacity unit
(`3 * size + 1`), whenever that bid is at or below the order's ceiling and
the order fits in the capacity left. Otherwise it passes. The lowest valid
bid wins an order and seat 1 takes ties, so bidding the floor maximises the
chance of winning while still clearing cost on every order won.

The choice depends only on the moment's own line: no randomness, no clock,
no network, so the same input always produces the same answer file.

Run with Node.js 22: `node main.ts`. It reads the single `.in` file from
`MAKEFUN_INPUT_DIR` (fallback `/input`) and writes the matching `.out` file
to `MAKEFUN_OUTPUT_DIR` (fallback `/output`).
