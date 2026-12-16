# System Design Master Curriculum & Cheat Sheet (Beginner to Advanced)

______________________________________________________________________

## Phase 1: Foundations & Design Methodology (Beginner)

### Module 1: System Design Fundamentals & Architectural Thinking

- **Functional vs. Non-Functional Requirements:**
  - Functional requirements (what the system does—core features and APIs).
  - Non-functional requirements (how well it does it—latency, availability, consistency, durability, scalability).
  - Identifying system constraints, assumptions, and traffic patterns.
- **Capacity Estimation & Back-of-the-Envelope Calculations:**
  - QPS (Queries Per Second) and Peak QPS estimation (2x–5x spikes).
  - Storage estimation (daily/5-year growth, metadata vs. media payloads).
  - Bandwidth estimation (ingress vs. egress network throughput).
  - Memory estimation (cache working set sizing, 80/20 rule).
  - Read/write ratio estimation (e.g., 100:1 read-heavy vs. 1:1 write-heavy).
- **Architecture Styles:**
  - Monolithic architecture.
  - Modular monolith.
  - Microservices architecture.
  - Service-Oriented Architecture (SOA).
  - Event-driven architecture.
  - Serverless architecture (FaaS / BaaS).
  - Cell-based architecture.
- **Architectural Trade-offs:**
  - Complexity vs. scalability.
  - Consistency vs. availability.
  - Cost vs. performance.
  - Build vs. buy.
  - Flexibility vs. operational simplicity.
- **System Design Diagrams:**
  - High-level architecture diagrams.
  - Component diagrams.
  - Data flow diagrams.
  - Sequence diagrams.
  - Deployment and infrastructure diagrams.
- **Evolutionary Architecture:**
  - Designing for future growth without premature optimization.
  - Identifying architectural bottlenecks and incremental migration strategies (Strangler Fig pattern).

### Module 2: Core Distributed Systems Principles

- **Latency vs. Throughput:** Response time vs. capacity (requests/sec), tail latency (p95, p99, p99.9), and Little's Law ($L = \\lambda W$).
- **Availability & Reliability:** SLA/SLO/SLI, the "Nines" of availability (99.9% vs. 99.999%), MTBF (Mean Time Between Failures), and MTTR (Mean Time to Recovery).
- **CAP & PACELC Theorems:** Consistency, Availability, Partition Tolerance; trade-offs during network partitions vs. normal operation (Latency vs. Consistency).
- **Consistency Models:** Strong Consistency (Linearizability), Sequential Consistency, Causal Consistency, and Eventual Consistency (Read-your-writes, Monotonic reads).
- **Idempotency & Statelessness:** Designing safe retries via idempotency keys and keeping compute tiers stateless.

### Module 3: Networking & Communication Protocols

- **OSI Model in Practice:** Layer 4 (Transport: TCP/UDP) vs. Layer 7 (Application: HTTP/gRPC) and where infrastructure components sit.
- **Transport Layer:** TCP (3-way handshake, congestion control, head-of-line blocking) vs. UDP (low overhead, custom reliability).
- **DNS, Anycast & CDNs:** DNS resolution flow, GeoDNS, BGP Anycast routing, and Edge Caching (Push vs. Pull CDNs).
- **Application Protocols & When to Choose Each:**
  - **HTTP/1.1 vs. HTTP/2 vs. HTTP/3 (QUIC):** Multiplexing, header compression, eliminating TCP head-of-line blocking.
  - **REST vs. gRPC vs. GraphQL:** Payload formats (JSON vs. Protobuf), schema contracts, and query flexibility.
  - **Real-Time Communication:** Short Polling vs. Long Polling vs. Server-Sent Events (SSE) vs. WebSockets vs. WebRTC.
- **Security at the Wire:** TLS 1.3 handshake, session resumption, and certificate termination.

______________________________________________________________________

## Phase 2: Edge Traffic, Security & Acceleration (Intermediate)

### Module 4: Load Balancing & High Availability

- **High Availability Topologies:**
  - **Active-Passive (Failover):** Hot/Warm/Cold standby, Floating/Virtual IPs (VIPs), Keepalived/VRRP.
  - **Active-Active:** Horizontal traffic distribution, session affinity (sticky sessions) vs. externalized session state.
- **L4 vs. L7 Load Balancers:** Packet-level NAT/DSR (Direct Server Return) vs. application-aware routing (headers, cookies, URL paths).
- **Routing Algorithms:** Round Robin, Weighted Round Robin, Least Connections, Least Response Time, IP Hash, and Consistent Hashing.
- **Health Checks & Failure Handling:** Active vs. Passive health checks, graceful degradation, connection draining, and preventing Split-Brain scenarios (fencing/quorum).
- **Recommendations & Anti-Patterns:** Avoiding single load balancer bottlenecks (DNS round-robin + L4 + L7 tiers).

### Module 5: API Gateways, Rate Limiting & Security Architecture

- **Edge Roles:** Reverse Proxy vs. API Gateway vs. Backend-for-Frontend (BFF).
- **Rate Limiting & Throttling:**
  - **Algorithms:** Token Bucket, Leaky Bucket, Fixed Window Counter, Sliding Window Log, Sliding Window Counter.
  - **Distributed Rate Limiting:** Redis + Lua scripts, race conditions, and local rate-limit fallback.
- **Security Principles:** Defense in depth, Zero-trust architecture, Least privilege, Security boundaries, Threat modeling, and Attack surface reduction.
- **Identity & Access Architecture:**
  - Authentication vs. Authorization.
  - OAuth2 / OIDC flows, stateless JWT verification at the gateway, and internal token propagation.
  - Access models: RBAC, ABAC, Policy-based access control (OPA), and Service Identity.
- **Service Mesh & Wire Security:** Sidecar proxies (Envoy), mutual TLS (mTLS), and dynamic traffic shifting.
- **Data & Application Security:**
  - Encryption at rest, encryption in transit, Key Management (KMS), and Secrets Management.
  - Data classification, PII handling, and data masking.
  - WAF, DDoS protection, API abuse prevention, and request validation boundaries.
- **Privacy Architecture:** Data minimization, consent management, data retention, right to deletion (GDPR/CCPA), data residency, and privacy by design.

### Module 6: Multi-Tier Caching Architectures

- **Multi-Tier Caching Layers:** Browser/Client Cache $\\rightarrow$ CDN $\\rightarrow$ Reverse Proxy (Varnish/Nginx) $\\rightarrow$ Distributed Cache $\\rightarrow$ Local In-Memory Cache (L1/L2 hybrid).
- **In-Memory Engines:** Redis (single-threaded event loop + I/O threads) vs. DragonflyDB (shared-nothing multi-threaded architecture) vs. Memcached.
- **Caching Strategies (Read & Write Patterns):**
  - **Read:** Cache-Aside (Lazy Loading) vs. Read-Through.
  - **Write:** Write-Through vs. Write-Behind (Write-Back) vs. Write-Around.
- **Eviction & Expiration Policies:** TTLs, LRU (Least Recently Used), LFU (Least Frequently Used), and W-TinyLFU.
- **Failure Modes & Mitigations:**
  - **Cache Stampede (Thundering Herd):** Mutex locks, probabilistic early expiration, request coalescing.
  - **Cache Penetration:** Bloom Filters, caching null/empty values.
  - **Cache Avalanche:** Jittered TTLs, circuit breakers, multi-cluster failover.

______________________________________________________________________

## Phase 3: Data Modeling, Storage & Scaling (Intermediate to Advanced)

### Module 7: Data Modeling, Domain-Driven Design (DDD) & Data Ownership

- **Data Modeling Fundamentals:**
  - Conceptual, logical, and physical data models.
  - Entity relationships (1:1, 1:N, M:N).
  - Normalization (1NF, 2NF, 3NF, BCNF) vs. Denormalization trade-offs.
- **Relational vs. NoSQL Data Modeling:**
  - Entity-oriented vs. access-pattern-oriented modeling.
  - Embedding vs. referencing and aggregate-oriented data modeling.
- **Domain-Driven Design (DDD):**
  - Entities, Value Objects, Aggregates, and Aggregate Roots.
  - Repositories, Bounded Contexts, Ubiquitous Language, and Context Mapping.
- **Data Ownership in Microservices:**
  - Database-per-service pattern vs. Shared database anti-pattern.
  - Service-level data ownership and controlled data duplication across services.
- **Data Lifecycle Management:** Data retention policies, archival strategies, TTL/expiration, GDPR-style erasure, and historical data management.

### Module 8: Storage Engines & Specialized Data Systems

- **Storage Engine Internals:** B+ Trees (read-optimized, in-place updates, PostgreSQL/InnoDB) vs. LSM-Trees (write-optimized, sequential append, SSTables, Compaction, Cassandra/RocksDB).
- **Specialized Storage Choices:**
  - **Object Storage (S3/GCS):** Blob storage, multipart uploads, presigned URLs.
  - **Search Engines (Elasticsearch/OpenSearch):** Inverted indexes, tokenization, relevance scoring.
  - **Columnar / OLAP Stores (ClickHouse/BigQuery):** Column compression, vectorized execution for analytics.
  - **Time-Series & Vector Databases:** Downsampling, HNSW indexing for embeddings/AI retrieval.

### Module 9: Database Vertical Scaling & Replication

- **Vertical Scaling & Optimization:** CPU, RAM (working set in memory), Disk IOPS/throughput, connection pooling (PgBouncer / ProxySQL), and read/write query tuning.
- **Load Balancing Database Traffic:** Read/Write splitting via smart drivers, ProxySQL/Pgpool, and handling replica lag.
- **Replication Topologies & Write Permissions:**
  - **Single-Leader (Primary-Replica):** Only the primary accepts writes; replicas serve reads.
  - **Multi-Leader (Active-Active):** Multiple nodes accept writes; conflict resolution strategies (Last-Write-Wins, CRDTs, custom merge logic).
  - **Leaderless (Dynamo-style):** Quorum reads/writes ($R + W > N$), read repair, and hinted handoff.
- **Data Sync Mechanisms:** Synchronous vs. Semi-Synchronous vs. Asynchronous replication; WAL (Write-Ahead Log) / Binlog shipping (Statement, Row, and Logical replication).
- **Failure Scenarios & Failover:** Primary crash detection, automated leader election, split-brain prevention (STONITH/fencing), and handling stale replicas.
- **Recommendations:** When to stop scaling vertically and move to replication or partitioning.

### Module 10: Database Sharding & Partitioning

- **Partitioning Fundamentals:** Vertical Partitioning (splitting columns/tables) vs. Horizontal Partitioning (Sharding rows across nodes).
- **Sharding Strategies:**
  - **Range-Based Sharding:** Simple range queries, prone to sequential hotspots.
  - **Hash-Based Sharding (`hash(key) % N`):** Even distribution, painful resharding.
  - **Consistent Hashing:** Virtual nodes (vnodes) to minimize data movement during scaling.
  - **Directory / Lookup-Based Sharding:** Dedicated lookup service for dynamic placement.
- **Choosing a Shard Key:** High cardinality, even frequency distribution, and query alignment.
- **Advanced Sharding Challenges & Solutions:**
  - **Hotspots / Celebrity Problem:** Salting keys, dedicated shards for hot tenants.
  - **Cross-Shard Queries & Joins:** Scatter-gather pattern, application-side joins, denormalization, and global secondary indexes.
  - **Distributed Transactions:** Two-Phase Commit (2PC) vs. eventual consistency.
- **Zero-Downtime Resharding:** Dual-writes, shadow reads, historical backfill, and cutover verification.

______________________________________________________________________

## Phase 4: Microservices & Event-Driven Systems (Advanced)

### Module 11: Service-to-Service Communication & Resilience

- **Communication Patterns & When Each Succeeds/Fails:**
  - **Synchronous:** REST, gRPC, GraphQL Federation (low latency queries vs. temporal coupling/cascading failures).
  - **Asynchronous:** Point-to-Point Task Queues (RabbitMQ) vs. Pub/Sub Event Streaming (Kafka).
- **Cross-Service Data Consistency Patterns:**
  - **API Composition:** Query-time aggregation via BFF/Gateway.
  - **Event-Carried State Transfer (CQRS):** Local read-replica projections via events.
  - **Transactional Outbox & CDC (Debezium):** Solving the dual-write problem atomically.
  - **Saga Pattern:** Choreography (event-driven) vs. Orchestration (state machine) with compensating transactions.
- **Handling Failures & Resilience Patterns:**
  - **Timeouts, Retries, Exponential Backoff + Jitter:** Preventing retry storms.
  - **Circuit Breaker:** Closed, Open, Half-Open states to fail fast.
  - **Bulkhead Isolation:** Thread/connection pool isolation so one slow dependency doesn't exhaust all resources.
  - **Dead Letter Queues (DLQs) & Poison Pill Handling:** Isolating unprocessable messages for inspection/replay.
- **Recommendations:** Avoiding the "Distributed Monolith" trap and designing backward-compatible schemas (Protobuf/Avro Schema Registry).

### Module 12: Advanced Messaging, Event Sourcing & Stream Processing

- **Messaging Semantics:** At-most-once delivery, At-least-once delivery, Exactly-once processing semantics, duplicate message handling (idempotent consumers), and message ordering guarantees.
- **Event Architecture:** Domain events vs. Integration events, Event notification, Event-carried state transfer, and Event sourcing.
- **Event Sourcing Architecture:** Append-only Event Store, aggregate event streams, snapshots, event replay, projection rebuilding, and schema evolution/upcasting.
- **Stream Processing:** Event time vs. processing time, windowing (tumbling, sliding, session windows), watermarks, late-arriving events, and stateful stream processing (Flink / Kafka Streams).
- **Messaging Topologies:** Competing consumers, Fan-out, Work queues, Request-reply messaging, Delayed messages, and Priority queues.
- **Backpressure & Flow Control:** Consumer lag monitoring, producer throttling, load shedding, queue buildup, and admission control.

### Module 13: Distributed Coordination, Consensus & Clocks

- **Distributed Coordination:** Leader election, distributed locks, distributed leases, heartbeats, membership protocols (Gossip / SWIM), and failure detectors (ZooKeeper / etcd).
- **Consensus Algorithms:** Raft, Paxos, Multi-Paxos, and Quorum-based consensus.
- **Coordination Challenges:** Split-brain scenarios, Fencing tokens, Clock synchronization (NTP, TrueTime), Logical clocks, Lamport timestamps, and Vector clocks.
- **Ordering Guarantees:** Total ordering, Partial ordering, Causal ordering, FIFO ordering, and Per-partition ordering.
- **Distributed Transaction & Concurrency Concepts:** Atomicity across distributed resources, Isolation levels (Read Uncommitted $\\rightarrow$ Serializable), Optimistic vs. Pessimistic concurrency control, MVCC, and Distributed commit protocols (2PC / 3PC).

______________________________________________________________________

## Phase 5: Global Scale & Specialized Domains (Advanced)

### Module 14: Multi-Region, Cell-Based & Disaster Recovery Architecture

- **Cell-Based Architecture:** Isolating users or tenants into independent cells, cell routing layers, cell failure containment, and eliminating global blast radius.
- **Multi-Region & Bulk Data Distribution:**
  - Active-active regions vs. Active-passive regions.
  - Cross-region replication, regional data ownership, data locality, global read replicas, and global consistency trade-offs.
  - Compliance and data residency enforcement.
- **Disaster Recovery Architecture:** RPO (Recovery Point Objective), RTO (Recovery Time Objective), Backup vs. live replication, cross-region failover, and automated disaster recovery drills.
- **Workload & Tenant Isolation:** Noisy neighbor problem, multi-tenant isolation models (pool vs. bridge vs. silo), resource quotas, and dedicated vs. shared infrastructure.
- **Large-Scale Data Patterns:** Fan-out and fan-in, Scatter-gather, Materialized views, Precomputation, and Write aggregation.

### Module 15: Search, Discovery, Recommendations & Geospatial Systems

- **Search Architecture:** Search indexing pipelines (CDC $\\rightarrow$ Kafka $\\rightarrow$ Elasticsearch), index freshness, full-text search, faceted search, autocomplete (Trie / edge n-grams), fuzzy search, and search ranking (BM25 / learning-to-rank).
- **Discovery & Feed Systems:** Feed generation, Fan-out-on-write (push) vs. Fan-out-on-read (pull), Hybrid feed architectures (celebrity handling), trending content, and real-time popularity tracking (Count-Min Sketch).
- **Recommendation Architecture:** Collaborative filtering, content-based recommendations, two-stage retrieval (Candidate Generation $\\rightarrow$ Ranking & Reranking), and real-time personalization.
- **Geospatial Architecture:** Geohashing, Quadtrees, Google S2 / Uber H3 hexagonal indexing, spatial indexing (R-Trees / PostGIS), proximity searches, and real-time location-based matching.

______________________________________________________________________

## Phase 6: Production Operations & Engineering Trade-offs (Staff / Principal Level)

### Module 16: Observability & Deployment Architecture

- **The Three Pillars of Observability:**
  - **Metrics:** RED method (Rate, Errors, Duration) and USE method (Utilization, Saturation, Errors).
  - **Structured Logging:** Correlation IDs across service boundaries and centralized log aggregation.
  - **Distributed Tracing:** OpenTelemetry, W3C trace context propagation, spans, sampling strategies, and bottleneck waterfall analysis.
- **Safe Deployment Architectures:** Rolling updates, Blue-Green deployments, Canary releases, Shadow traffic mirroring, and Feature Flags.
- **Chaos Engineering & Load Testing:** Fault injection, stress/soak/spike testing, and capacity validation.

### Module 17: Reliability Engineering & Capacity Management

- **Reliability Mathematics:** Error budgets, composite availability calculations (series vs. parallel dependencies), failure probability, fault tolerance, redundancy models ($N+1$, $2N$), and correlated failures.
- **Failure Domain Design:** Process-level isolation, host-level isolation, Availability Zone (AZ) isolation, regional isolation, and blast radius reduction.
- **Graceful Degradation:** Critical vs. non-critical functionality tiers, feature shedding, read-only modes, fallback responses, and stale data serving.
- **Capacity Management:** Headroom planning, autoscaling limitations (cold starts, DB connection spikes), burst capacity, resource saturation, and queue-based load leveling.
- **Operational Architecture:** Backup architecture, automated restore validation, business continuity planning, and dependency failure analysis.

### Module 18: Cloud Architecture, FinOps & Architecture Decision Records (ADRs)

- **Cloud Architecture Models:** IaaS vs. PaaS vs. SaaS, Public vs. Private vs. Hybrid cloud, Multi-cloud architecture, Cloud-native architecture, and Serverless vs. Container-based (Kubernetes) trade-offs.
- **Infrastructure Placement:** Availability zones, Regions, Edge computing, Data locality, and Compute placement.
- **Cost Architecture (FinOps):** Compute cost, Storage cost, Network egress cost, Cross-AZ / Cross-region transfer cost, Database licensing/IOPS cost, and Cache memory cost.
- **Cost Optimization Patterns:** Right-sizing, Reserved capacity / Savings Plans, Spot/preemptible workloads, Tiered storage (Hot $\\rightarrow$ Warm $\\rightarrow$ Cold/Glacier), Data lifecycle policies, and Compute vs. storage trade-offs.
- **Architecture Decision Records (ADRs):** Documenting architectural context, recording evaluated alternatives, capturing trade-offs and consequences, and revisiting decisions as requirements evolve.

### Module 19: End-to-End Tech Stack Selection & Case Studies

- **Workload Profiling:** I/O-bound vs. CPU-bound, Read-heavy vs. Write-heavy, Latency-sensitive vs. Throughput-heavy, ACID vs. BASE.
- **Backend Runtime & Framework Selection:**
  - **Python (FastAPI):** High velocity, async I/O, AI/ML ecosystem; GIL considerations for CPU-bound tasks.
  - **Go:** High concurrency (goroutines), low memory footprint, fast startup—ideal for gateways, proxies, and high-throughput microservices.
  - **Java / Kotlin (Spring Boot) or C#:** Mature enterprise ecosystems, JVM JIT performance for heavy business logic.
  - **Node.js / TypeScript:** Event-driven I/O, BFF layers, full-stack type sharing.
- **Database Selection Matrix:** PostgreSQL (default relational/JSONB workhorse), MongoDB (flexible document schemas), Cassandra/ScyllaDB (massive write scale/time-series), ClickHouse (real-time analytics).
- **Cache & Broker Selection Matrix:** Redis vs. DragonflyDB (single-node vertical throughput vs. distributed cluster); RabbitMQ (complex routing/task queues) vs. Kafka (high-throughput durable event log/replay).
- **End-to-End Architectural Case Studies:** Applying the entire 19-module framework from scratch (e.g., Global E-Commerce Platform, Ride-Sharing Dispatch Engine, Real-Time Messaging System, and Social Media News Feed).
