# Chaos Engineering

> Every system has failure modes. The question is whether you discover them in a chaos experiment or in production at 3am.

## What chaos engineering is

Chaos engineering is the practice of deliberately injecting failures into a system to verify that it behaves correctly under adverse conditions.

It is not random destruction. It is a scientific experiment:
1. Form a hypothesis about system behaviour under failure
2. Define the experiment (what to inject, how to measure)
3. Run the experiment in a controlled environment
4. Compare actual behaviour to expected behaviour
5. Document the finding — pass or fail

## Every chaos experiment must document

- **Hypothesis**: what do you expect to happen?
- **Method**: what failure are you injecting?
- **Expected behaviour**: what should the system do?
- **Actual behaviour**: what did it actually do?
- **Lessons learned**: what does this tell you about the system?

A FAIL result is not a bad outcome. It is a finding. The worst outcome is not running the experiment at all.

## Chaos experiments in this portfolio

| Project | Experiment | Finding |
|---|---|---|
| Database Engine | WAL corruption (truncated record) | FAIL: WAL reader crashes on truncated trailing record. Fix: wrap `_read_all()` in try/except. |
| Distributed Scheduler | Raft leader failure | PASS: new leader elected, cluster resumes |
| LLM Inference | KV cache eviction under pressure | PASS: LRU eviction correct, no crash |
| API Platform | DDoS simulation (1000 concurrent) | PASS: rate limiter holds, 100% accurate |
| Atlas IDP | Deployment crash mid-pipeline | PASS: rollback triggered, isolation correct |

## The WAL finding

The WAL chaos experiment found a real bug: `WALManager.__init__` reads all records eagerly on startup. A truncated trailing record raises `ValueError` before `recover()` is called.

This means the database cannot restart after a mid-write crash — the exact scenario WAL is designed to handle.

**Fix**: wrap each record read in `_read_all()` with `try/except (struct.error, ValueError)` and stop iteration at the first corrupt record. This is how SQLite and PostgreSQL handle it.

**Status**: documented as technical debt. Fix is small (5 lines). Tracked in ROADMAP.

This is the value of chaos engineering: the unit tests all passed. The chaos test found the bug.

## Failure scenarios to test for every project

| Category | Scenario |
|---|---|
| Storage | Corrupt file mid-write |
| Storage | Disk full during write |
| Network | Partition between nodes |
| Network | High latency (500ms+) |
| Process | Crash mid-transaction |
| Process | Crash during leader election |
| Memory | OOM during request processing |
| Load | 10x normal traffic |
| Load | All clients retry simultaneously |
| Dependency | Downstream service unavailable |
