# Quant Dev System Design: Inline Pre-Trade Risk Gateway & Kill Switch

## Interview Dialogue

**Interviewer:** A runaway bug in a trading algorithm can bankrupt a firm in seconds. Design an inline Pre-Trade Risk Gateway that sits between 50 trading strategies and the exchange gateway, enforcing risk limits with less than 2 microseconds of overhead.

**Candidate:** Because every order must pass through this gateway before hitting the exchange, it cannot make network calls to a database or Redis—a single network hop takes 20–50 microseconds. The Risk Gateway must run **in-process or over shared memory** directly on the critical order-routing path, maintaining all risk counters in CPU cache.

**Interviewer:** What checks does it run on every outbound order?

**Candidate:** It runs a deterministic pipeline of stateless and stateful checks in under 1 microsecond:
1. **Stateless checks:** Max single-order quantity, price collar (% deviation from current mid-price to catch fat-finger prices), and restricted symbol list.
2. **Stateful checks:** Max open order count, max net position per symbol, and max daily loss (PnL drawdown).

**Interviewer:** If 50 strategies send orders concurrently, how do you update the firm-wide `net_position` and `open_order_exposure` counters without lock contention?

**Candidate:** There are two approaches depending on scale:
* **Single-Threaded Risk Router:** All 50 strategies write outbound orders into SPSC lock-free ring buffers. A single pinned Risk Gateway thread polls these queues round-robin, checks/updates plain non-atomic integers in L1 cache (no atomic CAS instructions or mutexes needed!), and writes approved orders straight to the exchange NIC.
* **Drop-Copy Reconciliation:** Simultaneously, the gateway listens to an independent **Exchange Drop-Copy Feed** (execution reports directly from the exchange) to reconcile actual fills against internal state, ensuring an unacknowledged packet never drifts our risk state.

**Interviewer:** What if a risk officer hits the global **Kill Switch**?

**Candidate:** I’ll store a global `volatile / std::atomic<bool> kill_switch_active` flag on its own dedicated 64-byte cache line (padded to prevent **false sharing** with other variables).
* The Risk Gateway checks this single boolean on every loop iteration (~1 nanosecond).
* When triggered, it immediately blocks all new `OrderNew` messages, allows only `OrderCancel` messages through, and broadcasts a mass-cancel (`CancelAll`) packet to every connected exchange gateway.

---

## Architecture Summary & Key Takeaways

* **Latency Budget (`<2μs`):** Zero network I/O; runs inline via Shared-Memory Lock-Free Ring Buffers with risk state pinned in L1/L2 CPU cache.
* **Concurrency:** Single-threaded round-robin polling thread avoids mutexes and atomic contention while maintaining exact firm-wide exposure counters.
* **Hardware-Aware Kill Switch:** Cache-line padded (`alignas(64)`) atomic flag prevents false sharing, instantly halting new orders and firing exchange-level `CancelAll` commands.
