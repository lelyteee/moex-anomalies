# The whole market, 2025 and 2026

[Русская версия](market.ru.md) · [To the rules](rules.md) · [To manipulation](README.md) · [Main page](../../README.md)

Before this I looked for [pushes](shape.md) in stocks I already knew about. Here the same rule went through all of them: 239 stocks for 2025 and 251 for 2026, one-minute candles. First 2025, then [2026](#the-year-2026).

**An own push:** Sber, Gazprom and Lukoil on average moved less than a third of the way in the same minutes, and no more than two other companies were pushed the same way within 5 minutes before or after. **A candidate day:** two own pushes or more.

## Does the rule catch anything at all?

It's known for sure that the price of OGK-2 was moved several times per session in 2025, [the Bank of Russia wrote it](ogk2.md). I made the rule from Krasny Oktyabr, it never saw OGK-2. So this is a fair check: will it be at the top of the list.

I take 102 stocks with a turnover from 20 mln rubles a day. In smaller ones any order becomes a push, and it's not fair to compare with them.

| Place | Stock | Candidate days | Would be by chance |
|---|---|---|---|
| 1 | IVA Technologies | 20 | 15.7 |
| **2 – 3** | **OGK-2** | **18** | 14.1 |
| 2 – 3 | VSMPO-Avisma | 18 | 7.8 |
| 4 | TGK-14 | 17 | 11.7 |
| 5 – 6 | M.Video | 16 | 6.7 |
| 5 – 6 | UMG | 16 | 11.8 |

**OGK-2 is 2nd – 3rd of 102.** But it's not very different from chance: 18 days against 14. VSMPO and M.Video are very different.

"Would be by chance" is how many days with two pushes I would get if I scattered the pushes of the same stock over the days of the month at random.

## Why one such day is not enough

There are 1,637 candidate days in total. By chance there would be about 1,200, that is about three quarters.

## The brightest days

I kept the days when at least three own pushes came back within an hour. There are 12 of them, and I searched for news for each one.

| Day | Stock | Change | What I found |
|---|---|---|---|
| 20 February | VSMPO-Avisma | +17.4% | [a rumour from Telegram](https://ura.news/news/1052891902) that Boeing would come back |
| **23 April** | **Rusagro** | −1.1% | the founder in court, [minute by minute](days/2025-04-23_RAGR.md) |
| **4 June** | **TGK-14** | +21.2% | [no news that day](https://www.rbc.ru/quote/news/article/68400b459a79473cd020e792), the owners were arrested a week before |
| 25 July | IVA Technologies | −3.1% | [the Technology Investment Fund bought a stake](https://www.forbes.ru/investicii/542700-na-goszakaze-kak-sdelka-fonda-kateriny-tihonovoj-razognala-akcii-iva-technologies) on 22 July, +75% in four days |
| 21 February | NMTP | +1.6% | nothing |
| 28 February | IVA Technologies | +1.7% | nothing |
| 4 March | IVA Technologies | +6.2% | nothing, the market +2.7% |
| 28 July | Delimobil | +4.8% | nothing |
| 11 September | Delimobil | +0.3% | nothing |
| 24 November | M.Video | +3.5% | nothing |
| 12 December | RBC | +3.7% | nothing |
| 18 December | M.Video | +3.7% | nothing |

**A rumour moves the price as well as news.** Nobody confirmed the return of Boeing then, the founder of Rusagro wasn't released, and the stocks jumped by 10 – 20% on these days.

**TGK-14, 4 June.** By 11:28 the stock was up 27%, and the exchange stopped normal trading for half an hour. Before that it fell by a third in a few days: first the dividends, then the arrest of its owners, so it could be a rebound too. On 18 June it cost 0.00595, less than the day before the push (0.00603).

**M.Video** came up twice, and it has 2.4 times more candidate days than by chance. So I [looked at it separately](mvideo.md).

## The year 2026

I repeated the same for 2026 to check the list itself. If a stock is on top every year, its order book is just thin, and any big order becomes a push there. If it's only one year, something was happening that year.

| Stock | 2025: days and by chance | 2026: days and by chance |
|---|---|---|
| OGK-2 | 18 and 14 | 11 and 13 |
| M.Video | 16 and 7 | 15 and 13 |
| VSMPO-Avisma | 18 and 8 | 13 and 9 |
| TGK-14 | 17 and 12 | 21 and 19 |
| IVA Technologies | 20 and 16 | 17 and 10 |

- **The number of days is mostly a property of the stock itself.** For the 90 stocks that are in both years the correlation between the years is 0.70. So I have to look at the difference from chance, and it almost doesn't repeat (0.20).
- **OGK-2 is 26th of 100 in 2026.** The Bank of Russia wrote about 2025.
- **M.Video and VSMPO almost don't stand out in 2026.** Their pushes gathered in the same days in 2025.

In 2026 Whoosh is the most different from chance, 17 days against 9. But for 100 stocks it's not rare anymore: one of them could get it by itself.

**Sollers, 21 July 2026.** The strongest day of the year among stocks with a turnover from 20 mln. +73% at the top, a turnover of 3.6 bln rubles with the usual 22 mln. There was no news, [analysts spoke of a market rebound](https://www.vedomosti.ru/investments/news/2026/07/27/1216621-tsena-aktsii-sollersa) (in Russian).

<img src="img/2026-07-21_SVAV.svg" width="800" alt="Sollers, KAMAZ and Sber, 21 July 2026">

I took KAMAZ to compare, it makes vehicles too. In the morning it almost stood still, and at 16:08 it jumped together with Sollers. So in the second half of the day people were buying not only Sollers. And the price didn't come back: on 10 August the stock cost 411.5, almost as at the end of that day. It looks less like a pump from the schemes than M.Video.

The other 16 bright days of 2026 are [in the calculation](raw/market_years.txt). I searched for news only for three: Sollers, Yuzhuralzoloto ([67% of the company was being sold that day](https://www.vedomosti.ru/investments/news/2026/06/19/1207264-aktsii-yugk), in Russian) and EvroTrans (+38% by 11:06 on 14 September, I found no reason).

## Data

[The full list](raw/market_2025.txt), [the check with OGK-2 and the brightest days](raw/market_2025_look.txt), [the list for 2026](raw/market_2026.txt), [the two years compared](raw/market_years.txt). Moscow time, weekdays, 10:00 – 18:39.
