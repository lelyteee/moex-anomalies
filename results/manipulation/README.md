# Manipulation

[Русская версия](README.ru.md) · [Main page](../../README.md)

I take days for which the Bank of Russia punished someone for manipulation and look for what they have in common. Two questions:

1. Can I see such a day on one-minute candles?
2. Do these days have a common shape that I could use to search for others?

## Results so far

I checked all 17 cases where the price was pumped with trades.

**1. These days are unusual, but only when I take them together.** The price closed higher than the day before in 16 cases of 17. On ordinary days the same stocks do it half the time.

To check that it's not luck, I took a random day from the same table for every case, and did it 100,000 times. Only 4 sets of 100,000 had an average rise as strong as this. I looked at 8 measures. The price change of the day was the strongest one, turnover is weaker (833 of 100,000).

**2. Only 4 of 17 stand out on their own:** Kaluga and Voronezh on 18 July, Rosseti Volga and ChMK. They rose 5% or more with at least three times the usual turnover.

**3. A simple search rule doesn't work.** If I look for "up 5% and turnover 3×" in all 424 days, I get these 4 days and 17 more that are not on the list.

**4. The shape inside the day can say more than the numbers for the day.** On 1 November Krasny Oktyabr rose only 2.2%. But inside the day it looks like [scheme 3](schemes.md#3-pump-with-your-own-trades): at 14:51 the price jumped from 2768, by 14:58 it was at 2871, then it slid to 2794, and at 15:26 it fell to 2767 in one minute with a turnover of 2.5 mln rubles ([by minute](days/2023-11-01_KROT.md)).

<img src="img/2023-11-01_KROT.svg" width="800" alt="Krasny Oktyabr, 1 November 2023, price and turnover by minute">

**5. The price doesn't always come back.** After 5 trading days 7 of 17 were lower than before the pump.

**6. On 18 July two stocks from the list went up almost at the same time,** and six other power sales companies stood still ([details](days/2023-07-18_KLSB_VRSB.md)).

**7. Inside the day the best sign is several pushes up.** 5 of 16 days from the list have it and only 5% of ordinary days. One push says nothing, it happens on every fourth ordinary day too. [Pushes inside the day](shape.md)

## How it differs from spikes

In [One-minute spikes](../flash/README.md) the price also jumps and comes back. The reason for the jump is the same: someone buys more than there is in the order book ([how it works](schemes.md#where-the-price-comes-from)). The difference is in what happens next:

| | Spike | Krasny Oktyabr, 1 November |
|---|---|---|
| How long | 1 – 2 minutes | 35 minutes |
| Pushes up | usually one | two, at 14:51 and 14:57 |
| How it comes back | at once, sellers put their orders back | slides, then drops in one minute with 2.5 mln rubles of turnover |
| Where | currency and futures | a small stock |

A spike can be just a mistake. A pump needs time for other buyers to come.

## All 17 cases

| Day | Stock | Change | Place | High of the day | Turnover vs usual | Place | After 5 days |
|---|---|---|---|---|---|---|---|
| [14 Jul 2023](days/2023-07-14_WUSH.md) | Whoosh | +0.2% | 13 of 27 | +0.8% | 0.5× | 26 of 27 | −1.0% |
| [18 Jul 2023](days/2023-07-18_KLSB_VRSB.md) | Kaluga Sales Company | **+11.4%** | 2 of 26 | +12.5% | **9.2×** | 4 of 26 | +40.3% |
| [18 Jul 2023](days/2023-07-18_KLSB_VRSB.md) | TNS energo Voronezh | **+23.2%** | 1 of 26 | +24.6% | **31.8×** | 2 of 26 | +44.2% |
| [8 Aug 2023](img/2023-08-08_MRKV.svg) | Rosseti Volga | **+9.3%** | 1 of 26 | +10.6% | **6.5×** | 2 of 26 | +8.1% |
| [4 Sep 2023](img/2023-09-04_CHMK.svg) | ChMK | **+5.0%** | 3 of 25 | +8.6% | **3.9×** | 3 of 25 | −4.0% |
| [10 Oct 2023](img/2023-10-10_MRKZ.svg) | Rosseti North-West | +0.9% | 9 of 26 | +3.1% | 0.7× | 19 of 26 | +2.0% |
| [17 Oct 2023](img/2023-10-17_SFIN.svg) | SFI | +2.0% | 4 of 26 | +2.2% | 0.6× | 15 of 26 | +6.6% |
| [24 Oct 2023](img/2023-10-24_NSVZ.svg) | Nauka-Svyaz | +0.7% | 7 of 26 | +2.6% | 2.0× | 6 of 26 | −4.6% |
| [27 Oct 2023](img/2023-10-27_KLSB.svg) | Kaluga Sales Company | −1.7% | 22 of 27 | +5.5% | 4.1× | 1 of 27 | −6.6% |
| [1 Nov 2023](days/2023-11-01_KROT.md) | Krasny Oktyabr | +2.2% | 2 of 27 | +5.0% | 1.2× | 8 of 27 | −1.4% |
| [20 Nov 2023](img/2023-11-20_IRKT.svg) | Yakovlev | +1.8% | 5 of 25 | +5.9% | 1.5× | 8 of 25 | −13.4% |
| [13 Dec 2023](img/2023-12-13_MRKS.svg) | Rosseti Siberia | +5.8% | 7 of 27 | +10.2% | 2.2× | 9 of 27 | +28.6% |
| [13 Dec 2023](img/2023-12-13_NKHP.svg) | NKHP | +3.9% | 9 of 27 | +7.7% | 1.2× | 13 of 27 | +25.0% |
| [22 Jan 2024](img/2024-01-22_NKHP.svg) | NKHP | +2.7% | 4 of 23 | +3.0% | 0.9× | 12 of 23 | +1.7% |
| [26 Jan 2024](img/2024-01-26_PMSBP.svg) | Permenergosbyt, pref. | +1.5% | 5 of 25 | +3.9% | 3.2× | 3 of 25 | +1.7% |
| [30 Jan 2024](img/2024-01-30_HNFG.svg) | Henderson | +0.5% | 13 of 24 | +0.8% | 0.9× | 16 of 24 | +2.3% |
| [14 Feb 2024](img/2024-02-14_HNFG.svg) | Henderson | +1.3% | 5 of 27 | +1.5% | 1.3× | 8 of 27 | −2.3% |

"Change", "high of the day" and "after 5 days" are counted from the close of the day before. "Usual" is the median of the table. Place 1 is the biggest. The 4 days from point 2 are in bold. The link opens the page of the day, or the chart if there is no page yet.

## Where the days come from and how I check

**Why this case.** Usually the Bank of Russia gives only a year or a quarter. Here it named both the stocks and the exact days, so I can check them.

**The days.** The Bank of Russia published the days when one person manipulated stocks ([case No. 177](https://www.cbr.ru/inside/inside_detect/table/?year=2024), in Russian). [RBC writes](https://www.rbc.ru/quote/amp/news/6759de2a9a794796d9df8c9b) that he ran a Telegram channel. In 17 cases he pumped the price with his own trades, sometimes several times a day, in 10 he spread false information. I haven't looked at these 10 yet.

**The check.** I compare the day with the days around it for the same stock: 30 days before and 7 after. I take more days before, because after a pump the stock itself gets restless and is a bad "ordinary" one. Moscow time, main session, 10:00 – 18:39.

**Numbers:** [raw/all_days.txt](raw/all_days.txt).

## What else is here

- [Known schemes](schemes.md): how people manipulate, step by step, and where the profit comes from. Examples from the US and Russia.
- [Pushes inside the day](shape.md): the rule I use to look for a pump and how it worked.
- [OGK-2, 2025](ogk2.md): the Bank of Russia didn't name the days, so I look for them myself.
- `days/`: details for single days, with charts.
