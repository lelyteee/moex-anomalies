# 10 days of deceiving with words

[Русская версия](rumours.ru.md) · [To the 17 cases](cases.md) · [To manipulation](README.md) · [Main page](../../README.md)

[Case No. 177](https://www.cbr.ru/inside/inside_detect/table/?year=2024) (in Russian) has two lists. In [the first](cases.md) there are 17 cases where the author of a Telegram channel pumped the price with his own trades. In the second there are 10 days, and I connect them with false information. [RBC writes](https://www.rbc.ru/quote/amp/news/6759de2a9a794796d9df8c9b) (in Russian) that he told his subscribers he was buying while he was selling. This is [scheme 4](schemes.md#4-buy-recommend-sell): it's the subscribers who buy, not him.

I wanted to know which days stand out more: where he moved the price with money or where he moved it with words.

| Day | Stock | Day change | Place | Turnover vs usual | Place | 5 days later |
|---|---|---|---|---|---|---|
| 14 February 2023 | Kaluga sales | **+40.3%** | 1 of 27 | **143×** | 1 of 27 | +31.1% |
| 12 May 2023 | TGK-14 | +4.7% | 5 of 27 | 2.6× | 10 of 27 | +69.2% |
| 30 May 2023 | Sollers | −1.7% | 18 of 27 | 4.8× | 4 of 27 | −1.7% |
| 31 May 2023 | UMG | +9.9% | 2 of 27 | 11.5× | 3 of 27 | +34.8% |
| 2 June 2023 | Sovcomflot | +8.9% | 2 of 27 | 22.9× | 1 of 27 | +3.7% |
| 6 June 2023 | Ozon | +4.6% | 3 of 27 | 2.6× | 4 of 27 | +16.6% |
| 15 June 2023 | Kaluga sales | +4.3% | 2 of 27 | 11.9× | 1 of 27 | +2.7% |
| 16 June 2023 | TMK | +11.8% | 2 of 27 | 4.0× | 4 of 27 | +32.2% |
| 16 June 2023 | Krasny Oktyabr | +1.7% | 4 of 27 | 7.8× | 4 of 27 | +4.9% |
| 22 June 2023 | RSC Energia | +5.3% | 1 of 27 | 33.0× | 1 of 27 | +1.0% |

The place is among 21 days before and 5 after, "usual" is the median of these days. The prices are daily.

## Words are louder than trades

To compare fairly I recounted the 17 cases with trades on the same daily prices.

| | 10 days with words | 17 cases with trades |
|---|---|---|
| Closed higher | 9 of 10 | 16 of 17 |
| Day change, median | **+5.0%** | +1.9% |
| Turnover vs usual, median | **9.7×** | 1.4× |

When he moved the price himself, the turnover almost didn't change: one person can't trade that much. When the subscribers came, the turnover grew many times. Random sets of days never gave a turnover like on these 10 days in 100,000 tries.

**Kaluga sales, 14 February 2023.** About 2.1 bln rubles were traded in a day, that is around 126 mln shares. And [the company has only 91.5 mln](https://www.interfax.ru/Quote/KLSB). So the same shares were resold several times during the day. In the afternoon the exchange [raised the upper price limit](https://www.moex.com/n54594?nt=111) for this stock. I found no company news for this day.

## By minute

<img src="img/rumours.svg" width="1000" alt="All 10 days by minute">

- **Often it's a hill.** At 15:30 on 14 February Kaluga sales cost 80% more than the day before, and by the end of the day +39% was left. Krasny Oktyabr got to +8% and finished at +1%. Sollers went from +8% to below zero. Those who bought at the top lost money the same day.
- **But not always.** Ozon and TMK finished the day at the maximum.
- **[The push rule](shape.md) works here too.** It hadn't seen these days before, I made it from Krasny Oktyabr on 1 November.

| | 10 days with words | Days around | Random sets as good, of 100,000 |
|---|---|---|---|
| Has a push up | 6 of 10 | 19% | 633 |
| **Two pushes up or more** | **3 of 10** | **3%** | **517** |

Sber almost stood still during all these pushes, −0.35% at most. Kaluga sales on 14 February, TMK and RSC Energia had two pushes or more. Energia had four in two and a half hours.

So pushes can't tell words from trades, both have them. The turnover can.

## What speaks against

- **These are the days the Bank of Russia picks.** False information counts as manipulation when the price or the turnover moved a lot because of it. There could be no quiet days on this list.
- **The channel was not the only reason.** Sovcomflot had already risen 34% in the five days before, after [a strong report](https://old.brokerkf.ru/doc/ideas/Trade%20Ideas_FLOT_29052023.pdf), and on 2 June 9.9 bln rubles of it were traded. One channel hardly did all of that. Maybe the author just wrote about stocks that everyone was already watching.
- **Not all of them fell later.** Someone who bought at the end of the day was losing money after 5 days in 4 cases of 10, the worst one is Kaluga sales in February, −6.5%. In spring 2023 almost the whole market was rising, and it pulled out the rest.

It's easy to find such days with candles: a big turnover is visible at once. But any day with real news looks the same. The only way to tell them apart is to know what the channel wrote and when.

## Data

[The calculation](raw/rumours.txt).
