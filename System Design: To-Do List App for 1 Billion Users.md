# System Design: To-Do List App for 1 Billion Users

## Interview Dialogue

**Interviewer:** Design a to-do list app for one billion users.

**Candidate:** I'd start with a `tasks` table: `task_id`, `user_id`, `title`, and `due_date`. Each user has one hundred tasks.

**Interviewer:** How many rows is that?

**Candidate:** A hundred billion rows ($10^9 \text{ users} \times 100 \text{ tasks} = 10^{11} \text{ rows}$). I'd shard the database by `user_id`.

**Interviewer:** Why not `task_id`?

**Candidate:** When you open the app, you want to see all your tasks (`SELECT * FROM tasks WHERE user_id = ?`). If we shard by `task_id`, we'd have to query every shard (scatter-gather). Sharding by `user_id` keeps a user's tasks on a single shard.

**Interviewer:** Say I set a reminder for 9:00 tomorrow morning. How would you notify me?

**Candidate:** I'd run a cron job every minute to check for due reminders.

**Interviewer:** Across one hundred billion rows?

**Candidate:** I'd add an index on the reminder time.

**Interviewer:** But you sharded it by `user_id`. How do you know which shard has the 9:00 AM reminders?

**Candidate:** Oh, I'd still have to check every shard. Instead, I'd create a separate `reminders` table and partition it by time (e.g., `reminder_minute`).

**Interviewer:** What if 10 million reminders are due at 9:00 AM, all on one partition?

**Candidate:** I'd split that minute into 100 sub-partitions (`0` to `99`).

**Interviewer:** Which one gets my reminder?

**Candidate:** I'd hash your `user_id` and divide the result by 100 (`hash(user_id) % 100`). The remainder tells me which partition to use. When the clock hits 9:00 AM, each partition has about 100,000 reminders, and 100 workers can process them in parallel.

---

## Architecture Summary & Key Takeaways

* **Scale:** $10^9 \text{ users} \times 100 \text{ tasks/user} = 100\text{ Billion rows}$.
* **Primary Table (`tasks`):**
  * **Columns:** `task_id`, `user_id` (Shard Key), `title`, `due_date`, `status`.
  * **Trade-off:** Optimizes user dashboard reads (`WHERE user_id = ?`) and avoids scatter-gather queries.
* **Secondary Table (`reminders`):**
  * **Partition Key:** `(reminder_minute, bucket_id)`
  * **Salting Formula:** `bucket_id = hash(user_id) % 100`
  * **Why:** Eliminates top-of-the-hour hot partitions by spreading 10M writes/reads across 100 parallel worker buckets (~100k items per worker).
