## Abbreviations

- `hb` — highest bid
- `la` — lowest ask
- `COIN1/COIN2` — a bot’s trade pair
- `ld` — ladder module order type

## Ladder orders

Ladder orders are intended to realize trading grid strategy, where the bot places many orders to buy and sell tokens with prices starting from the spread:

When closest to spread ladder order is filled, a bot adds the same order to the opposite side. For example, if someone takes 0.105 100 ladder sell-order:

`filledSellOrderPrices = {}`

**Order's cycle**
1. Sell order at Index is filled
2. `If (Index > maxFilledSellOrderIndex + 1)`
    1. It’s not filled, but does not exist by some other reason
    2. Mark it as missed, re-create it
3. Else it’s filled
    1. Save `maxFilledSellOrderIndex`, `filledSellOrderPrices[Index]`
    2. Remove filled order from db
    3. Cancel and remove from db buy order with Index: `mm_ladderCount – 1 – maxFilledSellOrderIndex`

`If (maxFilledSellOrderIndex) Shift Indexes`
1. Each sell order: index – 1
2. Each buy order: index + 1

Calculate first buy order price:

1. Actually, set `mm_ladderMidPrice`
2. `If (maxFilledSellOrderIndex && maxFilledBuyOrderIndex)`
    1. As price of delta
3. `Else if (maxFilledSellOrderIndex)`
    1. As maxFilledSellOrderPrice
4. `Else if (maxFilledBuyOrderIndex)`
    1. As maxFilledBuyOrderPrice

## Purpose

Ladder orders offers:
- Make order book rich
- Gives a profit, as a bot sells higher than is buys, or buys lower than it sells

## Enable & disable ladder module

Command to enable ladder module has parameters:

`/start ld {AMOUNT} {COIN} {COUNT} {STEP%} [mid {MIDPRICE} COIN2]` <br/>
- `AMOUNT` — order value in `COIN`. `Amount` will be with random factor 2%. It’s a float number with precision depending on exchange. `AMOUNT` can be in `COIN1` or `COIN2`
- `COUNT` — number of orders each side, buy and sell
- `STEP%` — how much consequent orders will differ by price
- `Price` is a float number with precision depending on exchange
- `[mid {MIDPRICE} COIN2]` — optional middle price setting. If not set, midprice will be `(hb + la) / 2`

The command asks for a confirmation before run.

_Example_

`/enable ld 100 USDT 30 1%`

To disable ladder module:
- `/disable ladder`
This command stops the module, but keeps ld-type orders open
To close open ld orders, admin runs `/clear cl` command



