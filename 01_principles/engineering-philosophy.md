# Engineering Philosophy

> Build it like an engineer, document it like a researcher, measure it like an SRE, review it like a Staff Engineer, explain it like a teacher.

## The one principle for every feature

Every line of code must support one of five outcomes:

```
Improved correctness
Improved performance
Improved reliability
Improved maintainability
Deeper understanding
```

If a feature does not measurably contribute to one of those five — remove it.

## What separates engineers from coders

Most people write code. Engineers leave evidence.

The complete artifact set for any serious engineering work:

- Code
- ADRs (Architecture Decision Records) — why this, not that
- RFCs — written before implementation, not after
- Benchmarks — honest numbers, including where you lose
- Chaos experiments — what breaks and what the system does about it
- Postmortems — what went wrong and what changed
- Design evolution — the wrong turns, not just the final answer

## On honesty in benchmarks

Never cherry-pick numbers. The benchmark that shows where you lose is more valuable than the one that shows where you win.

Examples from this portfolio:
- ML optimizer does not beat cost-based on synthetic data — documented honestly
- FlashAttention speedup is 1.16x on CPU, not 5-10x — GPU numbers noted separately
- WAL reader crashes on truncated records — documented as technical debt, not hidden

An interviewer who finds a flaw you already documented trusts you more than one who finds a flaw you didn't know about.

## On YAGNI

Build what the problem requires. Not what might be needed. Not what would be impressive.

Examples of YAGNI applied in this portfolio:
- TF-IDF retrieval instead of a vector database — the problem doesn't require semantic embeddings
- In-process ring buffer instead of Kafka — the problem doesn't require horizontal scaling
- Adjacency list instead of Neo4j — the problem requires demonstrating graph algorithms, not ops knowledge

The interface is always designed so the YAGNI choice can be replaced. That's the difference between YAGNI and cutting corners.

## On fail fast

Validate at the boundary. Reject invalid input immediately. Never let bad data propagate deep into the system.

Applied in this portfolio:
- Gateway rejects invalid JWT at the auth stage, not at the backend
- Deployment engine rejects invalid state transitions immediately (ValueError)
- Rate limiter returns retry_after_ms so clients know exactly when to retry

## On separation of concerns

Each component has one job. The gateway doesn't know about rate limiting algorithms. The rate limiter doesn't know about JWT. The anomaly detector doesn't know about canary releases.

This is what makes each component independently testable, replaceable, and explainable.
