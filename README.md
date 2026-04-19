# Streaming Cryptocurrency Prediction and Wash Trading Detection

A Dockerized real-time streaming project that extends a fraud-detection architecture into a cryptocurrency market anomaly and wash-trading-pattern detection system.

The project uses historical BTCUSDT market data for model training and is being extended to use live cryptocurrency API streams for real-time prediction.

## Project Goal

The goal is to detect suspicious wash-trading-like behavior in cryptocurrency markets using streaming data, feature engineering, anomaly detection, and live dashboard visualization.

Public crypto APIs do not expose buyer/seller account identity, so this system does not claim legally confirmed wash trading. It predicts suspicious market behavior using public indicators such as abnormal volume, trade count, price movement, and buy/sell imbalance.

## Current Architecture

```text
Historical BTCUSDT Dataset
        -> Feature Engineering
        -> Isolation Forest Training
        -> wash_trading_model.pkl

Live Crypto API Data
        -> Kafka Producer
        -> Kafka
        -> Spark Structured Streaming
        -> Isolation Forest + Wash Score Rules
        -> TimescaleDB
        -> Grafana Dashboard
```

The original banking fraud detection pipeline is still available as a working reference/demo inside the project.

## Implemented Phases

### Phase 1: Dataset Preparation and Feature Engineering

Implemented in:

```text
model_build/crypto_feature_engineering.py
```

This script reads the downloaded BTCUSDT historical dataset and creates model-ready features such as:

```text
price_change_pct
high_low_spread_pct
total_volume
quote_volume
num_trades
avg_trade_size
volume_per_trade
taker_buy_ratio
taker_sell_ratio
buy_sell_imbalance
volume_to_price_movement_ratio
rolling_volume_zscore
rolling_trade_count_zscore
```

Run full feature generation:

```powershell
python model_build\crypto_feature_engineering.py
```

### Phase 2: Model Training

Implemented in:

```text
model_build/train_wash_model.py
```

The model used is:

```text
Isolation Forest
```

Reason:

```text
Confirmed wash-trading labels are not publicly available, so unsupervised anomaly detection is more suitable than supervised classification.
```

Run training:

```powershell
python model_build\train_wash_model.py
```

Generated local artifacts:

```text
data_processor/wash_trading_model.pkl
data_processor/wash_trading_features.json
data_processor/wash_trading_thresholds.json
model_build/wash_model_training_summary.json
```

These generated artifacts are intentionally ignored by Git.

## Dataset

The training dataset is BTCUSDT 1-minute Binance-style historical data.

It includes:

```text
open
high
low
close
volume
quote_volume
num_trades
taker_buy_base_vol
taker_sell_base_vol
timestamp_utc
```

The dataset is not committed to GitHub because it is large. Place it locally under:

```text
dataset/
```

## Existing Fraud Detection Demo

The original reference flow is still available:

```text
normal_transaction_producer.py / hacker_transaction_producer.py
        -> Kafka topic raw_transactions
        -> Spark fraud_detector.py
        -> TimescaleDB transactions table
        -> Grafana dashboard
```

Start the Docker stack:

```powershell
docker compose up --build -d
```

Open Grafana:

```text
http://localhost:3000/dashboards
```

Default login:

```text
admin / admin
```

## Useful Commands

Check containers:

```powershell
docker compose ps
```

Stop containers:

```powershell
docker compose down
```

Check existing fraud table:

```powershell
docker compose exec timescaledb psql -U user -d fraud_detection -c "SELECT COUNT(*) AS total, COUNT(*) FILTER (WHERE is_fraud) AS frauds FROM transactions;"
```

## Next Phases

Planned work:

```text
Phase 3: Live Binance API streaming producer
Phase 4: Spark real-time wash-trading prediction pipeline
Phase 5: Grafana dashboard and final presentation polish
```

## Attribution

This project extends an open-source real-time fraud detection architecture and adapts it for streaming cryptocurrency prediction and wash-trading-pattern detection. The original license is preserved in this repository.
