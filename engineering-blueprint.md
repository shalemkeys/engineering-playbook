# Engineering Blueprint
**Profile:** BEng AI + BT Software Engineering Placement
**Target:** Google, Meta, Amazon, Microsoft
**Timeline:** 10 months
**Goal:** A portfolio that demonstrates unusually mature engineering practices for a final year undergraduate.

---

> Build it like an engineer, document it like a researcher, measure it like an SRE, review it like a Staff Engineer, explain it like a teacher.

---

> Every engineering decision must leave evidence.

---

## The Mindset

```
Stage 1 — I need impressive projects        (most candidates)
Stage 2 — I need engineering evidence       (strong candidates)
Stage 3 — I need engineering artifacts      (what this blueprint produces)
```

Code is just one artifact. The complete set is:
- Code
- ADRs (Architecture Decision Records)
- RFCs (written before implementation)
- Benchmarks
- Flamegraphs and profiling results
- Threat models
- Chaos experiments
- Incident reports and postmortems
- Design reviews
- Performance budgets
- Failure scenarios
- Roadmaps
- Release notes
- Retrospectives

---

## The One Principle For Every Feature

Every line of code must support one of five outcomes:
```
Improved correctness
Improved performance
Improved reliability
Improved maintainability
Deeper understanding
```
If a feature does not measurably contribute to one of those five — remove it.

---

## The Engineering Rubric

Every feature must answer these questions before it is merged:

| Dimension | Questions |
|---|---|
| Correctness | Is it functionally correct? What invariants does it maintain? |
| Performance | What is the complexity? Have you benchmarked it? |
| Reliability | How does it fail? Can it recover? |
| Maintainability | Is the design modular? Is it documented? |
| Observability | Can you measure and debug it in production? |
| Security | What are the attack surfaces? |
| Testing | What automated tests prove it works? |
| Scalability | What breaks first as load grows? |
| Alternatives | What other approaches were considered and rejected? |
| Evidence | What artifact proves this decision was the right one? |

---

## The Staff Engineer PR Test

Every pull request must answer:
1. What problem are we solving?
2. Why now?
3. What alternatives were considered?
4. Why was this chosen?
5. What metrics improve?
6. How can it fail?
7. How do we observe it?
8. How do we test it?
9. How does it scale?
10. What technical debt does it introduce?

If a feature cannot answer all ten — it does not get merged.

---

## Engineering Standards (applies to all 6 repositories)

### Documentation
- README with architecture overview and north star
- Architecture diagram
- ADRs for every major decision
- RFC before every significant feature
- API documentation
- Benchmark report
- Non-goals explicitly stated

### Testing
- Unit tests
- Integration tests
- Load tests
- Chaos tests

### Performance
- Complexity analysis
- Benchmarks against real competitors
- Profiling results and flamegraphs
- Regression benchmarks
- Performance budgets with explicit targets

### Security
- Threat model
- Dependency scanning
- Secrets management
- Security checklist

### Operations
- Structured JSON logging with correlation IDs
- Metrics exported to Prometheus
- Health checks
- Graceful shutdown
- Configuration management

### Observability Contract (same across all projects)
Metrics: CPU, memory, latency, throughput, queue depth, error rate
Tracing: request path, database calls, scheduling decisions
Logging: structured JSON, correlation IDs, log levels

---

## Repository Structure (every project)

```
project/
├── README.md
├── CONTRIBUTING.md
├── ROADMAP.md
├── CHANGELOG.md
├── RELEASE_NOTES.md
├── docs/
├── architecture/          # diagrams, sequence diagrams
├── adr/                   # Architecture Decision Records
│   └── 001-example.md
├── rfcs/                  # written before implementation
│   └── 001-initial-design.md
├── benchmarks/
├── flamegraphs/
├── profiling/
├── security/              # threat model, security review
├── chaos/                 # failure injection experiments
│   ├── kill-node/
│   ├── corrupt-log/
│   ├── network-partition/
│   ├── memory-pressure/
│   └── disk-full/
├── monitoring/            # Prometheus configs, Grafana dashboards
├── performance/
├── diagrams/
├── examples/
├── scripts/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── load/
│   └── chaos/
└── .github/
    ├── workflows/
    └── PULL_REQUEST_TEMPLATE.md
```

---

## Design Evolution (document for every project)

Do not pretend you got the architecture right immediately. Document every wrong turn.

Example format:
```
Version 1 — global mutex
↓ benchmark showed contention too high
Version 2 — reader-writer lock
↓ still slow under high concurrency
Version 3 — MVCC
↓ 3x throughput improvement, benchmark attached
```

---

## Chaos Engineering (every project)

Every chaos experiment must document:
- Expected behaviour
- Actual behaviour
- Lessons learned

---

## Retrospectives (after every major milestone)

- What assumptions were wrong?
- What surprised you?
- What would you redesign?
- What would you keep?
- What did benchmarking reveal?
- What technical debt remains?

---

---

# Project 1 — Database Engine with ML Query Optimizer

**Identity:** Storage Systems
**Language:** C++ or Go, Python for ML optimizer
**Duration:** Months 1-3
**Difficulty:** 10/10

## North Star
> Build the fastest educational row-store database while exploring whether machine learning can improve query optimization.

## Non-Goals
- Distributed replication
- Columnar storage
- Full SQL standard compliance
- Petabyte scale
- Replacing PostgreSQL or DuckDB

*These are intentionally excluded to focus on storage engine correctness and query execution excellence.*

## Success Criteria
- [ ] TPC-H benchmark results documented and compared against SQLite and DuckDB
- [ ] MVCC handles concurrent reads and writes correctly under load
- [ ] WAL survives crash and recovers correctly 100% of the time
- [ ] ML optimizer outperforms traditional cost-based optimizer on 70%+ of benchmark queries
- [ ] Buffer pool hit rate above 90% on standard workloads
- [ ] p99 query latency under 10ms for single-row lookups
- [ ] 90%+ unit test coverage

## Performance Budgets
| Operation | Target |
|---|---|
| Single row lookup | < 1ms |
| Query planner | < 10ms |
| Buffer pool hit | < 0.1ms |
| Transaction commit | < 5ms |
| WAL write | < 2ms |

## Core Components

### Storage Layer
- B+ Tree from scratch
- Write-Ahead Log (WAL) for crash recovery
- Buffer Pool Manager — LRU vs Clock replacement strategy comparison
- Slotted pages
- Variable-length records
- Page compaction
- Disk I/O manager

### Concurrency
- MVCC (Multi-Version Concurrency Control)
- Transaction management — BEGIN, COMMIT, ROLLBACK
- Deadlock detection
- Statistics collection

### Query Engine
- Tokenizer and recursive descent SQL parser
- AST builder
- Logical query planner
- EXPLAIN query plans
- Query profiling
- Physical execution engine — scans, joins, aggregations
- Vectorized execution (SIMD)
- Bloom filters
- Join algorithms — nested loop, hash join, sort merge
- Parallel query execution

### ML Query Optimizer
- Collect query execution statistics — row counts, join costs, index hits
- Train model (PyTorch) to predict optimal execution plans
- Replace cost-based heuristics with learned model
- Benchmark: learned optimizer vs traditional optimizer accuracy and latency

## Rejected Designs (ADRs required for each)
- B+ Tree vs LSM Tree — why B+ tree for this workload
- MVCC vs locking — trade-offs and why MVCC
- Row store vs column store — why row store and what you lose
- LRU vs Clock buffer pool replacement — benchmark both

## Benchmarks
- TPC-H against SQLite and DuckDB
- Query latency at 1k, 10k, 100k, 1M rows
- Memory usage under different buffer pool sizes
- ML optimizer vs traditional optimizer — accuracy and latency
- Concurrent transaction throughput

## Failure Scenarios (chaos tests)
- Corrupt WAL mid-write — does recovery work?
- Crash during COMMIT — what is the state after restart?
- Buffer pool exhaustion — does the system degrade gracefully?
- Deadlock under high concurrency — is it detected and resolved?
- Disk full during write — what happens?

## Observability
- Query latency histogram
- Buffer pool hit/miss rate
- Transaction abort rate
- WAL write throughput
- Slow query log
- All exported to Prometheus, visualised in Grafana

## Security
- SQL injection in your own parser — test and harden
- Privilege model — who can read, write, drop
- Data at rest encryption consideration and ADR

## Testing Strategy
- Unit: every storage primitive, every query operator
- Integration: full query execution end to end
- Load: TPC-H under concurrent connections
- Chaos: WAL corruption, crash recovery, buffer exhaustion

## Killer Demo
```
Run query
↓
See EXPLAIN plan
↓
ML optimizer rewrites plan
↓
Compare latency before and after
↓
Show benchmark graph live
```

## System Design Questions This Answers
| Question | Component |
|---|---|
| Design a distributed database | Storage layer, WAL, MVCC |
| How do you handle concurrent reads and writes | MVCC, transactions |
| How do you make queries fast at scale | ML optimizer, vectorized execution |
| How do you manage memory efficiently | Buffer pool, LRU vs Clock |
| Design Google Spanner | Reference Spanner, explain TrueTime, explain what you'd add |

## Staff Engineer Questions You Must Answer
- "Your ML optimizer predicts the wrong plan under high concurrency — how do you detect and recover?"
- "Your WAL grows unbounded — how do you handle log compaction without blocking writes?"
- "Walk me through exactly what happens when two transactions update the same row simultaneously."
- "Why B+ tree over LSM tree for this workload? Show me the benchmark."
- "How would Google build this differently — reference Spanner and F1."

## Reading List
- Architecture of a Database System — Hellerstein, Stonebraker
- Database Internals — Alex Petrov
- SQLite Architecture documentation
- CMU 15-445 Database Systems course
- The Design and Implementation of Modern Column-Oriented Database Systems

## Week by Week
| Week | What You Build |
|---|---|
| 1-2 | B+ Tree, WAL, buffer pool, slotted pages |
| 3-4 | MVCC, transactions, deadlock detection |
| 5-6 | SQL parser, AST, logical planner, EXPLAIN |
| 7-8 | Execution engine, join algorithms, vectorized execution |
| 9-10 | Bloom filters, page compaction, statistics collection |
| 11-12 | ML optimizer, benchmarks, chaos tests, docs |

---

---

# Project 2 — Atlas: Distributed Compute Orchestrator

**Identity:** Distributed Systems
**Language:** Go
**Duration:** Months 3-5
**Difficulty:** 10/10

## North Star
> Build a fault-tolerant distributed compute scheduler that demonstrates consensus, scheduling, and recovery under failure.

## Non-Goals
- Full Kubernetes compatibility
- Container orchestration
- Multi-cloud deployment
- Production hardening at Google scale

*Intentionally excluded to focus on consensus correctness, scheduling algorithms, and failure recovery.*

## Success Criteria
- [ ] Recover from leader failure in under 3 seconds
- [ ] Schedule 10,000 tasks with zero task loss
- [ ] Zero task loss during node failure
- [ ] Support 100 simulated worker nodes
- [ ] Scheduler latency below 50ms p99
- [ ] 90%+ unit test coverage
- [ ] p99 API latency under 100ms

## Performance Budgets
| Operation | Target |
|---|---|
| Leader election | < 3 seconds |
| Task scheduling decision | < 50ms |
| Heartbeat interval | 500ms |
| Failure detection | < 2 seconds |
| API response | < 100ms p99 |

## Core Components

### Consensus Layer
- Raft consensus from scratch — no libraries
- Leader election
- Log replication
- Cluster membership changes
- Split brain prevention

### Scheduler
- Resource-aware placement — CPU, memory, GPU
- Scheduling policies — priority, fair share, gang scheduling
- Bin packing optimisation
- Affinity and anti-affinity rules

### Cluster Management
- Worker node registration
- Heartbeat mechanism — failure detection
- Automatic task rescheduling on node failure
- Autoscaling simulation

### Observability
- Real time dashboard — cluster state, task queues, node health
- Metrics — task throughput, scheduling latency, resource utilisation
- gRPC API for task submission and management

## Rejected Designs (ADRs required for each)
- Raft vs Paxos — why Raft, what you lose
- Go vs Rust — trade-offs
- gRPC vs REST — why gRPC for internal cluster communication
- Push vs pull scheduling model

## Benchmarks
- Scheduling throughput at 10, 100, 1000 simulated nodes
- Task scheduling latency under different load levels
- Leader election time under different network conditions
- Compare scheduling policies — FIFO vs round robin vs resource-aware

## Failure Scenarios (chaos tests)
- Leader dies mid log replication — what happens to in-flight tasks?
- Network partition — split brain simulation
- Node failure during task execution — automatic rescheduling
- All nodes fail simultaneously — recovery from cold start
- High latency network — does Raft still converge?

## Observability
- Scheduling latency p50/p95/p99
- Task queue depth per node
- Node utilisation heatmap
- Leader election events
- Task failure and retry rate
- All exported to Prometheus, visualised in Grafana

## Security
- mTLS between all cluster nodes
- RBAC for task submission
- Audit log of all scheduling decisions

## Testing Strategy
- Unit: every Raft state transition, every scheduling policy
- Integration: full cluster with real node failures
- Load: 10,000 tasks scheduled concurrently
- Chaos: split brain, network partition, leader failure

## Killer Demo
```
Live cluster running
↓
Kill the leader node
↓
Watch leader election happen in real time
↓
Tasks automatically migrate to healthy nodes
↓
Zero task loss confirmed
↓
New leader elected, cluster healthy
```

## System Design Questions This Answers
| Question | Component |
|---|---|
| Design Kubernetes / Google Borg | Entire project |
| How do distributed nodes agree on state | Raft consensus |
| How do you handle node failures | Heartbeats, automatic rescheduling |
| How do you place workloads efficiently | Resource-aware scheduler |
| Design a distributed lock | Raft log |

## Staff Engineer Questions You Must Answer
- "Your Raft leader dies mid log replication — walk me through exactly what happens to in-flight tasks."
- "How does your scheduler handle a task that keeps failing — what is your backoff strategy?"
- "You have 1000 nodes and need to schedule 10,000 tasks in under 100ms — where is your bottleneck?"
- "Why Raft over Paxos? What does Raft sacrifice to be more understandable?"
- "How would Google build this differently — reference Borg, Omega, and Kubernetes and explain the evolution."

## Reading List
- In Search of an Understandable Consensus Algorithm — Raft paper
- Large-scale cluster management at Google with Borg — Borg paper
- Omega: flexible, scalable schedulers for large compute clusters
- Kubernetes Scheduler design documentation
- Designing Distributed Systems — Brendan Burns

## Week by Week
| Week | What You Build |
|---|---|
| 1-2 | Raft — leader election, log replication |
| 3-4 | Scheduler — resource aware placement, all policies |
| 5-6 | Cluster management — heartbeats, failure recovery |
| 7-8 | Autoscaling, gRPC API, live visualiser dashboard |

---

---

# Project 3 — LLM Inference Engine

**Identity:** AI Infrastructure
**Language:** C++, CUDA, Python
**Duration:** Months 5-7
**Difficulty:** 9.5/10

## North Star
> Build the smallest inference engine that clearly explains modern LLM serving techniques through measurable performance improvements.

## Non-Goals
- Competing with vLLM or TensorRT-LLM feature for feature
- Supporting every model architecture
- Multi-GPU distributed inference
- Production deployment at scale

*The goal is deep understanding and honest benchmarking — not building a better vLLM.*

## Success Criteria
- [ ] FlashAttention implementation correct and benchmarked against naive attention
- [ ] KV cache reduces redundant computation — measured and documented
- [ ] Continuous batching improves GPU utilisation — benchmark attached
- [ ] Quantisation reduces memory footprint — before and after numbers
- [ ] Honest benchmark against vLLM baseline with explanation of gaps
- [ ] Every optimisation explained with a diagram and trade-off analysis

## Performance Budgets
| Operation | Target |
|---|---|
| Time to first token | < 500ms |
| Throughput | > 30 tokens/sec on target hardware |
| GPU utilisation | > 70% under load |
| KV cache hit rate | > 80% on repeated prompts |

## Core Components

### GPU Layer
- CUDA kernel implementation
- GPU memory hierarchy — HBM, SRAM, registers
- Memory bandwidth optimisation
- Triton kernels for attention

### Attention Optimisation
- Naive attention baseline — O(N²) memory, fully documented
- FlashAttention — tiled computation, O(N) memory
- Benchmark memory and latency at different sequence lengths

### Inference Optimisations
- KV Cache — avoid recomputing past token attention
- Continuous batching — maximise GPU utilisation
- Paged attention — simplified implementation
- Quantisation — INT8/INT4 memory reduction
- Speculative decoding — documented even if partially implemented

### Serving Layer
- FastAPI endpoint
- Request queue management
- Latency and throughput monitoring

## Rejected Designs (ADRs required for each)
- Triton vs raw CUDA — trade-offs
- Static batching vs continuous batching — benchmark both
- INT8 vs INT4 quantisation — accuracy vs memory trade-off
- Why not just use vLLM — what you learn by building it yourself

## Benchmarks
```
Method              Memory (GB)    Latency (ms)    Throughput (tokens/s)
Naive Attention         12.4           84.2              48,000
Your Implementation      1.2           18.7             219,000
vLLM Baseline           0.9           14.1             285,000
```
Show where you win, where you lose, and explain exactly why.

## Failure Scenarios (chaos tests)
- GPU OOM mid-request — graceful degradation
- KV cache full — eviction strategy and latency impact
- Request queue overload — backpressure behaviour
- Model corruption — detection and recovery

## Observability
- GPU utilisation per request
- KV cache hit/miss rate
- Time to first token
- Tokens per second
- Queue depth
- Memory usage over time
- All exported to Prometheus, visualised in Grafana

## Security
- Prompt injection — document the attack surface
- Model extraction attacks — rate limiting per user
- Input validation and sanitisation

## Testing Strategy
- Unit: attention correctness vs naive baseline
- Integration: full inference pipeline end to end
- Load: throughput under concurrent requests
- Chaos: GPU OOM, queue overload, cache eviction

## Killer Demo
```
Single request — show latency
↓
Batch of 10 — show throughput improvement
↓
GPU utilisation graph live
↓
KV cache hit rate climbing over repeated prompts
↓
Memory comparison: naive vs your implementation
```

## System Design Questions This Answers
| Question | Component |
|---|---|
| Design a scalable ML serving platform | Entire project |
| How do you serve a model to 100M users | Autoscaling, continuous batching |
| How do you reduce ML inference costs | Quantisation, KV caching |
| How do you maximise GPU utilisation | Continuous batching, paged attention |

## Staff Engineer Questions You Must Answer
- "Your KV cache is full and a new request arrives — what is your eviction strategy and what are the latency implications?"
- "Walk me through the memory layout of your attention kernel."
- "Where does your implementation lose to vLLM and why — be specific."
- "How would Google build this differently — reference TPUs, XLA, and PaLM serving."
- "What would change if you needed to serve 1 million concurrent users?"

## Reading List
- Attention Is All You Need — Vaswani et al.
- FlashAttention — Dao et al.
- Efficient Memory Management for Large Language Model Serving with PagedAttention — vLLM paper
- Continuous Batching — Orca paper
- CUDA Programming Guide — NVIDIA

## Week by Week
| Week | What You Build |
|---|---|
| 1-2 | GPU architecture study, naive attention baseline, correctness tests |
| 3-4 | FlashAttention in Triton, benchmark vs naive |
| 5-6 | KV cache, continuous batching, paged attention |
| 7-8 | Quantisation, serving layer, full benchmarks, docs |

---

---

# Project 4 — AI API Management Platform

**Identity:** Networking and Developer Platform
**Language:** Go (gateway core), Python (AI layer), React (dashboard)
**Duration:** Months 7-9
**Difficulty:** 9.8/10

## North Star
> Build an intelligent API gateway that combines production networking primitives with adaptive traffic intelligence.

## Non-Goals
- Full Kubernetes ingress replacement
- Multi-region global load balancing
- Replacing Kong or Envoy in production
- Service mesh capabilities

*Intentionally excluded to focus on gateway correctness, rate limiting algorithms, and AI-driven traffic intelligence.*

## Success Criteria
- [ ] Gateway handles 100k requests/sec on target hardware
- [ ] Rate limiting correct under concurrent load — all 3 algorithms
- [ ] AI anomaly detector achieves > 90% precision on test traffic
- [ ] Canary releases work correctly with configurable traffic splits
- [ ] p99 gateway latency under 5ms overhead
- [ ] Zero request loss during gateway restart (graceful shutdown)
- [ ] Honest benchmark against Nginx and Envoy with explanation of gaps

## Performance Budgets
| Operation | Target |
|---|---|
| Gateway overhead per request | < 5ms p99 |
| Rate limit check | < 1ms |
| Anomaly detection | < 10ms |
| Dashboard update | < 1 second |
| Throughput | 100k requests/sec |

## Core Components

### Gateway Core
- Reverse proxy — route requests to backend services
- Authentication — JWT, API keys, OAuth2
- Rate limiting from scratch — token bucket, sliding window, leaky bucket
- Request/response transformation
- Load balancing
- Graceful shutdown

### AI Layer
- Anomaly detection on traffic patterns — detect abuse, DDoS, unusual behaviour
- Learns normal traffic patterns per endpoint
- Alerts with confidence scores
- Traffic spike prediction

### Developer Platform
- API versioning
- Canary releases — configurable traffic splits
- Service discovery
- Mock servers for testing
- Request replay
- Performance monitoring per endpoint

### Analytics Pipeline
- Real time request logging — structured JSON
- Latency percentiles — p50, p95, p99
- Error rate tracking
- Dashboard with live updates

## Rejected Designs (ADRs required for each)
- Token bucket vs sliding window vs leaky bucket — benchmark all three
- Go vs Rust for gateway core — trade-offs
- gRPC vs REST for management API
- Rule-based vs ML anomaly detection — why ML, what you lose

## Benchmarks
- Requests per second at different concurrency levels
- Latency under load — compare against Nginx and Envoy
- Rate limiting accuracy under concurrent requests
- Anomaly detection precision and recall on test traffic
- Canary release traffic split accuracy

## Failure Scenarios (chaos tests)
- Gateway crash under load — zero request loss on restart
- Anomaly detector false positive storm — circuit breaker behaviour
- Auth service unavailable — fail open vs fail closed decision
- Downstream service unavailable — timeout and retry behaviour
- DDoS simulation — rate limiter under extreme load
- Distributed rate limit state lost — what happens to counters

## Observability
- Request latency p50/p95/p99 per endpoint
- Error rates per endpoint
- Rate limit hit rate
- Anomaly detection precision/recall in production
- Canary traffic split accuracy
- All exported to Prometheus, visualised in Grafana

## Security
- JWT validation — signature, expiry, claims
- mTLS between gateway and backends
- DDoS protection via rate limiting
- OWASP API Top 10 — document each and how you address it
- Secrets management — no credentials in config files

## Testing Strategy
- Unit: every rate limiting algorithm, every auth flow
- Integration: full request path end to end
- Load: 100k requests/sec sustained
- Chaos: gateway crash, DDoS simulation, auth failure, downstream unavailable

## Killer Demo
```
Normal traffic flowing
↓
Simulate traffic spike
↓
Rate limiter activates — show algorithm working
↓
Anomaly detected — dashboard alerts live
↓
Canary release — show traffic split in real time
↓
Kill downstream service — show graceful degradation
```

## System Design Questions This Answers
| Question | Component |
|---|---|
| Design an API Gateway | Entire project |
| Design a rate limiter | All 3 algorithms from scratch |
| How do you secure APIs at scale | Auth layer, mTLS, OWASP |
| How do you detect API abuse | AI anomaly detection |
| Design a canary release system | Canary releases component |

## Staff Engineer Questions You Must Answer
- "Your anomaly detector flags 40% of legitimate traffic — how do you detect this and what do you do?"
- "Your rate limiter state is in memory and the gateway crashes — what happens to the counters?"
- "How do you implement distributed rate limiting across 50 gateway instances?"
- "Walk me through exactly how your token bucket algorithm works under concurrent requests."
- "How would Google build this differently — reference Envoy, Apigee, and Google Cloud Armor."

## Reading List
- The Tail at Scale — Dean and Barroso
- Envoy Proxy architecture documentation
- Kong architecture documentation
- Google SRE Book — chapters on reliability and load balancing
- OWASP API Security Top 10

## Week by Week
| Week | What You Build |
|---|---|
| 1-2 | Gateway core — proxy, routing, auth, load balancing |
| 3-4 | Rate limiting — all 3 algorithms from scratch, benchmarked |
| 5-6 | AI anomaly detection, traffic prediction, canary releases |
| 7-8 | Service discovery, analytics pipeline, dashboard, chaos tests |

---

---

# Project 5 — Atlas: AI-Powered Internal Developer Platform

**Identity:** Developer Platform + AI Intelligence
**Language:** Go (backend services), React/Next.js (frontend), Python (AI layer)
**Duration:** Months 9-12
**Difficulty:** 10/10

## North Star
> Build an open-source engineering intelligence platform that reduces developer friction by unifying deployment, observability, incident analysis, and architectural knowledge into one cohesive system.

## Non-Goals
- Replacing GitHub, Jira, or Kubernetes entirely
- Full enterprise feature parity with Backstage or Datadog
- Multi-cloud orchestration
- Supporting every programming language and framework

*Intentionally excluded to focus on the 4 modules with the deepest engineering signal.*

## The 4 Deep Modules (not 13 shallow ones)

### Module 1 — Deployment Engine
the hardest and most impressive module
- detect code changes, run tests, build Docker image, security scan, deploy, health check, notify
- rollbacks — automatic on health check failure
- canary deployments — configurable traffic splits
- blue-green deployments
- deployment history with full audit trail
- why it's deep: distributed coordination, state machines, failure recovery, rollback logic

### Module 2 — AI Incident Analysis Engine
not a chatbot — a system that understands your entire platform
- correlates signals across logs, metrics, deployments, and commits automatically
- builds a real time incident timeline
- answers: "why did yesterday's deployment fail?"
- answers: "which commit introduced the memory leak?"
- answers: "summarise today's incidents"
- RAG over your entire platform context — not just documents, live system state
- why it's deep: RAG architecture, context-aware retrieval, real time data pipelines, LLM integration done properly

### Module 3 — Service Catalog and Architecture Knowledge
inspired by Spotify Backstage but with AI on top
- every microservice has: owner, dependencies, APIs, health, documentation, deployments, metrics
- engineers upload RFCs, ADRs, design documents — Atlas indexes them
- new engineers ask "how does authentication work?" and get an answer grounded in your actual docs
- dependency graph visualisation — which services depend on what
- why it's deep: graph data structures, semantic search, knowledge retrieval, service mesh concepts

### Module 4 — Observability Pipeline
not just showing metrics — understanding them
- every deployed application automatically exposes CPU, memory, disk, network, latency, error rates, throughput, uptime
- log correlation — search logs connected to deployments, commits, pull requests
- structured log search: "ERROR payment-service last 24 hours" → stack traces → related deployment → related commit
- custom dashboards per engineer
- why it's deep: time series data, stream processing, log indexing, real time visualisation

## Success Criteria
- [ ] Deployment engine handles rollback automatically on health check failure
- [ ] Canary deployments split traffic correctly at configured percentages
- [ ] AI incident analysis correctly identifies root cause on 80%+ of test incidents
- [ ] Service catalog dependency graph is accurate and queryable
- [ ] Log search returns results in under 500ms on 1M log entries
- [ ] Observability pipeline handles 10k events/sec without dropping data
- [ ] Full end to end deployment pipeline runs in under 5 minutes
- [ ] Zero downtime during Atlas itself being redeployed

## Performance Budgets
| Operation | Target |
|---|---|
| Deployment pipeline trigger to first status | < 5 seconds |
| Log search on 1M entries | < 500ms |
| AI incident analysis response | < 10 seconds |
| Dashboard load | < 1 second |
| Service catalog page load | < 500ms |
| Observability pipeline ingestion | 10k events/sec |

## Architecture
```
                   +----------------------+
                   |      Web UI          |
                   | React / Next.js      |
                   +----------+-----------+
                              |
                         API Gateway
                              |
        --------------------------------------------------
        |          |          |          |               |
   Deployment   AI Engine  Catalog  Observability    Auth
        |          |          |          |               |
        --------------------------------------------------
                              |
                    Event Bus (Kafka / NATS)
                              |
        --------------------------------------------------
        |          |          |          |
     Workers     Logs      Metrics   Notifications
                              |
              PostgreSQL / Redis / Object Storage / Vector DB
```

Every service independently deployable. Every service observable.

## Rejected Designs (ADRs required for each)
- Monolith vs microservices — why microservices for this platform
- Kafka vs NATS for event bus — trade-offs
- PostgreSQL vs dedicated time series DB for metrics — benchmark both
- Rule-based vs RAG-based incident analysis — why RAG, what you lose
- REST vs gRPC for internal service communication

## Benchmarks
- Deployment pipeline end to end latency
- Log search latency at 100k, 1M, 10M entries
- AI incident analysis accuracy on synthetic incident dataset
- Observability pipeline throughput — events per second
- Service catalog query performance on 100, 1000 services

## Failure Scenarios (chaos tests)
- Deployment engine crashes mid-deployment — what is the state?
- AI service unavailable — does the platform degrade gracefully?
- Event bus partition — do events get lost?
- Database unavailable — what fails, what stays up?
- Log ingestion overload — does backpressure work?

## Observability (Atlas observes itself)
- Every service exposes its own metrics to the observability pipeline
- Atlas monitors Atlas — dogfooding
- Deployment success/failure rate
- AI analysis accuracy over time
- Log ingestion lag
- All exported to Prometheus, visualised in Atlas's own dashboard

## Security
- Organisation-level RBAC — who can deploy, who can view, who can admin
- MFA for all users
- mTLS between all internal services
- Secrets management — no credentials in environment variables
- Audit log of every action — who deployed what, when, from where
- OWASP Top 10 — document each and how Atlas addresses it

## Testing Strategy
- Unit: every deployment state machine transition, every AI retrieval step
- Integration: full deployment pipeline end to end
- Load: 10k events/sec through observability pipeline
- Chaos: service failures, event bus partition, database unavailable
- End to end: deploy a real application through Atlas and verify every step

## Killer Demo
```
Push code to a connected repository
↓
Atlas detects change automatically
↓
Pipeline runs — lint, test, build, scan, deploy
↓
Canary deployment — 10% traffic to new version
↓
Metrics show anomaly in new version
↓
AI incident analysis: "new version has 3x higher error rate on /payment endpoint"
↓
Automatic rollback triggered
↓
Full incident timeline generated
↓
Everything visible in Atlas dashboard
```

## How To Present It
- not as "a project" — as an open source engineering platform
- professional website with documentation
- versioned releases — v0.1, v0.2, v0.3, v1.0
- public roadmap
- contribution guidelines
- API documentation
- design docs for every module

## Release Roadmap
| Version | What Ships |
|---|---|
| v0.1 | Auth, organisations, projects, API gateway |
| v0.2 | Deployment engine, rollbacks, canary deployments |
| v0.3 | Observability pipeline, log search, dashboards |
| v0.4 | AI incident analysis, service catalog, architecture knowledge |
| v1.0 | Polish, security hardening, performance testing, public docs |

## System Design Questions This Answers
| Question | Component |
|---|---|
| Design a CI/CD pipeline | Deployment engine |
| Design a log aggregation system | Observability pipeline |
| Design an incident management system | AI incident analysis |
| Design a service catalog | Service catalog module |
| Design a canary release system | Deployment engine |
| Design a real time dashboard | Observability pipeline |

## Staff Engineer Questions You Must Answer
- "Your deployment engine crashes mid-deployment — walk me through exactly what state the system is in and how you recover."
- "Your AI incident analysis gives a wrong root cause — how do you detect this and what do you do?"
- "How does your RAG pipeline stay current as logs and metrics change in real time?"
- "Your observability pipeline is dropping events under load — where is the bottleneck?"
- "How would Stripe or Google build this differently — reference Backstage, Borg, and Datadog."

## Reading List
- Backstage by Spotify — architecture documentation
- Google SRE Book — entire book
- Designing Data-Intensive Applications — Martin Kleppmann
- The Phoenix Project — Gene Kim
- Accelerate — Nicole Forsgren

## Week by Week
| Week | What You Build |
|---|---|
| 1-2 | Auth, organisations, RBAC, API gateway |
| 3-4 | Deployment engine — pipeline, state machine, health checks |
| 5-6 | Rollbacks, canary deployments, blue-green deployments |
| 7-8 | Observability pipeline — metrics, logs, stream processing |
| 9-10 | Log search, dashboards, service catalog, dependency graph |
| 11-12 | AI incident analysis, RAG pipeline, architecture knowledge |
| 13-14 | Polish, security hardening, public docs, professional website |

---

---

# Repo 6 — Engineering Playbook

**Not code. Your engineering philosophy.**
**Every project links back to this.**

```
engineering-playbook/
├── 01_principles/
│   ├── engineering-philosophy.md
│   └── design-principles.md
├── 02_architecture/
│   ├── adr-template.md
│   ├── rfc-template.md
│   └── design-review-template.md
├── 03_performance/
│   ├── benchmarking-guide.md
│   └── profiling-guide.md
├── 04_testing/
│   ├── testing-philosophy.md
│   └── chaos-engineering.md
├── 05_observability/
│   ├── metrics.md
│   ├── logging.md
│   └── tracing.md
├── 06_security/
│   ├── threat-model-template.md
│   └── security-review-checklist.md
├── 07_code-review/
│   ├── pr-template.md
│   └── review-checklist.md
├── 08_postmortems/
│   ├── incident-template.md
│   └── root-cause-analysis.md
└── 09_learning/
    ├── books.md
    ├── papers.md
    └── notes.md
```

The engineering rubric, PR checklist, observability contract, and engineering standards from this blueprint all live here.

---

---

# Repo 7 — Interview Notes

**Private. Your preparation artifact.**

For every project document:
- Why this architecture?
- Biggest mistake made?
- Hardest bug debugged?
- Biggest trade-off?
- What would you change with 10 engineers?
- What would you change with unlimited budget?
- Biggest technical debt remaining?
- Biggest performance bottleneck found?
- What did benchmarking reveal that surprised you?
- What assumptions were wrong?

When an interviewer asks "tell me about the hardest thing you built" — you already have a deeply considered answer grounded in your own work.

---

---

## Full System Design Coverage

| Classic Big 4 Question | Your Project |
|---|---|
| Design a distributed database | Project 1 |
| Design Google Spanner | Project 1 — reference TrueTime and F1 |
| Design a distributed cache | Project 1 — buffer pool |
| Design Google Borg / Kubernetes | Project 2 |
| Design a job scheduling system | Project 2 |
| Design a distributed lock | Project 2 — Raft |
| Design an ML serving platform | Project 3 |
| Design a system to serve 100M users | Project 3 |
| Design an API Gateway | Project 4 |
| Design a rate limiter | Project 4 |
| Design a canary release system | Project 4 |
| Design a monitoring system | Project 4 — analytics pipeline |

---

## Leetcode Alongside This

The projects get you the interview. Leetcode gets you through it.

| Month | Focus |
|---|---|
| 1-2 | Arrays, strings, hashmaps — easy/medium |
| 3-4 | Trees, graphs, BFS/DFS — medium |
| 5-6 | Dynamic programming — medium/hard |
| 7-8 | System design — Grokking the System Design |
| 9-10 | Hard problems, mock interviews |

Target: 200+ problems, 70% medium, 30% hard by month 10.

---

## The Honest Truth

A portfolio alone does not get you into Google, Meta, Amazon, or Microsoft.

What this portfolio does:
- Gets you interviews at companies that would otherwise overlook a new graduate
- Gives you genuinely memorable technical conversations
- Proves engineering maturity that almost no undergraduate demonstrates

What still matters equally:
- Data structures and algorithms — grind Leetcode consistently
- System design — your projects prepare you, but study the theory too
- Communication — you must explain every decision clearly under pressure
- Behavioural — STAR method, prepare stories from BT placement
- Team fit — be someone people want to work with

---

## Your Interview Story

> "I'm an AI engineer who understands systems from the storage layer up to ML infrastructure and developer tooling. I've built a database engine, a distributed orchestrator, an LLM inference engine, and an API platform — all from scratch, all benchmarked against real tools, all with documented design decisions and failure scenarios. I've seen enterprise systems at BT and I know what production engineering looks like."

That is not a graduate story. That is a mid-level engineer story told by a graduate. And that is what makes the difference.

---

---

## Complete Body of Work

```
Project 1 — Database Engine with ML Query Optimizer    storage systems
Project 2 — Atlas Distributed Compute Orchestrator     distributed systems
Project 3 — LLM Inference Engine                       AI infrastructure
Project 4 — AI API Management Platform                 networking + developer platform
Project 5 — Atlas IDP                                  developer platform + AI intelligence
Repo 6    — Engineering Playbook                       your engineering philosophy
Repo 7    — Interview Notes                            your preparation artifact
```

---

*Engineering Blueprint v1.0 — BEng AI, BT Placement, targeting Google Meta Amazon Microsoft*
