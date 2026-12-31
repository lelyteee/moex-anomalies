# Known schemes

[Русская версия](schemes.ru.md) · [Manipulation](README.md) · [Main page](../../README.md)

Here I collect schemes that were uncovered in the US and Russia: what a person did step by step, where the profit came from and what trace it leaves on a chart.

Examples marked "made-up" are mine, to show the arithmetic. All other numbers are from the documents.

## Where the price comes from

Nobody sets the price of a stock. The number on the chart is the price of the last trade, that's all.

Trades come from the order book. It's a list of orders: who is ready to sell or buy and at what price. A made-up example, the last trade was at 100 and the sellers stand like this:

| Price | Shares for sale |
|---|---|
| 100 | 50 |
| 100.5 | 30 |
| 101 | 40 |
| 103 | 20 |

Someone comes and buys 120 shares at any price. He takes 50 at 100, 30 at 100.5 and 40 at 101, 12,055 rubles in total. The last trade was at 101, so the chart shows +1%. The next seller is already at 103.

Only 120 shares were sold, but all of them became more expensive. If the company has a million shares, on paper it's worth a million rubles more, and the person spent 12 thousand.

**Why it doesn't work with every stock.** Big companies have thousands of orders at every price step, 12 thousand rubles won't move anything there. In small ones the order book is almost empty.

**Why the price doesn't fall back at once.** Sellers see the rise and put their orders higher. Others see it and buy too. If nobody comes, the price goes back as soon as the person starts selling: he eats the buy orders in the same way, only down.

## Why you can't just buy and sell higher

When I buy a lot, I push the price up myself. When I sell the same amount, I push it down.

A made-up example. I bought 1,000 shares, the price went from 100 to 110, on average I paid 105. I started selling, the price went back from 110 to 100, on average I got 105. Profit 0, minus the fee.

So to earn something I need someone else. In all the schemes below it's one of three things:

| Where the profit comes from | Schemes |
|---|---|
| There is a bigger position nearby that depends on the same price | 1, 2 |
| Other people buy after me and I sell to them | 3, 4, 5 |
| I know the news before the others | 6 |

## 1. Push the close

**Case:** Athena Capital Research, US, June – December 2009.

**Step by step:**

1. 10 minutes before the close Nasdaq shows which side has more orders for the close. Let's say there are more buyers.
2. The fund puts an order to sell them 10,000 shares at the closing price. Nobody knows yet what it will be.
3. To have something to sell, the fund buys these 10,000 shares in normal trading. Most of it is left for the last 2 seconds.
4. Buying in the last seconds lifts the price. The closing price is set near the last trade, so it's higher too.

**Where the profit is.** It bought at different prices while the price was going up, and sold everything at the last, highest one.

A made-up example: bought 10,000 shares from 10.00 to 10.05, 10.02 on average. The close is 10.05. Profit 0.03 × 10,000 = 300 dollars on one stock per day. There were thousands of such stocks.

**Who pays.** Those who bought at the closing price.

**Trace.** A jump in the last seconds. The fund made more than 70% of the volume at that time.

**Looks similar but legal.** Index funds also buy a lot at the close.

[SEC](https://www.sec.gov/news/press-release/2014-229), [analysis](https://www.whitecase.com/sites/default/files/files/download/publications/wc-alert-sec-announces-first-ever-manipulation-case-against-high-frequency-t.pdf). The fund paid 1 mln dollars and neither admitted nor denied it.

## 2. Push the settlement price

**Case:** Amaranth, US, natural gas futures, 24 February, 29 March and 26 April 2006.

**What the settlement price is.** On the last day of a futures contract the exchange takes the average trade price of the last 30 minutes, weighted by volume. Swaps, bets on the gas price in another place, use the same price.

**Step by step, 24 February:**

1. In the morning the fund had a bet on a fall: 11,943 contracts in swaps. During the day it raised it to 14,005.
2. At the same time it bought futures, about 3,000 contracts.
3. In the last 30 minutes it sold almost all these futures, 19.4% of the market volume at that time.
4. The price fell from 7.45 to 7.00, the settlement price was 7.11.

**Where the profit is.** It lost on futures and earned on swaps, and there were almost 5 times more swaps.

A made-up example, if the contracts have the same size (10,000 units of gas). The price fell by 1 cent:

- futures: 3,000 × 10,000 × 0.01 = minus 0.3 mln dollars;
- swaps: 14,005 × 10,000 × 0.01 = plus 1.4 mln.

The fund made about 45 mln dollars on that whole day. This includes its other positions.

**On 26 April** it did the same, but sold mostly in the last 8 minutes: about 2,600 contracts, 14.4% of the volume. The bet on a fall grew from 5,570 to 16,902 during the day.

**Who pays.** Those who had the opposite bet in swaps.

**Trace.** Price and volume change sharply inside the settlement window. The big bet itself is not on the chart.

**Looks similar but legal.** On the last day many people close positions or move to the next contract.

[FERC](https://ferc.gov/sites/default/files/2020-05/135FERC61054.pdf), [CFTC](https://www.cftc.gov/PressRoom/PressReleases/5359-07). A court later cancelled the FERC fine for the trader, because it's the area of another agency, the CFTC.

## 3. Pump with your own trades

**Example:** a Moscow Exchange presentation, 16 July 2024. The stock is not named.

**Step by step:**

1. 18:01:28 – 18:03:05. A person sent 19 orders, 20 – 100 shares each, and bought at any price in the order book. The price went from 19,900 to 23,900 rubles, 20% in a minute and a half. There was no news.
2. 18:05:33 – 18:28:48. 23 more buy orders, 322 trades.
3. 18:37:51 – 18:39:49. 14 trades to sell.

**Why a little money is enough.** An illiquid stock has few sell orders in the book. A few small purchases eat all of them and the price jumps.

**Where the profit is.** Others see that the stock rose 20% and buy too. He sells to them. If nobody comes, it's the example from the beginning: zero minus the fee. The presentation doesn't say how much he made.

**Trace.** A sharp rise without news, then a pause, then sales and the price slides.

**Looks similar but legal.** One big buyer in a hurry.

[Moscow Exchange](https://fs.moex.com/f/20501/2.pdf) (in Russian).

## 4. Buy, recommend, sell

**Case:** Atlas Trading, US, 2020 – 2022. Everything below is what the prosecution says. As of November 2026 there was no trial yet.

**Step by step, stock TRCH, 12 February 2021, one of the participants:**

| Time | What he did | Price |
|---|---|---|
| 16:40 – 16:47 | bought 153,582 shares | 2.84 – 2.99 |
| 16:47 – 16:49 | three of them write to followers: we are adding and holding | |
| before 16:50 | sold 30,000 | 3.14 |
| 16:50 – 16:54 | writes that the price will be above 4 and sells 49,602 | 3.32 |
| | 38,977 | 3.43 |
| | 29,298 | 3.56 |
| | 5,430 | 3.63 |
| | the last 176 | 3.48 |

14 minutes in total. He made 75,116 dollars that day.

**Where the profit is.** Followers buy, the price goes up and there are many buyers in the book. He sells in parts, so his sales don't push the price down.

**Where the lie is.** They wrote that they were holding, and were selling. In another case a participant bought 100,000 CEI shares at 1.65, wrote that he was keeping them overnight and sold all of them at 1.66. It took a couple of minutes.

**You don't have to lie about the stock.** In 1963 the US Supreme Court decided that an adviser deceives his clients if he bought a stock, recommended it, sold it on the rise and didn't tell them. It's called scalping.

**Trace.** Volume grows minutes before the post, the price jumps after it, then slides.

**Looks similar but legal.** The channel writes about something that already went up. There will be volume before the post too.

[SEC complaint](https://www.sec.gov/files/litigation/complaints/2022/comp-pr2022-221.pdf), [appeal decision, 2025](https://law.justia.com/cases/federal/appellate-courts/ca5/24-20143/24-20143-2025-10-02.html), [the 1963 case](https://quimbee.com/cases/sec-v-capital-gains-research-bureau-inc).

## 5. Show fake orders (spoofing)

**Case:** one trader, US, 2011, copper futures.

**Step by step:**

1. He puts a small real order: sell 5 contracts at 32,755, a bit above the market.
2. He puts big fake buy orders: 32,740, 32,745, 32,750. It looks like there are many buyers and the price goes up. The small order is filled, the big ones are cancelled.
3. Now the other way: a small order to buy 5 contracts at 32,750 and big fake sell orders, 184 contracts. The price goes down, the small one is filled, the big ones are cancelled.

All of it took about 2/3 of a second.

**Where the profit is.** Sold at 32,755, bought at 32,750. It's one price step. By my count it's 12.5 dollars per contract (a contract is 25,000 pounds of copper, the step is 0.0005 dollars per pound), so 62.5 dollars per round. There were tens of thousands of rounds, he made about 1.4 mln dollars in total.

**Who pays.** Those who believed the big orders.

**Trace.** Only in the order book: on the CME 35.61% of the small orders were filled and 0.08% of the big ones. Candles can't show it.

[Court decision](https://caselaw.findlaw.com/court/us-7th-circuit/1869999.html).

## 6. Get the news earlier

**Case:** hacked press release services, US, a 2015 lawsuit. This is what the SEC says.

**Step by step, 1 May 2013:**

1. A company uploaded a release: its profit and revenue forecast got worse.
2. There were 36 minutes before publication. Hackers got the text and passed it to traders.
3. 10 minutes after the upload the traders started selling the stock short.
4. The release came out, the price fell, they bought it back cheaper.

**Where the profit is.** Selling short means selling borrowed shares. A made-up example: borrowed and sold at 100, after the news bought at 90 and gave it back, 10 is left. They made 511,000 dollars that day.

**Who pays.** Those who bought from them in these 26 minutes and didn't know the news.

**Trace.** Price and volume go in the direction of the news before the news. It's almost what I was looking for before the rate decisions.

**Looks similar but legal.** Someone just guessed right.

[SEC](https://www.sec.gov/litigation/litreleases/2015/lr23319.htm).

## What I can look for in Russia

| Scheme | Visible on one-minute candles? | Where to look on MOEX |
|---|---|---|
| Close | yes | last minutes and the closing auction |
| Settlement price | yes | futures expiry days |
| Pump with own trades | yes | illiquid stocks on days without news |
| Buy, recommend, sell | yes, if the time of the post is known | Telegram channels |
| Fake orders | no | only an order book recording |
| News earlier | yes, if the time of the news is known | rate decisions, reports, dividends |

## Russian cases without dates

The days are not named. For OGK-2 I tried to [find them myself](ogk2.md).

**OGK-2, 2025.** Scheme 3 in both directions. Two people bought, pumped the price and sold at the top. Or they sold, pushed the price down and bought back cheaper. Several times per session, more than 10,000 trades. [Bank of Russia](https://www.cbr.ru/press/pr/?file=639234244569087880PNP.htm) (in Russian).

**The channels RDV, "Volk s Mosbirzhi" and "Signaly RCB".** Scheme 4. The Bank of Russia says that in some cases people connected to the channels traded before the posts. The police write about 19 companies and more than 55,000 trades. As of July 2026 these are charges, there is no verdict. [Vedomosti](https://www.vedomosti.ru/investments/news/2026/07/28/1216939-tsb-rf-dokazal) (in Russian).
