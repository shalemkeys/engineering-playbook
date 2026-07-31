# Portfolio Plan — Big 4 (Google, Meta, Amazon, Microsoft)
**Profile:** BEng AI + BT Software Engineering Placement  
**Target:** Google, Meta, Amazon, Microsoft  
**Timeline:** 10 months total

---

## Overview

| # | Project | Signal | Timeline |
|---|---------|--------|----------|
| 1 | Database Engine with ML Query Optimizer | Systems depth, storage, ML applied | Months 1-3 |
| 2 | Distributed Compute Orchestrator (Atlas) | Distributed systems, consensus, fault tolerance | Months 3-5 |
| 3 | LLM Inference Engine | AI infrastructure, GPU, ML serving | Months 5-7 |
| 4 | AI API Management Platform | Developer products, networking, security, AI | Months 7-9 |
| - | Polish, blog posts, deployment, prep | Portfolio presentation + system design prep | Month 10 |

---

## Project 1: Database Engine with ML Query Optimizer
**Duration:** Months 1-3  
**Language:** C++ or Go (Python for ML optimizer)  
**Difficulty:** 10/10

### What You're Building
A fully functional, queryable, persistent database engine with a learned query optimizer that replaces traditional hand-written heuristics.

### Core Components

#### Storage Layer
- B+ Tree implementation from scratch
- Write-Ahead Log (WAL) for crash recovery
- Buffer Pool Manager — LRU eviction, dirty page tracking
- Disk I/O manager

#### Concurrency
- MVCC (Multi-Version Concurrency Control)
- Transaction management — BEGIN, COMMIT, ROLLBACK
- Deadlock detection

#### Query Engine
- Tokenizer and recursive descent SQL parser
- AST builder
- Logical query planner
- Physical execution engine — scans, joins, aggregations

#### Advanced
- Vectorized execution (SIMD)
- Bloom filters for index optimisation
- Join algorithms — nested loop, hash join, sort merge
- Parallel query execution

#### ML Query Optimizer (the wow factor)
- Collect query execution statistics — row counts, join costs, index hits
- Train a model (PyTorch) to predict optimal execution plans
- Replace cost-based heuristics with learned model
- Gets smarter the more queries it runs
- Benchmark: learned optimizer vs traditional optimizer

### Benchmarks To Show
- TPC-H benchmark against SQLite
- Query latency at different data sizes
- Memory usage comparison
- ML optimizer vs traditional optimizer accuracy

### System Design Questions This Answers
| Interview Question | Component |
|---|---|
| Design a distributed database | Storage layer, WAL, MVCC |
| How do you handle concurrent reads/writes | MVCC, transactions |
| How do you make queries fast at scale | ML optimizer, vectorized execution |
| How do you manage memory efficiently | Buffer pool, LRU eviction |

### Repo Structure
```
database-engine/
├── README.md                  # architecture, benchmarks, design decisions
├── docs/
│   ├── architecture.md
│   ├── design-decisions.md    # why B+ tree not LSM, why MVCC not locking
│   └── benchmarks.md
├── src/
│   ├── storage/
│   │   ├── btree.cpp
│   │   ├── wal.cpp
│   │   └── buffer_pool.cpp
│   ├── concurrency/
│   │   ├── mvcc.cpp
│   │   └── transaction.cpp
│   ├── query/
│   │   ├── parser.cpp
│   │   ├── planner.cpp
│   │   └── executor.cpp
│   └── optimizer/
│       ├── ml_optimizer.py
│       └── cost_model.py
├── benchmarks/
│   ├── tpch/
│   └── results/
└── tests/
```

### Week by Week
| Week | What You Build |
|---|---|
| 1-2 | B+ Tree, WAL, buffer pool |
| 3-4 | MVCC, transactions |
| 5-6 | SQL parser, logical planner |
| 7-8 | Execution engine, join algorithms |
| 9-10 | Vectorized execution, bloom filters |
| 11-12 | ML optimizer, benchmarks, docs |

---

## Project 2: Distributed Compute Orchestrator (Atlas)
**Duration:** Months 3-5  
**Language:** Go  
**Difficulty:** 10/10

### What You're Building
A distributed task orchestration system that mirrors Google Borg and Kubernetes scheduler internals — with Raft consensus implemented from scratch.

### Core Components

#### Consensus Layer
- Raft consensus algorithm from scratch — no libraries
- Leader election
- Log replication
- Cluster membership changes

#### Scheduler
- Resource-aware task placement — CPU, memory, GPU
- Scheduling policies — priority, fair share, gang scheduling
- Bin packing optimisation
- Affinity and anti-affinity rules

#### Cluster Management
- Worker node registration
- Heartbeat mechanism — failure detection
- Automatic task rescheduling on node failure
- Autoscaling simulation

#### Observability
- Real time dashboard — cluster state, task queues, node health
- Metrics — task throughput, scheduling latency, resource utilisation
- gRPC API for task submission and management

### System Design Questions This Answers
| Interview Question | Component |
|---|---|
| Design Kubernetes / Google Borg | Entire project |
| How do distributed nodes agree on state | Raft consensus |
| How do you handle node failures | Heartbeats, automatic rescheduling |
| How do you place workloads efficiently | Resource-aware scheduler |
| How do you handle traffic spikes | Autoscaling simulation |

### Repo Structure
```
atlas/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── raft-implementation.md     # your Raft design decisions
│   └── scheduling-policies.md
├── src/
│   ├── raft/
│   │   ├── node.go
│   │   ├── election.go
│   │   └── replication.go
│   ├── scheduler/
│   │   ├── scheduler.go
│   │   ├── policies.go
│   │   └── placement.go
│   ├── cluster/
│   │   ├── worker.go
│   │   └── heartbeat.go
│   └── api/
│       └── grpc_server.go
├── dashboard/                     # React real time dashboard
├── benchmarks/
└── tests/
```

### Week by Week
| Week | What You Build |
|---|---|
| 1-2 | Raft consensus — leader election, log replication |
| 3-4 | Scheduler — resource aware placement, policies |
| 5-6 | Cluster management — heartbeats, failure recovery |
| 7-8 | Autoscaling, gRPC API, dashboard |

---

## Project 3: LLM Inference Engine
**Duration:** Months 5-7  
**Language:** C++, CUDA, Python  
**Difficulty:** 9.5/10  
**Warning:** Only build this if you go deep on GPU architecture — otherwise it becomes "I copied vLLM"

### What You're Building
A high performance inference serving system for large language models — understanding and implementing the core optimisations that make LLMs fast in production.

### Core Components

#### GPU Layer (the hard part)
- CUDA kernel implementation
- GPU memory hierarchy understanding — HBM, SRAM, registers
- Memory bandwidth optimisation
- Triton kernels for attention

#### Attention Optimisation
- Naive attention baseline — O(N²) memory
- FlashAttention algorithm — tiled computation, O(N) memory
- Benchmark memory usage and latency at different sequence lengths

#### Inference Optimisations
- KV Cache — avoid recomputing past token attention
- Continuous batching — maximise GPU utilisation across requests
- Quantisation — INT8/INT4 to reduce memory footprint
- Speculative decoding

#### Serving Layer
- FastAPI serving endpoint
- Request queue management
- Autoscaling based on GPU utilisation
- Latency and throughput monitoring

### Benchmarks To Show
```
Method              Memory (GB)    Latency (ms)    Throughput (tokens/s)
Naive Attention         12.4           84.2              48,000
Your Implementation      1.2           18.7             219,000
Speedup                10.3x           4.5x               4.6x
```

### System Design Questions This Answers
| Interview Question | Component |
|---|---|
| Design a scalable ML serving platform | Entire project |
| How do you serve a model to 100M users | Autoscaling, continuous batching |
| How do you reduce ML inference costs | Quantisation, KV caching |
| How do you maximise GPU utilisation | Continuous batching |

### Repo Structure
```
llm-inference-engine/
├── README.md                      # benchmarks front and centre
├── docs/
│   ├── gpu-architecture.md        # show you understand the hardware
│   ├── flash-attention.md         # your explanation of the algorithm
│   └── optimisations.md
├── src/
│   ├── kernels/
│   │   ├── attention.cu           # CUDA kernel
│   │   └── flash_attn.py          # Triton implementation
│   ├── inference/
│   │   ├── kv_cache.py
│   │   ├── batching.py
│   │   └── quantisation.py
│   └── serving/
│       └── api.py
├── benchmarks/
│   ├── run_benchmarks.py
│   └── results/
└── tests/
```

### Week by Week
| Week | What You Build |
|---|---|
| 1-2 | GPU architecture study, naive attention baseline |
| 3-4 | FlashAttention implementation in Triton |
| 5-6 | KV cache, continuous batching, quantisation |
| 7-8 | Serving layer, benchmarks, docs |

---

## Project 4: AI API Management Platform
**Duration:** Months 7-9  
**Language:** Python (FastAPI), Go (gateway core), React (dashboard)  
**Difficulty:** 9.8/10

### What You're Building
A production-grade API gateway with AI-powered anomaly detection, intelligent rate limiting, and full developer tooling — think Kong + Postman + Datadog combined.

### Core Components

#### Gateway Core
- Reverse proxy — route requests to backend services
- Authentication — JWT, API keys, OAuth2
- Rate limiting from scratch — token bucket, sliding window, leaky bucket algorithms
- Request/response transformation
- Load balancing

#### AI Layer (the differentiator)
- Anomaly detection on traffic patterns — detect abuse, DDoS, unusual behaviour
- Learns normal traffic patterns per API endpoint
- Alerts on deviations with confidence scores
- Predicts traffic spikes before they happen

#### Developer Tooling
- API versioning
- Mock servers for testing
- Request replay
- SDK generation
- Performance monitoring per endpoint

#### Analytics Pipeline
- Real time request logging
- Latency percentiles — p50, p95, p99
- Error rate tracking
- Geographic traffic distribution
- Dashboard with live updates

### System Design Questions This Answers
| Interview Question | Component |
|---|---|
| Design an API Gateway | Entire project |
| Design a rate limiter | Token bucket, sliding window implementation |
| How do you secure APIs at scale | Authentication layer |
| How do you detect API abuse | AI anomaly detection |
| How do you process millions of API calls | Analytics pipeline |

### Repo Structure
```
ai-api-platform/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── rate-limiting-algorithms.md    # explain all 3 algorithms
│   └── anomaly-detection.md
├── src/
│   ├── gateway/
│   │   ├── proxy.go
│   │   ├── auth.go
│   │   └── rate_limiter.go            # all 3 algorithms from scratch
│   ├── ai/
│   │   ├── anomaly_detector.py
│   │   └── traffic_predictor.py
│   ├── analytics/
│   │   └── pipeline.py
│   └── api/
│       └── management_api.py
├── dashboard/                         # React live dashboard
├── tests/
└── docker-compose.yml
```

### Week by Week
| Week | What You Build |
|---|---|
| 1-2 | Gateway core — proxy, routing, auth |
| 3-4 | Rate limiting — all 3 algorithms from scratch |
| 5-6 | AI anomaly detection, traffic prediction |
| 7-8 | Developer tooling, analytics pipeline, dashboard |

---

## Month 10: Polish and Presentation

### Every Project Must Have
- [ ] Clean README with architecture diagram
- [ ] Live demo or video walkthrough
- [ ] Benchmark results with real numbers
- [ ] Design decisions doc — why you made each choice
- [ ] What you'd do differently at Google scale
- [ ] Tests — unit, integration, load tests
- [ ] CI/CD pipeline
- [ ] Deployed and accessible

### Blog Posts (one per project)
Write a technical blog post for each project covering:
- The problem you were solving
- The hardest technical challenge
- Key design decisions and trade-offs
- What you learned
- What you'd do at 10x, 100x scale

Post on: personal site, Medium, Dev.to, LinkedIn

### GitHub Profile
- Pin all 4 projects
- Consistent commit history — commit daily
- Meaningful commit messages
- Use PRs even for solo work — shows professional workflow

---

## The Full System Design Coverage

By completing all 4 projects you will have lived the answers to these interview questions:

| Classic Big 4 Question | Your Project |
|---|---|
| Design a distributed database | Project 1 |
| Design Google Spanner | Project 1 |
| Design a distributed cache | Project 1 — buffer pool |
| Design Google Borg / Kubernetes | Project 2 |
| Design a job scheduling system | Project 2 |
| Design a distributed lock | Project 2 — Raft |
| Design an ML serving platform | Project 3 |
| Design a system to serve 100M users | Project 3 |
| Design an API Gateway | Project 4 |
| Design a rate limiter | Project 4 |
| Design a monitoring system | Project 4 — analytics |

---

## Your Story For Big 4 Interviews

> "I'm an AI engineer who understands systems from the storage layer up to ML infrastructure and developer products. I've built a database engine, a distributed orchestrator, an LLM inference engine, and an API platform — all from scratch. I've seen enterprise systems at BT and I know how to build for production."

That is not a graduate story. That is a mid-level engineer story told by a graduate.

---

## Leetcode Alongside This

Don't neglect this — the projects get you the interview, Leetcode gets you through it.

| Month | Leetcode Focus |
|---|---|
| 1-2 | Arrays, strings, hashmaps — easy/medium |
| 3-4 | Trees, graphs, BFS/DFS — medium |
| 5-6 | Dynamic programming — medium/hard |
| 7-8 | System design problems — Grokking the System Design |
| 9-10 | Hard problems, mock interviews |

Target: 200+ problems solved, 70% medium, 30% hard by month 10.

---

*Built by a BEng AI graduate with BT placement experience targeting Google, Meta, Amazon, Microsoft.*
