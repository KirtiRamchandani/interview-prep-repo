# System Design — 20 Must-Know Designs

> For L4+ roles at FAANG. Study 1 per day for 3 weeks.  
> Based on [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) and [ByteByteGo](https://github.com/ByteByteGoHq/system-design-101).

[← Back to README](../README.md)

---

| # | System | Key concepts | Difficulty |
|---|--------|--------------|------------|
| 1 | [URL Shortener](https://bytebytego.com/courses/system-design-interview/design-a-url-shortener) | Hashing, base62, read/write ratio, cache | ⭐ |
| 2 | [Rate Limiter](https://bytebytego.com/courses/system-design-interview/design-a-rate-limiter) | Token bucket, sliding window, Redis | ⭐ |
| 3 | [Twitter / News Feed](https://bytebytego.com/courses/system-design-interview/design-twitter) | Fan-out on write vs read, timeline, cache | ⭐⭐ |
| 4 | [Chat System (WhatsApp)](https://bytebytego.com/courses/system-design-interview/design-a-chat-system) | WebSockets, message queue, presence | ⭐⭐ |
| 5 | [Web Crawler](https://bytebytego.com/courses/system-design-interview/design-a-web-crawler) | BFS, politeness, dedup, distributed | ⭐⭐ |
| 6 | [Notification System](https://bytebytego.com/courses/system-design-interview/design-a-notification-system) | Push/pull, priority queue, templates | ⭐ |
| 7 | [YouTube / Video Streaming](https://bytebytego.com/courses/system-design-interview/design-youtube) | CDN, transcoding, blob storage | ⭐⭐⭐ |
| 8 | [Google Drive / Dropbox](https://bytebytego.com/courses/system-design-interview/design-google-drive) | Sync, conflict resolution, chunking | ⭐⭐ |
| 9 | [Uber / Ride Sharing](https://bytebytego.com/courses/system-design-interview/design-uber) | Geohashing, matching, ETA, surge | ⭐⭐⭐ |
| 10 | [Instagram / Photo Sharing](https://bytebytego.com/courses/system-design-interview/design-instagram) | Blob storage, CDN, feed generation | ⭐⭐ |
| 11 | [Search Autocomplete](https://bytebytego.com/courses/system-design-interview/design-search-autocomplete-system) | Trie, ranking, cache | ⭐ |
| 12 | [Distributed Cache](https://bytebytego.com/courses/system-design-interview/design-a-key-value-store) | Consistent hashing, replication, eviction | ⭐⭐ |
| 13 | [Payment System (Stripe)](https://bytebytego.com/courses/system-design-interview/design-a-payment-system) | Idempotency, ledger, PCI compliance | ⭐⭐⭐ |
| 14 | [Metrics / Monitoring](https://bytebytego.com/courses/system-design-interview/design-a-metrics-monitoring-system) | Time-series DB, aggregation, alerting | ⭐⭐ |
| 15 | [Ticketmaster](https://bytebytego.com/courses/system-design-interview/design-ticketmaster) | Concurrency, locking, queue | ⭐⭐ |
| 16 | [Distributed Message Queue](https://bytebytego.com/courses/system-design-interview/design-a-distributed-message-queue) | Kafka, partitions, consumer groups | ⭐⭐⭐ |
| 17 | [Ad Click Aggregator](https://bytebytego.com/courses/system-design-interview/design-ad-click-event-aggregation-system) | Stream processing, MapReduce, lambda | ⭐⭐ |
| 18 | [Hotel Reservation](https://bytebytego.com/courses/system-design-interview/design-a-hotel-reservation-system) | ACID, overbooking, availability | ⭐⭐ |
| 19 | [API Gateway](https://bytebytego.com/courses/system-design-interview/design-an-api-gateway) | Routing, auth, rate limit, load balance | ⭐⭐ |
| 20 | [Distributed Job Scheduler](https://bytebytego.com/courses/system-design-interview/design-a-distributed-job-scheduler) | Cron, leader election, retries | ⭐⭐⭐ |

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

## Free deep dives

- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [System Design 101](https://github.com/ByteByteGoHq/system-design-101)
- [Gaurav Sen YouTube](https://www.youtube.com/@gkcs)
