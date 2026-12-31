# Before and around the decision

[Русская версия](README.ru.md)

If someone knew the decision before 10:30, I would expect more trading and a price that already goes the right way. Here I check this, and also bonds, banks and the press conference.

Times are UTC: the decision is at **10:30 UTC = 13:30 Moscow**, the press conference at **12:00 UTC = 15:00 Moscow**. **RGBI** is the government bond index. RGBI up = the decision was softer than the market expected, down = harder, so I use it as a measure of **surprise**. **corr** is from −1 to +1, the **noise level** (about ±0.30–0.39 here) is what random numbers would give.

## More trading before the release

<img src="img/volume.svg" width="800" alt="Trading volume in the last half hour before the release">

I took big stocks and made them different on purpose: the rate matters a lot for Sber and VTB, and much less for Lukoil, Gazprom and Rosneft.

Median of SBER, VTBR, LKOH, GAZP, ROSN and IMOEXF, 1 is an average minute of 10:00–10:24 on the same day. I can't take the norm later than 10:24: 10:25–10:29 are the minutes I'm checking, and after 10:30 it's already the reaction. Volume starts to grow about five minutes before the release, and the last minute is about 4× normal. On control days nothing happens.

On the right is the average of the last five minutes, one line is one meeting. It's 2.10 on decision days and 0.92 a week earlier, difference 1.19 [0.57; 1.90] (the 95% interval in brackets), and it went up on 21 of 27 meetings. The interval comes from **bootstrap**: many times I pick dates at random from my list (one date can be picked twice), count again each time and see how the result moves. 95% of the answers are inside the interval ([more](../../METHODS.md)). Before July 2023 there was nothing like this (1.02 and 1.16).

## But no direction

<img src="img/direction.svg" width="800" alt="IMOEX before and after the decision">

Horizontal is the move before the release, vertical is the move after. If the market knew the answer, the dots would be in the blue corners. The morning and the first hour went the same way on 11 of 26 days, the last five minutes and the first minute on 11 of 27. A coin is not worse.

So people trade more, but I can't see that they know something. They can just close risky positions or get ready for the release.

## Stocks and bonds

<img src="img/bonds.svg" width="800" alt="First hour: government bonds and IMOEX">

First hour after the release, one dot is one meeting. Horizontal is bonds, vertical is stocks. The line is drawn to be as close as possible to all the dots. Its slope says how many percent IMOEX moves on average when RGBI moves 1%: here it's 2.2%. So if bonds go up 1%, stocks go up 2.2% on average. The closer the dots are to the line, the tighter the link. The grey dashed line is the same line without 20 Dec 2024. Stocks and bonds went the same way on 23 of 27. The correlation is 0.90, but a lot of it is one dot in the corner: on 20 Dec 2024 many expected a hike and the rate stayed at 21%. Without it I get 0.70.

## Details

**1. The week before tells nothing.** Neither the index nor bonds in the week before predict the reaction (all correlations inside the noise). The week before looks like any other week. Sometimes the market moved a lot in it, but for other reasons: for example, +8% before 14 Feb 2025 was the news about Russia–US talks, not the rate.

**2. Bonds explain the stock reaction.**

| Time after the decision | corr bonds vs stocks | Same direction |
|---|---|---|
| 1 minute | +0.64 | 31 of 44 |
| 5 minutes | +0.67 | 30 of 44 |
| 60 minutes | **+0.86** | 32 of 44 |
| 60 minutes, since Jul 2023 | **+0.90** | 23 of 27 |
| same, without 20 Dec 2024 | +0.70 | |

Softer than expected → stocks up. Harder → stocks down. The surprise decides the direction, not the decision itself.

How solid is 0.90: bootstrap gives the interval [0.50; 0.98], without 20 Dec 2024 it's 0.70, rank corr 0.74. So the link is strong, but 0.90 is the optimistic end.

And there's a catch. The first minute of IMOEX predicts where RGBI goes over the next hour (corr +0.70), the other way it doesn't work (−0.44). It's about how the indices are counted. IMOEX is made of the last prices of stocks and changes at once. RGBI is made of bonds, and for each bond it takes the average price of trades, where old trades are still inside. So RGBI is late, and a part of its move comes after stocks. It's a good hint about the surprise, but not a clean outside measure of it.

**3. Why the reaction became 15× bigger in 2023.**

| | before Jul 2023 | since Jul 2023 | × |
|---|---|---|---|
| Size of the surprise (bonds, first hour) | 0.08% | 0.33% | 4 |
| Index move per 1% of bonds | 0.75% | 2.20% | 3 |

The Bank started to surprise more (4×) and stocks started to react more to the same surprise (3×). 4 × 3 ≈ 12–15. But after the catch in finding 2 I don't trust this split: if RGBI partly follows stocks, "bigger surprise" and "more sensitive" get mixed. The "before" sensitivity is also rough, surprises were tiny then. To split it properly I need a surprise measure that doesn't depend on stocks, like analyst consensus.

**4. Rate cuts in 2025–2026.** A cut should be good for stocks, but on 8 of 10 such days the index fell. In 6 of the cuts bonds fell too, so the market wanted more, and there the index fell every time. What matters is not the cut itself but whether it matched the expectations.

**5. Banks swing more, but the whole market moves together.** Since Jul 2023, first hour:

| Stock | per 1% of IMOEX | per 1% of bonds | corr with bonds | share of the hour done in the first minute |
|---|---|---|---|---|
| T-Technologies | 1.43 | 3.32 | 0.91 | 100% |
| VTB | 1.35 | 3.08 | 0.88 | 75% |
| Sberbank | 1.10 | 2.49 | 0.90 | 93% |
| Bank Saint Petersburg | 1.00 | 2.21 | 0.81 | 93% |
| IMOEX | 1.00 | 2.20 | 0.90 | 84% |
| Lukoil (for comparison) | 0.74 | 1.60 | 0.79 | 91% |

T-Technologies and VTB react about 1.4× stronger than the index, Lukoil weaker. VTB is the slowest, but too little to trade on.

**6. Moves before the announcement go through the whole market.** The strange 10:29 minutes happen on the same days for every stock:

| Date | Sberbank | VTB | T | BSPB | Lukoil | After |
|---|---|---|---|---|---|---|
| 6 Jun 2025 | −1.14% | −0.31% | −2.40% | −0.33% | −0.43% | up |
| 24 Jul 2026 | +0.34% | +0.35% | +0.39% | +0.36% | +0.31% | up |
| 11 Sep 2026 | +0.73% | +0.86% | +0.87% | +0.34% | +1.19% | down |

On 11 Sep 2026 Lukoil, which cares least about the rate, moved the most. I have no explanation for these moves yet.

**7. Small banks.** Since Jul 2023, first hour:

| Bank | Minutes with trades (of 75) | per 1% of IMOEX | corr with bonds |
|---|---|---|---|
| Sovcombank | 75 | 1.40 | 0.89 |
| MTS Bank | 68 | 0.88 | 0.82 |
| MKB | 65 | 1.17 | 0.83 |
| Zaymer | 50 | 0.64 | 0.84 |
| Rosbank | 41 | 0.56 | 0.43 |
| Avangard | 25 | 0.44 | 0.74 |
| Kuznetsky | 22 | 1.23 | 0.48 |

The rarer a stock trades, the weaker and more random its reaction: there are no trades, so the price just stays old. Nothing suspicious before the announcement: 4 bigger moves, two on the market-wide day 11 Sep 2026 and two in Avangard and Kuznetsky, which almost nobody trades.

Sovcombank swings the most of all banks (1.39% average move in the first hour), but per unit of surprise it is like T and VTB. The extra swing is its own noise, mostly from 2–3 big drops (26 Jul 2024: −4.95%).

**8. The press conference is a second event.** Average index move since Jul 2023:

| Time (UTC) | Decision day | Same time a week earlier |
|---|---|---|
| 11:29 → 11:59, before it | 0.21% | 0.11% |
| 11:59 → 12:30 | **0.33%** | 0.10% |
| 11:59 → 13:00 | 0.44% | 0.19% |
| 13:00 → close | 0.51% | 0.43% |

Before Jul 2023 there was no difference. The press conference explains most of the days where the end of the day was far from the first hour: 6 Jun 2025 (+0.51% in the first hour, then −1.11% during the press conference), 13 Sep 2024 (−1.45%, then +1.16%), 24 Jul 2026 (+1.46%). Bonds move with stocks during it, but weaker (corr +0.48): the market reacts to words about the future. The first hour does not tell where the press conference will go.

**9. Key meetings vs regular ones.** Four times a year (Feb, Apr, Jul, Oct, plus 15 Sep 2023) the Bank also publishes a new forecast, including where the rate is going in the next years.

| Since Jul 2023 | Key (15) | Regular (12) |
|---|---|---|
| index move, first hour | 0.65% | 1.15% |
| bond surprise | 0.28% | 0.39% |
| corr bonds vs stocks | +0.63 | **+0.96** |
| move not explained by bonds | 0.43% | 0.32% |

On regular meetings bonds explain the stock reaction almost completely. On key meetings much worse: part of the surprise is in the forecast, and the bond index catches it badly. But it's only 15 vs 12 meetings: a random split of the same meetings gives the same or bigger difference in 29% of cases, so this is an idea, not a result. 15 Sep 2023, when stocks went most against bonds (+0.78% while bonds −0.40%), was a key meeting.

**10. News on the strange days.** Days where stocks moved far from what bonds explain, checked against the news. The last column is my guess how much the news explains the move. It's easy to find a fitting news story afterwards, so "yes" only means "looks right".

| Date | Decision | What the news says | Explains it? |
|---|---|---|---|
| 24 Oct 2025 (key) | cut 17 → 16.5% | the Bank raised its average rate forecast for 2026 to 13–15% (was 12–13%); analysts called it more negative than the cut itself. Two days earlier the US sanctioned Rosneft and Lukoil | **Partly.** The rise in the first minute (+0.96%) looks like the cut, the fall over the hour (−1.42%) like the forecast. But they came out together, and there were sanctions too |
| 15 Dec 2023 | hike 15 → 16% | the Bank hinted the hiking cycle may be over. Same day: Sovcombank IPO, Lukoil dividend gap at the open | **Partly.** The hint fits the direction, but Lukoil and the IPO also moved the index that day |
| 11 Sep 2026 | hold at 14% | 23 of 30 economists expected a hold, yet the index fell about 1%. The media also saw a short jump at about 13:20 Moscow (2295 → 2317) before the release | **Partly.** The fall makes sense if the market hoped for a cut. The jump before the release is not explained |
| 24 Jul 2026 | cut 14.25 → 14% | most analysts expected a hold; the index fell more than 2% before the decision, then +1.06% at 13:30 | **Yes.** The cut was not expected, the index went up. The rise in the minutes before the release is not explained |
| 15 Sep 2023 (key) | hike 12 → 13% | hike of 100 bp was mostly expected; the Bank said more hikes were possible; the US sanctioned 150+ companies the same day | **No.** Stocks +0.78% while bonds −0.40% |

Sources: [Moscow Times 24.10.2025](https://ru.themoscowtimes.com/2025/10/24/obobschenie-tsbr-ponizil-stavku-do-1650-povysiv-ee-traektoriyu-na-sleduyuschiy-god-a178296), [Investfuture 15.12.2023](https://investfuture.ru/articles/stavka-16-ts-b-tushit-pozhar-v-ekonomike-lukoyl-uronil-rynok-moschniy-start-sovkombanka-novosti), [Vedomosti 11.09.2026](https://www.vedomosti.ru/investments/news/2026/09/11/1228155-indeks-snizilsya), [Kommersant 24.07.2026](https://www.kommersant.ru/doc/8843967), [Prime 24.07.2026](https://1prime.ru/20260724/aktsii-871749704.html), [Investfuture 15.09.2023](https://investfuture.ru/articles/ts-b-povysil-stavku-chto-dalshe-otskok-mosbirzhi-novye-sanktsii-i-zoloto-na-kolyme-novosti).

**11. Developers don't move before the release.** If someone knew the decision, developers would be the best place to trade it: after the release they move about 2× the index (here developers minus IMOEX after 10:30 goes with IMOEX at corr +0.90). And they get less attention than the futures. So I checked: does Samolet, LSR, Etalon, Glorax (average) minus IMOEX before 10:30 go the way the market goes after?

| Since Jul 2023, 27 decisions | corr with IMOEX after | same direction | control days corr |
|---|---|---|---|
| morning 07:00–10:29 | −0.28 | 11 of 27 | +0.13 |
| 10:00–10:29 | −0.12 | 13 of 27 | −0.04 |
| 10:24–10:29 | −0.29 | 9 of 27 | +0.29 |

All inside the noise (±0.38), and if anything the wrong way. In the last 5 minutes developers move more than usual relative to the index (0.17% vs 0.07% on control days), but in random directions. So more trading before the release, no knowledge, same as with the index and banks. Maybe this kind of trading has to be caught in some other way, for example in single trades and the order book, not in candles.

**12. No "pre-FOMC drift" here.** In the US stocks rise in the day before Fed decisions (Lucca and Moench, 2015), and nobody knows exactly why. If it was here too, the market would go a clear way even before the decision. In the morning IMOEX really goes up more often, so I compared it with the control day of each meeting.

| Since Jul 2023, 26 pairs | decision | up | control | difference, 95% |
|---|---|---|---|---|
| previous close → 10:29 | +0.24% | 19 of 26 | +0.24% | +0.00 [−0.51; +0.51] |
| 07:00 → 10:29 | +0.19% | 20 of 26 | −0.00% | +0.20 [−0.10; +0.50] |
| 07:00 → 08:30 | +0.12% | 16 of 26 | −0.01% | +0.14 [−0.11; +0.37] |
| 08:30 → 10:29 | +0.07% | 14 of 26 | +0.01% | +0.06 [−0.24; +0.35] |

The morning goes up on 20 of 26 decision days, but against its own control day the difference includes zero. And over the whole time from the previous close it's exactly the same as the control: the morning rise just makes up for a weaker night. The morning also doesn't guess where the market goes after the release (corr +0.23, same sign 11 of 26, noise ±0.39). So I don't see a rise like in the US here.

**13. Fear before the decision.** In the US the option market expects bigger moves before a Fed decision and calms down right after. Here with RVI (the "fear index", from option prices), daily closes, change in % of the RVI level, vs all other Fridays.

| Since Jul 2023, 27 decisions | decision | other Fridays | difference, 95% | RVI went down |
|---|---|---|---|---|
| 5 sessions before | +2.98% | −0.01% | +3.00 [−1.73; +8.18] | 10 of 27 |
| the decision day | −1.04% | −0.02% | −1.02 [−3.56; +1.62] | 18 of 27 |
| the day after | +4.25% | +2.94% | +1.32 [−1.95; +5.04] | 4 of 27 |

The shape is the US one: fear goes up in the days before, down on the day itself in 18 of 27 meetings. But every interval includes zero, and before Jul 2023 it was the other way (−3.9% in the 5 sessions before). The day after is a Monday, and RVI goes up on Mondays anyway. So the option market barely prices the meeting in advance.

## Raw data

| File | What |
|---|---|
| [`index_week.txt`](raw/index_week.txt) | index in the week and the day before each decision |
| [`bonds.txt`](raw/bonds.txt) | bonds vs stocks after the decision, 44 decisions since Apr 2021 |
| [`bonds_check.txt`](raw/bonds_check.txt) | how solid the link between bonds and stocks is |
| [`banks.txt`](raw/banks.txt) | Sberbank, VTB, T-Technologies, Bank Saint Petersburg, Lukoil (for comparison) |
| [`small_banks.txt`](raw/small_banks.txt) | small and rarely traded banks |
| [`press.txt`](raw/press.txt) | the press conference vs the same time a week earlier |
| [`dev_leak.txt`](raw/dev_leak.txt) | developers before the release |
| [`morning_check.txt`](raw/morning_check.txt) | the morning before the decision vs the control day |
| [`rvi.txt`](raw/rvi.txt) | RVI around decisions |
