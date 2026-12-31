# Search rules

[Русская версия](rules.ru.md) · [To manipulation](README.md) · [Main page](../../README.md)

I take a known case, write down one sign from it that is visible on a chart, and check how often it happens on ordinary days. If it's rare, the rule stays and I use it to look for other days. A new case gives a new rule.

| Rule | Which case it comes from | What I got |
|---|---|---|
| [1. Several pushes in a day](#1-several-pushes-in-a-day) | Krasny Oktyabr, 2023 | **works:** 5 of 16 listed days against 5% of ordinary ones |
| [2. +50% in a month](#2-50-in-a-month) | Chinese companies on Nasdaq, 2024 | **works:** every fourth one then falls 20% or more, usually it's one of twenty |
| [3. The whole group rises](#3-the-whole-group-rises) | Kaluga and Voronezh, 18 July 2023 | **works:** it found waves that are not on the list |
| [4. Two stocks jump on the same day](#4-two-stocks-jump-on-the-same-day) | the same two | **has leads:** Nauka-Svyaz and NPO Nauka, 16 common days instead of 2 – 3 |
| [5. A trace before the news](#5-a-trace-before-the-news) | Raspadskaya, 2020, and the US, 2026 | **doesn't work:** 121 against 123 |
| [6. There and back in two minutes](#6-there-and-back-in-two-minutes) | France, 2018 – 2021 | **can't be checked with candles,** I need the order book |

I checked rules 2 – 5 on daily prices of 251 stocks from January 2021 to 10 November 2026. These are the stocks that trade now. The ones that left the exchange are not there.

## 1. Several pushes in a day

The price rises sharply within 10 minutes on a big turnover, and it happens twice a day or more. The exact rule and the check are [here](shape.md), an example of how I searched with it is [here](ogk2.md).

Then I ran it on all stocks for 2025. OGK-2, which the Bank of Russia confirmed, came 2nd – 3rd of 102, and 26th of 100 in 2026. [The whole market](market.md)

## 2. +50% in a month

**Where it comes from.** In [scheme 9](schemes.md#9-raise-it-for-weeks-and-crash-it-in-a-day) a stock was raised for a long time and then lost three quarters of its price in a day.

**What I take.** Moments when a stock is up at least 50% in 20 trading days, and I look at the next 20 days. I compare them with ordinary moments, when it moved from −10% to +10% in 20 days.

| | Moments | 20 days later against the index, median | Fell 20% or more on the way |
|---|---|---|---|
| After +50% | 445 | −5.4% | **25%** |
| the same without July – September 2023 | 323 | −8.1% | **24%** |
| Ordinary | 14,343 | −0.9% | 5% |

I took summer 2023 out separately, because more than 50 stocks took off at once then and it could have made the whole result. It didn't.

## 3. The whole group rises

**Where it comes from.** On 18 July 2023 [Kaluga and Voronezh](days/2023-07-18_KLSB_VRSB.md) went up almost at the same time. Both are on the Bank of Russia list and both sell electricity.

**What I take.** Days when at least 5 stocks are up 50% in 20 days at the same time, and I look at which stocks they are.

Most often they are the same power sales companies: autumn 2021, spring 2023, summer 2023, January 2024, January 2025. In March 2026 small oil companies went the same way. [More about two waves](waves.md)

## 4. Two stocks jump on the same day

**What I take.** Days when a stock beat the index by 5% or more with 5 times the usual turnover. For every pair of stocks I count how many of these days they share.

**What I compare it with.** Inside each month I shuffle the days of every stock and count again, 200 times. I don't mix the months, so the hot August 2023 stays hot. The best of 31,334 pairs in the shuffled data usually has 9 common days, 12 at most.

| Pair | Common days | Expected by chance |
|---|---|---|
| TNS energo Kuban and Rostov | 19 | 5.6 |
| **Nauka-Svyaz and NPO Nauka** | **16** | 2.6 |
| Rosseti Siberia and Rosseti South | 15 | 2.2 |
| **Chelyabinsk Forge-and-Press Plant and OMZ, pref.** | **15** | 2.8 |
| TGK-14 and TGK-2 | 15 | 2.9 |
| TNS energo Voronezh and Kaluga | 14 | 3.8 |

The other pairs at the top are almost all from TNS energo. It's one group, so jumping together is natural for them. The two in bold are more interesting. Nauka-Svyaz is on the Bank of Russia list for 24 October 2023, but NPO Nauka didn't jump that day. I don't know yet why they go as a pair.

## 5. A trace before the news

**Where it comes from.** On 13 November 2020 Raspadskaya announced a buyback. In the four days before that the stock [rose from 114 to 131](https://www.kommersant.ru/doc/5650570), and after the news it went over 153. The Bank of Russia found the people who knew in advance.

**What I take.** Sudden jumps of 7% or more after 10 quiet days, in stocks with a usual turnover from 5 mln rubles a day. I look at the 5 days before the jump: did the stock already move at least 3% the same way, or the other way. If news leaked often, there would be more of the first.

| Jump | Total | Moved the same way before | Moved the other way |
|---|---|---|---|
| Up 7%+ | 581 | 121 | 123 |
| Down 7%+ | 185 | 46 | 38 |

The same inside the day. In 2025 the index moved 0.7% or more in 5 minutes 55 times, without the rate decisions. In the 15 minutes before that it went the same way 16 times, the other way 21 times and stood still 18 times.

One Raspadskaya is not visible in this crowd. If I make a list of "suspicious" days, the list for the opposite direction is just as long.

## 6. There and back in two minutes

**Where it comes from.** In the [French case](schemes.md#7-move-the-stock-with-orders-earn-on-a-warrant) the price was moved in the evening, when the order book is empty, and it came back within a minute.

**What I take.** One-second candles for 40 days from 26 October 2026, 21 stocks. I look for moves of 0.5% or more within a minute that kept no more than a third after the next two minutes.

| Session | Such moves per hour, all stocks and days together |
|---|---|
| Morning, before 9:50 | **131** |
| Day | 67 |
| Evening | 33 |

I expected most of them in the evening, but they are in the morning. But candles are made of trades, and in France the price was moved with orders that were then cancelled. A candle shows nothing of this.

## Data

[Calculation on daily prices and seconds](raw/hunt.txt).
