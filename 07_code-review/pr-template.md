# Staff Engineer PR Test

Every pull request must answer all 10 questions before merging.
If a feature cannot answer all ten — it does not get merged.

---

## The 10 questions

**1. What problem are we solving?**
State the problem in one sentence. If you can't, the feature isn't ready.

**2. Why now?**
Why is this the right time to build this? What unblocks if we do?

**3. What alternatives were considered?**
Name at least two. Reference the ADR if one exists.

**4. Why was this chosen?**
What evidence supports this choice over the alternatives?

**5. What metrics improve?**
Name the specific metric and the expected delta. If no metric improves, the feature has no measurable value.

**6. How can it fail?**
Name at least three failure modes. What is the blast radius of each?

**7. How do we observe it?**
What logs, metrics, or traces prove it is working correctly in production?

**8. How do we test it?**
Unit tests, integration tests, chaos tests. What is the coverage?

**9. How does it scale?**
What breaks first as load grows? At what order of magnitude?

**10. What technical debt does it introduce?**
Be honest. Every shortcut taken now is a cost paid later.

---

## How to use this

Before opening a PR, write answers to all 10 questions in the PR description.
A reviewer who finds a question unanswered should request changes, not approve.

This is not bureaucracy. It is the minimum bar for engineering maturity.

---

## Example: Token Bucket Rate Limiter

1. **Problem**: The gateway has no protection against clients sending unlimited requests.
2. **Why now**: Required before any public endpoint is exposed.
3. **Alternatives**: Sliding window (more accurate, more memory), leaky bucket (smooth output). All three implemented — see ADR-001.
4. **Why chosen**: Token bucket allows legitimate bursts while bounding sustained rate. Most appropriate for general API use.
5. **Metrics**: `atlas_requests_total{status="rate_limited"}` — currently 0, will show rate limiting activity.
6. **Failure modes**: (a) State lost on restart — counters reset, burst window opens. (b) Distributed instances don't share state — each instance enforces independently. (c) Clock skew — refill rate slightly off under NTP correction.
7. **Observability**: `atlas_requests_total` labelled by status. `retry_after_ms` in response headers.
8. **Tests**: 7 unit tests including concurrent load test. 1 chaos test (DDoS simulation).
9. **Scale**: O(1) per check, O(clients) memory. Breaks at ~10M concurrent clients on a single instance.
10. **Debt**: Distributed rate limiting not implemented. Documented in ROADMAP.
