# OGK-2, 2025: looking for the days nobody named

[Русская версия](ogk2.ru.md) · [Manipulation](README.md) · [Main page](../../README.md)

The Bank of Russia [wrote](https://www.cbr.ru/press/pr/?file=639234244569087880PNP.htm) that in 2025 two people moved the price of OGK-2 many times: they pushed it up with buying and sold at the top, or pushed it down with selling and bought back cheaper. All within one session, more than 10,000 trades. The days are not named, so I try to find them myself.

## Why these stocks

**OGK-2** is power plants all over Russia, the company belongs to Gazprom. I take it because the Bank of Russia wrote about it.

**TGK-1 and Mosenergo** are also power plants and also Gazprom: TGK-1 is Saint Petersburg and the north-west, Mosenergo is Moscow. I need them to compare. They have one owner, so news about one often touches the others. On 23 May TGK-1 [recommended dividends](https://smart-lab.ru/blog/1158573.php) and jumped 7%, and OGK-2 went after it at once, though it had no news of its own yet (the left chart).

**IMOEX** is the whole market. I need it for days when everything goes up or down.

If OGK-2 jumps alone while the neighbours and the market stand still, common news can't explain it. What is left is news of the company itself or someone's game.

<img src="img/ogk2.svg" width="900" alt="OGK-2, TGK-1, Mosenergo and IMOEX on three days of 2025">

## How I searched

1. I take the [push rule](shape.md), up and down, and go through all of 2025. The Bank of Russia writes that the scheme was repeated several times per session, so I need days with two pushes or more.
2. I keep only "own" pushes: TGK-1, Mosenergo and the index went less than a third of the same way in the same minutes.
3. I remove 4 days with OGK-2 dividend news: 23 May, 25 June, 15 September, 22 October. The biggest pushes of the year were there, up to 9.1% in a few minutes.

## What I found

| | Days with two "own" pushes or more, of 253 | Days in a row |
|---|---|---|
| **OGK-2** | **15** | **5 pairs** |
| TGK-1 | 7 | 0 |
| Mosenergo | 6 | 1 pair |

The rule is the same for all three. OGK-2 has about twice as many such days, and they come in a row: 16, 17 and 20 January, 27 and 28 February, 6, 7 and 8 August. If I throw 15 days over the year at random, I get 5 pairs or more in 0.1% of cases.

I removed dividend days only for OGK-2, so if anything this comparison helps the neighbours.

| Day | Pushes up | Down | Biggest | OGK-2 that day | IMOEX that day | News |
|---|---|---|---|---|---|---|
| ~~16 Jan~~ | 3 | 0 | 3.30% | +10.8% | +2.4% | market +2.4% |
| 17 Jan | 1 | 1 | 1.75% | −0.4% | +1.1% | not found |
| 20 Jan | 1 | 1 | 2.98% | −0.6% | −0.5% | not found |
| 14 Feb | 3 | 0 | 8.39% | +0.7% | −0.6% | not found, rate decision that day |
| 27 Feb | 1 | 1 | 2.01% | −4.3% | −1.1% | not found |
| 28 Feb | 1 | 2 | 4.61% | +1.9% | −1.1% | not found |
| ~~5 May~~ | 1 | 1 | 1.40% | −3.2% | −3.4% | market −3.4% |
| ~~9 Jul~~ | 0 | 2 | 1.28% | −4.1% | −2.2% | market −2.2% |
| 22 Jul | 3 | 0 | 1.67% | +4.1% | +0.1% | not found |
| 6 Aug | 3 | 0 | 2.21% | +3.8% | −0.6% | not found |
| ~~7 Aug~~ | 2 | 0 | 1.73% | +4.2% | +3.9% | market +3.9% |
| 8 Aug | 1 | 1 | 1.87% | +3.2% | +1.7% | not found |
| 21 Aug | 0 | 2 | 1.35% | −3.5% | −1.97% | not found |
| 30 Sep | 0 | 2 | 1.81% | −0.3% | +0.1% | not found, waiting for dividends |
| ~~9 Oct~~ | 1 | 1 | 1.29% | +2.7% | +3.0% | market +3.0% |

**News.** I searched for OGK-2 news around each of the 15 days, and for 16 January, 14 and 28 February, 22 July and 6 August I also read the market reviews. I didn't find any news of the company itself for any of them. I crossed out five days: the market moved more than 2%, and then a push in one stock means less. 10 are left.

**14 February** stands out the most. From 11:15 to 11:18 the price rose almost 8%, with 80 mln rubles traded in three minutes. TGK-1 moved after it only at 11:19. At 12:28 there was one more push, 3.4%, and half an hour later almost nothing was left of it. By the end of the day 0.7% was left of the whole rise. OGK-2 was named [among the leaders](https://www.finmarket.ru/analytics/6342584), but nobody gave a reason. It was also a rate decision day, but the decision came at 13:30, after all three pushes.

**28 February** is the closest to what the Bank of Russia describes. From 15:02 to 15:07 up 4.4%, and by 15:09 almost all of it was gone. TGK-1 and Mosenergo stood still.

**22 July and 6 August** have three pushes up each. OGK-2 rose about 4% on each day, the neighbours and the market didn't. The report on power output came out on [24 July](https://research.rencap.ru/report/10770/download), two days later. On 6 August the market jumped on news about the talks, but [after 20:00](https://expert.ru/finance/peregovory-ozhivili-bykov), and the pushes were at 10:36, 15:33 and 17:02.

## What it doesn't prove

These are candidates, not found days. Only the exchange and the Bank of Russia see who traded.

## Data

[All pushes and what the others did in the same minutes](raw/OGKB_2025_own.txt). Moscow time, weekdays, 10:00 – 18:39.
