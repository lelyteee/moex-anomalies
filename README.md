# moex-anomalies

[Русская версия](README.ru.md)

Price anomalies on the Moscow Exchange and how the market reacts to Bank of Russia rate decisions.
AI360, HSE University.

**Research note (English):** [PDF](paper/moex-anomalies.pdf). This is an older version from 8 December 2026, the newest results are in this README.

I compare the minutes around each rate decision with the same minutes a week earlier. Then I look for sharp one-minute jumps on ordinary days. The data is minute and five-second candles from T-Invest.

## Rate decisions

<img src="results/key_rate/img/speed.svg" width="800" alt="How fast IMOEX reacts to the decision">

- Since July 2023 IMOEX moves **0.73%** in the first minute after the release, before that it was **0.05%**. The first hour grew about 2.5×. [Key rate](results/key_rate/)
- Before the release people trade about 2× more than usual, but the price doesn't show where the market will go. [Before the decision](results/pre_decision/)
- Developers and big banks react more than on an ordinary day. For developers it's **2.11%** per 1% of IMOEX against **1.26%**. [Sectors](results/sectors/)

Before the meeting of 18 December 2026 I wrote down three predictions, two of them worked. [Predictions and results](PREREG.md)

## Jumps

<img src="results/flash/img/examples.svg" width="800" alt="Three real jumps, one-minute candles">

I found **171 jumps on 103 days**. After five minutes 82 of them came back and 46 stayed. From the 12 biggest 11 came back. Candles can't show if it was a mistake, a thin market or someone did it on purpose. [Jumps](results/flash/)

How I count intervals, betas and control days is in [METHODS.md](METHODS.md).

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
