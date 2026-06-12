# Database & SQL Interview Guide

[← Roles](./README.md) · [← README](../README.md)

> SQL mastery, indexing, transactions, query optimization, and NoSQL comparison.

---

## SQL fundamentals (45 questions)

| # | Question |
|---|----------|
| 1 | SELECT, FROM, WHERE, GROUP BY, HAVING, ORDER BY — execution order |
| 2 | INNER JOIN vs LEFT JOIN vs RIGHT JOIN vs FULL JOIN |
| 3 | CROSS JOIN — when to use |
| 4 | Self-join example |
| 5 | Subquery vs CTE — when to prefer each |
| 6 | Correlated subquery |
| 7 | EXISTS vs IN vs JOIN |
| 8 | UNION vs UNION ALL |
| 9 | INTERSECT and EXCEPT |
| 10 | CASE WHEN for conditional logic |
| 11 | COALESCE and NULLIF |
| 12 | DISTINCT vs GROUP BY |
| 13 | COUNT(*) vs COUNT(column) |
| 14 | Aggregate functions with NULL |
| 15 | String functions: CONCAT, SUBSTRING, TRIM |
| 16 | Date functions: DATE_TRUNC, EXTRACT, INTERVAL |
| 17 | Window functions overview |
| 18 | ROW_NUMBER, RANK, DENSE_RANK |
| 19 | LAG and LEAD |
| 20 | Running totals with SUM() OVER |
| 21 | PARTITION BY use cases |
| 22 | NTILE for bucketing |
| 23 | FIRST_VALUE and LAST_VALUE |
| 24 | Recursive CTE |
| 25 | PIVOT and UNPIVOT |
| 26 | INSERT, UPDATE, DELETE best practices |
| 27 | TRUNCATE vs DELETE |
| 28 | MERGE / UPSERT (INSERT ON CONFLICT) |
| 29 | Transaction isolation levels |
| 30 | ACID properties with examples |
| 31 | Deadlock scenario and resolution |
| 32 | Optimistic vs pessimistic locking |
| 33 | Primary key vs unique constraint |
| 34 | Foreign key constraints |
| 35 | CHECK constraints |
| 36 | Index types: B-tree, hash, GIN, GiST |
| 37 | Composite index column order |
| 38 | Covering index |
| 39 | Partial index |
| 40 | EXPLAIN ANALYZE reading |
| 41 | Query plan: seq scan vs index scan |
| 42 | N+1 query problem |
| 43 | Normal forms (1NF, 2NF, 3NF, BCNF) |
| 44 | Denormalization trade-offs |
| 45 | Schema design for e-commerce |

---

## Query optimization (20 questions)

| # | Question |
|---|----------|
| 1 | When does an index not help? |
| 2 | Index selectivity |
| 3 | Function-based index pitfalls |
| 4 | LIKE '%pattern' index issue |
| 5 | OR conditions and indexes |
| 6 | Join order optimization |
| 7 | Nested loop vs hash join vs merge join |
| 8 | Statistics and query planner |
| 9 | Table partitioning strategies |
| 10 | Materialized views for performance |
| 11 | Query caching |
| 12 | Connection pooling impact |
| 13 | Read replica for analytics |
| 14 | Write amplification |
| 15 | Vacuum/analyze (PostgreSQL) |
| 16 | Index maintenance overhead |
| 17 | Slow query log analysis |
| 18 | Query rewrite techniques |
| 19 | Batch insert optimization |
| 20 | Pagination: OFFSET vs cursor |

---

## Database design (20 questions)

| # | Question |
|---|----------|
| 1 | Entity-relationship modeling |
| 2 | One-to-many vs many-to-many |
| 3 | Junction/bridge tables |
| 4 | Surrogate vs natural keys |
| 5 | UUID vs auto-increment |
| 6 | Soft delete vs hard delete |
| 7 | Audit trail design |
| 8 | Multi-tenancy: shared vs separate schema |
| 9 | Sharding strategies |
| 10 | Consistent hashing for sharding |
| 11 | Replication: master-slave vs multi-master |
| 12 | Replication lag handling |
| 13 | CAP theorem for databases |
| 14 | Event sourcing schema |
| 15 | Temporal tables |
| 16 | JSON column use cases |
| 17 | Full-text search indexing |
| 18 | Geospatial indexing |
| 19 | Time-series database design |
| 20 | Data warehouse vs OLTP |

---

## NoSQL comparison (15 questions)

| # | Question |
|---|----------|
| 1 | SQL vs NoSQL — decision criteria |
| 2 | Document store (MongoDB) use cases |
| 3 | Key-value store (Redis) use cases |
| 4 | Wide-column (Cassandra) use cases |
| 5 | Graph database (Neo4j) use cases |
| 6 | DynamoDB partition key design |
| 7 | MongoDB aggregation pipeline |
| 8 | Redis data structures |
| 9 | Cassandra consistency levels |
| 10 | Eventual consistency explained |
| 11 | BASE vs ACID |
| 12 | Polyglot persistence |
| 13 | NewSQL databases (CockroachDB, Spanner) |
| 14 | Migration from SQL to NoSQL |
| 15 | When NOT to use NoSQL |

---

## Classic SQL problems

| # | Problem |
|---|---------|
| 1 | Second highest salary |
| 2 | Nth highest salary |
| 3 | Duplicate emails |
| 4 | Rising temperature (consecutive days) |
| 5 | Department top 3 salaries |
| 6 | Consecutive numbers |
| 7 | Trips and users (cancellation rate) |
| 8 | Exchange seats |
| 9 | Human traffic of stadium |
| 10 | Median salary per department |
| 11 | Tree node (hierarchy) |
| 12 | Friend requests acceptance rate |
| 13 | Active users (30-day window) |
| 14 | Product price at a date |
| 15 | Game play analysis |

→ Practice: [LeetCode Database](https://leetcode.com/problemset/database/) · [HackerRank SQL](https://www.hackerrank.com/domains/sql)

---

## Best resources

| Resource | Link |
|----------|------|
| SQLBolt | [sqlbolt.com](https://sqlbolt.com/) |
| Use The Index, Luke | [use-the-index-luke.com](https://use-the-index-luke.com/) |
| PostgreSQL docs | [postgresql.org/docs](https://www.postgresql.org/docs/) |
| Data Science SQL | [data-science.md](./data-science.md) |
