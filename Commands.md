## `/balances`

Shows your holdings on the exchange.

The list includes only non-empty balances, and estimates in USD and BTC.

Next `/balances` requests will also show changes relative to previous data. The bot analyzes buys and sells on pair of the config-file, but it may be wrong, as it uses only balances, but not trades history.

The command uses the exchange you set in the exchange field of the config. It is necessary to set up API keys as well.

### Format

`/balances`

### Example

```text
/balances

Azbit balances:
9 201.27923727 ADM (3 700.36923727 available & 5 500.91 frozen) 
0.05603766 RES 
97.02754082 USDT (63.22883482 available & 33.798706 frozen)
Total holdings ~ 209.69 USD or 0.00784110 BTC

Changes:
ADM: +117.31
USDT: −1.45405745
Total holdings +4.04 USD or +0.00017664 BTC
I've bought 117.31 ADM at 0.012395 USDT price.
```

## `/orders`

Show open orders on a trade pair.

The bot shows total open orders on exchange for a trade pair, and order number by type in internal storage. Total orders on a trade pair in storage may differ from real orders number on exchange: you’ve placed orders aside from the bot; API didn’t close an order, but reported as closed. It is a reference only. This difference the bot shows as Unknown orders.

Next `/orders` requests will also show changes relative to previous data.

Order types:

- Manual orders—orders you’ve placed with `/buy`, `/sell`, commands.
- Total—total orders in the bot’s storage.

The command uses the exchange you set in the exchange field of the config. It is necessary to set up API keys as well.

### Format

`/orders [trade pair]`

If you omit a trading pair, a bot will use pair from the config-file.

### Example

```cmd
/orders adm/usdt

Azbit open orders for ADM/USDT pair: 2 (+1).

Orders in my database:
Market making: 0,
Dynamic order book: 0,
Liquidity: 0,
Price watcher: 0,
Manual: 2 (+1) — 10.01000000 USDT buys & 0.00000000 ADM sells,
All types: 2 (+1) — 10.01000000 USDT buys & 0.00000000 ADM sells.

Orders which are not in my database (Unknown orders): 0.
```


## `/stats`
Shows stats on a trading pair.

Information includes general trading statistics for a day, and trading stats for a day, a month, and for all the time.

`/stats` command uses the exchange you set in the exchange field of the config. It might be necessary to set up API keys as well.

### Format

`/stats [trading pair]`

If you omit trading pair, a bot will use pair from the config-file.

### Example

```cmd
/stats adm/usdt

Azbit 24h stats for ADM/USDT pair:
Vol: 68 956.18 ADM & 690.848578 USDT.
Low: 0.009470, high: 0.010455, delta: 0.000985 USDT (9.89%).
Bid: 0.009557, ask: 0.009584, spread: 0.000027 USDT (0.28%).
```

## `/rates`

Shows market price for a coin

The bot gets rates from infoService and from an exchange. Rates from an exchange also includes bid, ask and spread.

InfoService is an [ADAMANT currency rates provider](https://github.com/Adamant-im/adamant-currencyinfo-services), which fetches and stores rates form MOEX, Coinmarketcap, CryptoCompare and Coingecko. Default is https://info.adamant.im. If it doesn't store a coin you need, run your own infoService and specify it in the infoservice field of the config file, or [ask us](https://marketmaking.app/contact/) to add it to a default one.

`/rates` command uses exchange you set in the exchange field of the config. It might be necessary to set up API keys as well.

### Format

`/rates [coin or pair]`

If you pass a pair, the bot shows rates from an exchange also.

### Example

```cmd
/rates adm/usdt`

Global market rates for ADM:
ADM/USD: 0.01478896, ADM/RUB: 1.18451463, ADM/EUR: 0.01377346,
ADM/CNY: 0.10474922, ADM/JPY: 2.07867087, ADM/BTC: 5.5e-7,
ADM/ETH: 0.00000812, ADM/KRW: 19.55818948.

Azbit rates for ADM/USDT pair:
Bid: 0.0102, ask: 0.0110, spread: 0.0008 USDT (7.27%).
```

## `/calc`

Calculates value of one coin in another.

Uses market data from InfoService and from exchange.

InfoService is an [ADAMANT currency rates provider](https://github.com/Adamant-im/adamant-currencyinfo-services), which fetches and stores rates form MOEX, Coinmarketcap, CryptoCompare and Coingecko. Default is https://info.adamant.im. If it doesn't store a coin you need, run your own infoService and specify it in the infoservice field of the config file, or [ask us](https://marketmaking.app/contact/) to add it to a default one.

The command uses an exchange you set in the exchange field of the config. It might be necessary to set up API keys as well.

### Format

`/calc [amount] [coin-1] in [coin-2]`

### Example

```cmd
/calc 2.05 BTC in USDT

Global market value of 2.05 BTC equals 55 241.17488547 USDT.

Azbit value of 2.05 BTC:
Bid: 55 403.62800000 USDT, ask: 55 434.05000000 USDT.
```

## `/start`

Starts the bot.

Possible trading strategies:

- Ladder / Grid strategy. Bot places many orders to buy and sell tokens with prices starting from the spread. When closest to spread order is filled, a bot adds the same order to the opposite side, following the rule "buy lower than you sell, and sell higher than you buy". It works best on volatile market.

### Format

`/start [strategy]`

### Example

```cmd
/start ld 100 USDT 10 2%

The bot will show current price information and ask for a confirmation. If you agree, confirm with `/y` command.

Starting Ladder/ Grid strategy with 10 ~100 USDT orders on each side with 2% step, starting from the middle of 0.000154 USDT on ADM/USDT pair.
```

## `/stop`

Stops (pauses) trading.

### Format

`/stop`

### Example

```cmd
/stop

Trading on ADM/USDT pair stopped.
```

## `/buy`

Places an order to buy tokens.

Buys tokens at a market price, or places an order in the order book—that are market and limit orders. The bot stores information about buy orders in the internal database with man type. See `/orders`.
Some exchanges don’t create market orders by API, you need to use website instead.

The `/buy` command is a “manual” buy order, and independent from trading.

Depending on the price, a placed order can go to the order book or executes immediately.

### Format

`/buy [trading pair] [amount= or quote=] [price=]`

If you omit a trading pair, a bot will place an order for pair from the config-file.

If you have not specified a price, the bot will place an order at a market price. Same as price=market.

You can set a volume in tokens (amount), or in quote-currency (quote). Note: on some exchanges, buying at market price available only with quote. Note: for `ADM/BTC`, ADM token is a base, and BTC is a quote currency.

### Examples

```cmd
/buy ADM/USDT amount=200 price=0.005

Order placed to buy 200 ADM at 0.005 USDT. Order Id: 07aa2246-1508-411c-a29b-8b59bdf9dbbc.

/buy ADM/USDT quote=0.01 price=0.005

Order placed to buy 2 ADM at 0.005 USDT. Order Id: f5300923-67ed-4ce0-82d7-0ce8ed143e52.
```

## `/sell`

Places an order to sell tokens.

Sells tokens at a market price, or places an order in the order book—that are market and limit orders. The bot stores information about sell orders in the internal database with man type. See `/orders`.
Some exchanges don’t create market orders by API, you need to use website instead.

The `/sell` command is a “manual” buy order, and independent from trading.

Depending on the price, a placed order can go to the order book or executes immediately.

### Format

`/sell [trading pair] [amount= or quote=] [price=]`

If you omit a trading pair, a bot will place an order for pair from the config-file.

If you have not specified a price, the bot will place an order at a market price. Same as price=market.

You can set a volume in tokens (amount), or in quote-currency (quote). Note: on some exchanges, selling at market price available only with amount. Note: for `ADM/BTC`, ADM token is a base, and BTC is a quote currency.

### Examples

```cmd
/sell ADM/USDT amount=400 price=5

Order placed to sell 400 ADM at 5 USDT. Order Id: 8e3258c8-564c-4c98-968a-91300ebb1762.
```

## `/clear`

Cancel active orders on a trading pair.
The list of active orders available with `/orders` command.

`/clear` command cancels orders on the exchange you set in the exchange field of the config.

### Format

`/clear [trade pair] [type or all] [force]`

If you omit a trading pair, a bot will cancel orders on pair from the config-file.

See types of orders with `/orders`. If instead specify all, the bot will request all active orders on a trading pair from exchange, and cancel them. Since the exchange API may have a limit on the number of requests, use the parameter force to make several iterations.

### Example

```cmd
/clear adm/usdt all

Successfully closed 2 of 2 orders: 2 of 2 locally stored, and 0 of 0 received from exchange.
```

## `/y`

Confirms a command execution.

If there is a command in the bot's memory that requested confirmation, `/y` will execute it.

### Format

`/y`

### Example

```cmd
/y

Starting Ladder/ Grid strategy with 10 ~100 USDT orders on each side with 2% step, starting from the middle of 0.000154 USDT on ADM/USDT pair.
```

## `/deposit`

Shows a deposit address for a coin.

An exchange provides a deposit address. Some exchanges don’t create deposit addresses by API, you need to use website instead.

You can get current asset balances with `/balances` command.

The command provides deposit addresses on the exchange you set in the exchange field of the config.

### Format

`/deposit [coin]`

### Example

```cmd
/deposit adm

The deposit addresses for ADM on Azbit:
350: U11800316764752172108
```

## `/version`

Shows the bot's application version.

Shows the bot’s software version from the `package.json` file.

Check the actual version regularly on [GitHub](https://github.com/Adamant-im/adamant-coinoptimus).

### Format

`/version`

### Example

```cmd
/version

I am running on adamant-coinoptimus software version 1.0.0. Revise code on ADAMANT's GitHub.
```

## `/help`

Shows help on the bot.

### Format

`/help`
