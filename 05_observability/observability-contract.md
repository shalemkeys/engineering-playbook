# Observability Contract

The same observability standard applies to every project in this portfolio.
An interviewer should be able to ask "how would you debug this in production?" and get a specific answer.

## Metrics (Prometheus)

Every service exports these metrics:

| Metric | Type | Labels | What it measures |
|---|---|---|---|
| `{service}_requests_total` | Counter | status | Total requests by outcome |
| `{service}_request_duration_seconds` | Histogram | — | End-to-end latency |
| `{service}_errors_total` | Counter | type | Errors by category |
| `{service}_queue_depth` | Gauge | — | Pending work |
| `{service}_active_requests` | Gauge | — | In-flight requests |

Latency buckets: `[0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0]`

## Logging

All logs are structured JSON with these fields:

```json
{
  "timestamp": "2026-07-07T10:00:00Z",
  "level": "error",
  "service": "payment-service",
  "request_id": "req-abc123",
  "message": "stripe timeout after 5s",
  "deployment_id": "dep-xyz789",
  "commit_sha": "a1b2c3d"
}
```

Rules:
- Every request has a `request_id` (UUID, propagated through all downstream calls)
- Every log line at ERROR or above includes the `deployment_id` if one is active
- No PII in logs — user IDs only, never names or emails
- Log levels: DEBUG (local only), INFO (normal operation), WARN (degraded), ERROR (action required), FATAL (service down)

## Tracing

Every request path is traceable:

```
request_id: req-abc123
  → gateway (12µs)
  → rate_limiter (1µs)
  → backend (8ms)
    → database (6ms)
      → buffer_pool (0.1ms)
      → btree_lookup (0.3ms)
```

## Health checks

Every service exposes `GET /health` returning:

```json
{
  "status": "ok",
  "version": "1.2.3",
  "uptime_seconds": 3600,
  "dependencies": {
    "database": "ok",
    "cache": "ok"
  }
}
```

Status is `"ok"` or `"degraded"` or `"down"`. Never just an HTTP 200 with no body.

## Performance budgets

| Project | Operation | Budget |
|---|---|---|
| Database Engine | Single row lookup | < 1ms |
| Distributed Scheduler | Task scheduling decision | < 50ms |
| LLM Inference | Time to first token | < 500ms |
| API Platform | Gateway overhead | < 5ms p99 |
| Atlas IDP | Log search (1M entries) | < 500ms |

If a budget is exceeded, it is a regression. Regressions block merges.

## The "3am test"

For every component, answer: if this breaks at 3am, what do you look at first?

- Database Engine: WAL file size, buffer pool hit rate, slow query log
- Distributed Scheduler: leader election events, task queue depth, worker health
- LLM Inference: queue depth, TTFT p99, active requests vs max batch size
- API Platform: rate limit hit rate, anomaly detector alerts, error rate per endpoint
- Atlas IDP: deployment success rate, log ingestion lag, AI analysis latency
