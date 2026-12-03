# Databases

Data modeling, SQL, indexing, transactions, and choosing between relational stores, warehouses, and document stores for a specific customer workload.

These 38 exercises adapt company-labeled SQL practice prompts and public interview reports. The linked company hashtags identify the source of the underlying exercise. SQL notation follows PostgreSQL where dialect matters. Table names and additional constraints are illustrative.

## Joins, grouping, and counts

### 1. How would you produce a histogram of users by how many posts each wrote during a year?

**Answer**

Filter timestamps with a half-open interval. In one CTE, count posts by user. In a second aggregation, group by that count and count the users in each bin. Start from a users table with a left join if the report must show a zero-post bin.

[#twitter](https://datalemur.com/questions/sql-histogram-tweets "DataLemur SQL interview prompt")

### 2. How would you find candidates who have every required skill?

**Answer**

Filter to the required skill set, then group by candidate and compare COUNT(DISTINCT skill_id) with the number of required skills. Joining distinct requirements avoids duplicate inflation. Define what an empty requirement set means before writing the query.

[#linkedin](https://datalemur.com/questions/matching-skills "DataLemur SQL interview prompt")

### 3. How would you find pages that have never received a like?

**Answer**

Use NOT EXISTS with a correlated lookup on page ID. It avoids duplicate matches and handles nullable values in the likes table more predictably than NOT IN. Index the likes table by page ID for selective lookups.

[#meta](https://datalemur.com/questions/sql-page-with-no-likes "DataLemur SQL interview prompt")

### 4. How would you list manufacturing steps that have started and still have no completion record?

**Answer**

Filter started rows where completed_at IS NULL. If the same part can repeat a step, retain the step-attempt key and report only the unresolved attempts in scope. Avoid treating a missing timestamp as a zero or default date.

[#tesla](https://datalemur.com/questions/tesla-unfinished-parts "DataLemur SQL interview prompt")

### 5. How would you compare laptop traffic with phone and tablet traffic in one result row?

**Answer**

Use conditional counts, for example COUNT(*) FILTER with a laptop predicate and a separate phone-or-tablet predicate. Report or explicitly exclude unknown device types. Use the same event grain and time filter across both counts.

[#nytimes](https://datalemur.com/questions/laptop-mobile-viewership "DataLemur SQL interview prompt")

### 6. How would you measure the time between each user's first and most recent post?

**Answer**

Group posts by user and subtract MIN(posted_at) from MAX(posted_at). Require at least two posts if a hiatus is meant to represent elapsed time between observations. Define whether the report counts calendar days or elapsed 24-hour periods.

[#meta](https://datalemur.com/questions/sql-average-post-hiatus-1 "DataLemur SQL interview prompt")

### 7. How would you return a fixed number of the most active chat users in a month?

**Answer**

Count qualifying messages per sender in a half-open month interval. Order by count descending and then sender ID for deterministic results. Use a rank if the business wants to include all users tied at the cutoff.

[#microsoft](https://datalemur.com/questions/teams-power-users "DataLemur SQL interview prompt")

### 8. How would you count employers that published at least one duplicate job listing?

**Answer**

Group by employer and the fields that define listing identity, then retain groups with COUNT(*) greater than one. Count distinct employer IDs over those groups so a company with several duplicate groups counts once.

[#linkedin](https://datalemur.com/questions/duplicate-job-listings "DataLemur SQL interview prompt")

### 9. How would you rank cities by completed trades without multiplying the counts?

**Answer**

Filter to completed trades and join each trade to one relevant city record, ideally using the location at trade time. Group by city, order by count, and add a deterministic tie-breaker. Count distinct trade IDs only when the join can legitimately repeat a trade.

[#robinhood](https://datalemur.com/questions/completed-trades "DataLemur SQL interview prompt")

### 10. How would you compute each product's mean review score by calendar month?

**Answer**

Derive the month in the agreed reporting time zone, group by month and product ID, and apply AVG to the numeric score. Specify how missing ratings are handled and round only the final result. Keep the year in the group key instead of combining January across years.

[#amazon](https://datalemur.com/questions/sql-avg-review-ratings "DataLemur SQL interview prompt")

## Time windows, ranking, and rates

### 11. How would you calculate balances from deposit and withdrawal records?

**Answer**

Map each supported transaction type to a signed amount and sum by account and currency. Use integer minor units or an exact decimal type for money. Decide whether pending and reversed transactions contribute before you aggregate.

[#paypal](https://datalemur.com/questions/final-account-balance "DataLemur SQL interview prompt")

### 12. How would you calculate click-through rate for each app without integer division?

**Answer**

Divide a numeric click count by NULLIF(impression_count, 0), then multiply by 100 for a percentage. Use the same app and reporting period on both sides. Agree whether zero impressions means an undefined rate or a displayed zero.

[#meta](https://datalemur.com/questions/click-through-rate "DataLemur SQL interview prompt")

### 13. How would you find users who confirmed an account on the day after signing up?

**Answer**

Join confirmations to the signup or account key and compare local calendar dates. Use EXISTS when the output is one row per user, so duplicate confirmations do not multiply results. If the requirement is elapsed time instead, compare timestamp ranges.

[#tiktok](https://datalemur.com/questions/second-day-confirmation "DataLemur SQL interview prompt")

### 14. How would you calculate a mean from observations stored as values with frequencies?

**Answer**

Compute SUM(value times frequency) divided by SUM(frequency), using a numeric type and guarding a zero denominator. Validate that frequencies are nonnegative and decide whether null values or counts are accepted. There is no need to expand the rows.

[#alibaba](https://datalemur.com/questions/alibaba-compressed-mean "DataLemur SQL interview prompt")

### 15. How would you find each customer's third transaction in a reproducible order?

**Answer**

Use ROW_NUMBER partitioned by customer, ordered by transaction time and then transaction ID. Select rank three from an outer query. Clarify whether pending or reversed transactions count before ranking.

[#uber](https://datalemur.com/questions/sql-third-transaction "DataLemur SQL interview prompt")

### 16. How would you compute a three-day rolling post average when some days have no rows?

**Answer**

Build one row per user and reporting date, left join daily counts, and fill absence with zero where appropriate. Apply AVG with ROWS BETWEEN 2 PRECEDING AND CURRENT ROW. Decide whether the first two rows use partial windows or are omitted.

[#twitter](https://datalemur.com/questions/rolling-average-tweets "DataLemur SQL interview prompt")

### 17. How would you find the top two products by revenue within each category?

**Answer**

Aggregate revenue per category and product before ranking. Use ROW_NUMBER with a tie-breaker for exactly two products or DENSE_RANK for every product within the top two distinct amounts. Apply the date and currency policy before aggregating.

[#amazon](https://datalemur.com/questions/sql-highest-grossing "DataLemur SQL interview prompt")

### 18. How would you measure signup activation without counting repeated confirmations?

**Answer**

Build a distinct signup cohort for the agreed time range. Use EXISTS to flag accounts with an eligible confirmation by the cutoff. Divide the number of activated accounts by the cohort size using numeric arithmetic, and let each cohort mature for the same period.

[#tiktok](https://datalemur.com/questions/signup-confirmation-rate "DataLemur SQL interview prompt")

### 19. How would you sum odd- and even-positioned sensor readings by day?

**Answer**

Number each day's readings by timestamp and a stable measurement ID. Sum the values by parity with conditional aggregation or FILTER. Derive the day in the correct time zone and decide whether the ordering resets per device as well.

[#google](https://datalemur.com/questions/odd-even-measurements "DataLemur SQL interview prompt")

### 20. How would you report year-over-year growth by product when years can be missing?

**Answer**

Aggregate per product and year, then join each aggregate to the same product at year minus one. Compute the percent change with a guarded prior-year denominator. A missing year should produce a missing comparison rather than accidentally using the last available row.

[#wayfair](https://datalemur.com/questions/yoy-growth-rate "DataLemur SQL interview prompt")

## Event streams and analytical queries

### 21. How would you find customers who placed orders on at least three consecutive dates?

**Answer**

Deduplicate to customer and local date. Number each customer's dates, subtract the row sequence from the date to label contiguous islands, and keep islands with at least three dates. Count each customer once even if several islands qualify.

[#amazon](https://datalemur.com/questions/amazon-shopping-spree "DataLemur SQL interview prompt")

### 22. How would you count the distinct items from every shopper's most recent purchase day?

**Answer**

Find the maximum purchase date per user and join it back to all purchases on that date. Count the distinct purchased items per user and only then group into a histogram if requested. Clarify whether the date is measured in the shopper's zone or the store's zone.

[#walmart](https://datalemur.com/questions/histogram-users-purchases "DataLemur SQL interview prompt")

### 23. How would you find a median when search counts are stored with frequencies?

**Answer**

Compute cumulative frequency ordered by search count and locate the observations at the two middle ranks. Average their search counts when the population is even. Handle an empty population separately and avoid expanding large frequency counts into individual records.

[#google](https://datalemur.com/questions/median-search-freq "DataLemur SQL interview prompt")

### 24. How would you classify advertisers who are new, continuing, inactive, or returning this period?

**Answer**

Reduce activity records to one row per advertiser and period. Compare activity in the current and immediately previous periods, then use earlier history to distinguish first activity from a return. Include advertisers without current activity if the output needs inactive statuses.

[#meta](https://datalemur.com/questions/updated-status "DataLemur SQL interview prompt")

### 25. How would you identify accounts that filed in at least three consecutive years?

**Answer**

Deduplicate by account and filing year. Subtract a per-account ROW_NUMBER from the year to label consecutive sequences. Group by account and sequence key, and keep sequences with at least three records.

[#intuit](https://datalemur.com/questions/consecutive-filing-years "DataLemur SQL interview prompt")

### 26. How would you find contacts with marketing activity in three consecutive weeks and at least one trial request?

**Answer**

Reduce the event stream to distinct contact and calendar-week pairs. Use LAG or subtract seven days times the row number to identify consecutive weeks, and keep runs of at least three weeks. Apply the separate trial-request condition with EXISTS so repeated requests do not duplicate contacts.

[#snowflake](https://datalemur.com/questions/marketing-touch-streak "DataLemur SQL interview prompt")

### 27. How would you find suspiciously similar consecutive payment attempts within a short time window?

**Answer**

Partition by the agreed identity fields, such as merchant, card token, amount, and currency. Use LAG ordered by event time and event ID, then compare the elapsed interval to the threshold. Count candidate repeat attempts and send ambiguous cases to review.

[#stripe](https://datalemur.com/questions/repeated-payments "DataLemur SQL interview prompt")

### 28. How would you calculate a fleet's total runtime from start and stop events?

**Answer**

Order transitions per server and pair each valid start with its matching stop. Clip intervals at the reporting boundaries and sum elapsed time. Define how repeated transitions and missing stops are handled so corrupted event sequences do not inflate totals.

[#amazon](https://datalemur.com/questions/total-utilization-time "DataLemur SQL interview prompt")

### 29. How would you distinguish users returning after a full month away from newly active users?

**Answer**

Reduce activity to user-month pairs and order them per user. A returning user has some earlier month of activity but no activity in the immediately previous calendar month. Exclude the first observed month from the returning cohort.

[#meta](https://datalemur.com/questions/reactivated-users "DataLemur SQL interview prompt")

### 30. How would you count users retained from one calendar month to the next?

**Answer**

Create a deduplicated user-month relation and join it to itself on user ID and adjacent calendar months. Count returning users per source month, and divide by that month's distinct active population if reporting a rate. Use a consistent time zone on both sides.

[#meta](https://datalemur.com/questions/user-retention "DataLemur SQL interview prompt")

## Data modeling and operational trade-offs

### 31. How would you implement an in-memory key-value store whose records can expire?

**Answer**

Store each value with an optional expiry and apply the expiry rule on reads. Use a test clock and, if cleanup needs to be proactive, a time-ordered expiry queue. Compare record generations so a stale queue entry cannot remove an updated record.

[#meta](https://www.hellointerview.com/guides/meta/e5 "Hello Interview Meta E5 guide with in-memory database assessment example")

### 32. How would you choose a replication model for a multi-region data store?

**Answer**

Start with acceptable write latency, allowed data loss, and recovery time. A leader with asynchronous replicas is straightforward but can lose recent writes at failover. A quorum can strengthen guarantees while increasing latency and affecting write availability during a partition. Test failover and stale reads against the SLA.

[#google](https://www.hellointerview.com/guides/google/l6 "Hello Interview Google L6 guide with multi-region storage prompt")

### 33. How would you model reservable date ranges so the database can reject overlaps?

**Answer**

Store a canonical half-open range per reservation. In PostgreSQL, use an exclusion constraint comparing resource equality and range overlap, scoped to statuses that consume availability. Check adjacent ranges, cancellations, and two concurrent inserts in integration tests.

[#airbnb](https://www.hellointerview.com/guides/airbnb/g9 "Hello Interview Airbnb G9 guide with reservation prompt")

### 34. How would you make seat inventory correct when two transactions claim the last seat?

**Answer**

Serialize conflicting transitions with a row lock or an atomic conditional update. Persist one authoritative state per seat and event, and make the hold and its expiry part of the same invariant. Treat a zero-row update as a conflict and test concurrent claims.

[#meta](https://www.hellointerview.com/guides/meta/e5 "Hello Interview Meta E5 guide with ticket booking prompt")

### 35. How would you store host-health telemetry so recent queries stay fast but history remains available?

**Answer**

Partition time-series rows by time, retain a stable host key, and index the recent host-and-time access path. Roll older data into aggregate tables for typical queries. Use separate retention rules for raw events and rollups, and trace gaps caused by delayed ingestion.

[#google](https://www.hellointerview.com/guides/google/l5 "Hello Interview Google L5 guide with global VM monitoring prompt")

### 36. How would you reconcile balances when an external processor settles later than your ledger commits?

**Answer**

Match processor records to local journal entries with an immutable external reference and a unique import key. Keep unmatched items visible for review and post only balanced reconciliation adjustments. Verify that rerunning the import cannot duplicate entries.

[#stripe](https://www.hacktherounds.com/blog/stripe-software-engineer-vo-5round-interview-experience-2026-offer "Stripe ledger design candidate account")

### 37. How would you store document history without replaying every edit to open a large document?

**Answer**

Keep an ordered edit log, write periodic snapshots with a durable revision watermark, then replay only newer edits. Retain enough history for offline clients or require them to rebase on a snapshot. Keep recovery and audit requirements in scope before compacting older segments.

[#amazon](https://www.hellointerview.com/guides/amazon/l5 "Hello Interview Amazon L5 guide with collaborative document prompt")

### 38. How would you backfill click counts after discovering duplicate source records?

**Answer**

Keep immutable raw events keyed by stable identity and build aggregates in versioned time partitions. Regenerate affected partitions from deduplicated input, compare totals and sampled groups, then switch readers to the corrected set atomically. Handle late arrivals against a documented watermark.

[#meta](https://www.hellointerview.com/guides/meta/e5 "Hello Interview Meta E5 guide with click aggregation prompt")
