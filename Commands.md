So far we have a list of the following commands:

## `/BALANCES`
Shows your holdings on the exchange.  <br />
The list includes only non-empty balances, and estimates in USD and BTC.

Next `/balances` requests will also show changes relative to previous data. The bot analyzes buys and sells on pair of the config-file, but it may be wrong, as it uses only balances, but not trades history.

The command uses the exchange you set in the exchange field of the config. It is necessary to set up API keys as well.

_Format_

`/balances`

_Example_

`/balances`

Resfinex balances: <br />
`9 201.27923727 ADM (3 700.36923727 available & 5 500.91 frozen)` <br />
`0.05603766 RES` <br />
`97.02754082 USDT (63.22883482 available & 33.798706 frozen)` <br />
`Total holdings ~ 209.69 USD or 0.00784110 BTC` <br />

Changes: <br />
`ADM: +117.31` <br />
`USDT: −1.45405745` <br />
`Total holdings +4.04 USD or +0.00017664 BTC` <br />
`I've bought 117.31 ADM at 0.012395 USDT price.`

## `/ORDERS`
Show open orders on a trade pair. <br />
The bot shows total open orders on exchange for a trade pair, and order number by type in internal storage. Total orders on a trade pair in storage may differ from real orders number on exchange: you’ve placed orders aside from the bot; API didn’t close an order, but reported as closed. It is a reference only. This difference the bot shows as Unknown orders.

Next `/orders` requests will also show changes relative to previous data. <br />

Order types:

- Market making—orders placed by market-making module. Amount is close to 0 usually, because they fit each other.
- Dynamic order book—orders placed in the order book. See `/enable ob`.
- Tradebot—trading for profit orders. Not working, use Zenbot instead.
- Liquidity—support for liquidity and spread. See `/enable liq`.
- Price watching—orders to control token price. See `/enable pw`.
- Manual orders—orders you’ve placed with `/buy`, `/sell`, `/fill`, `/make price` commands.
- Total—total orders in the bot’s storage.
The bot will show Unknown orders additionally — orders, which are not in the bot’s storage. You may have placed these orders on the exchange website. But if the number of Unknown orders constantly increases, they appear due to API errors. This will freeze balances and the bot will
stop placing orders. To prevent API errors from interrupting, configure the `clearAllOrdersInterval` parameter in the config file.

The command uses the exchange you set in the exchange field of the config. It is necessary to set up API keys as well.

_Format_

`/orders [trade pair]`

If you omit a trading pair, a bot will use pair from the config-file.

_Example_

`/orders adm/usdt`

Atomars open orders for `ADM/USDT` pair: 61 (−27).

Orders in my database: <br />
`Market making: 0,` <br />
`Dynamic order book: 6 (+1),` <br />
`Tradebot: 0,` <br />
`Liquidity: 7 (+1),` <br />
`Price watching: 0,` <br />
`Manual orders: 48,` <br />
`Total — 61 (+2).`

`Orders which are not in my database (Unknown orders): 0 (−29).`


## `/STATS`
Shows stats on a trading pair. <br />
Information includes general trading statistics for a day, and market-making stats for a day, a month, and for all the time.

`/stats` command uses the exchange you set in the exchange field of the config. It might be necessary to set up API keys as well.

_Format_

`/stats [trading pair]`

If you omit trading pair, a bot will use pair from the config-file.

_Example_

`/stats adm/usdt`

`Resfinex 24h stats for ADM/USDT pair:` <br />
`Vol: 68 956.18 ADM & 690.848578 USDT.` <br />
`Low: 0.009470, high: 0.010455, delta: 0.000985 USDT (9.89%).` <br />
`Bid: 0.009557, ask: 0.009584, spread: 0.000027 USDT (0.28%).`

`Market making stats for ADM/USDT pair:` <br />
`24h: 742 orders with 68 277.88 ADM and 685.511816 USDT,`  <br />
`30d: 18018 orders with 2 012 408.19 ADM and 20 670.789837 USDT,`  <br />
`all time: 139591 orders with 96 741 870.44 ADM and 995 097.123482 USDT.`