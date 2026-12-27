# Quant Dev System Design: Point-in-Time Feature Store for Alpha Research

## Interview Dialogue

**Interviewer:** Quantitative researchers train ML models on historical market ticks, news sentiment, and fundamental earnings data. A common disaster is **look-ahead bias**—accidentally training a model using data that wasn't actually known at that timestamp. Design a Feature Store that guarantees zero look-ahead bias during backtesting and serves the same features live during trading.

**Candidate:** The root cause of look-ahead bias is storing only one timestamp per event. Fundamental data (like an earnings revision or restated GDP number) has two distinct timestamps:
1. `event_timestamp`: When the economic event occurred or applied.
2. `knowledge_timestamp` (`as_of_time`): When our system actually received and ingested that information.

I’ll enforce a **bi-temporal schema** `(entity_id, feature_name, event_timestamp, knowledge_timestamp, value)` in our offline store (partitioned Parquet files on S3/Iceberg).

**Interviewer:** How does a researcher query features for a training label at `10:05:00 AM` without leaking future revisions?

**Candidate:** We use an **`ASOF` Join** filtered strictly by `knowledge_timestamp <= decision_timestamp`. Even if an earnings number for Q1 is revised two weeks later, querying `ASOF 10:05:00 AM` only sees the record whose `knowledge_timestamp` was already in our database at `10:05:00 AM`.

**Interviewer:** In live trading, researchers complain that rewriting their Python Pandas feature logic into C++ for production causes **train-serve skew** (subtle math differences between training and live features). How do you solve that?

**Candidate:** I’ll unify the transformation layer using a **declarative feature engine** (e.g., C++/Rust core with Python bindings, or Apache Flink streaming operators):
* During **live trading**, a stream processor computes rolling window features (e.g., 5-minute VWAP or order book imbalance) incrementally in RAM and writes the latest feature vector to a low-latency online store (Redis / RocksDB) keyed by `symbol`.
* During **backtesting**, the exact same compiled feature operator replays the historical event log ordered by `knowledge_timestamp`, guaranteeing bit-for-bit identical feature values between research and live execution.

---

## Architecture Summary & Key Takeaways

* **Preventing Look-Ahead Bias:** Bi-temporal data model separating `event_timestamp` from `knowledge_timestamp` (`ingestion_time`), queried via `ASOF` joins (`knowledge_timestamp <= t`).
* **Storage Architecture (Dual Store):**
  * **Offline Store:** Columnar Parquet/Iceberg partitioned by `(date, feature_group)` for high-throughput vectorized backtests.
  * **Online Store:** In-memory key-value store (Redis/RocksDB) keyed by `symbol` for `<1ms` live inference lookups.
* **Eliminating Train-Serve Skew:** Single shared transformation engine (C++/Rust with Python bindings) executed over live streams and historical event replays.
