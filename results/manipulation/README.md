# Manipulation

[Русская версия](README.ru.md) · [Main page](../../README.md)

Can ordinary candles show that someone moves the price of a stock on purpose? I took days for which the Bank of Russia has already punished someone, looked at how they look, made rules from them and went through the whole market of 2025 and 2026 with these rules.

**In short:**

- A single day almost never proves anything. The days from the Bank of Russia list are unusual all together, but only 4 of 17 stand out on their own.
- The best sign is several pushes in a day without news and without a move of the market.
- The rules found days that are not on the list. The most interesting one is [M.Video, 22 December 2025](mvideo.md).
- Candles don't show who was trading.

<img src="img/mvideo.svg" width="900" alt="M.Video: price from January 2025 and 22 December 2025 by minute">

## How I got here

**1. Spikes left a question.** In [One-minute spikes](../flash/README.md) I found 171 cases when the price jumps in a minute. They don't tell if it was a mistake or someone did it on purpose. To learn the difference I needed examples where it's already known to be on purpose.

**2. First I worked out how people earn on it.** You can't just buy and sell higher: your own buying raises the price, your own selling drops it, and you get zero. Someone else is needed. I collected [9 schemes](schemes.md) from cases in the US, France and Russia, step by step and with numbers.

**3. I took the days named by the Bank of Russia.** Usually it gives only the year, but one case has both stocks and dates: [17 cases](cases.md). Together they are unusual. Only 4 random sets of days of 100,000 give the same average rise. But a simple rule "up 5% and three times the turnover" brings 17 extra days along with the 4 right ones.

**4. I looked inside the day.** [Krasny Oktyabr, 1 November 2023](days/2023-11-01_KROT.md) rose only 2.2% over the day, but the whole pump is visible by minute: silence, a push, a top, a fall. I made the [push rule](shape.md) from it. 5 of 16 listed days have two pushes or more, and 5% of ordinary days do.

**5. I tried to find days that the Bank of Russia didn't name.** It wrote that [OGK-2](ogk2.md) was moved in 2025 but didn't say when. I got 10 candidates, 14 and 28 February among them.

**6. I made rules from other cases.** I took one sign from each scheme and [checked it on 251 stocks](rules.md). This is how I found [waves](waves.md): after Kaluga and Voronezh, two stocks from the list, 23 of 31 power sales stocks at least doubled in three weeks and crashed together on 10 August 2023. Another rule: after a rise of 50% in a month every fourth stock falls by 20% or more, usually it's every twentieth. But there is no trace before the news: 121 times the stock moved the same way, 123 the other way.

**7. I went through the whole market.** The same push rule, [all stocks, 2025 and 2026 by minute](market.md). [Rusagro](days/2025-04-23_RAGR.md) and [M.Video](mvideo.md) come from here.

**8. I checked myself with a second year.** If a stock is at the top of the list every year, it's just thin. OGK-2 was 2nd – 3rd in 2025 and only 26th in 2026. M.Video and VSMPO stopped standing out in 2026 too.

**9. I came back to where I started.** I looked for [one-minute spikes in stocks](../flash/stocks.md): they are not a sign of a pump, listed days have no more of them than usual. I looked at [rate decision days](decisions.md): nobody hides pumps in them.

**10. I finished the case.** Besides the 17 cases with trades it has [10 days with false information](rumours.md). They are much louder: the turnover is almost 10 times the usual, and with trades 1.4 times. The push rule hadn't seen these days before, and it worked on them too.

## The most interesting days

These days are not on the Bank of Russia list with dates.

| Day | What happened | What speaks against |
|---|---|---|
| [M.Video, 22 December 2025](mvideo.md) | +10% in six minutes, no news, the market and a co-owner stand still, −11% in the next two days | people could be buying back shares sold short in a hurry |
| [OGK-2, 14 and 28 February 2025](ogk2.md) | pushes up and back, neighbours stand still, the year matches the Bank of Russia case | the Bank of Russia didn't name the days |
| [Rusagro, 23 April 2025](days/2025-04-23_RAGR.md) | four jumps of 5 – 10% on the day of a court hearing, the first one without news and the wrong way | it could be just a rumour |
| [Slavneft-YANOS, 26 February 2026](waves.md#small-oil-companies-march-2026) | turnover 100 times the usual two days before the war in Iran, other oil companies stand still | one buyer is enough in an empty order book |
| [TGK-14, 4 June 2025](market.md#the-brightest-days) | +27% by 11:28 without news | it had fallen by a third before that, it could be a rebound |
| [Sollers, 21 July 2026](market.md#the-year-2026) | +73% at the top, turnover 165 times the usual | KAMAZ jumped together with it, and the price didn't come back |

## Who is behind it

My data can't tell. Candles have price and volume but no names, only the exchange and the Bank of Russia see them. I could look at who gained from the rise, but usually many people gain at once, and a match in time proves nothing. So it's very hard to guess who is behind it, and the project doesn't set out to do that.

But I can see who the Bank of Russia found itself. [This list](https://smart-lab.ru/blog/1392609.php) (in Russian) has 10 of its reports for 2026, both on manipulation and insider trading:

| Who | Cases |
|---|---|
| Worked with other people's money or orders: a bank consultant, a broker's trader, the head of an asset manager, a person with powers of attorney, an investor's assistant | 5 |
| A top manager of the company itself | 1 |
| A group of related companies and their owners | 1 |
| Telegram channels | 1 |
| The role is not named | 2 |

In half of the cases it's a person trusted with other people's money, not the owner of the company.

## How it differs from spikes

In [One-minute spikes](../flash/README.md) the price also jumps and comes back. The reason for the jump is the same: someone buys more than there is in the order book ([how it works](schemes.md#where-the-price-comes-from)). The difference is in what happens next:

| | Spike | Krasny Oktyabr, 1 November |
|---|---|---|
| How long | 1 – 2 minutes | 35 minutes |
| Pushes up | usually one | two, at 14:51 and 14:57 |
| How it comes back | at once, sellers put their orders back | slides, then drops in one minute with 2.5 mln rubles of turnover |
| Where | currency and futures | a small stock |

A spike can be just a mistake. A pump needs time for other buyers to come. In stocks there are spikes [every day](../flash/stocks.md), but they are rarely inside a push, in 12 – 14% of cases.

## What is where

| Page | About |
|---|---|
| [17 cases of the Bank of Russia](cases.md) | the table, the check, where the days come from |
| [10 days with words](rumours.md) | the second part of the same case, false information |
| [Known schemes](schemes.md) | how people manipulate, step by step, and where the profit comes from |
| [Pushes inside the day](shape.md) | the main rule and how it worked |
| [OGK-2, 2025](ogk2.md) | looking for days that the Bank of Russia didn't name |
| [Search rules](rules.md) | six rules, what worked and what didn't |
| [Waves](waves.md) | summer 2023 and March 2026 |
| [The whole market](market.md) | 2025 and 2026, the brightest days, the check with a second year |
| [M.Video](mvideo.md) | 22 December 2025 and its other days |
| [Rate decision days](decisions.md) | whether pumps hide in them |
| [Spikes in stocks](../flash/stocks.md) | how a spike differs from a pump, it's in the section on spikes |
| `days/` | single days by minute: [Whoosh](days/2023-07-14_WUSH.md), [Kaluga and Voronezh](days/2023-07-18_KLSB_VRSB.md), [Krasny Oktyabr](days/2023-11-01_KROT.md), [Rusagro](days/2025-04-23_RAGR.md) |
| `raw/` | all calculations |
