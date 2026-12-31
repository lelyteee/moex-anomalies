# Pushes inside the day

[Русская версия](shape.ru.md) · [Manipulation](README.md) · [Main page](../../README.md)

[Krasny Oktyabr on 1 November](days/2023-11-01_KROT.md) looked like a pump from a textbook. I wrote this shape down as a rule and checked if other days from the list have it and how often it happens on ordinary days.

## The rule

**Push:** in 10 minutes the price rose at least 1%, and it's 5 times more than the stock usually moves in 10 minutes. Turnover is also 5 times the usual. The 10 minutes before were quiet: at most 1/5 of the turnover of the push.

**Return:** at least 2/3 of the rise is gone within an hour after the top.

The rule was written from Krasny Oktyabr alone, so it's not in the check.

## What I got

| | Days from the list | Ordinary days | Random sets that are as good, of 100,000 |
|---|---|---|---|
| Has a push up | 7 of 16 | 25% | 6,979 |
| Has a push up and a return | 5 of 16 | 16% | 10,055 |
| **Two pushes up or more** | **5 of 16** | **5%** | **150** |
| Has a push down | 1 of 16 | 10% | 84,256 |

The last column: 100,000 times I took random days of the same stocks instead of the days from the list and counted how often I got as many or more. The smaller the number, the harder it is to explain the result by luck.

- **One push says almost nothing.** These stocks have it on every fourth ordinary day.
- **Several pushes on one day are already rare.** The idea to check this didn't come from the charts: RBC [wrote](https://www.rbc.ru/quote/amp/news/6759de2a9a794796d9df8c9b) that he pumped the price several times per session.
- **There is little data.** Two of the five days are Kaluga and Voronezh on 18 July. Without them it's 3 of 14, and 3,714 random sets are as good.

The five days with several pushes: Kaluga and Voronezh on 18 July, Rosseti Volga on 8 August, Nauka-Svyaz on 24 October, Kaluga on 27 October.

21 more such days are among the ordinary ones. Some are next to the days from the list: 19 July for Kaluga and Voronezh, 9 August for Rosseti Volga, 5 September for ChMK.

Later I checked the rule on [10 days with false information](rumours.md) from the same case: 3 of 10 have two pushes, and 3% of the days around them do.

## Data

[The count, with softer and stricter rules](raw/shape.txt), [all pushes](raw/shape_events.csv).
