# Learning Resources

Papers, books, and resources that directly informed the projects in this portfolio.

---

## Papers Read

### Database Engine
- **Architecture of a Database System** — Hellerstein, Stonebraker, Hamilton (2007)
  Informed the overall layer structure: storage, buffer pool, concurrency, query processing.

- **The Design and Implementation of Modern Column-Oriented Database Systems** — Abadi et al.
  Read to understand what we're NOT building and why row-store is right for OLTP.

- **A Critique of ANSI SQL Isolation Levels** — Berenson et al. (1995)
  Informed the MVCC visibility rules and snapshot isolation implementation.

- **Neo: A Learned Query Optimizer** — Marcus et al. (2019)
  Direct inspiration for the ML optimizer. The paper uses deep reinforcement learning; we used logistic regression as a simpler baseline.

### Distributed Scheduler
- **In Search of an Understandable Consensus Algorithm (Raft)** — Ongaro & Ousterhout (2014)
  The primary reference for the Raft implementation. Every state transition in the code maps to a section of this paper.

- **Large-scale cluster management at Google with Borg** — Verma et al. (2015)
  Informed the scheduling policies and resource model. Borg uses a push model with resource-aware placement — same as our implementation.

### LLM Inference
- **FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness** — Dao et al. (2022)
  Direct implementation reference. The tiling algorithm in `flash_attention.py` follows this paper.

- **Efficient Memory Management for Large Language Model Serving with PagedAttention** — Kwon et al. (2023)
  Read to understand KV cache management. We implemented a simpler LRU cache rather than paged attention.

- **Orca: A Distributed Serving System for Transformer-Based Generative Models** — Yu et al. (2022)
  Informed the continuous batching implementation.

---

## Books

- **Database Internals** — Alex Petrov (2019)
  Best practical reference for storage engine implementation. Chapters on B+ Trees, WAL, and MVCC directly informed the database engine.

- **Designing Data-Intensive Applications** — Martin Kleppmann (2017)
  Background reading for distributed systems concepts. Chapters on replication and consensus informed the scheduler.

- **The Google SRE Book** — Beyer et al. (2016)
  Informed the observability approach across all projects. The observability contract in `engineering-playbook/05_observability/` is based on SRE principles.

---

## Courses

- **CMU 15-445 Database Systems** — Andy Pavlo
  Watched lectures on buffer pool management, B+ Trees, and query execution. The buffer pool implementation follows the CMU project structure.

---

## What I Would Read Next

- **Designing Distributed Systems** — Brendan Burns — for more distributed patterns
- **The Art of Multiprocessor Programming** — Herlihy & Shavit — for lock-free data structures
- **Attention Is All You Need** — Vaswani et al. — the original transformer paper
