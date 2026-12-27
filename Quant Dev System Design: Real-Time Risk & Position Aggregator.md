# Quant Dev System Design: Real-Time Risk & Position Aggregator

## Interview Dialogue

**Interviewer:** A trading firm has 500 trading strategies executing 100,000 orders per second globally. The Risk Team needs a live dashboard showing real-time net exposure per symbol across the entire firm, updated within 50 milliseconds. How do you design the storage and aggregation pipeline?

**Candidate:** At 100,000 trades per second, writing every trade to a relational database and running `SELECT symbol, SUM(qty) FROM trades GROUP BY symbol` will cause lock contention and blow past the 50ms latency SLA.
* I’ll ingest all execution reports into an append-only log (like Kafka) partitioned by `symbol`.
* Downstream, stateful stream processors (like Apache Flink or a custom in-memory C++/Rust engine) consume these partitions and maintain the running `net_position` per symbol directly in RAM.

**Interviewer:** Why partition the stream by `symbol` instead of `strategy_id`?

**Candidate:** Because the Risk Team’s primary query is **firm-wide exposure per symbol** (e.g., *"What is our total net exposure on NVDA right now?"*). Partitioning by `symbol` guarantees that every single fill for `NVDA`—regardless of which of the 500 strategies executed it—routes to the exact same consumer thread in memory. That thread updates an atomic counter in nanoseconds with zero cross-node locks or coordination.

**Interviewer:** What if a portfolio manager asks: *"Show me my strategy's current positions across all symbols?"*

**Candidate:** Since `symbol` partitioning scatters a single strategy's trades across all nodes, querying those nodes directly would cause a slow scatter-gather. Instead, I’ll use **CQRS (Command Query Responsibility Segregation)** to maintain a secondary read view:
* Whenever a symbol-partitioned worker updates its in-memory state, it emits a lightweight delta event `(strategy_id, symbol, new_net_qty)` to an in-memory key-value store (like Redis) sharded by `strategy_id`.
* Firm-wide risk queries hit the symbol-partitioned RAM state (<1ms), and per-strategy queries hit the `strategy_id`-sharded Redis cluster (<5ms)—completely eliminating scatter-gather queries.

---

## Architecture Summary & Key Takeaways

* **Throughput & SLA:** $100,000 \text{ trades/sec}$ with $<50\text{ms}$ end-to-end latency.
* **Primary Write/Aggregation Path:** Partition Kafka + stateful stream workers by `symbol` so firm-wide net exposure updates lock-free in RAM.
* **Secondary Read Path (CQRS):** Emit `(strategy_id, symbol, net_qty)` deltas into a `strategy_id`-sharded Redis cluster so strategy-level queries avoid scatter-gather across symbol nodes.
