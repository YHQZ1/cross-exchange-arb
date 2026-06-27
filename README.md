# cross-exchange-arb

## What this is

Most retail arbitrage backtests find a price gap between two exchanges, assume you can trade on it instantly and for free, and report a clean profit curve. That curve is almost always wrong, because it ignores three things that exist in the real world: how long it takes to act on the signal, what it costs to trade, and how much your own order moves the price against you.

This project builds the naive version first, then rebuilds it with those three things modeled using real, measured numbers instead of assumptions. The goal is to quantify the gap between "the backtest says this works" and "this actually works," and to show why that gap exists.

If you have a finance background: this is a study in execution cost and market impact, applied to a textbook arbitrage setup.
If you have a tech background: this is a data pipeline and analysis project, built to be honest about what its own numbers do and don't prove.

## The setup

Bitcoin trades on multiple exchanges at the same time. Prices on different exchanges can briefly diverge; for example, BTC/USDT might be quoted slightly higher on Binance than on OKX for a few seconds before the market corrects. In theory, you could buy on the cheaper exchange and sell on the more expensive one and pocket the difference.

In practice, capturing that difference requires:

- Seeing the price gap before it closes (limited by how fast your data arrives)
- Placing both trades before the gap closes (limited by network and exchange latency)
- Paying trading fees on both legs
- Filling your order without your own size pushing the price away from you (slippage, determined by how much liquidity sits in the order book at that moment)

A backtest that ignores all four of these will almost always show a profitable strategy. This project measures all four directly instead of assuming them away.

## What the project does, step by step

**1. Ingests live order book data from multiple exchanges**
Connects to Binance, OKX, and Bybit via their public WebSocket feeds and reconstructs the live limit order book (the full list of resting buy and sell orders, not just the best price) for BTC/USDT on each.

**2. Measures real latency**
Times actual round-trip API calls to each exchange over the data collection period, instead of guessing a number like "100ms." This becomes an input to the execution-aware backtest later.

**3. Detects arbitrage signals**
Scans the reconstructed order books for moments where the best bid on one exchange exceeds the best ask on another by more than the cost of trading, which is the textbook arbitrage condition.

**4. Runs a naive backtest**
Backtests the signal assuming instant, free, unlimited-size execution. This produces the "looks profitable" baseline that most simple projects stop at.

**5. Runs an execution-aware backtest**
Re-runs the same signal through a model that applies real measured latency (the gap may have closed by the time you could act), real exchange fee schedules, and slippage calculated by simulating how much of the order book your trade size would actually consume.

**6. Compares the two**
Reports the gap between the naive and execution-aware results directly: how much of the "profit" in the naive version disappears once real-world constraints are applied, and which constraint (latency, fees, or slippage) matters most.

**7. (Stretch) Models slippage with a learned function instead of a fixed assumption**
Instead of assuming a flat slippage percentage, a simple regression model is trained on the actual collected order book depth to predict expected slippage as a function of order size and prevailing liquidity. This replaces a guess with a measured relationship.

## Methodology notes (for rigor-focused readers)

- All signal detection and backtesting use a strict train/test split. The signal logic is defined and tuned only on the earlier portion of the data; performance is reported only on the later, untouched portion. No parameter is fit on data it is later evaluated on.
- The backtest is point-in-time correct: at every decision point, the model only has access to data that would have actually been available at that timestamp. No future information leaks into past decisions.
- Latency and fee numbers are measured or sourced from each exchange's published schedule, not assumed.
- Results are reported with the explicit caveat that historical order book replay cannot perfectly capture real execution (queue position, partial fills, and competing bots are simplified), and this limitation is stated rather than hidden.

## Tech stack

- **Ingestion:** Python, `asyncio` and `websockets`, one connector per exchange, normalized into a common order book event schema
- **Storage:** ClickHouse, chosen for fast time-series range scans over high-frequency order book snapshots
- **Analysis and backtesting:** Python, `pandas`, `numpy`, `scipy`
- **Slippage model (stretch):** `scikit-learn`, gradient boosting regression
- **Reporting:** a single Jupyter notebook containing the full narrative, from raw data to final comparison, plus exported charts

## Repository structure

```
cross-exchange-arb/
├── ingestion/          exchange WebSocket connectors, order book reconstruction, latency measurement
├── storage/            ClickHouse schema and insert helpers
├── analysis/           signal detection, naive backtest, execution-aware backtest, comparison logic
├── notebooks/          final narrative notebook
├── results/            output charts and summary tables
└── tests/              correctness checks, including an explicit no-lookahead test on the backtest logic
```

## How to run

```bash
# 1. install dependencies
pip install -r requirements.txt

# 2. set up exchange API access (read-only, public market data, no trading keys required)
cp .env.example .env

# 3. start data ingestion (run for at least several hours to collect a usable dataset)
python ingestion/run_ingestion.py

# 4. run the analysis pipeline
python analysis/compare.py

# 5. or open the full narrative notebook
jupyter notebook notebooks/final_report.ipynb
```

## Key finding

_[To be filled in once the backtest is run: state the naive return, the execution-aware return, and which single factor — latency, fees, or slippage — accounted for most of the gap between them.]_

## Limitations

- Built on public crypto market data, not the licensed futures/equity data used in institutional research; the methodology transfers, the specific numbers do not.
- Historical replay cannot fully simulate live execution: queue position relative to other orders, and the reactions of other market participants to your own trade, are both simplified.
- Latency was measured from a single physical location and network connection, not from a co-located server, so the absolute numbers understate what a professional setup would achieve.

## Why this project

Most introductory quant projects backtest a price signal and stop, reporting a clean equity curve as if that were the whole story. The interesting part of real systematic trading is usually what happens after the signal is found: whether it survives contact with real costs, real latency, and real liquidity constraints. This project is built around that second half of the problem.
