# Benchmarking Guide

## Principles

**Benchmark what you actually built, not what you wish you built.**

Every benchmark in this portfolio was run on real hardware (Intel Core Ultra 5 135U, Windows 11) and the results are reported honestly — including cases where the implementation loses to the baseline.

---

## What Makes a Good Benchmark

1. **Reproducible** — anyone can run it with `python benchmarks/run_benchmarks.py` or `go test -bench=.`
2. **Honest** — report the cases where you lose, not just where you win
3. **Contextualised** — explain what the number means and what it doesn't
4. **Hardware-documented** — the same code runs differently on different hardware

---

## What Each Project Benchmarks

### atlas-database-engine
- B+ Tree insert throughput (100k keys)
- B+ Tree point lookup (10k queries)
- B+ Tree range scan (1k rows from 100k)
- ML optimizer vs cost-based accuracy
- End-to-end query latency

### atlas-scheduler
- Task submission throughput
- Scheduling cycle time per policy (FIFO, Priority, Round-Robin)
- Failure recovery time (rescheduling 100 tasks)

### atlas-llm-inference
- Naive vs FlashAttention latency at seq_len 64, 128, 256, 512
- Memory usage comparison
- Quantisation error and compression ratio
- Continuous batching throughput at batch sizes 1, 2, 4, 8

### atlas-api-platform
- Rate limiter throughput (all 3 algorithms)
- Rate limiter accuracy
- Anomaly detector latency
- Canary routing accuracy
- Full gateway pipeline latency

---

## Honest Findings Across Projects

| Project | Finding |
|---|---|
| Database Engine | ML optimizer does not beat cost model on synthetic data |
| LLM Inference | FlashAttention is slower than naive at short seq lengths on CPU |
| API Platform | Leaky bucket allows 10% over-limit due to off-by-one |
| Scheduler | FIFO is 7x slower than Priority due to O(n log n) sort per cycle |

These findings are reported in each project's `performance/analysis.md`.

---

## How to Run All Benchmarks

```bash
# Database Engine
cd atlas-database-engine
python benchmarks/run_benchmarks.py

# Scheduler
cd atlas-scheduler
go test ./internal/scheduler/ -bench=. -benchtime=3s

# LLM Inference
cd atlas-llm-inference
python benchmarks/run_benchmarks.py

# API Platform
cd atlas-api-platform
python benchmarks/run_benchmarks.py
```
