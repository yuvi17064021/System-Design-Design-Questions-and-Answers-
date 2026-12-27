# System Design Interview Notes: Data Partitioning, Sharding & Low-Latency Pipelines

A structured collection of conversational system design walkthroughs focused on **high-scale data modeling**, **sharding trade-offs**, **hot-partition mitigation**, and **quantitative trading infrastructure**.

Each note follows a realistic back-and-forth interview format—highlighting how an initial naive design breaks at scale and how to iteratively evolve the architecture.

---

## Repository Index

| # | Topic | Domain | Core Patterns Covered |
| :--- | :--- | :--- | :--- |
| **01** | [To-Do List App for 1 Billion Users](<./System Design: To-Do List App for 1 Billion Users.md>) | Consumer Backend | User-ID sharding, decoupled time-based reminder tables, modulo salting |
| **02** | [Scheduled Marketing & Push Notifications](<./System Design: Scheduled Marketing & Push Notification System.md>) | E-Commerce / Messaging | Ephemeral execution queues, avoiding scatter-gather, flash-sale load balancing |
| **03** | [Distributed Task / Cron Job Scheduler](<./System Design: Distributed Task / Cron Job Scheduler.md>) | Distributed Infrastructure | Dispatcher vs. Executor separation, visibility leases, idempotency keys |
| **04** | [Historical Tick Data & Order Book Replay](<./Quant Dev System Design: Historical Tick Data & Order Book Replay.md>) | Quantitative Finance | Composite `(symbol, date)` sharding, chronological time-bucketing for hot symbols |
| **05** | [Real-Time Risk & Position Aggregator](<./Quant Dev System Design: Real-Time Risk & Position Aggregator.md>) | Quantitative Finance | Stateful stream processing (RAM), lock-free symbol partitioning, CQRS read views |

---

## The 4-Step Interview Blueprint

Every design in this repository applies a repeatable four-step framework to solve storage and throughput bottlenecks:

1. **Estimate Order-of-Magnitude Scale**
   * Calculate total rows, daily ingestion volume, and peak QPS upfront (e.g., $10^{11}$ rows or 100k trades/sec).
2. **Shard for the Primary Read Pattern**
   * Choose a partition key (`user_id`, `tenant_id`, `symbol`) that serves the most frequent user or system query from a **single node**.
3. **Eliminate Secondary Scatter-Gather Queries**
   * Never scan across all user/tenant shards for time-based or cross-entity queries. Decouple secondary access patterns into dedicated schedules, queues, or **CQRS** read views.
4. **Mitigate Hot Partitions**
   * **Unordered workloads** (reminders, webhooks): Apply modulo salting (`hash(id) % N`) to fan out traffic across $N$ parallel workers.
   * **Ordered workloads** (market tick data): Sub-partition by chronological buckets (`hour_bucket`) to spread write load while preserving sequential disk reads.

---

## How to Use These Notes

* **Active Recall:** Read the interviewer's prompt and constraints first, pause to sketch your own shard keys and bottlenecks, and then compare with the candidate dialogue.
* **Quantitative Prep:** Notes `04` and `05` focus specifically on nanosecond/millisecond latency SLAs, sequential disk I/O, and stateful in-memory aggregation tailored for graduate Quantitative Developer interviews.
