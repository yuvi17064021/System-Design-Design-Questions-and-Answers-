# Quant Dev System Design: High-Throughput Limit Order Book & Matching Engine

## Interview Dialogue

**Interviewer:** Design the core matching engine and Limit Order Book (LOB) for an electronic exchange handling 500,000 orders per second with sub-10-microsecond internal latency.

**Candidate:** To hit single-digit microsecond latency without lock contention, I’ll design the matching engine around a **single-threaded deterministic event loop** per symbol (or group of symbols) pinned to a dedicated CPU core.

**Interviewer:** Why single-threaded instead of using a multi-threaded lock-based order book?

**Candidate:** Locks (`std::mutex`) introduce kernel context switches and cache invalidation jitter that easily spike latency into tens of microseconds. A single-threaded loop processes a sequenced inbound event stream sequentially in L1/L2 CPU cache with zero synchronization overhead—and makes state recovery deterministic by simply replaying the event log.

**Interviewer:** What data structures do you use inside the order book so `Add`, `Cancel`, and `Match` all run fast?

**Candidate:** I’ll combine three structures:
1. **Price Levels (Bids & Asks):** A sorted map (e.g., flat array/B-tree or `std::map`) mapping `Price -> PriceLevel` to find the Best Bid and Best Ask in $O(1)$ (by caching top-of-book pointers).
2. **Order Queue per Price Level:** A **doubly linked list** of orders at that price to enforce FIFO (price-time priority).
3. **Order Lookup Map:** A flat hash map (`order_id -> OrderNode*`) for $O(1)$ direct pointer access when a trader sends a `Cancel` or `Modify` request—avoiding an $O(N)$ scan through the price level's queue.

**Interviewer:** If you allocate a new `OrderNode` on the heap every time an order arrives, `malloc`/`new` will cause latency spikes. How do you avoid that?

**Candidate:** I’ll pre-allocate a contiguous **Object Pool (Arena)** of `OrderNode` structs in memory at startup before market open. On `Add`, we grab a pre-allocated slot from a free-list in $O(1)$; on `Cancel` or `Fill`, we return the slot to the free-list. There are **zero dynamic heap allocations (`malloc`/`free`)** on the critical trading path.

---

## Architecture Summary & Key Takeaways

* **Concurrency Model:** Single-threaded event loop pinned to an isolated CPU core (`isolcpus`) per symbol partition—zero locks, deterministic replay.
* **Data Structures:**
  * `Price -> PriceLevel` (Cached Best Bid/Ask pointers for $O(1)$ top-of-book access).
  * **Doubly Linked List** per price level for FIFO time priority.
  * **Hash Map** (`order_id -> OrderNode*`) for $O(1)$ order cancellation.
* **Memory Management:** Pre-allocated **Object Pool / Intrusive Linked List** to eliminate `malloc` jitter and keep nodes contiguous in CPU cache lines.
