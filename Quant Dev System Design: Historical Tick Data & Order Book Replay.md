# Quant Dev System Design: Historical Tick Data & Order Book Replay

## Interview Dialogue

**Interviewer:** You’re building a market data service for quantitative researchers. We ingest 5 billion order book updates (ticks) per day across 10,000 stock symbols. Researchers run backtests that replay tick-by-tick data for a single symbol over a given day. How do you store and shard this?

**Candidate:** At 5 billion rows per day over 250 trading days a year, that’s **1.25 trillion rows per year**.
* **Schema:** `symbol`, `exchange_timestamp` (nanoseconds), `order_id`, `side`, `price`, `quantity`.
* **Sharding:** I’ll shard using a composite key of `(symbol, trading_date)`.

**Interviewer:** Why include `trading_date` in the shard key instead of just sharding by `symbol`?

**Candidate:** Two reasons:
1. **Unbounded growth:** Sharding only by `symbol` causes high-volume stocks like `AAPL` to grow infinitely on one node until disk capacity is exhausted. Adding `trading_date` creates bounded daily partitions that can be easily tiered to cold object storage (e.g., S3 + Parquet).
2. **Sequential read performance:** A backtest replays one symbol for a specific date (`WHERE symbol = 'AAPL' AND trading_date = '2026-12-27'`). With `(symbol, trading_date)`, the entire day's ticks are stored contiguously on disk on a single node, enabling sequential disk reads at GB/s speeds.

**Interviewer:** What happens on Fed rate-decision days when `SPY` generates 500 million ticks in a single day—100x more than a normal stock? That single `(SPY, 2026-12-27)` shard will melt down.

**Candidate:** That’s a classic hot-symbol problem. For ultra-high-volume symbols (or dynamically when a daily partition crosses a size threshold), I’ll sub-partition by **hour of the trading day**: `(symbol, trading_date, hour_bucket)`. Unlike random modulo salting, time-bucketing preserves chronological ordering—spreading write throughput across 7–8 storage nodes during market hours while letting backtests stream `09:00 -> 10:00 -> 11:00` sequentially.

---

## Architecture Summary & Key Takeaways

* **Scale:** $5\text{B ticks/day} \times 250 \text{ days} = 1.25\text{ Trillion rows/year}$.
* **Shard Key:** `(symbol, trading_date)` — bounds storage size per partition and enables contiguous sequential disk scans for backtesting.
* **Hot-Symbol Mitigation:** Sub-partition by `(symbol, trading_date, hour_bucket)` instead of random hashing so data stays sorted in time order for sequential replay.
