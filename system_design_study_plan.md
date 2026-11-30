# System Design Study Plan — 100 Days (14 Weeks)

A structured plan for mastering System Design fundamentals, patterns, and real-world architectures.

---

## Key Topics

| Category | Topics |
|---|---|
| **Fundamentals** | Scalability, Latency vs Throughput, CAP Theorem, PACELC, Consistency Models, Networking Basics (DNS, TCP/UDP, HTTP/2, HTTP/3, gRPC, WebSockets) |
| **Data** | SQL vs NoSQL, Sharding, Replication, Partitioning, ACID vs BASE, LSM Trees, B-Trees, Data Lakes, Change Data Capture (CDC), Event Sourcing, CQRS |
| **Compute & Infrastructure** | Load Balancing, Reverse Proxy, CDNs, Auto-Scaling, Containers & Orchestration (K8s), Serverless, Edge Computing, Service Mesh |
| **Communication** | REST, GraphQL, gRPC, Message Queues, Pub/Sub, Event-Driven Architecture, Kafka, Webhooks, Server-Sent Events |
| **Reliability** | Redundancy, Failover, Circuit Breaker, Rate Limiting, Backpressure, Bulkhead, Retry with Exponential Backoff, Chaos Engineering |
| **Modern Patterns** | Microservices, Saga Pattern, Sidecar/Ambassador, Strangler Fig, Cell-Based Architecture, Multi-Tenancy, Feature Flags, Blue-Green & Canary Deployments |
| **Observability** | Distributed Tracing, Logging, Metrics, Alerting, SLOs/SLIs/SLAs, OpenTelemetry |

---

## Resources

### Books

| Book | Link |
|---|---|
| Designing Data-Intensive Applications (Martin Kleppmann) | [O'Reilly](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/) |
| System Design Interview Vol. 1 (Alex Xu) | [bytebytego.com](https://bytebytego.com/) |
| System Design Interview Vol. 2 (Alex Xu) | [bytebytego.com](https://bytebytego.com/) |
| Building Microservices, 2nd Ed (Sam Newman) | [O'Reilly](https://www.oreilly.com/library/view/building-microservices-2nd/9781492034018/) |
| Understanding Distributed Systems (Roberto Vitillo) | [understandingdistributed.systems](https://understandingdistributed.systems/) |
| Software Architecture: The Hard Parts (Neal Ford et al.) | [O'Reilly](https://www.oreilly.com/library/view/software-architecture-the/9781492086888/) |

### Courses & Platforms

| Course | Platform | Link |
|---|---|---|
| Grokking the System Design Interview | DesignGurus | [Link](https://www.designgurus.io/course/grokking-the-system-design-interview) |
| Grokking the Advanced System Design Interview | DesignGurus | [Link](https://www.designgurus.io/course/grokking-the-advanced-system-design-interview) |
| System Design for Beginners (Gaurav Sen) | Udemy | [Link](https://www.udemy.com/course/system-design-for-beginners/) |
| ByteByteGo — System Design Newsletter & Course | ByteByteGo | [Link](https://bytebytego.com/) |
| MIT 6.824: Distributed Systems | MIT OCW | [Link](https://pdos.csail.mit.edu/6.824/) |

### YouTube Channels

| Channel | Focus | Link |
|---|---|---|
| System Design Interview (Alex Xu) | End-to-end system walkthroughs | [YouTube](https://www.youtube.com/@SystemDesignInterview) |
| Gaurav Sen | Core concepts & trade-offs | [YouTube](https://www.youtube.com/@gaborsen) |
| Hussein Nasser | Networking, databases, protocols | [YouTube](https://www.youtube.com/@haborsen) |
| ByteByteGo | Animated system design breakdowns | [YouTube](https://www.youtube.com/@ByteByteGo) |
| CodeKarle | Practical design walkthroughs | [YouTube](https://www.youtube.com/@codekarle) |
| Jordan Has No Life | Distributed systems deep dives | [YouTube](https://www.youtube.com/@jordanhasnolife5163) |

### Blogs & References

| Resource | Link |
|---|---|
| System Design Primer (Donne Martin) | [GitHub](https://github.com/donnemartin/system-design-primer) |
| High Scalability Blog | [highscalability.com](http://highscalability.com/) |
| Martin Fowler's Architecture Blog | [martinfowler.com](https://martinfowler.com/architecture/) |
| AWS Architecture Center | [aws.amazon.com/architecture](https://aws.amazon.com/architecture/) |
| Google SRE Book | [sre.google/sre-book](https://sre.google/sre-book/table-of-contents/) |
| Microsoft Azure Architecture Center | [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/architecture/) |
| The Twelve-Factor App | [12factor.net](https://12factor.net/) |

---

## Weekly Plan

### Week 1 — Fundamentals: Scalability & Networking

> **Goal:** Build a strong mental model of how systems scale and how the internet works under the hood.

| | Details |
|---|---|
| **Theory** | Horizontal vs Vertical Scaling · Load Balancing (Round Robin, Least Connections, Consistent Hashing) · DNS resolution · TCP/UDP · HTTP/1.1 vs HTTP/2 vs HTTP/3 (QUIC) · TLS handshake |
| **Study** | DDIA Ch. 1 (Reliable, Scalable, Maintainable) · System Design Primer (Scalability section) · ByteByteGo: Scaling overview |
| **Practice** | Estimate capacity for a URL shortener (QPS, storage, bandwidth) · Sketch a single-server → multi-server evolution diagram |
| **Focus** | Back-of-the-envelope estimation and understanding latency numbers every engineer should know |
| **Resources** | [DDIA](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/) · [System Design Primer](https://github.com/donnemartin/system-design-primer) · [ByteByteGo](https://bytebytego.com/) |

---

### Week 2 — APIs & Communication Patterns

> **Goal:** Understand how services talk to each other — synchronous and asynchronous.

| | Details |
|---|---|
| **Theory** | REST (Richardson Maturity Model) · GraphQL (query, mutation, subscription) · gRPC & Protocol Buffers · WebSockets vs SSE vs Long Polling · API Versioning · API Gateway pattern · Rate Limiting (Token Bucket, Leaky Bucket, Sliding Window) |
| **Study** | DDIA Ch. 4 (Encoding and Evolution) · Grokking SDI: API Gateway · ByteByteGo: API design |
| **Practice** | Design an API gateway for a multi-service app · Compare REST vs gRPC vs GraphQL for a social media feed |
| **Focus** | Choosing the right communication protocol for the use case |
| **Resources** | [Grokking SDI](https://www.designgurus.io/course/grokking-the-system-design-interview) · [ByteByteGo](https://bytebytego.com/) |

---

### Week 3 — Databases: SQL, NoSQL & Data Modeling

> **Goal:** Master when to use relational vs non-relational databases and how to model data.

| | Details |
|---|---|
| **Theory** | Relational (PostgreSQL, MySQL) vs Document (MongoDB) vs Wide-Column (Cassandra) vs Key-Value (Redis, DynamoDB) vs Graph (Neo4j) · Normalization vs Denormalization · ACID vs BASE · Indexing (B-Tree, LSM Tree, Bloom Filters) · Connection pooling |
| **Study** | DDIA Ch. 2–3 (Data Models, Storage & Retrieval) · Grokking SDI: SQL vs NoSQL · ByteByteGo: Database comparisons |
| **Practice** | Model a schema for an e-commerce platform in both SQL and NoSQL · Explain trade-offs for each |
| **Focus** | Matching database type to access patterns and consistency requirements |
| **Resources** | [DDIA](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/) · [Grokking SDI](https://www.designgurus.io/course/grokking-the-system-design-interview) |

---

### Week 4 — Data Partitioning, Replication & Consistency

> **Goal:** Understand how data is distributed and kept consistent across nodes.

| | Details |
|---|---|
| **Theory** | Sharding strategies (Range, Hash, Directory-based) · Replication (Single-Leader, Multi-Leader, Leaderless) · Consistency models (Strong, Eventual, Causal, Read-your-writes) · CAP Theorem · PACELC · Consensus protocols (Paxos, Raft) · Vector Clocks · Conflict resolution (LWW, CRDTs) |
| **Study** | DDIA Ch. 5–7 (Replication, Partitioning, Transactions) · MIT 6.824 Raft lecture · ByteByteGo: Consistency patterns |
| **Practice** | Design a replication strategy for a global chat app · Explain how DynamoDB handles eventual consistency |
| **Focus** | Trade-offs between consistency, availability, and partition tolerance in real systems |
| **Resources** | [DDIA](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/) · [MIT 6.824](https://pdos.csail.mit.edu/6.824/) · [ByteByteGo](https://bytebytego.com/) |

---

### Week 5 — Caching & CDNs

> **Goal:** Learn caching strategies at every layer — application, database, CDN, and client.

| | Details |
|---|---|
| **Theory** | Cache-Aside, Read-Through, Write-Through, Write-Behind, Write-Around · Cache Eviction (LRU, LFU, TTL) · Redis & Memcached · CDN (Pull vs Push, Edge caching) · Cache Invalidation problem · Thundering Herd · Cache Stampede prevention · Distributed caching with Consistent Hashing |
| **Study** | DDIA Ch. 5 (Caching references) · Grokking SDI: Caching · System Design Primer: Cache section · ByteByteGo: CDN deep dive |
| **Practice** | Add a caching layer to a URL shortener design · Design a CDN strategy for a video streaming service |
| **Focus** | Cache invalidation trade-offs and knowing when NOT to cache |
| **Resources** | [System Design Primer](https://github.com/donnemartin/system-design-primer) · [Grokking SDI](https://www.designgurus.io/course/grokking-the-system-design-interview) · [AWS Architecture](https://aws.amazon.com/architecture/) |

---

### Week 6 — Message Queues & Event-Driven Architecture

> **Goal:** Master asynchronous processing, decoupling, and event streaming.

| | Details |
|---|---|
| **Theory** | Message Queues (RabbitMQ, SQS) vs Event Streaming (Kafka, Pulsar) · Pub/Sub pattern · Fan-out · Exactly-once vs At-least-once vs At-most-once delivery · Dead Letter Queues · Backpressure · Event Sourcing · Change Data Capture (CDC with Debezium) · CQRS pattern |
| **Study** | DDIA Ch. 11 (Stream Processing) · Building Microservices Ch. 4 (Integration) · ByteByteGo: Kafka deep dive |
| **Practice** | Design a notification system using event-driven architecture · Compare Kafka vs RabbitMQ for an order processing pipeline |
| **Focus** | Understanding when to use queues vs streams and delivery guarantees |
| **Resources** | [DDIA](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/) · [Building Microservices](https://www.oreilly.com/library/view/building-microservices-2nd/9781492034018/) · [ByteByteGo](https://bytebytego.com/) |

---

### Week 7 — Microservices, Service Mesh & Decomposition

> **Goal:** Learn how to decompose monoliths and manage distributed service architectures.

| | Details |
|---|---|
| **Theory** | Monolith vs Microservices trade-offs · Domain-Driven Design (Bounded Contexts, Aggregates) · Strangler Fig migration pattern · Service Mesh (Istio, Linkerd) · Sidecar & Ambassador patterns · API Composition · Service Discovery (Consul, etcd) · Circuit Breaker (Hystrix pattern) · Saga pattern (Orchestration vs Choreography) |
| **Study** | Building Microservices Ch. 1–3, 6 · Software Architecture: The Hard Parts Ch. 1–4 · ByteByteGo: Microservices patterns |
| **Practice** | Decompose an e-commerce monolith into bounded contexts · Design a saga for a multi-step booking system |
| **Focus** | When microservices help vs when they add unnecessary complexity |
| **Resources** | [Building Microservices](https://www.oreilly.com/library/view/building-microservices-2nd/9781492034018/) · [Software Architecture: The Hard Parts](https://www.oreilly.com/library/view/software-architecture-the/9781492086888/) · [Martin Fowler](https://martinfowler.com/architecture/) |

---

### Week 8 — Reliability, Fault Tolerance & Resilience Patterns

> **Goal:** Design systems that survive failures gracefully.

| | Details |
|---|---|
| **Theory** | Redundancy & Failover (Active-Passive, Active-Active) · Circuit Breaker · Bulkhead · Retry with Exponential Backoff & Jitter · Timeout tuning · Health Checks · Graceful Degradation · Idempotency · Chaos Engineering (Principles, Netflix Simian Army) · Disaster Recovery (RPO, RTO) · Multi-region architectures |
| **Study** | Google SRE Book Ch. 1–4 (Embracing Risk, SLOs) · DDIA Ch. 8–9 (Distributed System Troubles, Consistency) · Understanding Distributed Systems Ch. 7–10 |
| **Practice** | Add fault tolerance to a payment service design · Create a chaos testing plan for a microservice |
| **Focus** | Designing for failure — every component will fail eventually |
| **Resources** | [Google SRE Book](https://sre.google/sre-book/table-of-contents/) · [DDIA](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/) · [Understanding Distributed Systems](https://understandingdistributed.systems/) |

---

### Week 9 — Observability, Monitoring & SRE

> **Goal:** Build systems you can understand, debug, and operate at scale.

| | Details |
|---|---|
| **Theory** | Three Pillars: Logs, Metrics, Traces · Distributed Tracing (Jaeger, Zipkin, OpenTelemetry) · Structured Logging · Metrics (Prometheus, Grafana) · SLOs, SLIs, SLAs & Error Budgets · Alerting strategies (Symptom-based vs Cause-based) · Dashboards · On-call best practices · Incident Management |
| **Study** | Google SRE Book Ch. 5–11 (Monitoring, Alerting, On-Call) · 12 Factor App (Logs) · ByteByteGo: Observability overview |
| **Practice** | Define SLOs for a payment API (latency p99, availability) · Design an alerting pipeline for a distributed system |
| **Focus** | You can't fix what you can't see — observability is not optional |
| **Resources** | [Google SRE Book](https://sre.google/sre-book/table-of-contents/) · [The Twelve-Factor App](https://12factor.net/) · [ByteByteGo](https://bytebytego.com/) |

---

### Week 10 — Storage, Blob Stores & Data Processing

> **Goal:** Understand large-scale storage systems and batch/stream processing.

| | Details |
|---|---|
| **Theory** | Object Storage (S3, GCS) · Block vs File vs Object storage · Data Lakes & Lakehouses (Delta Lake, Apache Iceberg) · Batch Processing (MapReduce, Spark) · Stream Processing (Kafka Streams, Flink, Spark Streaming) · Lambda vs Kappa Architecture · ETL vs ELT · Data Warehousing (BigQuery, Snowflake, Redshift) |
| **Study** | DDIA Ch. 10–11 (Batch & Stream Processing) · ByteByteGo: Data pipeline design · AWS Architecture: Data analytics |
| **Practice** | Design a data pipeline for real-time analytics on user clickstreams · Compare Lambda vs Kappa architecture for a recommendation engine |
| **Focus** | Choosing between batch and stream processing based on latency requirements |
| **Resources** | [DDIA](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/) · [ByteByteGo](https://bytebytego.com/) · [AWS Architecture](https://aws.amazon.com/architecture/) |

---

### Week 11 — Modern Patterns: Cell Architecture, Multi-Tenancy & Edge

> **Goal:** Study cutting-edge architecture patterns used at scale by top tech companies.

| | Details |
|---|---|
| **Theory** | Cell-Based Architecture (AWS, Slack) · Multi-Tenancy (Silo, Pool, Bridge models) · Edge Computing & Edge Functions (Cloudflare Workers, Deno Deploy) · Feature Flags & Progressive Rollouts · Blue-Green Deployment · Canary Deployment · A/B Testing infrastructure · GitOps (ArgoCD, Flux) · Platform Engineering & Internal Developer Platforms |
| **Study** | AWS Architecture: Cell-based patterns · Azure Architecture Center: Multi-tenancy · ByteByteGo: Deployment strategies |
| **Practice** | Design a multi-tenant SaaS platform with tenant isolation · Plan a canary deployment pipeline for a global service |
| **Focus** | These patterns solve problems you'll only see at significant scale — know when they're warranted |
| **Resources** | [AWS Architecture](https://aws.amazon.com/architecture/) · [Azure Architecture](https://learn.microsoft.com/en-us/azure/architecture/) · [ByteByteGo](https://bytebytego.com/) |

---

### Week 12 — Security, Auth & Infrastructure Patterns

> **Goal:** Design secure systems with proper authentication, authorization, and infrastructure.

| | Details |
|---|---|
| **Theory** | Authentication (OAuth 2.0, OpenID Connect, JWT, SAML) · Authorization (RBAC, ABAC, ReBAC) · Zero Trust Architecture · API Security (OWASP Top 10) · Encryption (at rest, in transit, E2E) · Secret Management (Vault, AWS Secrets Manager) · DDoS Mitigation · Containers & Kubernetes architecture · Infrastructure as Code (Terraform, Pulumi) · Service Accounts & Workload Identity |
| **Study** | Building Microservices Ch. 9 (Security) · OWASP guides · ByteByteGo: Auth deep dive · Google SRE Book (Security) |
| **Practice** | Design an auth system with SSO for a multi-service platform · Create a threat model for a payment processing service |
| **Focus** | Security is a cross-cutting concern — it touches every layer of the system |
| **Resources** | [Building Microservices](https://www.oreilly.com/library/view/building-microservices-2nd/9781492034018/) · [Google SRE Book](https://sre.google/sre-book/table-of-contents/) · [ByteByteGo](https://bytebytego.com/) |

---

### Week 13 — Classic System Design Problems (Part 1)

> **Goal:** Practice end-to-end system design with commonly asked interview problems.

| | Details |
|---|---|
| **Theory** | Review frameworks: Requirements → Estimation → High-Level Design → Deep Dive → Bottlenecks |
| **Design Problems** | URL Shortener (TinyURL) · Rate Limiter · Consistent Hashing · Key-Value Store · Unique ID Generator · Notification System · News Feed (Twitter/X timeline) |
| **Approach** | For each: functional + non-functional requirements → capacity estimation → API design → data model → high-level architecture → deep dive on 2–3 components → trade-offs |
| **Focus** | Structured communication — interviewers care about your process as much as your answer |
| **Resources** | [System Design Interview Vol. 1](https://bytebytego.com/) · [Grokking SDI](https://www.designgurus.io/course/grokking-the-system-design-interview) · [System Design Primer](https://github.com/donnemartin/system-design-primer) |

---

### Week 14 — Classic System Design Problems (Part 2) & Review

> **Goal:** Tackle advanced design problems and consolidate everything.

| | Details |
|---|---|
| **Theory** | Revisit weak areas · Review trade-off decision trees for databases, communication patterns, and consistency models |
| **Design Problems** | Chat System (WhatsApp/Slack) · Video Streaming (YouTube/Netflix) · Search Autocomplete · Distributed File Storage (Google Drive) · Nearby Friends / Location Service · Ticket Booking System (with seat locking) · Payment System · Web Crawler |
| **Approach** | Mock interviews — 35 min design + 10 min Q&A · Record yourself and review · Practice drawing clean architecture diagrams |
| **Focus** | Speed, clarity, and depth — know when to go broad vs when to deep-dive |
| **Resources** | [System Design Interview Vol. 2](https://bytebytego.com/) · [Grokking Advanced SDI](https://www.designgurus.io/course/grokking-the-advanced-system-design-interview) · [System Design Primer](https://github.com/donnemartin/system-design-primer) · [High Scalability](http://highscalability.com/) |

---

## System Design Interview Framework

```
1. Requirements    → Clarify functional & non-functional requirements (latency, availability, scale)
2. Estimation      → Back-of-the-envelope: QPS, storage, bandwidth, memory
3. API Design      → Define core endpoints / interfaces
4. Data Model      → Schema, database choice, access patterns
5. High-Level      → Draw the architecture — clients, services, databases, caches, queues
6. Deep Dive       → Pick 2–3 critical components and go deep on trade-offs
7. Bottlenecks     → Identify failure points, propose solutions (scaling, redundancy, caching)
8. Wrap Up         → Summarize trade-offs and mention what you'd improve with more time
```

---

## Latency Numbers to Know

```
L1 cache reference .................. 0.5 ns
L2 cache reference ..................   7 ns
Main memory reference ............... 100 ns
SSD random read .................. 16,000 ns  (16 µs)
HDD seek ..................... 2,000,000 ns  (2 ms)
Send packet CA → NL → CA .... 150,000,000 ns  (150 ms)

1 MB sequentially from memory ....... 250 µs
1 MB sequentially from SSD .......... 1 ms
1 MB sequentially from HDD .......... 20 ms
1 MB sequentially over 1 Gbps ..... 10 ms
```

---

## Quick Reference: Powers of Two

| Power | Approximate Value | Shorthand |
|---|---|---|
| 10 | 1 Thousand | 1 KB |
| 20 | 1 Million | 1 MB |
| 30 | 1 Billion | 1 GB |
| 40 | 1 Trillion | 1 TB |
| 50 | 1 Quadrillion | 1 PB |

---

*Total: 14 weeks · Covers fundamentals through modern patterns · Last updated: December 2026*
