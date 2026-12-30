# Pre-registration

[Русская версия](PREREG.ru.md)

I've looked at the same 27 meetings from every side, so some of what I found can be fitted to noise. The honest check is new meetings, with rules fixed before them. No changing the rules after this commit.

## What I expect

1. **Big.** In the first 10 minutes after 10:30 IMOEX moves at least 0.35% (5× an ordinary day, see [`faster.txt`](results/key_rate/raw/faster.txt)).
2. **Fast.** The first minute is more than half of the first hour, same direction.
3. **Continuation.** The direction of 13:00–15:39 on the decision day continues the next session.

## What I only record

4. **Before the release.** Buys minus sells in IMOEXF at 10:25–10:29 from the live record. I expect it doesn't guess the direction.

## Results

| Meeting | 1. Big | 2. Fast | 3. Continuation | 4. Before |
|---|---|---|---|---|
| 18 Dec 2026 | Fail | Pass | Pass | No trade-side data |

On 18 December I checked the three predictions against IMOEX:

1. **Size.** After ten minutes the index was 0.127% above its pre-release level. The absolute move fell short of the 0.35% threshold.
2. **Speed.** The index fell 0.361% in the first minute and 0.535% in the first hour. Both moves were down, and the first was 67.5% of the second, above the 50% threshold.
3. **Continuation.** IMOEX fell 0.410% in the late window. Its close fell from 2176.04 on Friday to 2174.51 on Saturday, 19 December (-0.070%, T-Invest). The direction matched.

4. **Before the release.** Not checked. For buys minus sells I needed the live record of trades, and I have no such record for this meeting. The candles give only total volume, so I can't say if the imbalance guessed the direction or not.

I deleted point 4 from this file after the meeting, in the commit "small fix", and then put it back with the same words. The three predictions didn't change.
