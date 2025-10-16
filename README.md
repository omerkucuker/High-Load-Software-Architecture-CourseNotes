# High-Load Software Architecture Course notes

## Highload Systems

**Definition:**  
Highload refers to systems handling a very large number of operations, which can be real-time or batch processes, synchronous or asynchronous. These systems often involve heavy CPU or data processing.

---

### Highload Challenges  
- **Concurrency:** Handling multiple simultaneous operations efficiently.  
- **Availability:** Ensuring the system remains responsive even under high CPU/RAM pressure or partial failures.  
- **Scalability:** Systems should be designed to scale from a small user base to millions without redesign.  
- **Resilience:** System must not crash in case of errors, must recover gracefully.  
- **Bulkhead Pattern:** Isolation of components to prevent failure propagation.  
- **Infrastructure Issues:** Network problems, even in cloud environments, affect performance.

---

### Optimisation  
- **Infrastructure:** Improving machines, networking, and other physical resources, keeping cost in mind.  
- **Software Design:** Some improvements can be made here, but gains are limited.  
- **System Design:** Major benefits come from architecture changes. Prefer horizontal scaling (adding more machines) over vertical scaling (upgrading machine capacity).

---

### Reliability  
- System must operate continuously and securely, resisting hacking attempts.  
- Handle errors gracefully (e.g., rate limiting to prevent double clicks or duplicate actions).  
- Redirect traffic to backup machines during hardware failures (multi-cloud setups can be used for redundancy).  
- Use connection pools for database requests to avoid opening new connections per request; prefer asynchronous processing and lightweight threads.  

---

### Scalability  
- System should grow with increasing demand and shrink when load decreases (elasticity).  
- Automatic or manual scaling depending on conditions.

---

### Maintainability  
- Bugs should be fixable within minutes.  
- CI/CD pipelines must be efficient to allow quick deployments and feature additions.  
- Operational expertise is key.

---

### Stages of Growth (From 0 to Millions)  
- **Early Stage:** Avoid over-engineering; focus on stability rather than scalability.  
- **Growth Stage:** Keep web tiers stateless; avoid storing objects in memory; build redundancy with caches and databases; alert system to potential scaling needs.  
- **Late Stage:** Fewer new features, less frequent changes.

---

### Back-of-the-Envelope Calculations  
- Estimate system capacity roughly (requests per second, DB size, cache size).  
- Example: 1 million requests per day ≈ 1200 requests per second.

---

### Load Description Example (Twitter)  
- As follower tables grow, use fan-out approach (writing to queues, distributing load to different machines).  
- Hybrid load management to balance read/write loads.  
- Use percentiles to understand load distribution.

---

### High Availability  
- Techniques: clustering, load balancing, replication, redundancy, fault tolerance, auto-scaling (e.g., Kubernetes), disaster recovery.  
- Uptime calculation:  
Uptime % = (uptime / (uptime + downtime)) * 100
- Examples:  
- 99% uptime = ~3 days downtime/year  
- 99.99% uptime = ~52 minutes downtime/year

---

## Network

- **DNS:** Cache issues may cause outdated data; solutions include using web workers, adding timestamps in config, and version control to validate local storage.  
- **CDN:** Expensive but effective for serving static content/media.  
- **Load Balancer:** Improves availability, responsiveness, and scalability; can be hardware or software-based (e.g., Nginx).  
- Deployment can use load balancers to avoid downtime during releases. Feature flags allow rolling back buggy features without full redeploy.  
- **Rate Limiting:** Crucial for public APIs to prevent abuse, DDoS attacks, and reduce costs.

---

## Data Transfer Models

- **GraphQL:** Flexible query language for APIs.  
- **Rate Limiter Design:**  
- Should have low latency.  
- Can limit by IP address or user ID.  
- Distributed rate limiting (using Redis clusters, partitions).  
- Atomic counters and concurrency control important.  
- Handle fallback if rate limiter fails.  
- **Throttling:** Different from rate limiting; buffers excess requests and processes them later to smooth traffic spikes.

---

## Message-Driven Design Patterns

- Example: Kafka for reliable, scalable message queues.

---

## Data Models

- Start design with data model.  
- Validation schemes should be used.  
- RDBMS: vertical scaling (scale-up), ACID properties (Atomicity, Consistency, Isolation, Durability).  
- NoSQL: horizontal scaling (scale-out), BASE properties (Basically Available, Soft-state, Eventual consistency).  
- **CAP Theorem:** You can only have two of three - Consistency, Availability, Partition tolerance.

---

## Distributed DBMS

- Focus on optimisation, concurrency, logging, and recovery.  
- Connection pools managed with hexagonal architecture for modularity.  
- CAP theorem explained:  
- Consistency: All nodes see the same data at the same time.  
- Availability: System continues to operate despite failures.  
- Partition Tolerance: System operates despite network partitions (must be supported; choice is between consistency and availability).

---

## Replication Lag

- Problems like "reading your own writes" can occur; use strategies like:  
- Read-after-write consistency (read from the same node where write happened).  
- Monotonic reads (all reads/writes happen on same node).  
- Consistent prefix reads (reads reflect data in the order written, typically via primary node).

---

## Partitioning

- Partitioning improves scalability and availability by splitting data across machines.
