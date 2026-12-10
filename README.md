# OperationQuant

**Self-hosted quantitative FX research and automated trading infrastructure.**

A Kirjane Labs research and development initiative exploring proprietary quantitative models, systematic market research, and deterministic trading execution.

**Status:** Architecture and research planning · **Operating scope:** Demo and simulation only

## What is OperationQuant?

OperationQuant (Operation Quantitative) is a proposed quantitative financial research platform designed to transform historical and real-time foreign exchange (FX) market data into testable trading hypotheses, independently validated mathematical models, and controlled automated trading strategies.

The project combines financial data engineering, statistical modeling, machine learning, AI-assisted research, historical market simulation, and a native trading runtime with an independently enforced risk policy.

Its objective is not to build another indicator-based retail trading bot. It is to establish the infrastructure required to develop, test, operate, and continuously evaluate our own quantitative financial intelligence.

## What is it for?

- **Financial data acquisition:** Collect and normalize historical FX prices, bid/ask spreads, macroeconomic releases, interest rates, central-bank communications, and other permitted datasets.
- **Quantitative research:** Investigate market behavior using statistics, financial mathematics, and reproducible scientific experiments.
- **Proprietary model development:** Develop and train specialized mathematical and machine learning models rather than relying exclusively on external trading signals.
- **Historical simulation:** Replay recorded markets chronologically and evaluate strategies against transaction costs, slippage, financing costs, and realistic execution assumptions.
- **Automated demo trading:** Execute approved strategies using virtual capital through a dedicated brokerage practice account.
- **Independent risk and assurance:** Enforce exposure limits, reject invalid orders, reconcile broker state, and evaluate strategy robustness independently of the research agents.
- **Self-hosted market desk:** Provide a privately operated dashboard for market monitoring, research, model performance, order execution, portfolio exposure, and audit evidence.

## Architecture

```mermaid
flowchart TD
    A["Market data, macroeconomic data, research"] --> B["Data acquisition and validation"]
    B --> C["Historical data lake"]
    C --> D["Python quantitative research laboratory"]
    E["AI research agents"] --> D
    D --> F["Independent validation and approval"]
    F --> G["Versioned strategy and model registry"]
    B --> H["Rust trading runtime"]
    G --> H
    H --> I["Deterministic risk gateway"]
    I --> J["Demo broker adapter"]
    J --> K["Broker reconciliation and execution ledger"]
    K --> H
    H --> L["PostgreSQL and operational API"]
    L --> M["Self-hosted React market desk"]
    K --> C
```

The proposed architecture separates three responsibilities:

| Layer | Responsibility |
| --- | --- |
| Scientific intelligence | Python-based quantitative research, statistical modeling, training, and validation |
| Operational authority | Rust-based market event processing, inference, strategy execution, risk, and broker reconciliation |
| Research assistance | LLM-based research, hypothesis generation, economic interpretation, and independent review assistance |

Language models are not the execution authority. They have no direct brokerage credentials, cannot override risk controls, and cannot promote their own strategies into execution.

## Backend technology stack

| Domain | Proposed technology |
| --- | --- |
| Primary trading runtime | Rust (Edition 2024), Cargo workspace |
| Asynchronous networking | Tokio, reqwest, rustls |
| Operational API | Axum, REST, WebSocket |
| Serialization | Serde; Protobuf where a typed cross-process protocol is needed |
| Financial precision | Fixed-point / decimal arithmetic with explicit instrument precision and rounding rules |
| Quantitative research | Python, NumPy, SciPy, pandas, statsmodels |
| Machine learning | scikit-learn, XGBoost, PyTorch |
| Specialized financial mathematics | QuantLib and established native libraries |
| Specialized native computation | C++ where existing libraries, vendor SDKs, or measured workloads justify it |
| Model deployment | Versioned artifacts; ONNX Runtime where model export is supported and qualified |
| Rust–Python interoperability | PyO3 and Maturin where direct bindings are necessary |
| Operational database | PostgreSQL, SQLx |
| Historical data lake | Apache Parquet, DuckDB |
| Data processing | Polars, Apache Arrow |
| Testing and benchmarking | Rust test suite, proptest, Criterion, pytest |
| Observability | tracing, OpenTelemetry, Prometheus, Grafana |
| Infrastructure | Linux, Docker Compose, Nginx, TLS |
| Research agents | Provider-independent LLM interface; local inference or external APIs |

The primary runtime language is proposed to be **Rust**, subject to bounded architecture qualification. Rust provides native performance and memory-safety guarantees in safe code, while Python supplies the established scientific computing ecosystem. C++ remains an available integration and optimization path rather than a mandatory application language.

The initial deployment should use a modular Rust workspace and a small number of isolated processes, not a distributed microservice architecture. Research and model training must be resource-isolated from the trading runtime.

## Trading runtime

The planned runtime includes market-data ingestion, event sequencing, deterministic market replay, feature calculation, strategy lifecycle management, portfolio accounting, model inference, pre-trade risk validation, order management, broker reconciliation, and durable execution journaling.

Qualified strategies should be able to operate independently of LLM availability. The same strategy and risk logic should be exercised in historical simulation and demo execution wherever practical.

Rust and C++ runtime choices will be evaluated against reproducibility, numerical accuracy, integration effort, memory usage, replay throughput, and operational recovery before the architecture is frozen.

## Quantitative research lifecycle

1. Acquire authorized datasets and record their provenance, availability timestamps, and versions.
2. Formulate a falsifiable research hypothesis.
3. Construct numerical features and train or implement a candidate model.
4. Evaluate it using chronological, out-of-sample and walk-forward tests.
5. Challenge results for look-ahead bias, leakage, overfitting, costs, and multiple-testing effects.
6. Independently approve or reject the candidate against documented acceptance criteria.
7. Deploy approved, immutable strategy and model versions into the demo environment.
8. Monitor forward performance, model drift, and execution quality; retire or requalify deteriorating candidates.

A quantitative model may be an explicit mathematical rule, a statistical estimator, or a trained machine learning model. Training a foundation language model is not an initial project requirement.

## Financial data infrastructure

Potential data sources include Dukascopy, OANDA, FRED/ALFRED, BIS, CFTC, and central-bank publications, subject to availability, licensing, and source qualification.

Historical datasets will be stored separately from transactional state. Data quality checks will address timestamp consistency, missing observations, duplication, instrument metadata, original release vintages, and future-information leakage.

## Proprietary market desk

The planned React and TypeScript dashboard will be served from our own infrastructure using an authenticated operational API.

Core workspaces include a market terminal, FX intelligence, strategy laboratory, backtesting, model registry, portfolio and execution monitoring, risk command, research agents, performance analytics, and audit history.

The dashboard is an operational interface, not a separate trading authority. Orders and configuration changes remain subject to backend authorization and risk enforcement.

## Safety and operating boundaries

The initial project is strictly limited to historical simulation and broker demo accounts.

- Live-money brokerage endpoints and credentials are excluded from R1.
- Strategy promotion requires independent validation and explicit authorization.
- Risk limits are enforced independently of strategies and research agents.
- Stale or invalid market data, ambiguous broker state, and unresolved reconciliation failures must prevent new risk-increasing orders.
- Execution recovery must prevent blind retries and duplicate order submission.
- Every model, strategy, decision, and submitted order must be traceable to its versioned inputs and applicable risk policy.
- Emergency controls must remain available independently of AI services.

A successful backtest or demo result does not establish profitability, suitability for live trading, or readiness to manage external capital.

## Initial development roadmap

| Milestone | Scope |
| --- | --- |
| R0 — Architecture qualification | Runtime evaluation, broker feasibility, data-source assessment, governance and risk boundaries |
| R1 — Research foundation | Historical data acquisition, validated storage, baseline models and deterministic replay |
| R2 — Demo runtime | Broker practice integration, order lifecycle, risk gateway, reconciliation and recovery |
| R3 — Market desk | Self-hosted dashboard, monitoring, research evidence and operational controls |
| R4 — Model intelligence | Versioned model training, inference, independent qualification and drift monitoring |
| R5 — Controlled research evolution | AI-assisted hypothesis discovery, competing candidates and governed model promotion |

## Project status

This repository establishes the project direction. The architecture, stack, broker integration, and milestones described above are proposed specifications, not claims of implemented or validated capabilities. No live trading capability or performance record is asserted.

OperationQuant is experimental research software, not investment advice, a managed investment service, or a guarantee of financial returns.

---

**Kirjane Labs — OperationQuant**

*Research systematically. Validate independently. Execute deterministically.*
