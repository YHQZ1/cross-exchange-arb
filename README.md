# cross-exchange-arb

**Cross-exchange cryptocurrency arbitrage research, with execution costs taken seriously.**

This project detects price discrepancies for the same asset across multiple exchanges, backtests them the way most introductory projects do (assuming free, instant, unlimited-size execution), and then rebuilds the backtest with real measured latency, real exchange fee schedules, and real order-book-depth-based slippage. The result is a direct, quantified answer to the question every naive arbitrage backtest avoids: how much of that profit actually survives contact with the real market.

---

## Table of Contents

- [Motivation](#motivation)
- [The Core Problem](#the-core-problem)
- [What This Project Does](#what-this-project-does)
- [System Architecture](#system-architecture)
- [Methodology](#methodology)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Setup and Installation](#setup-and-installation)
- [Usage](#usage)
- [Results](#results)
- [Limitations and Honest Caveats](#limitations-and-honest-caveats)
- [Future Work](#future-work)
- [Background and Further Reading](#background-and-further-reading)

---

## Motivation

A large fraction of publicly shared retail arbitrage and signal-backtesting projects share the same flaw: they find a price discrepancy or a statistical edge, simulate trading on it with no friction, and present a clean, upward-sloping equity curve as proof of concept. That curve is almost never representative of what would happen in live trading, because it silently assumes away four things that determine whether an edge is real:

1. **Detection delay** — how long it takes between a price discrepancy appearing and your system observing it
2. **Action delay** — how long it takes to place and confirm an order after observing the opportunity
3. **Transaction cost** — the fees charged by each exchange on every trade
4. **Market impact** — the degree to which your own order, by consuming resting liquidity in the order book, moves the price against you before it fully fills

This project does not assume any of these. It measures them directly from real exchange data and folds them back into the backtest, so the final reported result reflects what would have actually been achievable, not what a frictionless simulation implies.

This distinction matters for anyone evaluating systematic trading strategies professionally: an edge that disappears once execution costs are modeled is not a smaller edge, it is not an edge at all.

## The Core Problem

Bitcoin and other major cryptocurrencies trade simultaneously on dozens of exchanges. Because each exchange maintains its own independent order book, the price of BTC/USDT on Binance and the price of BTC/USDT on OKX are not mechanically linked; they can briefly diverge before market participants (often automated bots) correct the imbalance.

In principle, a divergence creates a risk-free arbitrage opportunity: buy on the cheaper exchange, sell on the more expensive one, and capture the spread. In practice, the opportunity exists for a very short window, and capturing it requires beating both the natural correction of the market and every other participant attempting the same trade, while still paying real costs along the way.

The interesting research question is therefore not "do these discrepancies exist" (they reliably do), but "how much of the apparent profit from trading on them survives once realistic execution constraints are applied."

## What This Project Does

The pipeline proceeds through six explicit stages:

**1. Live order book ingestion**
Connects to the public WebSocket market data feeds of three exchanges (Binance, OKX, Bybit) and reconstructs the full limit order book for BTC/USDT on each, continuously, from incremental depth updates.

**2. Real latency measurement**
Independently measures actual round-trip API response times to each exchange over the full data collection window, producing an empirical latency distribution per exchange rather than an assumed constant.

**3. Arbitrage signal detection**
Scans the three synchronized order books for moments where the best bid on one exchange exceeds the best ask on another by more than the combined cost of trading both legs, the standard cross-exchange arbitrage condition.

**4. Naive backtest**
Backtests every detected signal under the simplifying assumption used by most introductory projects: instant execution, zero fees, unlimited size, no price impact. This is the deliberately unrealistic baseline.

**5. Execution-aware backtest**
Re-runs the identical set of signals through a second backtest that applies the empirically measured latency (the opportunity may have already closed by the time an order could be placed), the actual published fee schedule of each exchange, and slippage computed by simulating how much of the resting order book depth the trade size would consume.

**6. Comparative analysis**
Directly reports the gap between the naive and execution-aware results, decomposed by cause, so it is possible to state precisely how much of the apparent edge was destroyed by latency, by fees, and by slippage respectively.

An optional extension trains a lightweight regression model to predict slippage as a function of order size and prevailing order book depth, replacing a fixed slippage assumption with a measured, data-driven relationship.

## System Architecture

```
                    ┌─────────────────┐
                    │   Binance WS     │
                    └────────┬─────────┘
                             │
                    ┌─────────────────┐
                    │    OKX WS        │──────┐
                    └────────┬─────────┘      │
                             │                │
                    ┌─────────────────┐       │
                    │   Bybit WS       │──────┤
                    └────────┬─────────┘      │
                             │                │
                             ▼                ▼
                    ┌──────────────────────────────┐
                    │   Order Book Reconstruction    │
                    │   (per-exchange local state)   │
                    └────────────────┬─────────────┘
                                     │
                                     ▼
                    ┌──────────────────────────────┐
                    │         ClickHouse              │
                    │  (order book snapshots,        │
                    │   trades, measured latency)    │
                    └────────────────┬─────────────┘
                                     │
                       ┌─────────────┴─────────────┐
                       ▼                            ▼
            ┌────────────────────┐       ┌────────────────────────┐
            │   Naive Backtest    │       │ Execution-Aware        │
            │ (no friction)       │       │ Backtest (real fees,   │
            │                     │       │ latency, slippage)     │
            └──────────┬──────────┘       └───────────┬────────────┘
                       │                              │
                       └──────────────┬───────────────┘
                                      ▼
                          ┌───────────────────────┐
                          │   Comparative Report    │
                          │ (gap, attributed cause) │
                          └───────────────────────┘
```

## Methodology

The credibility of this project rests on a small number of explicit methodological commitments, stated here rather than left implicit:

**Train/test separation.** All signal detection thresholds and model parameters are determined using only the earlier portion of the collected dataset. Final performance, in both the naive and execution-aware backtests, is reported exclusively on the later, untouched portion. No parameter is evaluated on the data it was tuned against.

**Point-in-time correctness.** At every simulated decision point, the backtest has access only to information that would have been available at that exact timestamp. No future order book state, trade, or price is permitted to leak into an earlier decision, which is the most common and most easily overlooked source of artificially inflated backtest performance.

**Empirical, not assumed, frictions.** Latency is measured directly from real API calls made during the data collection period. Fees are taken from each exchange's published, current fee schedule. Slippage is computed by simulating the consumption of actual recorded order book depth at the time of the trade, not estimated from a flat percentage.

**Explicit decomposition of the gap.** Rather than reporting a single aggregate "real-world return," the analysis isolates the individual contribution of latency, fees, and slippage to the total gap between the naive and execution-aware results, so the binding constraint is identified rather than obscured.

## Tech Stack

| Layer                     | Technology                         | Rationale                                                                                                                        |
| ------------------------- | ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Ingestion                 | Python, `asyncio`, `websockets`    | Concurrent handling of multiple exchange streams without the overhead of a multi-language pipeline                               |
| Storage                   | ClickHouse                         | Columnar, time-series-oriented storage suited to high-frequency order book snapshot data and fast range scans during backtesting |
| Analysis and backtesting  | Python, `pandas`, `numpy`, `scipy` | Standard, auditable tooling for signal detection and statistical evaluation                                                      |
| Slippage model (optional) | `scikit-learn`                     | Lightweight gradient boosting regression, kept intentionally simple since the contribution is the framing, not model complexity  |
| Reporting                 | Jupyter Notebook, `matplotlib`     | Single coherent narrative from raw data to final comparison                                                                      |

## Repository Structure

```
cross-exchange-arb/
├── ingestion/
│   ├── exchange_clients/
│   │   ├── binance_ws.py
│   │   ├── okx_ws.py
│   │   └── bybit_ws.py
│   ├── orderbook.py
│   ├── latency.py
│   └── run_ingestion.py
├── storage/
│   ├── schema.sql
│   └── db.py
├── analysis/
│   ├── signal.py
│   ├── backtest_naive.py
│   ├── backtest_real.py
│   ├── slippage_model.py
│   └── compare.py
├── notebooks/
│   └── final_report.ipynb
├── results/
│   ├── naive_equity_curve.png
│   ├── execution_aware_equity_curve.png
│   └── comparison_summary.csv
├── tests/
│   ├── test_orderbook.py
│   └── test_backtest.py
├── requirements.txt
├── .env.example
└── README.md
```

## Setup and Installation

```bash
git clone https://github.com/<your-username>/cross-exchange-arb.git
cd cross-exchange-arb

python -m venv venv
source venv/bin/activate

pip install -r requirements.txt

cp .env.example .env
# populate .env with read-only public API access where required;
# no exchange trading keys are needed since the project never places live orders
```

ClickHouse must be running locally or accessible remotely. To run it locally via Docker:

```bash
docker run -d --name clickhouse-server -p 8123:8123 -p 9000:9000 clickhouse/clickhouse-server
python storage/db.py --init  # applies schema.sql
```

## Usage

**Step 1: Collect data.** Run ingestion for an extended period to build a usable dataset (recommended minimum: several hours across normal and volatile market conditions).

```bash
python ingestion/run_ingestion.py
```

**Step 2: Run the analysis pipeline.**

```bash
python analysis/compare.py
```

This detects signals, runs both backtests, and writes the comparison summary to `results/`.

**Step 3: Review the full narrative.**

```bash
jupyter notebook notebooks/final_report.ipynb
```

## Results

_This section is intentionally left as a template, to be completed with real output once the pipeline has been run against collected data. Reporting placeholder or assumed numbers here would defeat the purpose of the project._

| Metric                                   | Naive Backtest | Execution-Aware Backtest |
| ---------------------------------------- | -------------- | ------------------------ |
| Total signals detected                   | —              | —                        |
| Signals still profitable after frictions | —              | —                        |
| Cumulative return                        | —              | —                        |
| Sharpe ratio                             | —              | —                        |
| Gap attributed to latency                | —              | n/a                      |
| Gap attributed to fees                   | —              | n/a                      |
| Gap attributed to slippage               | —              | n/a                      |

**Headline finding:** _[one to two sentences stating the naive return, the execution-aware return, and which single friction accounted for the majority of the gap between them]_

## Limitations and Honest Caveats

- **Asset class.** Built on publicly available cryptocurrency exchange data rather than licensed futures or equity tick data. The methodology generalizes directly; the specific numerical results do not.
- **Execution realism ceiling.** Historical replay cannot fully reproduce live execution: queue position relative to other resting orders, and the strategic reactions of other market participants to one's own order, are both simplified rather than modeled.
- **Infrastructure realism ceiling.** Latency was measured from a single standard network connection and physical location, not from infrastructure co-located with the exchanges. Professional market-making and arbitrage operations achieve materially lower latency than what is reported here, meaning the results in this project likely understate what is achievable with institutional infrastructure, not overstate it.
- **No live capital at risk.** This project is a research and backtesting exercise. No trading keys are used and no live orders are placed at any point.

## Future Work

- Extend the execution-aware model to account for partial fills and queue position explicitly, rather than assuming full fills at simulated depth.
- Incorporate a fourth and fifth exchange to study whether the size of the friction-adjusted gap scales with the number of venues monitored.
- Compare the empirically measured slippage model against the simpler fixed-percentage assumption directly, to quantify how much the modeling choice itself affects the conclusion.

## Background and Further Reading

This project sits at the intersection of two ideas worth understanding independently: the mechanics of limit order books and market microstructure, and the standard pitfalls of backtesting (look-ahead bias, survivorship bias, and unrealistic execution assumptions) that apply to any systematic trading research, regardless of asset class.
