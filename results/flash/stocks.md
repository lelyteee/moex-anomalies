# Spikes in stocks

[Русская версия](stocks.ru.md) · [To spikes](README.md) · [Main page](../../README.md)

Before this I looked for one-minute spikes only in currencies and the index future. After [manipulation](../manipulation/README.md) I came back to stocks with the same detector. The question is simple: are a spike and a pump the same thing?

I took stocks with a turnover from 20 mln rubles a day: 102 for 2025 and 101 for 2026, all minutes. The rule is [the same](README.md#detector): the minute went at least 0.7% and 20 times further than usual, came back at once or in the next minute, volume from 5×. An "own" spike means that at most two other stocks jumped in the same minute. I count the main session without the first five minutes, Moscow time.

<img src="img/stocks.svg" width="900" alt="Three spikes by minute: Lukoil, Rusagro, M.Video">

## How often

- **In stocks it's an ordinary thing.** There are 3,720 own spikes in 2025 and 3,520 in 2026, about 15 a day in all stocks. A typical stock has 24 a year, that is one in two weeks. In currencies and IMOEXF there are only 89 since 2023.
- **They come back less often than in currencies.** Here I take all jumps, even those that didn't come back. After 5 minutes 48% came back in currencies and 31 – 32% in stocks. Probably when a stock jumps, more often there is a real reason behind it.

## The biggest ones

| Minute | Stock | Went | Closed | Turnover of the minute | What I found |
|---|---|---|---|---|---|
| 14 May 2025, 10:13 | Rusagro | **−13.8%** | −3.5% | 224 mln | [the board is against dividends](https://www.interfax.ru/business/1025636) |
| 24 March 2026, 16:05 | M.Video | +8.2% | +3.7% | 77 mln | the day before [the sale of new shares started](https://www.retail.ru/news/aktsionery-m-video-smogut-realizovat-preimushchestvennoe-pravo-pokupki-aktsiy-s--24-marta-2026-275873/) |
| 6 February 2026, 18:34 | M.Video | +7.1% | +3.1% | 36 mln | didn't search |
| **9 July 2025, 15:18** | **Lukoil** | **+5.0%** | +0.3% | **664 mln** | didn't find |
| 21 August 2025, 13:11 | Samolet | −4.8% | −2.0% | 491 mln | [searches in the offices](https://www.sberometer.ru/rvn/196390/akcii-samoleta-upali-na-12-na-fone-soobscheniy-ob-obyskah-v-ofisah) |

The links are in Russian. I didn't take everything: the biggest one, two with a large turnover and M.Video, because it has 5 of the 43 spikes from 4.5%, more than any other stock. The rest are [in the file](raw/stock_spikes_big.csv).

**News and a spike can go together.** In Rusagro and Samolet the price first flew too far and then came part of the way back. The news is real, but the first orders ate the whole order book.

**Lukoil, 9 July 2025.** This one is strange. The price stood at 5,927.5, went to 6,223 within a minute and closed the same minute at 5,946.5. An hour later nothing was left of the spike. Lukoil is one of the most liquid stocks on the exchange, and it's hard to move it by 5%. To compare I also took Sber, Gazprom, Rosneft, T and Novatek: in two years the second biggest spike of these six is 1.9%. It looks like one huge order sent by mistake, but candles can't check that.

This minute had a sequel. Two days later [a review by BCS](https://bcs-express.ru/tehanaliz/lkoh/11.07.25) (in Russian) already has 6,223 as a resistance level. So one minute got into technical analysis as a real level.

## A spike and a pump are different

I look for pumps with [the push rule](../manipulation/shape.md): up to 10 minutes up or down on a big turnover.

| | 2025 | 2026 |
|---|---|---|
| Pushes with a spike inside | 14% | 12% |
| Spikes that are inside a push | 16% | 17% |

And the main check, on the days that [the Bank of Russia already called a pump](../manipulation/cases.md): there is a spike in 2 cases of 17, and on 21% of the days around them. So a spike doesn't give a pump away. Two pushes in a day were there in 5 of 16 against 5%.

But they live in the same days. On days with two pushes there is a separate spike, not inside a push, in 28% of cases in 2025 and 25% in 2026, on other days in 8%. If the days of spikes are scattered over the month at random, 67 days would match, and 152 did (72 and 173 in 2026). It was the same [in currencies](README.md#was-the-market-thin-right-before): spikes come on restless days.

## Data

[The calculation](raw/stock_spikes.txt), [spikes from 2%](raw/stock_spikes_big.csv).
