# NIFTY-50 Investment Intelligence Platform

An AI-powered decision-support system built for the **"Data-Driven Investment Intelligence Using NIFTY-50 Market Data"** challenge. The platform transforms historical NIFTY-50 OHLCV data into actionable, *explainable* investment insights — covering forecasting, portfolio construction, risk analytics, anomaly detection, and natural-language recommendations — via a FastAPI backend and a Next.js 15 dashboard.

> Operates exclusively on the supplied historical dataset. No live data, no external APIs, no sentiment feeds. All forecasts use walk-forward validation. Nothing here constitutes investment advice.

---

## Quick Start (One Command)

```bash
docker compose up --build
```

- **Frontend:** http://localhost:3000
- **API + Swagger docs:** http://localhost:8000/docs

On first boot, if the Kaggle dataset is absent, the platform automatically generates a reproducible synthetic demo dataset so everything works out of the box.

---

## Quick Start (Local Dev)

```bash
# Backend (Python 3.11)
python -m venv .venv && .venv\Scripts\activate     # Windows; use source .venv/bin/activate on Unix
pip install -r requirements.txt                    # add requirements-deep.txt for LSTM/Transformer
python scripts/download_data.py                    # optional: download real Kaggle data into data/raw/
uvicorn backend.main:app --reload                  # http://localhost:8000

# Frontend
cd frontend && npm install && npm run dev          # http://localhost:3000

# Tests
pytest
```

> **Tip: warm the cache for an instant dashboard.** The first call to `/forecast`, `/recommendations`, or `/pdf-report` trains models on demand. Leakage-safe walk-forward validation takes ~10 seconds per stock, so the full 50-stock universe can take a few minutes from a cold start. Run `python scripts/train_all.py` once after setup (or hit `/recommendations?with_forecasts=true`) to pre-warm every cache the API uses — subsequent dashboard loads are instant. This is expected behaviour, not a hang.

---

## Using the Real Dataset

Download [rohanrao/nifty50-stock-market-data](https://www.kaggle.com/datasets/rohanrao/nifty50-stock-market-data) from Kaggle (or run `python scripts/download_data.py` with `kagglehub` installed) and place the per-stock CSVs and `stock_metadata.csv` in `data/raw/`. Set `ALLOW_SYNTHETIC_DATA=false` to disable the synthetic fallback.

The ingestion pipeline (`python -m backend.data_loader`) validates schema, deduplicates records, repairs date gaps, and writes parquet artifacts to `data/processed/`.

---

## Capabilities

| Capability | Module | Highlights |
|---|---|---|
| Data ingestion | `backend/data_loader.py` | Schema validation, dedup, gap repair, parquet outputs |
| Feature engineering | `ml/features.py` | MA/EMA, RSI, MACD, Bollinger, ATR, momentum, ROC, returns, rolling vol, volume, sector metrics |
| EDA | `ml/eda.py` | Price, volume, sector, correlation, distribution, volatility, and drawdown charts |
| Forecasting | `ml/models/`, `ml/training/`, `ml/evaluation/` | Linear / RF / XGBoost / LightGBM / LSTM / Transformer; 1/5/20-day horizons; time-series CV + walk-forward; full metric suite |
| Portfolios | `ml/portfolio/` | Equal-weight, risk parity, Markowitz, max-Sharpe, min-vol; Conservative / Balanced / Aggressive profiles |
| Risk engine | `ml/risk/` | Volatility, Sharpe, Sortino, Calmar, max drawdown, VaR, CVaR, alpha, beta — stock and portfolio level |
| Anomaly detection | `ml/anomaly/` | IsolationForest + DBSCAN + Autoencoder ensemble with typed anomaly reports |
| Explainability | `ml/explainability/` | SHAP, LIME, feature importance, per-prediction confidence intervals |
| Recommendations | `ml/recommendation/` | BUY / HOLD / SELL with natural-language reasoning over five weighted signals |
| API | `backend/` | `/stocks`, `/forecast`, `/portfolio`, `/risk`, `/anomalies`, `/recommendations`, `/explainability` + bonus endpoints |
| Dashboard | `frontend/` | Next.js 15 + TypeScript + Tailwind + Recharts; dark mode; 8 pages |
| Reports | `ml/reports.py`, `scripts/build_report.py` | Downloadable analytics PDF + written **[Technical Report](reports/generated/TECHNICAL_REPORT.pdf)** (`docs/TECHNICAL_REPORT.md`) |
| Bonus | `ml/analytics.py`, `ml/backtest.py`, `ml/simulation.py`, `ml/assistant.py` | Sector rotation, correlation network, backtesting, Monte Carlo & scenario simulation, risk questionnaire, insight chat assistant |

---

## Repository Layout

```
investment-intelligence/
├── backend/          FastAPI app: data loader, services, routers, schemas
├── ml/               Feature, modelling, portfolio, risk, anomaly, and XAI engines
├── frontend/         Next.js 15 dashboard
├── data/             raw/ (input CSVs) and processed/ (parquet artifacts)
├── scripts/          download_data.py, train_all.py
├── tests/            pytest unit and API integration suite
├── docs/             Architecture diagram, API reference, model docs, install guide
├── reports/          Generated PDF reports and EDA charts
├── docker/           Backend and frontend Dockerfiles
└── docker-compose.yml
```

---

## Reproducing Results

To recreate every result artifact and report figure from scratch:

```bash
# 1. Install dependencies (see Quick Start above)
pip install -r requirements.txt

# 2. Use the real dataset so numbers match the report
python scripts/download_data.py            # or place the Kaggle CSVs in data/raw/ manually
export ALLOW_SYNTHETIC_DATA=false          # Windows: set ALLOW_SYNTHETIC_DATA=false

# 3. Ingest → clean → parquet
python -m backend.data_loader              # writes to data/processed/

# 4. Train, evaluate, score, and render the report
python scripts/train_all.py                # ~10 min for the full 50-stock universe
```

Artifacts are written to `ml/artifacts/`:

| Artifact | Contents |
|---|---|
| `model_comparison.csv` | Every stock × model × horizon: RMSE, MAE, MAPE, R², directional accuracy (out-of-fold) |
| `risk_table.csv` | Volatility, Sharpe, Sortino, Calmar, max drawdown, VaR, CVaR, alpha, beta per stock |
| `recommendations.json` | BUY / HOLD / SELL signals with component scores and reasoning |
| `*_ret20.joblib` | Trained per-stock forecasters served by the API |

A timestamped PDF is written to `reports/generated/`. Because every stochastic step is seeded (`random_state=42`, seeded synthetic generator), a clean run reproduces the headline figures in the technical report:

- **20-day best directional accuracy ≈ 0.64**
- **Mean Sharpe ≈ 0.27**
- **Recommendation split: 23 BUY / 20 HOLD / 6 SELL**

> The dashboard's default fast view omits the forecast signal; the full five-signal engine is used for the `recommendations.json` artifact. See [docs/MODELS.md](docs/MODELS.md) for details.

---

## Evaluation Integrity

All reported metrics are **leakage-safe**. The evaluation pipeline uses expanding-window walk-forward splits with a gap equal to the forecast horizon, ensuring overlapping forward-return targets never cross the train/test boundary. Every metric is computed out-of-fold only.

See `docs/` for the full architecture diagram, API reference, model documentation, and detailed installation instructions.
