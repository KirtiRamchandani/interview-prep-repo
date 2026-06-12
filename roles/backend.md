# Backend Engineering Interview Guide

[← Roles](./README.md) · [← README](../README.md)

> APIs, databases, caching, message queues, concurrency, and distributed systems fundamentals.

---

## Interview rounds

| Round | Weight | Topics |
|-------|--------|--------|
| Coding | 30% | DSA — [Master List](../coding/MASTER-LIST.md) |
| System Design | 35% | [System Design](../system-design/README.md) |
| API & DB design | 20% | REST, SQL, schema design |
| Behavioral | 15% | [Behavioral](../behavioral/README.md) |

---

## API Design (25 questions)

| # | Question |
|---|----------|
| 1 | REST principles — resources, methods, status codes |
| 2 | REST vs GraphQL vs gRPC — trade-offs |
| 3 | Idempotency — which HTTP methods are idempotent? |
| 4 | Pagination strategies: offset vs cursor |
| 5 | Rate limiting implementation |
| 6 | API versioning strategies |
| 7 | Authentication: JWT vs session vs OAuth2 |
| 8 | Authorization: RBAC vs ABAC |
| 9 | HMAC request signing |
| 10 | Webhook design and retry logic |
| 11 | Long polling vs WebSockets vs SSE |
| 12 | API gateway responsibilities |
| 13 | Request validation and error response format |
| 14 | Content negotiation |
| 15 | CORS handling in APIs |
| 16 | File upload: multipart vs presigned URLs |
| 17 | Bulk operations and batch APIs |
| 18 | API documentation: OpenAPI/Swagger |
| 19 | Backward compatibility strategies |
| 20 | Circuit breaker pattern |
| 21 | Retry with exponential backoff |
| 22 | Health check endpoints |
| 23 | Graceful shutdown |
| 24 | Request tracing (correlation IDs) |
| 25 | API security: OWASP top 10 for APIs |

---

## Databases & SQL (30 questions)

| # | Question |
|---|----------|
| 1 | ACID properties explained |
| 2 | Isolation levels and anomalies |
| 3 | Index types: B-tree, hash, composite |
| 4 | When does an index hurt performance? |
| 5 | EXPLAIN ANALYZE — how to read query plans |
| 6 | Normalization vs denormalization |
| 7 | JOIN types with examples |
| 8 | Window functions: ROW_NUMBER, RANK, LAG |
| 9 | N+1 query problem and solutions |
| 10 | Connection pooling |
| 11 | Read replicas and replication lag |
| 12 | Sharding strategies |
| 13 | CAP theorem — explain with examples |
| 14 | SQL vs NoSQL — when to use each |
| 15 | Redis use cases: cache, pub/sub, rate limit |
| 16 | Cache invalidation strategies |
| 17 | Cache-aside vs write-through vs write-back |
| 18 | Database migrations best practices |
| 19 | Optimistic vs pessimistic locking |
| 20 | Deadlock detection and prevention |
| 21 | Two-phase commit |
| 22 | Event sourcing basics |
| 23 | CQRS pattern |
| 24 | Time-series database use cases |
| 25 | Full-text search: Elasticsearch basics |
| 26 | Database indexing for range queries |
| 27 | Partitioning vs sharding |
| 28 | Materialized views |
| 29 | Slow query troubleshooting workflow |
| 30 | Backup and disaster recovery |

→ Deep dive: [Database/SQL guide](./database-sql.md)

---

## Concurrency & Systems (25 questions)

| # | Question |
|---|----------|
| 1 | Process vs thread |
| 2 | Mutex vs semaphore vs monitor |
| 3 | Race condition — example and fix |
| 4 | Deadlock — four conditions |
| 5 | Thread pool design |
| 6 | Producer-consumer pattern |
| 7 | Message queue: Kafka vs RabbitMQ vs SQS |
| 8 | Pub/sub vs point-to-point |
| 9 | Exactly-once delivery semantics |
| 10 | Load balancing algorithms |
| 11 | Consistent hashing |
| 12 | Horizontal vs vertical scaling |
| 13 | Microservices vs monolith trade-offs |
| 14 | Service discovery |
| 15 | Container orchestration basics (K8s) |
| 16 | 12-factor app principles |
| 17 | Observability: logs, metrics, traces |
| 18 | SLI, SLO, SLA definitions |
| 19 | Blue-green vs canary deployments |
| 20 | Feature flags |
| 21 | Distributed tracing |
| 22 | Backpressure handling |
| 23 | Bulkhead pattern |
| 24 | Saga pattern for distributed transactions |
| 25 | Event-driven architecture |

---

## Coding problems (backend-focused)

| # | Problem | Pattern |
|---|---------|---------|
| 1 | [LRU Cache](https://leetcode.com/problems/lru-cache/) | Design |
| 2 | [LFU Cache](https://leetcode.com/problems/lfu-cache/) | Design |
| 3 | [Design Twitter](https://leetcode.com/problems/design-twitter/) | Design |
| 4 | [Design Hit Counter](https://leetcode.com/problems/design-hit-counter/) | Design |
| 5 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) | Design |
| 6 | [Design Underground System](https://leetcode.com/problems/design-underground-system/) | Design |
| 7 | [Logger Rate Limiter](https://leetcode.com/problems/logger-rate-limiter/) | Design |
| 8 | [Design Search Autocomplete System](https://leetcode.com/problems/design-search-autocomplete-system/) | Trie + Heap |
| 9 | [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) | Design |
| 10 | [Snapshot Array](https://leetcode.com/problems/snapshot-array/) | Design |
| 11 | [Range Module](https://leetcode.com/problems/range-module/) | Design |
| 12 | [My Calendar I/II/III](https://leetcode.com/problems/my-calendar-i/) | Design |
| 13 | [Design File System](https://leetcode.com/problems/design-file-system/) | Trie |
| 14 | [Design Browser History](https://leetcode.com/problems/design-browser-history/) | Design |
| 15 | [Maximum Frequency Stack](https://leetcode.com/problems/maximum-frequency-stack/) | Design |

---

## System design must-know (backend)

| # | System | Link |
|---|--------|------|
| 1 | URL Shortener | [System Design #1](../system-design/README.md) |
| 2 | Rate Limiter | [System Design #2](../system-design/README.md) |
| 3 | Distributed Cache | [System Design #12](../system-design/README.md) |
| 4 | Message Queue | [System Design #16](../system-design/README.md) |
| 5 | Payment System | [System Design #13](../system-design/README.md) |
| 6 | API Gateway | [System Design #19](../system-design/README.md) |
| 7 | Metrics/Monitoring | [System Design #14](../system-design/README.md) |
| 8 | Job Scheduler | [System Design #20](../system-design/README.md) |

---

## Best resources

| Resource | Link |
|----------|------|
| System Design Primer | [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) |
| ashishps1 System Design | [awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) |
| Backend exercises | [bregman-arie/devops-exercises](https://github.com/bregman-arie/devops-exercises) |
| SQL guide | [database-sql.md](./database-sql.md) |
