# Codebase Analysis — Investing Algorithm Framework

> Source-code analysis of `investing-algorithm-framework` **v8.10.0** (July 2026).
> Covers available functionality, architecture, gap analysis (must-have / nice-to-have),
> and an honest pros & cons assessment. Based on a full review of the
> `investing_algorithm_framework/` package (~286 Python files, ~60k lines),
> tests (~220 test files), examples, docs, and CI configuration.

---

## Table of Contents

1. [What the framework is](#1-what-the-framework-is)
2. [Available functionality](#2-available-functionality)
3. [Architecture](#3-architecture)
4. [Gap analysis — missing functionality](#4-gap-analysis--missing-functionality)
5. [Pros and cons](#5-pros-and-cons)
6. [Code-quality observations](#6-code-quality-observations)
7. [Suggested roadmap priorities](#7-suggested-roadmap-priorities)

---

## 1. What the framework is

A Python (>=3.10) framework covering the full quant workflow for **crypto spot
trading**: define a strategy once as a `TradingStrategy` class, vector-backtest
thousands of parameter variants, validate winners in a realistic event-driven
simulation, compare results in interactive HTML dashboards, and deploy the best
performer live (locally or serverless on AWS Lambda / Azure Functions) — without
rewriting code between research and production.

**Positioning:** research-and-backtesting-first. The backtesting/analysis side is
deep and mature; the live-trading side is intentionally narrower (crypto spot via
CCXT only, bar-driven scheduling, no derivatives). The
`examples/strategies_showcase/` folder documents this candidly with a fit legend
(✅/🟢/🟡/🔴) across 26 strategy archetypes: trend following, mean reversion,
cross-sectional momentum and portfolio construction are ✅; options, futures,
HFT, and order-book microstructure strategies are explicitly 🔴 out of scope.

---

## 2. Available functionality

### 2.1 Strategy authoring

| Capability | Details |
|---|---|
| `TradingStrategy` base class | Declarative attributes: `time_unit`, `interval`, `data_sources`, `symbols`, `position_sizes`, `stop_losses`, `take_profits`, `scaling_rules`, `trading_costs`, `cooldowns`, `metadata`, `pipelines` |
| Signal-based mode | Implement `generate_buy_signals` / `generate_sell_signals` (plus optional `generate_scale_in_signals` / `generate_scale_out_signals`); a built-in 4-phase engine collects buys, scales funds proportionally, executes with SL/TP attachment, then processes sells with cooldown gating |
| Imperative mode | Override `apply_strategy(context, data)` / use `@app.strategy` decorated functions and place orders directly |
| Trade event callbacks | `on_trade_opened/updated/closed`, `on_trade_stop_loss_*`, `on_trade_take_profit_*`, trailing-stop callbacks |
| Cross-sectional pipelines | Zipline-style declarative factor API: `Pipeline`, `Factor`, `CustomFactor`, `Filter`, built-ins (`SMA`, `RSI`, `Returns`, `Volatility`, `RollingBeta`, `AverageDollarVolume`, `CrossSectionalMean`, `Neutralize`) — rank/filter/score whole symbol universes each iteration; shared between live, event-backtest, and vector-backtest engines |
| Tasks & hooks | Scheduled `Task` workers; app lifecycle hooks (`on_initialize`, `after_initialize`, `on_strategy_run`) via `AppHook` |
| Parameters | `set_parameters` / `get_parameters` with JSON-serializable filtering for reproducible parameter sweeps |

### 2.2 Risk management rules

- **Stop loss / take profit** at trade level (`TradeStopLoss`, `TradeTakeProfit`),
  including **trailing** stop losses with high-water-mark tracking and partial
  exits (`sell_percentage`, validated to sum ≤ 100%).
- Declarative **risk rules**: `StopLossRule`, `TakeProfitRule`, `PositionSize`,
  `ScalingRule`, `CooldownRule`/`CooldownTracker`, `TradingCost` (per-symbol
  fee + slippage with portfolio-level fallbacks).

### 2.3 Orders, positions, portfolio, trades

- Order types: **LIMIT, MARKET, STOP, STOP_LIMIT**; sides: **BUY, SELL** (no short).
- Order lifecycle: CREATED → OPEN → CLOSED / CANCELED / EXPIRED / REJECTED, with
  full cash/position accounting on every transition (including restore handlers
  for cancelled/expired/rejected/failed orders).
- **Trade aggregate** over buy+sell orders with a **trade-allocation ledger**
  (many-to-many sell↔trade via `TradeAllocation`): FIFO auto-allocation or
  explicit allocation (used by SL/TP), proportional fee attribution, and exact
  cancellation reversal from stored values (no recompute drift).
- Portfolio snapshots (DAILY or per strategy iteration) carrying `cash_flow`,
  enabling **time-weighted return (TWR)** metrics that aren't distorted by deposits.
- Scheduled deposits (`ScheduledDeposit`, one-shot and recurring) simulated
  identically in backtests and live via `BrokerBalanceTracker`.
- Live **portfolio sync** with drift detection (`PortfolioOutOfSyncError`,
  configurable raise/warn/halt error modes) and config-drift guards on startup.

### 2.4 Backtesting (the framework's core strength)

| Engine | Purpose |
|---|---|
| **Vector backtesting** (`run_vector_backtest(s)`) | Fast signal research across thousands of parameter variants; multi-core (`n_workers`), batching, resumable checkpoints |
| **Event-driven backtesting** (`run_backtest(s)`) | Realistic simulation: candle-by-candle fills (market at next open; limit on Low/High cross; STOP/STOP_LIMIT trigger logic), partial fills, pending-order polling, portfolio accounting |
| **Permutation testing** (`run_permutation_test`) | Monte-Carlo OHLCV permutation with p-value — overfitting detection |
| **Walk-forward analysis** | `generate_rolling_backtest_windows`, `analyze_backtest_windows`, window correlation matrices, regime stats (Hurst exponent, trend slope/R²) |

Engine **parity is tested**: dedicated scenario suites assert vector and
event-driven results agree.

**Execution-cost modelling** (pluggable, applied at fill time via `SimulationBlotter`):

- Slippage: `NoSlippage`, `FixedSlippage`, `PercentageSlippage`,
  `FixedBasisPointsSlippage`, `VolumeImpactSlippage` (power-law),
  `VolumeShareSlippage` (quadratic impact with volume cap)
- Commission: `NoCommission`, `PercentageCommission`, `FixedCommission`
- Fill models: `FullFill`, `VolumeBasedFill` (partial fills capped by candle volume)

**Metrics (~85 computed per backtest):** CAGR, Sharpe (incl. rolling), Sortino,
Calmar, Treynor, alpha/beta, profit factor, VaR 95 / CVaR 95, annual volatility,
max drawdown (absolute/relative/duration, plus **TWR variants**), equity curve,
monthly/yearly returns, exposure ratio, win rate, win/loss ratio, consecutive
wins/losses, trade duration/size/return statistics, calendar stats
(best/worst month/year, % winning months), Ulcer index, recovery factor,
consistency/stability scores, price-efficiency ratio, and more. Metric
computation is fault-tolerant (per-metric guard, no hard fail).

### 2.5 Backtest result storage & tooling

- **`.iafbt` bundle format**: one zstd-compressed MessagePack file per backtest
  (versioned format, design doc in `docs/design/bundle-format-v2.md`).
- **Tiered local store**: Tier-1 SQLite index → Tier-2 Parquet datasets
  (hive-partitioned, DuckDB/Polars-queryable) → Tier-3 content-addressed OHLCV
  chunks with SHA-256 dedup. Ranks 10k+ results in milliseconds.
- Ranking/evaluation: `rank_results` with `BacktestEvaluationFocus` presets or
  custom metric weights; `combine_backtest_metrics` for aggregation.
- Memory-safe parallel metric recalculation (process pool with worker recycling,
  streaming bundles from disk).

### 2.6 Market data

- **Providers**: CCXT (default, crypto OHLCV + ticker), Yahoo Finance,
  Polygon, Alpha Vantage (optional extras), CSV (local + URL), JSON URL,
  Parquet URL, in-memory Pandas.
- Priority-based provider registry with O(1) (symbol, market, timeframe) lookup;
  most-granular-timeframe preference; custom providers via the `DataProvider` port.
- Backtest data pipeline: CSV caching, precomputed sliding-window lookups,
  missing-data detection/fill (`check_data_completeness`), retry and rate-limit
  handling for CCXT.
- Data on **Polars** internally with pandas conversion at the edges.

### 2.7 Live trading & deployment

- **Execution**: CCXT order executor (LIMIT/MARKET/STOP/STOP_LIMIT) + CCXT
  portfolio provider — i.e., any CCXT-supported crypto exchange, spot only.
- **Event loop**: bar-driven scheduler (live: 1s poll loop; backtest: iterates a
  timestamp schedule) handling deposits, market auto-sync, data fetching, SL/TP
  and pending-order evaluation, tasks, pipelines, strategies, and snapshots.
- **Serverless**: stateless handler (`RUN_STRATEGY` / `PING` actions) with
  Lambda-style responses; state persisted to **AWS S3** or **Azure Blob Storage**
  between invocations; `iaf init` scaffolds `aws_lambda` / `azure_function`
  project templates and `iaf deploy-*` commands deploy them.
- **Web API**: optional Flask app (read-only `GET /api/orders|positions|portfolios`),
  runs on a daemon thread alongside the bot.

### 2.8 Tooling: CLI, notebooks, MCP

- **CLI (`iaf`)**: `init` (project scaffolding, 4 template types),
  `deploy-aws-lambda`, `deploy-azure-function`, `mcp` (Model Context Protocol
  server exposing backtest results to AI assistants), `migrate-backtests`,
  `migrate-store`, `index`, `list`, `rank` (with `--prune`/`--archive-dir`),
  `validate-checkpoints`.
- **Notebook integration**: `%%backtest` cell magic and `%backtest` line magic
  (run event/vector backtests inline, render HTML reports in-notebook).
- **Reporting**: interactive HTML dashboards (Jinja2 + Plotly): equity curve +
  drawdown, rolling Sharpe, monthly-returns heatmap, yearly returns,
  entry/exit signal charts, data-completeness charts, trade/metric tables;
  ASCII pretty-printers for terminals.

### 2.9 Examples, docs, tests

- 26-strategy showcase with per-strategy README + fit rating; 7-notebook guided
  tutorial (data exploration → param sweep → robustness → deployment); live bot
  scaffolds (Bitvavo, Coinbase); storage-layer demo; Rust-vs-Python benchmark.
- Docusaurus documentation site (Getting Started, Advanced Concepts, Data,
  Risk Rules, Deployment, Contributing) + 4 internal design docs.
- ~220 test files incl. a dedicated `tests/scenarios/` regression tier
  (vector-vs-event consistency, permutation tests, SL/TP scenarios, trading
  costs, scaling rules, even a README-example guard test). CI matrix:
  Ubuntu/macOS/Windows × Python 3.10/3.11, Codecov, automated PyPI publish on
  release, docs auto-deploy.

---

## 3. Architecture

### 3.1 Layering (ports & adapters / hexagonal intent)

```
┌────────────────────────────────────────────────────────────────┐
│  app/          App (composition root, DI container, lifecycle) │
│                Algorithm, TradingStrategy, Task, Context,      │
│                EventLoopService, web (Flask), stateless,       │
│                reporting (HTML/Plotly)                         │
├────────────────────────────────────────────────────────────────┤
│  services/     Use-case orchestration: OrderService,           │
│                TradeService, PortfolioService, PositionService,│
│                DataProviderService, TradeOrderEvaluators,      │
│                PipelineEngine(s), metrics, backtest stores     │
├────────────────────────────────────────────────────────────────┤
│  domain/       Entities (Order, Position, Portfolio, Trade),   │
│                value objects (DataSource, BacktestMetrics…),   │
│                enums, exceptions, and PORTS: DataProvider,     │
│                OrderExecutor, PortfolioProvider, StateHandler, │
│                Blotter, Slippage/Commission/Fill models,       │
│                BacktestStore (Protocol)                        │
├────────────────────────────────────────────────────────────────┤
│  infrastructure/  ADAPTERS: SQLAlchemy repos & models (SQLite),│
│                CCXT executor/portfolio provider, data providers│
│                (CCXT/Yahoo/Polygon/AlphaVantage/CSV/…),        │
│                backtest engines, S3/Azure state handlers       │
└────────────────────────────────────────────────────────────────┘
   cli/  notebook/  analysis/   — peripheral tooling packages
```

Dependencies point inward: services depend on domain abstractions plus injected
repositories; concrete adapters live in `infrastructure/`. Wiring is done with
the `dependency_injector` container in `app/`, which makes the backtest/live
split elegant: `App.run_backtest` **overrides** container providers
(`OrderService` → `OrderBacktestService`, `PortfolioService` →
`BacktestPortfolioService`) so backtests exercise the same orchestration code
paths as live trading.

### 3.2 Key patterns

- **Repository pattern**: `RepositoryService` passthrough base + one SQL
  repository per aggregate (order, position, portfolio, trade, snapshots,
  SL/TP, allocations). Persistence is SQLite via SQLAlchemy 2.0, with a custom
  `SqliteDecimal` type (numeric stored as TEXT for lossless round-trip) and a
  mapper event normalizing naive datetimes to UTC.
- **Registry/strategy-selection with priorities**: `OrderExecutorLookup`,
  `PortfolioProviderLookup`, `DataProviderIndex` pick the lowest-priority-number
  adapter that supports a given market/symbol, O(1) after registration.
- **Backtest/live symmetry by subclassing**: backtest services override only the
  broker touchpoints; `BrokerBalanceTracker` simulates deposits/balances in
  backtests through the same code path live uses.
- **Facade**: `Context` exposes every service to strategies/tasks/hooks through
  one object (order creation, queries, `record()`, FX, blotter, sync).
- **Structural typing where it matters**: `BacktestStore` is a
  `@runtime_checkable Protocol` with capability sub-protocols
  (`SupportsCopyFrom`, `SupportsRelations`) enabling store migration tooling.
- **Two-phase pipeline engines**: eager per-`as_of` evaluation for live/event
  mode; windowed vectorized evaluation (with factor caching and look-ahead-safe
  filtering) for vector mode, designed for parity.

### 3.3 Runtime model

Single-process, **bar-driven** (not tick/stream-driven). The `EventLoopService`
loop wakes every second (live) or iterates a timestamp schedule (backtest); each
iteration fires due deposits, syncs markets, fetches data for due strategies,
evaluates SL/TP and pending orders, runs tasks/pipelines/strategies, and buffers
portfolio snapshots (bulk-saved at cleanup). The optional Flask API runs on a
daemon thread sharing the process. There is no async/websocket ingestion; the
minimum practical reaction time is the strategy interval.

### 3.4 Persistence & state

- Runtime state: SQLite (per-environment DB names), single shared connection
  (`StaticPool`, `check_same_thread=False`).
- Serverless state: the whole resource directory is saved/loaded to S3 or Azure
  Blob between invocations via `StateHandler` adapters.
- Backtest results: `.iafbt` bundles (canonical) + derived tiered sidecars
  (SQLite index / Parquet / content-addressed OHLCV chunks).

---

## 4. Gap analysis — missing functionality

Verified against the source (grep + file inspection), not assumed. Items the
project itself marks as out of scope are noted.

### 4.1 Must-have (for the framework's own stated goal of production live trading)

| Gap | Evidence | Why it matters |
|---|---|---|
| **Paper-trading / sandbox mode** | No paper/testnet/dry-run mode for live trading anywhere in source; "dry-run" exists only as a CLI flag for index pruning | The workflow markets "deploy the winner", but there is no supervised intermediate stage between backtest and real money. Wiring CCXT testnet/sandbox endpoints (`exchange.set_sandbox_mode`) would be a natural fit |
| **Alerting / notifications** | No Telegram/Slack/Discord/email/webhook integration; the only "notification" hit is MCP protocol plumbing | A live bot that fills orders, hits stop losses, or throws `PortfolioOutOfSyncError` has no way to tell its operator. Must-have for unattended operation |
| **Live operations monitoring / health** | Flask API is read-only data (orders/positions/portfolios); no health endpoint, no metrics export (Prometheus etc.), no run-history endpoint | Operators can't observe loop liveness, data-provider failures, or error rates in production |
| **Web API authentication** | `GET /api/*` endpoints have no auth; port 8080 hardcoded; dev-oriented CORS whitelist | Exposes full portfolio/order data to anyone who can reach the port. At minimum: token auth + bind-address/port config |
| **Secrets hygiene** | `MarketCredential.__repr__` prints `api_key` and `secret_key` in cleartext (leaks into logs/tracebacks); credentials held in plaintext dicts | Direct credential-leak vector in any log aggregation. Small fix, high impact |
| **Broker-error transparency** | `CCXTOrderExecutor` / `CCXTPortfolioProvider` catch bare `Exception` and re-raise a generic `OperationalException` with a fixed (sometimes wrong) message; portfolio provider violates its own "return None, don't raise" contract | Live failures (insufficient funds vs. rate limit vs. invalid symbol) become indistinguishable; retry/recovery logic can't be built on top |
| **Live execution test harness** | CCXT paths are essentially untested (no exchange mock harness); test suite favors real-object integration tests elsewhere | The least-tested layer is the one touching real money |
| **CHANGELOG** | No CHANGELOG/HISTORY file in-repo for a v8.x library | Users can't audit upgrade risk; release notes live only in GitHub Releases |
| **API reference documentation** | Docs are hand-written guides; no generated per-symbol reference despite ~200 public exports | The public surface is large; guides alone can't cover it. Sphinx/autodoc or mkdocstrings would close it |

### 4.2 Nice-to-have

| Gap | Notes |
|---|---|
| **Equity/stock broker execution** (Alpaca, IBKR) | Equity *data* providers exist (Yahoo/Polygon/AlphaVantage) but the only executor/portfolio provider is CCXT — data-only asset classes can be backtested but not traded. An Alpaca adapter would be the cheapest path to stocks |
| **Short selling** | `OrderSide` is BUY/SELL only; no borrow/short accounting. Long-only limits many strategy archetypes (pairs trading is 🟡 in the showcase for this reason) |
| **Margin / futures / perpetuals** | Explicitly out of scope today (spot-only portfolio model, acknowledged in showcase #06/#19). Would require margin accounting, funding rates, liquidation modelling |
| **Options / derivatives** | No instrument/chain/Greeks primitives; showcase #16–18 are README-only |
| **Websocket / streaming data** | Event loop is scheduled/bar-driven; a future `iaf_realtime` is referenced (issue #534). Enables faster reaction, live tickers, order-book strategies |
| **Trailing-stop *rule*** | Trailing exists on `TradeStopLoss` (model level), but there's no declarative `TrailingStopRule` alongside `StopLossRule`/`TakeProfitRule` |
| **OCO / bracket orders at exchange** | SL/TP are framework-evaluated each iteration, not placed as native exchange orders — a bot outage means unprotected positions. Pushing SL/TP to the exchange where supported would harden live trading |
| **Typed configuration** | Config is a stringly-keyed dict of ~50 constants; a typed/validated config object (pydantic or dataclass) would surface errors earlier |
| **Optimization algorithms** | Param sweeps are exhaustive grid + ranking; no Bayesian/genetic search (optuna integration would be a small, high-leverage addition) |
| **Lazy top-level imports** | `import investing_algorithm_framework` eagerly pulls Flask, ccxt, plotly, jupyter, numpy/pandas, azure SDKs — heavy for Lambda cold starts, ironically the framework's own deploy target |
| **Postgres/MySQL support** | SQLAlchemy is used but the adapter is SQLite-specific (`SqliteDecimal`, `StaticPool`); multi-instance or higher-concurrency deployments would need a real DB option |
| **Python 3.12/3.13 in CI** | pyproject allows `<4.0` and publishing uses 3.12, but the test matrix stops at 3.11 |
| **Benchmark-relative reporting** | Alpha/beta/Treynor exist, but there's no first-class "compare against buy-and-hold/benchmark series" in reports |

---

## 5. Pros and cons

### Pros

1. **Exceptional backtesting depth.** Two engines (vector + event-driven) with
   *tested* result parity, Monte-Carlo permutation tests, walk-forward window
   analysis, checkpointed/parallel sweeps, pluggable slippage/commission/fill
   models applied at fill time, and ~85 metrics including TWR-adjusted drawdowns
   that correctly handle deposits. This combination is rare even in commercial
   tooling.
2. **Research-to-production continuity.** The same `TradingStrategy` class runs
   in vector backtests, event backtests, and live; backtest services subclass
   live services and override only broker touchpoints, so simulations exercise
   the real orchestration code.
3. **Serious storage engineering.** The `.iafbt` bundle format plus the tiered
   store (SQLite index / Parquet / content-addressed OHLCV dedup) makes 10k+
   result sets tractable, with migration tooling and design docs.
4. **Clean architecture with real seams.** Ports (`DataProvider`,
   `OrderExecutor`, `PortfolioProvider`, `Blotter`, `StateHandler`,
   `BacktestStore` Protocol) are genuinely pluggable; DI container overrides make
   the live/backtest split elegant.
5. **Accounting rigor.** Trade-allocation ledger with proportional fee
   attribution and exact cancellation reversal; decimal-as-TEXT storage; UTC
   normalization; config-drift and portfolio-sync guards; per-instance copying
   of mutable class defaults.
6. **Strong testing culture.** ~220 test files, a scenario/regression tier
   (including vector-vs-event consistency and a README-example guard), 3-OS CI
   matrix, Codecov, test-centric issue templates.
7. **Excellent developer experience.** 26-strategy showcase with honest
   capability ratings, 7-notebook tutorial, notebook magics, project scaffolding,
   one-command serverless deploys, an MCP server for AI-assisted analysis, and
   docstrings that cite the GitHub issues motivating each design decision.
8. **Honest self-documentation.** The project openly documents what it cannot do
   (futures, options, HFT) rather than overselling.

### Cons

1. **Live trading is the weak half.** Crypto-spot via CCXT only, long-only, no
   paper-trading mode, no alerting, no operational monitoring, framework-side
   (not exchange-side) stop losses, and broker errors flattened into generic
   exceptions. The gap between "great backtest" and "safe unattended live bot"
   is left to the user.
2. **Bar-driven only.** No websocket/streaming ingestion; reaction time is
   bounded by the strategy interval. Anything faster than ~1-minute bars is out
   of reach (acknowledged; `iaf_realtime` is planned).
3. **Security soft spots.** Unauthenticated Flask API, secrets printed by
   `MarketCredential.__repr__`, world-writable (`0o777`) permissions applied to
   state restored from S3, plaintext credential handling.
4. **`App` is a 2,687-line god object** mixing config bootstrapping, storage
   init, DI wiring, the live loop, and five backtest entry points, with
   duplicated data-provider setup blocks — the main maintainability risk.
5. **Concurrency model is fragile at the edges.** One shared SQLite connection
   (`StaticPool`, `check_same_thread=False`) is used by both the event loop and
   the Flask daemon thread; fine for a single bot, but a latent contention risk
   and a hard ceiling on scaling.
6. **Huge flat public API** (~200 top-level exports, some duplicated in
   `__all__`) with an eager import graph (Flask + ccxt + plotly + jupyter +
   azure SDKs on `import`), which hurts cold-start time on the framework's own
   serverless targets. Azure/AWS SDKs are mandatory dependencies even for users
   who never deploy to the cloud.
7. **Inconsistent internals.** Type hints strong in new code, absent in core
   models/services; enum error-raising conventions differ; duplicate service
   stubs (`PortfolioSyncService` in two packages); two overlapping cost systems
   (Blotter models vs `TradingCost`); comma-joined-string list serialization in
   `TradeStopLoss`; a few silent `except Exception` swallows in data-provider
   indexing; synthesized tickers set bid/ask/volume all to Close.
8. **Docs lack an API reference and a changelog**, and the lint gate exempts
   whole packages (`services/metrics`, `app/reporting`) while black/isort are
   installed but not enforced.

---

## 6. Code-quality observations

**Strengths**
- Extensive docstrings with worked numeric examples and GitHub-issue
  cross-references (#487, #502, #503, #511, #540) — unusual traceability.
- Zero `TODO`/`FIXME` markers; deferred work tracked in issues instead.
- Memory-conscious parallel processing (process-pool worker recycling, streaming
  Polars, disk-streamed bundles).
- Deliberate forward/backward compatibility: versioned bundle format,
  deprecation aliases with removal targets, unknown-key tolerance in
  `BacktestMetrics.from_dict`.

**Weaknesses (most actionable first)**
- `MarketCredential.__repr__` leaks secrets — one-line fix, do first.
- Broad `except Exception` → generic `OperationalException` in the CCXT executor
  and portfolio provider (wrong fixed message for sells/stops; violates the
  provider's return-None contract).
- Mutable default arguments in `OrderExecutorLookup(order_executors=[])`,
  `DataProviderIndex(data_providers=[])`, `DataProviderService(...=[])`.
- `TradeStopLoss.sell_prices` / `sell_dates` persisted as comma-joined strings.
- Dead/stub code: `PortfolioSnapshotService.get_latest_snapshot` is `pass`;
  `AbstractPortfolioSyncService` stubs; deprecated `recalculate_backtests` and
  `backtest_report_old.py` retained.
- `create_app` infers the app directory from `inspect.stack()[1]` — fragile
  under wrapping/re-export.
- Misspelled filename: `backtest_trade_oder_evaluator.py` ("oder").
- 50–150-line methods in `OrderService` / `TradeService`; `BaseModel.update`
  blanket-`setattr`s any field (mass-assignment risk).
- Contributing doc says Python 3.8+ while pyproject requires >=3.10.

---

## 7. Suggested roadmap priorities

1. **Safety first (small, high impact):** redact secrets in
   `MarketCredential.__repr__`; add token auth + configurable bind/port to the
   Flask API; preserve original exception type/message in CCXT adapters; tighten
   S3-restore file permissions.
2. **Close the live-trading loop:** paper-trading mode via CCXT sandbox/testnet;
   a `NotificationService` port with Telegram/webhook adapters wired to order
   fills, SL/TP triggers, sync errors, and loop crashes; a `/health` endpoint.
3. **Documentation debt:** generated API reference (Sphinx/mkdocstrings);
   CHANGELOG; extend CI to Python 3.12/3.13.
4. **Structural refactor:** split `App` into composition root + `BacktestRunner`
   + `LiveRunner`; make cloud SDKs optional extras; lazy top-level imports.
5. **Reach (nice-to-have):** Alpaca executor for equities; exchange-native
   SL/TP (OCO) where supported; optuna-based parameter search; websocket
   ingestion (`iaf_realtime`).

---

*Generated from source analysis of the `investing_algorithm_framework` package,
tests, examples, docs, and CI configuration at v8.10.0.*
