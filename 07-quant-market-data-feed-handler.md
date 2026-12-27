# Quant Dev System Design: Low-Latency Market Data Feed Handler

## Interview Dialogue

**Interviewer:** Exchanges broadcast raw market data over UDP Multicast at millions of messages per second. Design a Feed Handler that ingests this feed, normalizes it, and distributes it to 10 trading strategies on the same machine.

**Candidate:** Because exchanges use UDP Multicast for lowest latency, packets can arrive out-of-order or get dropped by the NIC/network switch. Every exchange message carries a strictly increasing `sequence_number`. My Feed Handler will read raw packets directly from the NIC using **kernel bypass** (like Solarflare OpenOnload or DPDK) to avoid OS kernel network stack overhead.

**Interviewer:** Suppose the last processed `sequence_number` was `1000`, and the next packet that arrives is `1005`. What happens?

**Candidate:** We detected a gap (`1001` through `1004` are missing). We cannot publish `1005` immediately because strategies would see an inconsistent order book state.
1. I’ll buffer `1005` (and subsequent packets) in a small out-of-order reassembly buffer.
2. Simultaneously, a background recovery thread sends a **TCP Retransmission Request** to the exchange’s recovery server asking for messages `1001–1004`.
3. Once `1001–1004` arrive over TCP, we apply them in order, flush `1005` from the buffer, and resume normal UDP processing. If the gap is too large, we request a full **Order Book Snapshot** over TCP and replay buffered deltas after the snapshot's sequence number.

**Interviewer:** Now the Feed Handler has normalized the tick. How do you pass it to 10 strategy processes on the same server without locks or copying memory 10 times?

**Candidate:** I’ll use a **Single-Producer, Multi-Consumer (SPMC) Lock-Free Ring Buffer in Shared Memory (`shm`)** (similar to the LMAX Disruptor pattern).
* The Feed Handler writes each normalized tick once into the next slot of the ring buffer and updates an atomic `write_cursor` using memory barriers (`std::memory_order_release`).
* Each of the 10 strategies maintains its own private `read_cursor` and busy-spins (`_mm_pause()`) polling the `write_cursor`. All 10 strategies read the exact same physical memory page with zero syscalls, zero locks, and zero data copies.

---

## Architecture Summary & Key Takeaways

* **Network Ingestion:** Kernel bypass (DPDK / OpenOnload) over UDP Multicast to eliminate kernel context switches.
* **Packet Loss & Gap Recovery:** Track monotonic `sequence_number`; buffer out-of-order ticks and recover missing gaps (or full book snapshots) out-of-band via TCP.
* **IPC Distribution:** **Shared-Memory Lock-Free Ring Buffer (SPMC)** with atomic cursors—enables zero-copy, zero-lock fan-out to multiple local strategy processes.
