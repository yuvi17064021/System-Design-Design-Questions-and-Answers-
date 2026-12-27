# System Design: Distributed Task / Cron Job Scheduler

## Interview Dialogue

**Interviewer:** Design a distributed task scheduler where developers can register millions of delayed or recurring jobs. Each job runs an HTTP webhook at a specific timestamp.

**Candidate:** I’ll start with a `jobs` table: `job_id`, `tenant_id`, `webhook_url`, `payload`, and `next_run_time`. Suppose we have 500 million jobs total.

**Interviewer:** How do you shard the `jobs` table?

**Candidate:** By `tenant_id`. When a developer opens their dashboard to inspect, edit, or cancel their scheduled jobs, all of their jobs live on a single shard. If we sharded by `job_id`, loading a tenant's dashboard would require scanning every shard.

**Interviewer:** Okay, now it’s `10:00:00 AM` and 5 million jobs are due to fire right now. How do your workers find and execute them?

**Candidate:** Querying `WHERE next_run_time <= NOW()` on the `jobs` table would trigger a scatter-gather across all tenant shards. Instead, I’ll maintain a separate `run_queue` table partitioned by `execution_minute` plus a salt bucket: `(execution_minute, bucket_id)`, where `bucket_id = hash(job_id) % 100`.

**Interviewer:** Great. Now a worker grabs bucket `42` for `10:00 AM`, sends 20,000 webhooks, and suddenly crashes before finishing the remaining 30,000. How do you guarantee at-least-once execution without duplicating the first 20,000?

**Candidate:** Instead of having workers read from the DB and fire webhooks directly while tracking progress in memory, the scheduler workers should act purely as **dispatchers**:
1. Dispatchers read rows in small batches (e.g., 500 rows), push them to a message queue (Kafka/SQS), and mark them `DISPATCHED` in a single transaction.
2. If a dispatcher crashes mid-batch, the transaction rolls back and a backup worker picks up the remaining `PENDING` rows via a lease/visibility timeout.
3. Downstream execution workers consume from Kafka, fire the HTTP webhook, and attach `job_id + next_run_time` as an **idempotency key** so client servers safely ignore rare duplicates.

---

## Architecture Summary & Key Takeaways

* **Primary Store (`jobs`):** Sharded by `tenant_id` for single-shard developer dashboard reads/edits.
* **Schedule Store (`run_queue`):** Partitioned by `(execution_minute, bucket_id)` with `bucket_id = hash(job_id) % 100`.
* **Fault Tolerance & Delivery Guarantees:**
  * Separate **Dispatcher Workers** (DB $\rightarrow$ Kafka) from **Executor Workers** (Kafka $\rightarrow$ HTTP Webhook).
  * Enforce **at-least-once delivery** via DB transactions + visibility leases, and **effective-once execution** via idempotency keys (`job_id + timestamp`).
