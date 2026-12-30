# Sectors

[Русская версия](README.ru.md)

Who reacts to the key rate the most. If I know the normal reaction of a sector, I can see when one stock does something strange.

<img src="img/sectors.svg" width="800" alt="Beta of six groups on decision days and control days">

Beta = how much a group moves when IMOEX moves 1% (slope, see [METHODS](../../METHODS.md)). First hour after the release (10:29 → 11:29 UTC), since Jul 2023, 26 pairs. Control = the same weekday a week earlier. On the right is the difference, blue means that zero is not in the interval. Only developers and big banks are like this.

| Group | Beta on decision days | Beta on control days | Difference, 95% |
|---|---|---|---|
| Developers (Samolet, LSR, Etalon, Glorax) | **2.11** | 1.26 | +0.86 [+0.43; +1.37] |
| Big banks (Sber, VTB, T) | 1.30 | 0.90 | +0.40 [+0.13; +0.63] |
| Mid banks (BSPB, Sovcombank, MTS Bank, MKB) | 1.13 | 0.87 | +0.26 [−0.27; +0.79] |
| Retail (X5, Magnit) | 1.20 | 1.46 | −0.26 [−1.26; +0.35] |
| Aeroflot | 1.69 | 1.54 | +0.15 [−0.41; +0.58] |
| Oil and gas (Lukoil, Rosneft, Gazprom) | 0.87 | 0.85 | +0.02 [−0.23; +0.21] |

- **Developers** move about 2× the index when the rate comes out, on an ordinary day about 1.3×. Their sales live on mortgages and their debt on the key rate, so it makes sense. Samolet 2.4, LSR 2.5, Etalon 1.6.
- **Big banks** also get more sensitive on decision days (1.3 vs 0.9), less than developers.
- **Oil and gas** doesn't care: same beta as on any day, below 1. Their money is in dollars and oil, not in the rate.
- Retail, Aeroflot and mid banks: no clear difference, intervals too wide.

Without 20 Dec 2024 it still holds: +0.81 [0.32; 1.45] for developers and +0.32 [0.08; 0.60] for big banks.

I hoped that developers minus oil and gas would be a cleaner "rate only" measure than the index. On decision days it goes with bonds at corr +0.85, but with IMOEX itself at +0.92, so here it's basically the index times a number. It could still help on days when the market moves for other reasons (sanctions, oil), I haven't checked that.

Raw: [`sectors.txt`](raw/sectors.txt).
