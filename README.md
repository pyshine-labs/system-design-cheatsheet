# System Design Cheatsheet

> The complete system design reference -- from load balancing to database sharding, caching to microservices. Everything you need for interviews and production architecture, in one place.

[![GitHub stars](https://img.shields.io/github/stars/pyshine-labs/system-design-cheatsheet?style=social)](https://github.com/pyshine-labs/system-design-cheatsheet/stargazers)
[![License: CC0](https://img.shields.io/badge/License-CC0-green.svg)](LICENSE)
[![Topics: 25+](https://img.shields.io/badge/Topics-25%2B-blue)](#contents)

Maintained by **[PyShine](https://pyshine.com)** -- Free Python tutorials, AI guides, and coding projects.

## Contents

- [Scale of the System](#scale-of-the-system)
- [Load Balancing](#load-balancing)
- [Caching](#caching)
- [Database Scaling](#database-scaling)
- [Replication](#replication)
- [Sharding](#sharding)
- [Consistency Patterns](#consistency-patterns)
- [Availability Patterns](#availability-patterns)
- [Message Queues](#message-queues)
- [API Design](#api-design)
- [CDN (Content Delivery Network)](#cdn-content-delivery-network)
- [Microservices](#microservices)
- [Reverse Proxy](#reverse-proxy)
- [Real-Time Communication](#real-time-communication)
- [Authentication & Authorization](#authentication--authorization)
- [Common System Design Interview Questions](#common-system-design-interview-questions)
- [Quick Reference Tables](#quick-reference-tables)
- [Deep Dive Tutorials](#deep-dive-tutorials)

---

## Scale of the System

| Scale | Users | Reads/sec | Writes/sec | Architecture |
|-------|-------|-----------|------------|--------------|
| Startup | 1K-10K | 100 | 10 | Single server |
| Small | 10K-100K | 1K | 100 | LB + 2-3 app servers, 1 DB |
| Medium | 100K-1M | 10K | 1K | LB + app cluster, DB replica, cache |
| Large | 1M-10M | 100K | 10K | Sharded DB, cache cluster, CDN |
| Mega | 10M+ | 1M+ | 100K+ | Multi-region, microservices, event-driven |

## Load Balancing

Distribute traffic across multiple servers to improve availability and throughput.

```
                    ┌──────────┐
            ┌──────►│ Server A │
            │       └──────────┘
┌───────────┤       ┌──────────┐
│   Load    ├──────►│ Server B │
│ Balancer  │       └──────────┘
└───────────┤       ┌──────────┐
            └──────►│ Server C │
                    └──────────┘
```

| Algorithm | How it works | Best for |
|-----------|-------------|----------|
| Round Robin | Distribute requests sequentially | Equal-capacity servers |
| Least Connections | Send to server with fewest active connections | Variable request lengths |
| IP Hash | Hash client IP to route to same server | Session persistence |
| Weighted | Distribute based on server capacity | Heterogeneous servers |
| Least Response Time | Send to fastest-responding server | Latency-sensitive apps |

**Tools:** Nginx, HAProxy, AWS ALB/NLB, Cloudflare

**Deep dive:** [Learn Nginx in a Single Post](https://pyshine.com/Learn-Nginx-in-One-Post-Complete-Tutorial-Reverse-Proxy-TLS-Load-Balancing-Quick-Start/)

## Caching

Store frequently accessed data in fast memory to reduce database load.

```
Client ──► Cache (Redis) ──► Database
           │  Hit? Return immediately
           │  Miss? Query DB, store in cache, return
```

| Cache Strategy | Write Path | Read Path | Best for |
|---------------|------------|-----------|----------|
| Cache-Aside | App writes to DB, then invalidates cache | App reads cache, falls back to DB | Read-heavy workloads |
| Write-Through | App writes to cache, cache writes to DB | Read from cache | Write-heavy, strong consistency |
| Write-Behind | App writes to cache, async write to DB | Read from cache | High write throughput |
| Refresh-Ahead | Cache refreshes before expiry | Read from cache | Predictable access patterns |

**Cache Eviction Policies:**

| Policy | Description |
|--------|-------------|
| LRU (Least Recently Used) | Evict the item not accessed for the longest time |
| LFU (Least Frequently Used) | Evict the item with the fewest accesses |
| FIFO (First In First Out) | Evict the oldest item |
| TTL (Time to Live) | Evict items after a set duration |

**Tools:** Redis, Memcached, Varnish, Cloudflare Cache

**Deep dive:** [Learn Redis in a Single Post](https://pyshine.com/Learn-Redis-in-One-Post-Complete-Tutorial-Data-Structures-Caching-Persistence-Quick-Start/)

## Database Scaling

```
Single DB          Master-Slave         Sharding
┌────────┐         ┌────────┐          ┌──┐ ┌──┐ ┌──┐
│   DB   │  ──►    │ Master │ ──►     │S1│ │S2│ │S3│
└────────┘         │  (W)   │          │  │ │  │ │  │
                   └────┬───┘          └──┘ └──┘ └──┘
                   ┌────┴───┐
                   │ Slaves │
                   │  (R)   │
                   └────────┘
```

| Approach | Reads | Writes | Complexity | When to use |
|----------|-------|--------|------------|-------------|
| Single DB | Low | Low | Low | < 10K users |
| Read Replicas | High | Low | Medium | Read-heavy apps |
| Master-Slave | Medium | Medium | Medium | Most web apps |
| Sharding | High | High | High | > 1M users |
| Polyglot | Varies | Varies | Very High | Mixed workloads |

## Replication

| Type | How it works | Pros | Cons |
|------|-------------|------|------|
| Synchronous | Master waits for slave ACK | No data loss | Higher write latency |
| Asynchronous | Master doesn't wait | Low latency | Possible data loss |
| Semi-synchronous | Master waits for at least 1 slave | Balanced | Moderate complexity |

## Sharding

Split a large database into smaller, faster, more easily managed parts.

```
             ┌─────────────────────┐
             │   Sharding Router   │
             └──┬────┬────┬────┬───┘
                │    │    │    │
           ┌────▼─┐ ┌▼───┐ ┌▼───┐ ┌▼───┐
           │Shard1│ │Sh2 │ │Sh3 │ │Sh4 │
           │ A-D  │ │E-H │ │I-L │ │M-Z │
           └──────┘ └────┘ └────┘ └────┘
```

| Sharding Key Strategy | How it works | Best for |
|----------------------|-------------|----------|
| Range-based | Partition by value ranges (A-D, E-H) | Range queries |
| Hash-based | Hash the key, modulo by shard count | Even distribution |
| Directory | Lookup table maps keys to shards | Flexible routing |
| Geo-based | Partition by geography | Multi-region apps |

**Challenges:** Hotspots, joins across shards, schema changes, rebalancing

## Consistency Patterns

| Pattern | Guarantee | Latency | Availability | When to use |
|---------|-----------|---------|--------------|-------------|
| Strong | All reads see latest write | High | Lower | Financial systems |
| Eventual | Reads may be stale briefly | Low | Higher | Social media, feeds |
| Causal | Causally-related ops are ordered | Medium | Medium | Comment threads |
| Read-your-writes | User sees their own writes | Medium | Medium | User profiles |

**CAP Theorem:** In a distributed system, you can only guarantee 2 of 3:
- **C**onsistency: All nodes see the same data
- **A**vailability: Every request gets a response
- **P**artition tolerance: System works despite network partitions

## Availability Patterns

| Pattern | What it does | Example |
|---------|-------------|---------|
| Failover | Switch to standby on failure | Active-Passive DB |
| Replication | Keep copies of data | Master-Slave, Multi-Master |
| Health checks | Monitor service health | HTTP /health endpoints |
| Circuit breaker | Stop calling failing service | Hystrix, Resilience4j |
| Rate limiting | Protect against overload | Token bucket, leaky bucket |
| Graceful degradation | Return partial results | Disable features, keep core |

**Availability numbers:**

| 9s | Uptime | Downtime/year |
|----|--------|---------------|
| 2 | 99% | 3.65 days |
| 3 | 99.9% | 8.77 hours |
| 4 | 99.99% | 52.6 minutes |
| 5 | 99.999% | 5.26 minutes |

## Message Queues

Decouple producers from consumers for asynchronous processing.

```
Producer ──► [ Queue ] ──► Consumer
              │  │  │
              ▼  ▼  ▼
           Buffer, retry, scale consumers independently
```

| Pattern | Description | Use case |
|---------|-------------|----------|
| Point-to-Point | One producer, one consumer | Task queues |
| Pub/Sub | One producer, many consumers | Event notifications |
| Request/Reply | Producer waits for response | RPC over queue |
| Dead Letter | Failed messages go to DLQ | Error handling |

**Tools:** RabbitMQ, Kafka, Redis Streams, SQS, NATS

**Deep dive:** [Learn RabbitMQ in a Single Post](https://pyshine.com/Learn-RabbitMQ-in-One-Post-Complete-Tutorial-Exchanges-Queues-Reliability-Quick-Start/)

## API Design

| Style | Protocol | Best for |
|-------|----------|----------|
| REST | HTTP | CRUD APIs, public APIs |
| GraphQL | HTTP | Flexible data fetching, mobile |
| gRPC | HTTP/2 + Protobuf | Microservices, low latency |
| WebSocket | TCP | Real-time bidirectional |
| Webhooks | HTTP | Event callbacks |

**REST best practices:**
- Use nouns, not verbs in URLs (`/users/123`, not `/getUser?id=123`)
- HTTP methods: GET (read), POST (create), PUT (update), DELETE (delete)
- Version your API (`/v1/users`, `/v2/users`)
- Return appropriate status codes (200, 201, 400, 401, 404, 500)
- Paginate large results (`?page=2&limit=20`)

**Deep dives:**
- [Learn GraphQL in a Single Post](https://pyshine.com/Learn-GraphQL-in-One-Post-Complete-Tutorial-Schema-Queries-Mutations-Resolvers-Apollo-Quick-Start/)
- [Learn gRPC in a Single Post](https://pyshine.com/Learn-gRPC-Protobuf-in-One-Post-Complete-Tutorial-Proto-Streaming-Interceptors-Quick-Start/)

## CDN (Content Delivery Network)

```
                 ┌─────────────┐
                 │  Origin Server │
                 └──────┬──────┘
                        │
           ┌────────────┼────────────┐
           ▼            ▼            ▼
      ┌─────────┐  ┌─────────┐  ┌─────────┐
      │ CDN EU  │  │ CDN US  │  │ CDN AS  │
      │ (edge)  │  │ (edge)  │  │ (edge)  │
      └────┬────┘  └────┬────┘  └────┬────┘
           │            │            │
      Users in EU   Users in US  Users in Asia
```

| What to cache | TTL | Why |
|---------------|-----|-----|
| Static assets (JS, CSS, images) | Long (1 year) | Rarely change |
| HTML pages | Short (5 min) | May update |
| API responses | Varies | Depends on data |
| User-specific content | Don't cache | Privacy |

**Tools:** Cloudflare, AWS CloudFront, Fastly, Cloudflare Pages

## Microservices

```
                    ┌──────────┐
            ┌──────►│ Auth Svc │
            │       └──────────┘
┌───────────┤       ┌──────────┐
│  API      ├──────►│ User Svc │
│  Gateway  │       └──────────┘
└───────────┤       ┌──────────┐
            ├──────►│ Order Svc│
            │       └──────────┘
            │       ┌──────────┐
            └──────►│ Payment  │
                    └──────────┘
```

| Pros | Cons |
|------|------|
| Independent deployment | Operational complexity |
| Technology diversity | Network latency |
| Independent scaling | Data consistency |
| Fault isolation | Distributed debugging |
| Team autonomy | Service discovery |

**Communication patterns:**
- **Synchronous:** REST, gRPC (for request/response)
- **Asynchronous:** Message queues, event streams (for decoupling)
- **Service mesh:** Istio, Linkerd (for traffic management)

## Reverse Proxy

```
Client ──► [ Reverse Proxy ] ──► App Server
                 │
                 ├── TLS termination
                 ├── Load balancing
                 ├── Caching
                 ├── Rate limiting
                 └── Compression
```

**Tools:** Nginx, HAProxy, Traefik, Envoy

**Deep dive:** [Learn Nginx in a Single Post](https://pyshine.com/Learn-Nginx-in-One-Post-Complete-Tutorial-Reverse-Proxy-TLS-Load-Balancing-Quick-Start/)

## Real-Time Communication

| Protocol | Best for | Latency | Bidirectional |
|----------|----------|---------|---------------|
| WebSocket | Chat, live updates | Very low | Yes |
| SSE (Server-Sent Events) | Live feeds | Low | No (server to client) |
| Long Polling | Legacy compatibility | Medium | Simulated |
| WebRTC | Video/voice | Very low | Yes (P2P) |

**Deep dive:** [Learn WebSocket in a Single Post](https://pyshine.com/Learn-WebSocket-in-One-Post-Complete-Tutorial-Handshake-Frames-Scaling-Quick-Start/)

## Authentication & Authorization

```
                    ┌──────────┐
                    │  Client  │
                    └────┬─────┘
                         │ 1. Redirect to auth
                         ▼
                    ┌──────────┐
                    │ Auth Svr │ ──► 2. User logs in
                    │ (OAuth)  │ ──► 3. Issue token
                    └────┬─────┘
                         │ 4. Token
                         ▼
                    ┌──────────┐
                    │  Client  │ ──► 5. API call + token
                    └──────────┘
```

| Flow | Best for |
|------|----------|
| Authorization Code | Web apps (server-side) |
| Authorization Code + PKCE | SPAs, mobile apps |
| Client Credentials | Service-to-service |
| Resource Owner Password | Legacy (deprecated) |
| Device Code | IoT, TVs, consoles |

**Deep dive:** [Learn OAuth 2.0 and OIDC in a Single Post](https://pyshine.com/Learn-OAuth-2-OIDC-in-One-Post-Complete-Tutorial-Flows-Tokens-PKCE-Security-Quick-Start/)

## Common System Design Interview Questions

| Question | Key Concepts |
|----------|-------------|
| Design URL shortener (bit.ly) | Base62 encoding, hash collision, cache, CDN |
| Design Twitter/X | Fan-out, timeline, sharding, cache, queue |
| Design YouTube | CDN, transcoding, object storage, metadata DB |
| Design Instagram | Object storage, CDN, cache, feed generation |
| Design WhatsApp | WebSocket, message queue, push notifications |
| Design Uber | Geo-indexing (Geohash/Quadtree), real-time tracking |
| Design Netflix | CDN, microservices, cache, chaos engineering |
| Design Rate Limiter | Token bucket, Redis, distributed coordination |
| Design Web Crawler | BFS, URL dedup, politeness, distributed queue |
| Design Chat System | WebSocket, message ordering, presence, push |

## Quick Reference Tables

### Latency Numbers Every Programmer Should Know

| Operation | Time |
|-----------|------|
| L1 cache reference | 0.5 ns |
| Branch mispredict | 5 ns |
| L2 cache reference | 7 ns |
| Mutex lock/unlock | 25 ns |
| Main memory reference | 100 ns |
| Compress 1KB with Zippy | 3,000 ns |
| Send 1KB over 1 Gbps network | 10,000 ns |
| Read 4KB randomly from SSD | 150,000 ns |
| Read 1MB sequentially from memory | 250,000 ns |
| Round trip within datacenter | 500,000 ns |
| Read 1MB sequentially from SSD | 1,000,000 ns |
| HDD seek | 10,000,000 ns |
| Read 1MB sequentially from HDD | 30,000,000 ns |
| Send packet CA→Netherlands→CA | 150,000,000 ns |

### Throughput Numbers

| Resource | Throughput |
|----------|-----------|
| HDD sequential read | 100-200 MB/s |
| SSD sequential read | 200-500 MB/s |
| 1 Gbps network | ~100 MB/s |
| 10 Gbps network | ~1 GB/s |
| Redis GET | 100K ops/sec |
| PostgreSQL simple query | 10K queries/sec |

## Deep Dive Tutorials

Want to go deeper on any topic? Read the complete single-post tutorials on **[PyShine](https://pyshine.com)**:

| Topic | Tutorial |
|-------|----------|
| Nginx (Reverse Proxy, LB, TLS) | [Learn Nginx in a Single Post](https://pyshine.com/Learn-Nginx-in-One-Post-Complete-Tutorial-Reverse-Proxy-TLS-Load-Balancing-Quick-Start/) |
| WebSocket (Real-time) | [Learn WebSocket in a Single Post](https://pyshine.com/Learn-WebSocket-in-One-Post-Complete-Tutorial-Handshake-Frames-Scaling-Quick-Start/) |
| OAuth 2.0 (Auth) | [Learn OAuth 2.0 in a Single Post](https://pyshine.com/Learn-OAuth-2-OIDC-in-One-Post-Complete-Tutorial-Flows-Tokens-PKCE-Security-Quick-Start/) |
| RabbitMQ (Message Queue) | [Learn RabbitMQ in a Single Post](https://pyshine.com/Learn-RabbitMQ-in-One-Post-Complete-Tutorial-Exchanges-Queues-Reliability-Quick-Start/) |
| Redis (Cache) | [Learn Redis in a Single Post](https://pyshine.com/Learn-Redis-in-One-Post-Complete-Tutorial-Data-Structures-Caching-Persistence-Quick-Start/) |
| PostgreSQL (Database) | [Learn PostgreSQL in a Single Post](https://pyshine.com/Learn-PostgreSQL-in-One-Post-Complete-Tutorial-Indexes-MVCC-Performance-Quick-Start/) |
| Docker (Containers) | [Learn Docker in a Single Post](https://pyshine.com/Learn-Docker-in-One-Post-Complete-Tutorial-Dockerfile-Volumes-Compose-Quick-Start/) |
| Kubernetes (Orchestration) | [Learn Kubernetes in a Single Post](https://pyshine.com/Learn-Kubernetes-in-One-Post-Complete-Tutorial-Pods-Deployments-Services-Production-Quick-Start/) |
| GraphQL (API) | [Learn GraphQL in a Single Post](https://pyshine.com/Learn-GraphQL-in-One-Post-Complete-Tutorial-Schema-Queries-Mutations-Resolvers-Apollo-Quick-Start/) |
| gRPC (API) | [Learn gRPC in a Single Post](https://pyshine.com/Learn-gRPC-Protobuf-in-One-Post-Complete-Tutorial-Proto-Streaming-Interceptors-Quick-Start/) |
| Next.js (Frontend) | [Learn Next.js App Router in a Single Post](https://pyshine.com/Learn-Next-js-App-Router-in-One-Post-Complete-Tutorial-Server-Components-Caching-Server-Actions-Quick-Start/) |
| Computer Architecture | [Learn Computer Architecture in a Single Post](https://pyshine.com/Learn-Computer-Architecture-in-One-Post-Complete-Tutorial-Pipeline-Memory-Cache-Multicore-Quick-Start/) |
| Operating Systems | [Learn Operating Systems in a Single Post](https://pyshine.com/Learn-Operating-Systems-in-One-Post-Complete-Tutorial-Processes-Memory-Threads-Quick-Start/) |
| Networking | [Learn Networking in a Single Post](https://pyshine.com/Learn-Computer-Networking-in-One-Post-Complete-Tutorial-OSI-TCP-UDP-HTTP-Quick-Start/) |
| Probability & Statistics for ML | [Learn Probability and Statistics for ML in a Single Post](https://pyshine.com/Learn-Probability-and-Statistics-for-ML-in-One-Post-Complete-Tutorial-Distributions-Bayes-Inference-Quick-Start/) |
| Linear Algebra | [Learn Linear Algebra in a Single Post](https://pyshine.com/Learn-Linear-Algebra-for-ML-in-One-Post-Complete-Tutorial-Vectors-Matrices-SVD-Eigen-Quick-Start/) |

## Contributing

PRs welcome! If you have a system design tip, diagram, or interview question to add:

1. Fork this repo
2. Add your content (keep it concise -- cheatsheet style)
3. Submit a pull request

## License

[CC0 1.0 (Public Domain)](LICENSE)

## About

Maintained by **[PyShine](https://pyshine.com)** -- Free Python tutorials, AI guides, and coding projects.

- Website: [https://pyshine.com](https://pyshine.com)
- GitHub: [pyshine-labs](https://github.com/pyshine-labs)

---

**Found this useful?** Star this repo and share it with anyone preparing for system design interviews!

**Want complete tutorials?** Each topic above links to a full single-post tutorial on [pyshine.com](https://pyshine.com) -- no signup required.
