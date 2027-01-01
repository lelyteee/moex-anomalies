# moex-anomalies

[Русская версия](README.ru.md)

Price anomalies on the Moscow Exchange and how the market reacts to Bank of Russia rate decisions.
AI360, HSE University.

**Research note:** [English](paper/moex-anomalies-en.pdf), [Russian](paper/moex-anomalies-ru.pdf). 12 pages with charts: rate decisions, one-minute jumps and price pumps.

I compare the minutes around each rate decision with the same minutes a week earlier. I also look for sharp one-minute jumps on ordinary days.

## Rate decisions

<img src="results/key_rate/img/speed.svg" width="800" alt="How fast IMOEX reacts to the decision">

- Since July 2023 IMOEX moves **0.73%** in the first minute after the release, before that it was **0.05%**. The first hour grew about 2.5×. [Key rate](results/key_rate/)
- Before the release people trade about 2× more than usual, but the price doesn't show where the market will go. [Before the decision](results/pre_decision/)
- Developers and big banks react more than on an ordinary day. For developers it's **2.11%** per 1% of IMOEX against **1.26%**. [Sectors](results/sectors/)

Before the meeting of 18 December 2026 I wrote down three predictions, two of them worked. [Predictions and results](PREREG.md)

## Jumps

<img src="results/flash/img/examples.svg" width="800" alt="Three real jumps, one-minute candles">

I found **171 jumps on 103 days**. After five minutes 82 of them came back and 46 stayed. From the 12 biggest 11 came back. Candles can't show if it was a mistake, a thin market or someone did it on purpose. [Jumps](results/flash/)

## Manipulation

<img src="results/manipulation/img/2023-11-01_KROT.svg" width="800" alt="Krasny Oktyabr, 1 November 2023">

I took 17 cases where the Bank of Russia found a pump. In **16 of 17** the price closed higher than the day before, on ordinary days it happens half the time. But only 4 of 17 stand out on their own. Then I made a rule from these days and ran it on the whole market of 2025 and 2026. [Manipulation](results/manipulation/)

How I count intervals, betas and control days is in [METHODS.md](METHODS.md).

## Topics

| Topic | Description |
| --- | --- |
| [Key rate](results/key_rate/) | Size and speed of the IMOEX reaction to rate decisions |
| [Before and around the decision](results/pre_decision/) | Pre-release movements, stocks and government bonds, and the press conference |
| [Sectors](results/sectors/) | How different groups of stocks move relative to IMOEX |
| [Flash spikes](results/flash/) | One-minute jumps and what prices do afterward |
| [Manipulation](results/manipulation/) | Known schemes, days from Bank of Russia cases and a search for similar ones in the whole market |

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
results/manipulation/         known schemes and days from the Bank of Russia list
```
