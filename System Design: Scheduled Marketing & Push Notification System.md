# System Design: Scheduled Marketing & Push Notification System

## Interview Dialogue

**Interviewer:** Design a scheduled email and push campaign system for an e-commerce platform with 500 million users. Users can view their scheduled and past notifications in an "Activity Log" tab, and the system must send out promotional alerts and cart-abandonment reminders at exact scheduled times.

**Candidate:** With 500 million users and roughly 200 historical or scheduled notifications per user, we are looking at **100 billion records** ($5 \times 10^8 \times 200 = 10^{11}$). I'll start with a primary `user_notifications` table containing `notification_id`, `user_id`, `campaign_type`, `payload`, `scheduled_at`, and `status`.

**Interviewer:** How will you partition or shard this table?

**Candidate:** I'll shard `user_notifications` by `user_id`. When a user opens their Activity Log (`SELECT * FROM user_notifications WHERE user_id = ? ORDER BY scheduled_at DESC`), all their records reside on a single shard. Sharding by `notification_id` or `scheduled_at` would force a scatter-gather query across the entire cluster just to render one user's history.

**Interviewer:** Now how do you trigger the notifications at the exact `scheduled_at` timestamp?

**Candidate:** Running a cron job every minute against `user_notifications` won't scale because `user_id` sharding forces every worker to scan every shard. Instead, I'll maintain a dedicated, lightweight `execution_queue` table containing `(execution_minute, bucket_id, notification_id, user_id)` partitioned by `execution_minute`. Once sent or cancelled, the row is deleted from `execution_queue`, while its permanent status updates in `user_notifications`.

**Interviewer:** During a Black Friday flash sale or at 12:00 PM, 20 million notifications might be scheduled for the exact same minute. Won't that melt down a single partition?

**Candidate:** Yes, that creates a hot partition. To fix this, I'll use a composite partition key `(execution_minute, bucket_id)` with modulo salting: `bucket_id = hash(notification_id) % 200`. At 12:00 PM, 200 parallel workers each claim one distinct bucket (`0` through `199`), processing ~100,000 messages each and pushing them to a message broker like Kafka for downstream delivery.

---

## Architecture Summary & Key Takeaways

* **Scale:** $500\text{M users} \times 200 \text{ notifications} = 100\text{ Billion rows}$.
* **Primary Table (`user_notifications`):** Sharded by `user_id` for fast single-shard Activity Log queries.
* **Execution Table (`execution_queue`):** Ephemeral table partitioned by `(execution_minute, bucket_id)`.
* **Hot Partition Mitigation:** `bucket_id = hash(notification_id) % 200` distributes 20M flash-sale notifications across 200 parallel consumer threads.
