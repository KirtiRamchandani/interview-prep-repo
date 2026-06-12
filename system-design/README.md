# System Design — 20 Must-Know Designs

> For L4+ roles at top tech companies. Study one design per day for 3 weeks.

[← Back to README](../README.md)

---

| # | System | Key concepts | Difficulty |
|---|--------|--------------|------------|
| 1 | URL Shortener | Hashing, base62, read/write ratio, cache | ⭐ |
| 2 | Rate Limiter | Token bucket, sliding window, Redis | ⭐ |
| 3 | Twitter / News Feed | Fan-out on write vs read, timeline, cache | ⭐⭐ |
| 4 | Chat System (WhatsApp) | WebSockets, message queue, presence | ⭐⭐ |
| 5 | Web Crawler | BFS, politeness, dedup, distributed workers | ⭐⭐ |
| 6 | Notification System | Push/pull, priority queue, templates | ⭐ |
| 7 | YouTube / Video Streaming | CDN, transcoding, blob storage | ⭐⭐⭐ |
| 8 | Google Drive / Dropbox | Sync, conflict resolution, chunking | ⭐⭐ |
| 9 | Uber / Ride Sharing | Geohashing, matching, ETA, surge pricing | ⭐⭐⭐ |
| 10 | Instagram / Photo Sharing | Blob storage, CDN, feed generation | ⭐⭐ |
| 11 | Search Autocomplete | Trie, ranking, cache | ⭐ |
| 12 | Distributed Cache | Consistent hashing, replication, eviction | ⭐⭐ |
| 13 | Payment System | Idempotency, ledger, PCI compliance | ⭐⭐⭐ |
| 14 | Metrics / Monitoring | Time-series DB, aggregation, alerting | ⭐⭐ |
| 15 | Ticketmaster | Concurrency, locking, queue | ⭐⭐ |
| 16 | Distributed Message Queue | Kafka, partitions, consumer groups | ⭐⭐⭐ |
| 17 | Ad Click Aggregator | Stream processing, MapReduce, lambda | ⭐⭐ |
| 18 | Hotel Reservation | ACID, overbooking, availability | ⭐⭐ |
| 19 | API Gateway | Routing, auth, rate limit, load balance | ⭐⭐ |
| 20 | Distributed Job Scheduler | Cron, leader election, retries | ⭐⭐⭐ |

---

## Framework for every design (RADIO)

1. **Requirements** — functional + non-functional (scale, latency, availability)
2. **Architecture** — high-level diagram (clients → LB → services → DB/cache/queue)
3. **Data model** — key entities and storage choices
4. **Interfaces** — main APIs
5. **Optimizations** — caching, sharding, replication, CDN

## Numbers to memorize

| Metric | Value |
|--------|-------|
| Latency: memory | ~100 ns |
| Latency: SSD read | ~100 μs |
| Latency: network round trip | ~150 ms |
| 1 million requests/day | ~12/sec |
| 1 billion requests/day | ~12,000/sec |
| Twitter DAU (approx) | ~200M |
| YouTube uploads/day | ~500 hours/min |

## Continue studying

- [Low Level Design](../roles/low-level-design.md) — machine coding complements HLD
- [Backend guide](../roles/backend.md) — APIs, databases, caching depth
- [Cloud guide](../roles/cloud.md) — AWS/GCP/Azure building blocks
- [Company playbooks](../companies/README.md) — design rounds by company
