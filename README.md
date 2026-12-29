# moex-anomalies

Research on market reactions and price anomalies on the Moscow Exchange.
AI360, HSE University.

**Research note (English):** [PDF](paper/moex-anomalies.pdf)

## What I did

- Built a calendar of Bank of Russia rate decisions and collected minute and five-second market data from T-Invest.
- Measured how stocks, government bonds, and currencies moved around rate releases. Compared the same time windows on announcement days and ordinary Fridays, and checked how much individual meetings affected the results.
- Built a detector for short price spikes in five spot and futures instruments. Then ran a separate analysis where a jump could qualify regardless of whether it later reversed.

## Main findings

- **Rate decisions move the market much more in the first minute than they used to.** The average absolute first-minute move in IMOEX rose from **0.05% to 0.73%** when comparing the periods before and after July 2023. The first-hour move grew about **2.5×**. [Key rate results](results/key_rate/)
- **Trading picks up before the release.** Across the windows I tested, pre-release moves gave little evidence that the market was consistently moving in the direction it would take after the announcement. [Before the decision](results/pre_decision/)
- **Developers react more strongly than usual.** Their first-hour sensitivity to IMOEX was **2.11** on decision days and **1.26** on control days. The oil and gas group had nearly the same sensitivity on both. [Sector results](results/sectors/)
- **Sharp jumps have several outcomes.** Of **171 moves** on **103 dates**, **82** were back within one third of the original jump after five minutes, while **46** still held at least two thirds in the original direction. Comparable jumps at lower volume were too scarce to isolate the contribution of volume. [Jump analysis](results/flash/)

**18 December 2026.** I tested three predictions written before the meeting. The first minute accounted for 67.5% of the first-hour decline, and the late decline continued the next session. The ten-minute move (+0.127%) fell short of my 0.35% threshold. [Predictions and results](PREREG.md)

The controls, bootstrap, and other checks are described in [METHODS.md](METHODS.md).

## Results by topic

| Topic | What I measured |
| --- | --- |
| [Key rate](results/key_rate/) | Size and speed of the IMOEX reaction to rate decisions |
| [Before and around the decision](results/pre_decision/) | Pre-release movements, stocks and government bonds, and the press conference |
| [Sectors](results/sectors/) | How different groups of stocks move relative to IMOEX |
| [Flash spikes](results/flash/) | One-minute jumps and what prices do afterward |

## Structure

```
data/instruments.csv          all instruments: ticker, name, kind, uid
data/cb_kir_decisions.csv     decision dates, rate before / after
data/imoex_daily.csv          IMOEX daily candles since 2021
data/banks.csv                banks and Lukoil: tickers and uids
results/key_rate/             reaction to the decision
results/pre_decision/         week before, bonds, banks, press conference
results/sectors/              which sectors react to the rate
results/flash/                one-minute spikes
```
