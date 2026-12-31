# Known schemes

[Русская версия](schemes.ru.md) · [Manipulation](README.md) · [Main page](../../README.md)

Here I collect schemes that were uncovered in the US, France and Russia: what a person did step by step, where the profit came from and what trace it leaves on a chart.

Examples marked "made-up" are mine, to show the arithmetic. All other numbers are from the documents.

## Where the price comes from

The price on a chart is the price of the last trade. A trade happens when someone accepts an order that is already in the order book. So the price is moved by whoever is ready to take several orders in a row.

A made-up example. The last trade was at 100, and these sell orders are in the book:

| Price | Shares |
|---|---|
| 100 | 50 |
| 100.5 | 30 |
| 101 | 40 |
| 103 | 20 |

A market order for 120 shares takes the first three lines: 50 at 100, 30 at 100.5 and 40 at 101. It costs 12,055 rubles. The last trade was at 101, the chart shows +1%, and the next seller is already at 103.

Now all shares of the company are counted at the new price, not only these 120. If there are a million of them, the market value grew by a million rubles on a trade of 12 thousand. Most of the schemes below live on this difference.

**What the size of the move depends on.** On how many orders stand near the price. Sber has thousands of them at every price step, and nobody will notice such a purchase. In an illiquid stock the book is almost empty, and it's enough to move the price by percents.

**Will the price come back.** If there are no other buyers, it will: when selling, the same person takes the buy orders and drops the price back. If others noticed the rise and came, the price can stay up or go further.

## Why you can't just buy and sell higher

When I buy a lot, I push the price up myself. When I sell the same amount, I push it down.

A made-up example. I bought 1,000 shares, the price went from 100 to 110, on average I paid 105. I started selling, the price went back from 110 to 100, on average I got 105. Profit 0, minus the fee.

So to earn something I need someone else. In all the schemes below it's one of three things:

| Where the profit comes from | Schemes |
|---|---|
| There is a bigger position nearby that depends on the same price | 1, 2, 7 |
| Other people buy after me and I sell to them | 3, 4, 5, 8, 9 |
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

**The same kind of case, but with a known profit.** US, AeroCentury stock, 13 May 2021, the SEC's version. From 14:45 to 14:56 one person bought 31,800 shares with 22 orders in a row. To keep the price from falling he put 9 more buy orders below, which he didn't intend to fill (this is already [scheme 5](#5-show-fake-orders-spoofing)). Buyers began to offer 8.50 instead of 7.35. In 10 seconds he sold everything and cancelled the orders. The profit is 19,456 dollars for 11 minutes, and he did it more than a thousand times. [SEC complaint](https://www.sec.gov/files/litigation/complaints/2026/comp26532.pdf).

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

**A similar footprint, but nobody has been named.** 23 March 2026, 6:49 in the morning in New York. About 6,200 oil futures worth 580 mln dollars were traded in one minute. At 7:04 the US president wrote about talks with Iran, oil fell and stocks rose. The [Financial Times](https://www.investing.com/news/economy-news/traders-placed-580m-in-oil-bets-minutes-before-trumps-iran-post-4576418) counted it, [CNBC](https://www.cnbc.com/2026/03/23/volume-in-stock-and-oil-futures-surged-minutes-before-trumps-market-turning-post.html) noticed the same.

## 7. Move the stock with orders, earn on a warrant

**Case:** decision of the French regulator AMF, February 2025. Three private individuals, 2018 – 2021. I took it because there is no fund and no hackers here, just a private trader.

**What a warrant is.** A security whose price depends on a stock. A put warrant gets more expensive when the stock gets cheaper. A bank sets its price from the middle between the best order to buy the stock and the best order to sell it. No trade in the stock is needed for that, an order is enough.

**Why in the evening.** Paris is closed, the stock trades only on small German venues and the order book is almost empty. One order moves the middle.

**Step by step, Alstom, 12 November 2019:**

| Time | What he did | Middle |
|---|---|---|
| | | 38.150 |
| 21:13:15 | order to buy 141 shares at 38.36 | 38.225 |
| 21:13:17 | buys 9,500 put warrants at 0.212, they got cheaper | |
| 21:13:29 | cancels the order | 38.150 |
| 21:14:24 | order to sell 141 shares at 37.66 | 37.935 |
| 21:14:25 | sells the warrants at 0.270, they got more expensive | |
| 21:14:36 | cancels the order | 38.150 |

**Where the profit comes from.** 9,500 × (0.270 − 0.212) = 551 euros in 68 seconds. The order for 141 shares is about 5,400 euros, and it wasn't even filled.

They did it 250 times on 39 stocks, cancelled almost all the orders (98.6% and more) and earned about 114 thousand euros. The fines are 590 thousand in total.

**Who pays.** The one who quoted the warrant.

**Footprint.** Visible in the order book: an order appears, the middle moves, the order disappears.

**Looks similar, but legal.** Someone changed their mind and cancelled an order. But not 250 times, each time right after a trade in the warrant.

[AMF decision](https://www.amf-france.org/sites/institutionnel/files/private/2025-02/san-2025-02_0.pdf) (in French), [short version](https://www.amf-france.org/en/news-publications/news-releases/enforcement-committee-news-releases/amf-enforcement-committee-fines-three-individuals-total-eu590000-price-manipulation).

## 8. Buy from other people's accounts

**Case:** shares of Lotus Bio-Technology, US. Everything below is the prosecution's version.

**Step by step:**

1. The participants collect a lot of shares of a small company that almost nobody trades.
2. Hackers break into brokerage accounts of ordinary people, at least 7 here.
3. These accounts buy the stock.
4. In the same minutes the participants sell theirs. Here they sold 7.75 mln shares for almost 1.1 mln dollars.

**Where the profit comes from.** In scheme 3 you have to wait for someone to come and buy. Here they made the buyer themselves, with other people's money.

**Who pays.** The owners of the hacked accounts.

**Footprint.** The same push as in scheme 3. Candles can't tell them apart.

[Review of the case](https://www.dandodiary.com/2026/11/articles/market-manipulation/pump-and-dump-scheme-highlights-growing-intersection-of-securities-fraud-and-cyber-risk/).

## 9. Raise it for weeks and crash it in a day

**Case:** OrangeKloud (ORKT), Nasdaq, 2024. The SEC's version. There are 10 such companies in the complaint.

**Step by step:**

1. On 25 July 2024 the company goes public at 4.75 dollars. The group buys shares on the exchange and from the first owners. By October it has 56.9% of all shares that can be bought at all.
2. Ads on social networks in the name of well-known investors invite people to an "investment club" on WhatsApp. At first it recommends ordinary big companies, so that people trust it.
3. Then everyone is told to buy ORKT and send a screenshot. They are promised 10 dollars.
4. On 23 October the price is 7.61. On 24 October it closes at 1.85, minus 76% in a day.

**Where the profit comes from.** Members of the club buy, the group sells to them. By the SEC's count it's 22 mln dollars on all 10 companies.

**Who pays.** Members of the club: they were told to hold.

**Footprint.** A long rise without news and a crash in one day. Bloomberg [counted](https://www.bloomberg.com/graphics/2026-wall-street-apparent-pump-and-dump-investor-scam/) that about 16 bln dollars disappeared in such crashes since 2023.

**Looks similar, but legal.** The stock rose on expectations and they didn't come true.

[SEC complaint](https://www.sec.gov/files/litigation/complaints/2026/comp26710.pdf).

## What I can look for in Russia

| Scheme | Visible on one-minute candles? | Where to look on MOEX |
|---|---|---|
| Close | yes | last minutes and the closing auction |
| Settlement price | yes | futures expiry days |
| Pump with own trades | yes | illiquid stocks on days without news |
| Buy, recommend, sell | yes, if the time of the post is known | Telegram channels |
| Fake orders | no | only an order book recording |
| News earlier | yes, if the time of the news is known | rate decisions, reports, dividends |
| Stock and warrant | no | an order book recording, evening and morning, a stock and its futures |
| Other people's accounts | yes, but it looks the same as a pump | illiquid stocks |
| Raising for weeks | yes, even on daily prices | small stocks after +50% in a month |

I turned this table into [rules](rules.md) and checked them on the whole market.

## Russian cases without dates

The days are not named. For OGK-2 I tried to [find them myself](ogk2.md).

**OGK-2, 2025.** Scheme 3 in both directions. Two people bought, pumped the price and sold at the top. Or they sold, pushed the price down and bought back cheaper. Several times per session, more than 10,000 trades. [Bank of Russia](https://www.cbr.ru/press/pr/?file=639234244569087880PNP.htm) (in Russian).

**The channels RDV, "Volk s Mosbirzhi" and "Signaly RCB".** Scheme 4. The Bank of Russia says that in some cases people connected to the channels traded before the posts. The police write about 19 companies and more than 55,000 trades. As of July 2026 these are charges, there is no verdict. [Vedomosti](https://www.vedomosti.ru/investments/news/2026/07/28/1216939-tsb-rf-dokazal) (in Russian).
