# Rahul Kumar

**Rust software engineer · Market data, backtesting and execution systems · India**

<p align="center">
  <a href="https://github.com/tamagami-hi/strategy_xspace"><img src="https://img.shields.io/badge/Rust-232323?style=flat-square&logo=rust&logoColor=white" alt="Rust"></a>
  <a href="https://github.com/tamagami-hi/blackbox_trage"><img src="https://img.shields.io/badge/Tokio-232323?style=flat-square&logo=tokio&logoColor=white" alt="Tokio"></a>
  <a href="https://github.com/tamagami-hi/strategy_xspace"><img src="https://img.shields.io/badge/Axum-232323?style=flat-square" alt="Axum"></a>
  <a href="https://github.com/tamagami-hi/market_data_dwndr"><img src="https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white" alt="Python"></a>
  <a href="https://github.com/tamagami-hi/market_data_dwndr"><img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"></a>
  <a href="https://github.com/tamagami-hi/market_data_dwndr"><img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"></a>
  <a href="https://github.com/tamagami-hi/strategy_xspace"><img src="https://img.shields.io/badge/Polars-0075FF?style=flat-square&logo=polars&logoColor=white" alt="Polars"></a>
  <a href="https://github.com/tamagami-hi/strategy_xspace"><img src="https://img.shields.io/badge/Apache%20Arrow-3C4A64?style=flat-square&logo=apachearrow&logoColor=white" alt="Apache Arrow"></a>
  <a href="https://github.com/tamagami-hi/strategy_xspace"><img src="https://img.shields.io/badge/Parquet-50ABF1?style=flat-square&logo=apacheparquet&logoColor=white" alt="Parquet"></a>
  <a href="https://github.com/tamagami-hi/tally"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"></a>
  <a href="https://github.com/tamagami-hi/boe_app"><img src="https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white" alt="React"></a>
  <a href="https://github.com/tamagami-hi/boe_app"><img src="https://img.shields.io/badge/Fastify-222222?style=flat-square&logo=fastify&logoColor=white" alt="Fastify"></a>
  <a href="https://github.com/tamagami-hi/boe_app"><img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"></a>
  <img src="https://img.shields.io/badge/XGBoost-189FDD?style=flat-square" alt="XGBoost">
  <img src="https://img.shields.io/badge/OpenVINO-2F2F8F?style=flat-square" alt="OpenVINO">
  <a href="https://github.com/tamagami-hi/boe_monitor"><img src="https://img.shields.io/badge/Linux-384454?style=flat-square&logo=linux&logoColor=white" alt="Linux"></a>
  <a href="https://github.com/tamagami-hi/boe_monitor"><img src="https://img.shields.io/badge/Bash-41633D?style=flat-square&logo=gnubash&logoColor=white" alt="Bash"></a>
  <a href="https://github.com/tamagami-hi/tally"><img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"></a>
  <a href="https://github.com/tamagami-hi/boe_monitor"><img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx"></a>
  <a href="https://github.com/tamagami-hi/strategy_xspace"><img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare"></a>
  <a href="https://github.com/tamagami-hi/boe_monitor"><img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus"></a>
  <a href="https://github.com/tamagami-hi/boe_monitor"><img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana"></a>
  <a href="https://github.com/tamagami-hi/strategy_xspace"><img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"></a>
</p>

I build software for Indian options markets. My work starts with recording the option chain as it changes and goes through replaying trading sessions, testing strategies and reconciling orders with a broker.

I started with **Python and Linux in 2022**. I picked up **Rust in March 2025**. Today I use Rust for replay and execution, Python for data and statistical analysis, and TypeScript for the applications people use to work with those systems.

I keep coming back to one question. **What can the data actually tell us?** A minute candle can show that a stop and a target were both crossed, but it cannot tell us which came first. A missing broker update leaves a similar problem. The software has to account for what it still doesn't know.

[Trading systems](#trading-systems) · [Machine learning](#machine-learning-and-inference) · [Developer tools](#developer-tools) · [Production systems](#production-systems) · [Email me](mailto:6200rahulkumar@gmail.com)

## Where to start

| If you're interested in… | Open this project | A good first question |
| --- | --- | --- |
| Rust simulation | [StrategySpace](https://github.com/tamagami-hi/strategy_xspace) | Which came first, the stop or the target? |
| Binary storage | [TickVault](https://github.com/tamagami-hi/market_data_dwndr) | What happens when the strike window moves? |
| Live execution | [BlackBox](https://github.com/tamagami-hi/blackbox_trage) | Which orders filled while the process was down? |
| Parallel coding agents | [Tally](https://github.com/tamagami-hi/tally) | Do two passing branches still work together? |
| Financial applications | [Investment client portal](https://github.com/tamagami-hi/boe_app) | What if a breakdown is one paisa short? |
| Observability | [Production monitoring](https://github.com/tamagami-hi/boe_monitor) | Can a healthy endpoint hide a missing metric? |

## Trading systems

### [StrategySpace](https://github.com/tamagami-hi/strategy_xspace) · Options backtesting

I built a visual strategy editor and a Rust engine for replaying historical options and futures sessions. A researcher can compare trades against one-second snapshots or OHLC candles, inspect individual fills and charges, and evaluate SPAN margin requirements.

<details>
<summary><strong>How the choice of market data changes a backtest</strong></summary>

Imagine an option that opens at ₹100, reaches ₹110 and ₹90, then closes at ₹102. A long position has a stop at ₹95 and a target at ₹108. Both of these paths fit the same candle:

| Possible path | First threshold reached |
| --- | --- |
| ₹100 → ₹110 → ₹90 → ₹102 | Target |
| ₹100 → ₹90 → ₹110 → ₹102 | Stop |

The simulator needs an explicit rule for the order of events. One-second observations narrow the uncertainty, though the sequence inside each second is still unknown. An exit signal and the price available to fill it are separate questions.

Rust handles the replay loop. The engine writes results to Parquet for a Python worker to analyse. That separation lets me examine drawdowns, run permutation tests and compare walk-forward periods without putting statistical analysis inside the simulation loop.

**Read the code** · [How candle paths are represented](https://github.com/tamagami-hi/strategy_xspace/blob/main/crates/ssp-core/src/candles/path.rs)

</details>

### [TickVault](https://github.com/tamagami-hi/market_data_dwndr) · Market data capture

I designed a fixed-width binary format for one-second market snapshots. TickVault captures index option chains with up to 101 strikes and records five levels of depth for stock derivatives. StrategySpace reads the resulting historical data.

<details>
<summary><strong>Why I store the strike list in each snapshot</strong></summary>

As the underlying moves, the set of strikes around the at-the-money option changes. If a reader uses the opening strike list for the whole day, the price in column 51 can silently end up attached to the wrong contract.

The index format stores the strike list alongside calls and puts in every frame. This costs a little extra space. In exchange, a reader can identify each strike without reconstructing every earlier window shift.

- The capture loop copies the latest state once per second. Writer threads append frames to disk.
- When stale-write suppression is active, a frozen feed leaves a visible gap instead of a seemingly quiet market.
- At the end of the day, the compressor verifies the decompressed bytes against the raw file before removing the original.
- Raw files support memory-mapped reads. Zstandard archives save disk space but require decompression before indexing.

**Read the code** · [Frame layout, integer columns and strike alignment](https://github.com/tamagami-hi/market_data_dwndr/blob/main/backend/app/bin_codec/layout.py)

</details>

### [BlackBox](https://github.com/tamagami-hi/blackbox_trage) · Live order execution

I built a Rust engine that placed live four-leg box-spread orders through Dhan. The strategy fell short of its goals. We lacked a direct NSE data feed and the infrastructure we needed for the timing of these trades.

The hardest engineering problem was **recovering an incomplete trade**. An order could fill while the process was offline. Sending a cancellation request still left the final quantity uncertain.

<details>
<summary><strong>What the engine does after a restart</strong></summary>

The engine rebuilds the last known state from its execution journal and checks outstanding live orders against the broker. If one leg filled while another was cancelled, the engine needs to account for the remaining exposure. If it cannot establish the final state, the position stays unresolved.

I used a scripted broker in the recovery tests to reproduce cases that would be difficult to trigger reliably in a live session.

**Read the tests** · [Restart during entry, cancellation and recovery](https://github.com/tamagami-hi/blackbox_trage/blob/main/tests/box_arbitrage/execution/executioner/restarted.rs)

</details>

## Machine learning and inference

### Fintech Kalinga v2 · From option chains to training data

My early model-training experiments grew out of a trading question. Given the information available at a particular minute, could a model help decide when to exit a position?

I worked on the data preparation in Rust and experimented with XGBoost in Python. The Rust pipeline assembled features from option-chain data, including changes in implied volatility, short-term trends and option Greeks. I prepared separate datasets for upward and downward moves in the at-the-money strike and worked with CSV and Parquet exports.

<details>
<summary><strong>The distinction between learning an exit rule and improving it</strong></summary>

A model trained on my existing exit labels can learn to imitate the rule I already use. That alone tells me little about whether a different exit would have produced a better result.

The distinction matters when designing the dataset. A later peak in profit is useful for evaluating an exit after the session. At decision time the model cannot know where that peak will be. I’m interested in how different labels, chronological validation and comparisons with the original rule affect the answer.

</details>

### OpenVINO · Inference from Rust

I’ve also worked on a Rust benchmarking tool for OpenVINO. It compares synchronous requests with multiple asynchronous requests in flight and reports mean latency and inferences per second. I measure how long a single prediction takes and how much work the device can finish under sustained load.

## Developer tools

### [Tally](https://github.com/tamagami-hi/tally) · Coordinating coding agents with Git

I use coding agents across multiple repositories. When agents work in parallel, a passing test on one branch can become outdated as soon as another branch lands. I built Tally to coordinate that handoff and connect each completed task to the commits and checks behind it.

<details>
<summary><strong>How two agents share one main branch</strong></summary>

An API agent and a dashboard agent work in separate Git worktrees. The API change lands first. The dashboard agent now needs to test against the updated API.

Tally gives each repository a landing queue. With per-commit checks configured, the second change is tested against the updated main branch in a clean checkout. A failure leaves main unchanged and gives the agent a failing commit and log to investigate.

The CLI, React board and Model Context Protocol server share the same task records. Version 0.12.1 exposes 73 tools in host mode and 71 when agents run project commands themselves. Builders and reviewers can use smaller, role-specific tool sets.

**Read the code** · [Landing tickets, states and queue ownership](https://github.com/tamagami-hi/tally/blob/main/packages/core/src/land/queue.ts)

</details>

## Production systems

I also build and run production systems end to end: architecture, application development, testing, releases and the Linux infrastructure the services run on.

### [Investment client portal](https://github.com/tamagami-hi/boe_app) · Web and Android

Existing clients use the portal to track their investments, review value changes and retrieve statements and receipts. Staff work in a separate admin console. Both use shared TypeScript contracts backed by Fastify and PostgreSQL.

The detail I care most about is what the client sees when the numbers disagree. If the itemised values are even one paisa short of the recorded fund value, the portal marks the breakdown as preparing. It avoids assigning the difference to an arbitrary investment.

[See the reconciliation tests](https://github.com/tamagami-hi/boe_app/blob/main/backend_controller/src/domain/client/investmentBreakdown.test.ts)

### [Production monitoring](https://github.com/tamagami-hi/boe_monitor) · Linux infrastructure and observability

I selected the server hardware, configured Linux, set up access controls and deployed monitoring with Prometheus, Grafana and Alertmanager. The production server maintained approximately **99.9% uptime over a four-month period**.

One of the checks looks for a backend that still answers Prometheus but has stopped reporting worker metrics. If a series disappears entirely, an alert that checks its age may have nothing left to evaluate.

[Read the Prometheus rules](https://github.com/tamagami-hi/boe_monitor/blob/main/stack/config/prometheus/rules/boe-alerts.yml)

## Tools I work with

| Area | Tools |
| --- | --- |
| Systems and backend | Rust, Tokio, Axum, SQLx, Python, FastAPI, TypeScript, Fastify, WebSockets |
| Data and statistics | SQL, PostgreSQL, Arrow, Parquet, Polars, PyArrow, NumPy, SciPy, Plotly, Zstandard |
| Machine learning and inference | XGBoost, scikit-learn, OpenVINO |
| AI-assisted frontend development | React, Next.js, Vite, Capacitor, Playwright |
| Infrastructure and delivery | Linux, Bash, Docker, Nginx, Cloudflare Access, Tailscale, GitHub Actions |
| Monitoring | Prometheus, Grafana, Alertmanager |

I use AI coding tools throughout frontend development. My workflow includes Claude Code, Codex, Kiro and OpenCode. Tally grew out of my need to keep tasks, decisions and test evidence available when a different agent picks up the work.

## Get in touch

I’m particularly interested in Rust backend engineering, market data systems and the practical challenges of running models on local hardware. If you’re working on a related problem, [email me](mailto:6200rahulkumar@gmail.com).
