# Hype Trading System

> Full trading infrastructure for Hyperliquid perpetual futures — from data collection to live deployment.

---

## What It Is

A production-grade algorithmic trading system designed for Hyperliquid perpetual futures markets. The system covers the entire lifecycle: market data collection, strategy backtesting, live trading execution, and infrastructure deployment — each in a dedicated repository with clear separation of concerns.

---

## Repository Structure

```
hype-market-data/    ← Time-series data collection + storage
hype-backtest/       ← Strategy backtesting framework
hype-trading/        ← Live trading engine
hype-deploy/         ← Infrastructure deployment
```

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────┐
│                      DATA LAYER                              │
│                                                              │
│  Hyperliquid API ──┐                                         │
│                    ├──→ Collector Container                  │
│  Binance API ──────┘        │                                │
│  (fallback)                 ▼                                │
│                       TimescaleDB                            │
│                    (time-series store)                       │
└──────────────────────────────────────────────────────────────┘
                              │
┌──────────────────────────────────────────────────────────────┐
│                    STRATEGY LAYER                            │
│                                                              │
│  BacktestEngine ←── TimescaleDB                              │
│       │                                                      │
│       ▼                                                      │
│  BaseStrategy ←── Unified abstraction for all strategies     │
│       │                                                      │
│  ┌────┴────┐                                                 │
│  │Strategy1│ │Strategy2│ │StrategyN│                         │
│  └─────────┘                                                 │
└──────────────────────────────────────────────────────────────┘
                              │
┌──────────────────────────────────────────────────────────────┐
│                    EXECUTION LAYER                           │
│                                                              │
│  Trading Engine                                              │
│       ├── Risk Manager (leverage-aware)                      │
│       ├── Order Router                                       │
│       └── Position Tracker                                   │
│                                                              │
│  Hot Deploy System                                           │
│       └── Live strategy swap (<30s, no restart)              │
└──────────────────────────────────────────────────────────────┘
                              │
┌──────────────────────────────────────────────────────────────┐
│                 INFRASTRUCTURE LAYER                         │
│                                                              │
│  Docker Compose ──→ All services containerized              │
│  GitHub Actions ──→ CI/CD pipeline                          │
│  Discord         ──→ Alerts and notifications               │
└──────────────────────────────────────────────────────────────┘
```

---

## hype-market-data

**Purpose**: Reliable, self-healing market data collection and storage.

**Key features**:
- Collects OHLCV, funding rates, open interest, liquidation data
- TimescaleDB backend with hypertable partitioning for efficient time-range queries
- Self-healing collector: automatically reconnects on API failures, backfills gaps
- Binance fallback: when Hyperliquid data is unavailable, falls back to Binance for the same instrument
- Health endpoint: exposes data freshness metrics for monitoring
- Discord alerts on collection failures or data quality issues

**Data quality guarantees**:
- Gap detection: identifies and backfills missing candles
- Deduplication: handles duplicate records from reconnect scenarios
- Integrity checks: validates OHLCV relationships (high >= low, close within range)

---

## hype-backtest

**Purpose**: Fast, realistic strategy backtesting with production-parity execution simulation.

**Key features**:
- Reads directly from TimescaleDB (same data store as live trading)
- Simulates Hyperliquid fee structure (maker/taker, funding)
- Slippage modeling based on historical order book depth
- Unified `BaseStrategy` class: all strategies implement the same interface for seamless live/backtest portability
- Walk-forward testing support to avoid overfitting
- Performance report generation: Sharpe, max drawdown, win rate, profit factor

**BaseStrategy interface**:
- Strategies define entry signals, exit signals, and position sizing
- Risk parameters (max leverage, position size, stop loss) are declared, not computed — the risk manager enforces them

---

## hype-trading

**Purpose**: Live trading engine with a focus on risk management and operational reliability.

**Key features**:

**Risk Manager** (leverage-aware):
- Hard position size limits per instrument
- Dynamic leverage caps based on recent volatility
- Portfolio-level exposure limits
- Drawdown circuit breakers: reduces position sizes automatically under drawdown
- All risk parameters configurable without restart

**Hot Strategy Deploy**:
- Load new or updated strategies into a running engine in under 30 seconds
- No engine restart required
- Atomic swap: old strategy positions are closed before new strategy activates
- Rollback support: can revert to previous strategy on failure

**Operational reliability**:
- Automatic reconnect on WebSocket disconnection
- Order state reconciliation on startup (handles crash recovery)
- Idempotent order submission (prevents duplicate orders on retry)

---

## hype-deploy

**Purpose**: Infrastructure-as-code for reproducible, one-command deployment.

**Key features**:
- Docker Compose orchestration for all services
- Environment-specific configs (dev / staging / production)
- Secrets management via environment variables (never in config files)
- Deployment scripts with pre-flight health checks
- Rollback procedure documented and tested

---

## System Review — 25 Issues Found & Fixed

A systematic review of the full system (prior to production launch) identified 25 issues:

| Severity | Count | Examples |
|----------|-------|---------|
| **CRITICAL** | 5 | Race condition in order state reconciliation; missing leverage cap enforcement in one code path; data gap could cause strategy to trade on stale prices |
| **HIGH** | 10 | No circuit breaker on consecutive losses; backtest slippage model too optimistic; collector silently dropped records on DB timeout |
| **MEDIUM** | 10 | Missing alerts on data quality degradation; hot deploy didn't close hedge positions correctly; walk-forward splits not enforced |

All 25 issues were resolved before live trading began.

---

## E2E Testing

Full end-to-end test suite runs against real Docker container topology:
- Data collection → storage → backtest → execution pipeline tested as a whole
- Simulated exchange responses for deterministic testing
- Failure injection: tests self-healing, reconnect, and gap backfill logic
- CI/CD: E2E tests run on every pull request

---

## Design Decisions

**Why TimescaleDB over a flat file store?**
Time-range queries across millions of candles are the core operation for backtesting. TimescaleDB's hypertable partitioning makes these queries 10–100x faster than PostgreSQL on unpartitioned tables, while keeping the familiar SQL interface.

**Why a unified BaseStrategy?**
Strategies that work in backtesting but fail in live trading due to interface differences are a common failure mode. Forcing all strategies through the same interface eliminates this entire class of bug.

**Why separate repos instead of a monorepo?**
Each component has a distinct deployment lifecycle. Market data runs 24/7 independent of whether trading is active. Backtest runs on-demand. Separating them prevents accidental coupling and makes each component independently deployable and testable.
