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

## `/RATES`
Shows market price for a coin <br />
The bot gets rates from infoService and from an exchange. Rates from an exchange also includes bid, ask and spread.

InfoService is an [ADAMANT currency rates provider](https://github.com/Adamant-im/adamant-currencyinfo-services), which fetches and stores rates form MOEX, Coinmarketcap, CryptoCompare and Coingecko. Default is https://info.adamant.im. If it doesn't store a coin you need, run your own infoService and specify it in the infoservice field of the config file, or [ask us](https://marketmaking.app/contact/) to add it to a default one.

`/rates` command uses exchange you set in the exchange field of the config. It might be necessary to set up API keys as well.

_Format_

`/rates [coin or pair]`

If you pass a pair, the bot shows rates from an exchange also.

_Example_

`/rates adm/usdt`

`Global market rates for ADM:` <br />
`ADM/USD: 0.01162218, ADM/RUB: 0.86203452, ADM/EUR: 0.00952751, ADM/CNY: 0.07569276, ADM/JPY: 1.18330227, ADM/BTC: 4.6e-7, ADM/ETH: 0.00001853.`

`Bit-Z rates for ADM/USDT pair:`<br />
`Bid: 0.0102, ask: 0.0110, spread: 0.0008 USDT (7.27%).`

## `/CALC`
Calculates value of one coin in another. <br />
Uses market data from InfoService and from exchange.

InfoService is an [ADAMANT currency rates provider](https://github.com/Adamant-im/adamant-currencyinfo-services), which fetches and stores rates form MOEX, Coinmarketcap, CryptoCompare and Coingecko. Default is https://info.adamant.im. If it doesn't store a coin you need, run your own infoService and specify it in the infoservice field of the config file, or [ask us](https://marketmaking.app/contact/) to add it to a default one.

The command uses an exchange you set in the exchange field of the config. It might be necessary to set up API keys as well.

_Format_

`/calc [amount] [coin-1] in [coin-2]`

_Example_

`/calc 2.05 BTC in USDT`

`Global market value of 2.05 BTC equals 55 241.17488547 USDT.`

`Resfinex value of 2.05 BTC:` <br />
`Bid: 55 403.62800000 USDT, ask: 55 434.05000000 USDT.`

## `/START`
Starts the market-making. <br />
Before you start the market-making, set trading intervals with `/interval` and amounts with `/amount` commands. See current parameters with `/params` command.

On start, the bot will tell you which options are enabled, and which are not. You can enable and disable them with `/enable` and `/disable` commands.

Possible market-making strategies:

- Spread—trade in spread only. The bot places orders at prices between bid and ask, and fits them by itself. If a spread is below minimal, it notifies you, and stops market making until spread appers again. Using this strategy means lower risk of assets loss. A percent of buy-type orders set with `/buyPercent`.
- Orderbook—trade from the order book only. The bot buys and sells from the order book. Trading looks realistic, but risk of assets loss is higher. If liquidity is enabled with `/enable` liq, the bot can trade with itself, reducing the risks. I don’t recommend using this strategy if liquidity is disabled—the bot will buy high, sell low, enhance spread and loose assets.
- Optimal—default strategy. If liquidity is set, the bot will trade both in spread and from the order books. If liquidity is disabled, the bot uses Spread strategy.
The command starts market-making for exchange and pair of the config. It is necessary to set up API keys as well.

_Format_

`/start mm [strategy]`

If you omit a strategy, the bot chooses Optimal.

`/start mm optimal`

Starting market making & order book building & liquidity and spread maintenance with optimal policy for `ADM/USDT` pair. Price watching is disabled—type `/enable` pw to enable.

## `/STOP`
Stops (pauses) market-making.

The bot leaves all active orders as is. To cancel them, use `/clear` command.

_Format_

`/stop mm`

_Example_

`/stop mm`

Market making, order book building, liquidity and spread maintenance, price watching for `ADM/USDT` pair are disabled now.

## `/AMOUNT`

Sets token amounts for placing market-making orders. <br />
Set a minimum and a maximum amounts the bot will place in one order of type mm and ob. See `/start mm` and `/enable ob` commands.

By increasing this value, you will increase the trading volume and the volume of orders in the order books. The higher this value, the more assets the bot needs on its balances. See also `/interval`.

The command sets amounts for exchange and pair of the config.

_Format_

`/amount [min-max]`

_Example_

`/amount 1-250`

Set to make market with amounts from 1 to 250 ADM for `ADM/USDT` pair.

## `/INTERVAL`
Sets time range (a minimum and a maximum time) between market-making orders. </br>

By decreasing this value, you will increase the trading volume—market-making orders will be placed more often. See also `/amount`.

The command sets intervals for exchange and pair of the config.

_Format_

`/interval [min-max] [unit]`

Time unit can be sec (default), min, hour.

_Example_

`/interval 3-210 sec`

Set to make market in intervals from 3 to 210 sec for `ADM/USDT` pair.

## `/BUYPERCENT`
Sets a percent of buy and sell market-making orders.<br />
By increasing this value, you will increase the number of token purchases and decrease the number of sales.

For ob-orders, a higher value means more of sell-orders in the order book, and a less of buy-orders. See `/enable` ob.

The command sets value for exchange and pair of the config.

_Format_

`/buyPercent [percent]`

_Example_

`/buyPercent 65`

Set to make market with 65% of buy orders for `ADM/USDT` pair. Order book building is set to 35% of buy orders.