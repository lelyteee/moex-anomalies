# Pumps and rate decision days

[Русская версия](decisions.ru.md) · [To manipulation](README.md) · [Main page](../../README.md)

The project started with [the key rate](../key_rate/README.md). On such a day everyone looks at the Bank of Russia, stocks jump, and it's easy to hide a pump in the noise. I checked if anyone uses this.

I took 16 decision days of 2025 and 2026 and compared them with 86 ordinary Fridays. Stocks with a turnover from 20 mln rubles a day, pushes by [the same rule](shape.md). An "own" push means that the market and other companies stood still at that time. Moscow time: the decision is at 13:30, the press conference at 15:00.

| When | Own pushes on a decision day | On an ordinary Friday | Pushes with the market | On an ordinary Friday |
|---|---|---|---|---|
| before, 10:05 – 13:24 | 7.4 | 7.9 | 6.8 | 2.3 |
| **the decision, 13:25 – 14:29** | 2.6 | 1.7 | **29.4** | **0.5** |
| a break, 14:30 – 14:59 | 1.1 | 0.7 | 0.2 | 0.3 |
| the press conference, 15:00 – 15:59 | 2.2 | 1.5 | 4.9 | 1.0 |
| after, 16:00 – 18:39 | 5.2 | 4.3 | 1.6 | 1.9 |

This is the average for one day, all stocks together.

- **Nobody hides pumps on decision days.** On average 2.3 stocks have two own pushes in a day, the same on both kinds of days.
- **Before the decision there are as many own pushes as usual.** But there are three times more pushes with the market: everyone waits and jumps at once. It fits what I saw earlier, [the market is nervous before the decision](../pre_decision/README.md).
- **During the decision and the press conference there are slightly more own pushes.** If I take 16 random Fridays, as many or more come out in 4% and 3% of cases. I looked at many time slots, so this is weak. And there is a simpler explanation than a pump: stocks answer the news one after another, and a late one looks like "its own".

- **But there are many more one-minute [spikes](../flash/stocks.md).** 7.8 against 1.3 in the hour of the decision, 4.1 against 1.2 during the press conference.

So I don't have to throw decision days out of the search for pumps, only the hour after 13:25. For spikes the press conference has to be skipped too.

## Data

[The calculation](raw/decision_days.txt).
