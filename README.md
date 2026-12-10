# OperationQuant

**Self-hosted quantitative FX research & automated trading platform.**

A Kirjane Labs R&D initiative to develop our own mathematical and machine learning models, validate trading strategies against historical market data, and execute them autonomously in a controlled demo environment.

![Rust](https://img.shields.io/badge/Runtime-Rust-CE422B?logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Research-Python-3776AB?logo=python&logoColor=white)
![C++](https://img.shields.io/badge/Native-C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![React](https://img.shields.io/badge/Terminal-React-087EA4?logo=react&logoColor=white)
![Status](https://img.shields.io/badge/Status-R%26D-lightgrey)
![Mode](https://img.shields.io/badge/Trading-Demo%20Only-blue)

## Purpose

- Acquire years of historical FX and macroeconomic data.
- Develop, train, and independently validate proprietary quantitative models.
- Backtest strategies through historical market replay.
- Execute approved strategies autonomously using virtual capital.
- Monitor research, positions, performance, and risk through our own self-hosted market desk.

## Technology Stack

| Layer | Proposed stack |
| :--- | :--- |
| Trading runtime | **Rust** · Tokio · Axum |
| Quantitative research | **Python** · NumPy · SciPy · statsmodels |
| Native financial computation | **C++** · QuantLib, where justified |
| Machine learning | XGBoost · PyTorch · scikit-learn · ONNX |
| Database | PostgreSQL |
| Financial data lake | DuckDB · Apache Parquet |
| Research intelligence | AI agents · Provider-independent LLMs |
| Trading dashboard | React · TypeScript |
| Infrastructure | Self-hosted Linux · Docker Compose · Nginx |

## Architecture

```mermaid
flowchart LR
    A["Market data"] --> B["Data lake"]
    B --> C["Quant research"]
    C --> D["Independent validation"]
    D --> E["Rust runtime"]
    E --> F["Risk gateway"]
    F --> G["Demo broker"]
    E --> H["Market desk"]
    G --> E
```

**Operating principles:** Deterministic execution, independent risk enforcement, reproducible research, and controlled strategy evolution. AI research agents cannot bypass risk controls or independently authorize strategy promotion.

**Current status:** Project inception. The stack is proposed, with Rust subject to runtime qualification. No trading engine or validated performance record exists yet. Initial operation is restricted to simulation and demo accounts.

---

**Kirjane Labs** · Research systematically. Validate independently. Execute deterministically.
