# Key rate decisions

[Русская версия](README.ru.md)

What happens to Russian stocks in the minutes when the Bank of Russia publishes the key rate.

Times are UTC, the release is at **10:30 UTC = 13:30 Moscow**. A move is counted from the last price before 10:30. **IMOEX** is the stock index, **IMOEXF** is the futures on it (it has volume). **RGBI** is the government bond index, it goes up when the market expects lower rates. A **control day** is the same weekday a week earlier, same minutes.

## The first minute became huge

<img src="img/years.svg" width="800" alt="Size of the IMOEX move after the decision by year">

One dot is one meeting, blue line is the average of the year, grey line is the control days. Before July 2023 the market almost didn't notice the release: 0.05% in the first minute, a normal minute is 0.04%. After that it's 0.73% on average, about 15× more. The first hour grew less, from 0.34% to 0.87%, about 2.5×.

Two dots near 2% are 20 Dec 2024 and 6 Jun 2025, they pull the average up.

Maybe the whole market just got more nervous? RVI says no. RVI is the "fear index" (like VIX in the US): from option prices, how big a move the market expects. The day before a decision it was 37.5 on average before Jul 2023 and 32.1 after, so the market got calmer. In these units the first hour after the release still grew, from 15% to 41% of an expected day's move (control days 8% and 10%).

## Compared with an ordinary day

Ordinary days also move, so I divide the average move on decision days by the average move on control days.

<img src="img/horizons.svg" width="800" alt="Decision day divided by control day for six time windows">

1× is an ordinary day, the vertical lines are 95% intervals: where the ratio most likely is, given that there are few meetings ([how I count](../../METHODS.md)). Since July 2023 the first minute is 18.7× bigger than normal, the hour is 4.1×, to the close 2.7×. The ratio goes down because on an ordinary day the price also moves more in an hour than in a minute. Before July 2023 there was a small effect in the first hour and nothing by the close.

## And faster

<img src="img/speed.svg" width="800" alt="How the price leaves the 10:29 level, and the first minute as a share of the first hour">

On the left is the average distance from the 10:29 price. Now almost the whole move is done in one or two minutes, before 2023 the price was slowly moving for an hour. On the right I add up all the first minutes of a year and divide by all the first hours. It can be more than 100% if part of the first move is lost later.

## 18 December 2026

<img src="img/dec18.svg" width="800" alt="IMOEX and IMOEXF volume on 18 December 2026">

The rate stayed at 14%, but the Bank said it would consider a hike at the next meetings. The index fell 0.36% in the first minute, was above zero after ten minutes and then went down until the evening. In the minute before the release there were 23,073 IMOEXF contracts, on 39 ordinary days the maximum for this minute is 10,255. The three rules I wrote before this meeting are in [PREREG](../../PREREG.md).

## Details

**1. The decision itself does not set the direction.** Index in the first minute:

| Decision | Days | Down | Up |
|---|---|---|---|
| Hike | 15 | 10 | 5 |
| Hold | 16 | 8 | 8 |
| Cut | 14 | 7 | 7 |

What decides is the surprise. When bonds rise after the decision stocks usually rise too, when bonds fall stocks fall (see [pre_decision](../pre_decision/)).

**2. Two periods.** Average size of the index move:

| Period | Days | first minute | first 5 min | to the end of the day |
|---|---|---|---|---|
| Mar 2021 – Jun 2023 | 18 | 0.05% | 0.13% | 0.53% |
| Jul 2023 – Oct 2026 | 27 | 0.73% | 0.83% | 1.59% |

The new period starts with the emergency decision of 15 Aug 2023 (8.5% → 12%, after the ruble fell below 100 per dollar). See finding 8.

**3. The move happens in the first minute and holds.** In all 18 regular meetings with a move of 0.5% or more in the first 5 minutes, the market was still on the same side an hour later. The only clear U-turn is 15 Aug 2023.

The table is another way to look at the speed. Share = (1 min move) / (1 hour move), median over the decisions of the year, so one big meeting can't change it much. That's why the numbers are not the same as on the chart. Same sign = the first minute and the hour went the same way.

| Year | Days | Share | Same sign |
|---|---|---|---|
| 2021 | 7 | −0.02 | 3/7 |
| 2022 | 7 | 0.10 | 5/7 |
| 2023 | 8 | 0.24 | 5/8 |
| 2024 | 8 | 0.45 | 6/8 |
| 2025 | 8 | 0.92 | 6/8 |
| 2026 | 7 | 0.87 | 7/7 |

In 2021 the first minute said nothing about the hour. In 2026 it's almost the whole hour and the direction matched 7 of 7. My guess is algos that read the release and trade within seconds, but minute candles can't show that.

**4. Expectations matter more than the decision.**

- 20 Dec 2024: the market expected a hike, the rate was kept at 21%. Index +2.0% in one minute, +7.8% by the end of the day.
- 19 Jun 2026 and 24 Jul 2026: the same decision, −0.25 p.p. Reactions in the first minute: −1.6% and +1.5%.

**5. Strange moves one minute before the announcement.** Usually the index barely moves in the minute 10:29 (typical move 0.025%). Three exceptions:

| Date | Decision | 10:29, before | first minute after |
|---|---|---|---|
| 6 Jun 2025 | 21 → 20 | −1.15% | +2.03% |
| 11 Sep 2026 | 14 → 14 | +0.94% | −0.69% |
| 24 Jul 2026 | 14.25 → 14 | +0.44% | +1.47% |

Possible reasons: the release came out a few seconds early, wrong timestamps in the data, other news in that minute, or trading by someone who knew in advance.

**6. The reaction starts within 5 seconds.** 5-second data is kept only for 30 days, so I have it for two meetings: 23 October and 18 December 2026. Percentages are from the last price before 10:30.

| | 23 Oct 2026 | 18 Dec 2026 |
|---|---|---|
| last price before 10:30 | 2433.84 | 2203.80 |
| low of the first 5 seconds | −0.36% | −0.23% |
| low of the first minute | −0.65% (10:30:35) | −0.40% (10:30:50) |
| close of the first minute | −0.48% | −0.36% |
| IMOEXF contracts in the minute before | 16,127 | 23,073 |
| contracts in the first 5 seconds | 50,449 | 16,980 |
| contracts in the first minute | 127,959 | 80,803 |

Both times the price moved in the very first 5 seconds, so the release came out exactly at 10:30:00 and the timestamps are correct. The bottom was not at once but in the second half of the minute.

In the minute before the decision people trade the futures much more than usual, but the price almost stands still. So volume before the announcement means nothing by itself, what matters is a price move.

On both days there is a burst exactly at 10:29:25: about 5,000 contracts in 5 seconds, and the price jumps a little. On 39 ordinary days it was never more than 600 in the same 5 seconds. I don't know what it is, and it's only two days.

**7. Futures confirm the moves before the announcement.** Volume = how many times above the normal level of 10:15–10:24 the same day.

| Date | Decision | Move before | Volume | Move after | Same direction? |
|---|---|---|---|---|---|
| 13 Sep 2024 | 18 → 19 | 10:25, −0.42% | 5.8× | −1.00% | yes |
| 6 Jun 2025 | 21 → 20 | 10:29, −1.16% | 18.2× | +2.03% | no |
| 24 Jul 2026 | 14.25 → 14 | 10:26, +0.83% | 12.6× | +1.47% | yes |
| 11 Sep 2026 | 14 → 14 | 10:29, +0.94% | 36.9× | −0.69% | no |

- On the other 20 days with futures data the index moved less than 0.2% in any minute before the announcement.
- Two times the move before matched the move after, two times it didn't. I don't know the reason.
- Futures volume grew from about 10 to 600–3,500 contracts per minute between Dec 2023 and 2025–2026: the instrument became popular. Volume comparisons before mid-2024 are not reliable.

**8. Emergency (unscheduled) decisions.** 28 Feb 2022 (9.5 → 20) is skipped: the stock market was closed.

| Date | Decision | Announced (UTC) | First minute | Next 45 minutes |
|---|---|---|---|---|
| 8 Apr 2022 | 20 → 17 | 08:40 | −0.03% | slow drift, −0.4% |
| 26 May 2022 | 14 → 11 | about 07:30 | −0.06% | slow drift, +0.5% |
| 15 Aug 2023 | 8.5 → 12 | 07:30 | **−0.82%** | U-turn: +1.2% above the start by 07:58 |

- Even 3 p.p. cuts in 2022 did not move the market. Bonds barely moved either: the cuts were expected.
- 15 Aug 2023 is the first strong reaction in the whole data and the start of the new period.

**9. What close hides: high and low.** Every minute has a high and a low, not only a close. Since Jul 2023, decision days vs the same weekday a week earlier.

Inside the minute 10:30 the price swings a lot: high − low is 12–38× an ordinary day (IMOEX 0.87% vs 0.05%, Samolet 3.9% vs 0.1%).

But it doesn't overshoot. The part of the move that comes back by the end of the minute is 15–32%, about the same as for any big minute on an ordinary day (9–34%). So at 10:30 the price jumps to the new level, it doesn't fly past it and come back.

Before the release it's different. Minutes in 10:25–10:29 where the price went 0.3% or more and came back inside the same minute: 17 on decision days, 0 on control days. Most of them are Samolet in random directions, it's a thin and jumpy stock. But one day stands out:

| 24 Oct 2025, minute 10:29 | went | closed | 10:30 after |
|---|---|---|---|
| IMOEXF | +0.62% | +0.04% | +1.07% |
| Lukoil | +0.62% | +0.02% | +0.55% |
| IMOEX | +0.46% | +0.09% | +0.97% |
| T | +0.46% | +0.01% | +1.04% |
| Sberbank | +0.40% | +0.12% | +1.41% |
| Gazprom | +0.31% | +0.03% | +0.99% |

The whole market jumped up and came back within one minute right before the release, and then went up for real. By closes this minute looks flat, that's why it's not in finding 5. Same kind of thing as the dollar spike on 21 Jul 2022, only here it's right before a decision. With minute candles I can't see what happened inside.

## Why the market became so sensitive

Opinions from conversations, not proven:

- **Economist.** After February 2022 companies lost foreign money and depend on Russian loans and the state. The key rate became the main lever, so the market reacts to it more.
- **Economist.** Prices already include the expected decision. If the rate does not change, loans do not change either, so a big move on such a day can only come from expectations.
- **Economist.** The moves at 10:29 may partly be expectations playing out just before the announcement.
- **Another view.** After February 2022 foreign companies sold their Russian businesses to local owners, often with loans. Money got stuck inside the country. About a year into the war the market accepted that this is long-term, and the mood changed.

What the data says:

| Rate before the decision | Days | average move, first minute |
|---|---|---|
| below 10% | 17 | 0.05% |
| 10–17% | 17 | 0.61% |
| 17% and above | 11 | 0.85% |

A higher rate goes with bigger reactions, but the rate was below 10% only before Aug 2023, so this mixes with time. In spring 2022 the rate was high (17% and 11%) and the reaction was tiny: bonds barely moved, those decisions were expected. Bonds hint that both the surprises and the sensitivity grew, but RGBI partly follows stocks, so I can't split it reliably ([pre_decision](../pre_decision/), findings 2 and 3).

Still open: the first explanation says *why* the market reacts, but not *why exactly from 2023*. And expectations build up over days, so a 1% move in the minute before the announcement still needs a reason.

## Raw data

| File | What |
|---|---|
| [`results_2.txt`](raw/results_2.txt) | moves after 10:29 |
| [`results_1.txt`](raw/results_1.txt) | first version, windows around 10:30 |
| [`around_1030.txt`](raw/around_1030.txt) | every minute 10:25–10:35 |
| [`faster.txt`](raw/faster.txt) | comparison with control days, speed by year |
| [`rvi.txt`](../pre_decision/raw/rvi.txt) | RVI around decisions |
| [`imoexf.txt`](raw/imoexf.txt) | futures before and after the announcement |
| [`imoexf_seconds.txt`](raw/imoexf_seconds.txt) | futures by 5 seconds, 23 Oct 2026 |
| [`highlow_check.txt`](raw/highlow_check.txt) | high and low of the minutes |
