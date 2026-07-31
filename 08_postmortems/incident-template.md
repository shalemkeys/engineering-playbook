# Postmortem Template

> Blameless. Honest. Actionable.

---

## Incident summary

**Date**: YYYY-MM-DD
**Duration**: X hours Y minutes
**Severity**: P1 (total outage) / P2 (degraded) / P3 (minor)
**Services affected**:
**On-call engineer**:

## Timeline

| Time | Event |
|---|---|
| HH:MM | First alert fired |
| HH:MM | Engineer paged |
| HH:MM | Root cause identified |
| HH:MM | Mitigation applied |
| HH:MM | Service restored |

## Root cause

One paragraph. What actually caused the incident?

## Contributing factors

- What made this harder to detect?
- What made this harder to fix?
- What assumptions were wrong?

## What went well

- What worked as designed?
- What helped the response?

## What went wrong

- What failed?
- What slowed the response?

## Action items

| Action | Owner | Due date | Status |
|---|---|---|---|
| Fix X | @engineer | YYYY-MM-DD | Open |
| Add alert for Y | @engineer | YYYY-MM-DD | Open |
| Document Z | @engineer | YYYY-MM-DD | Open |

## Lessons learned

What would you tell a new engineer joining the team about this incident?

---

## Portfolio postmortem: WAL corruption finding

**Date**: 2026-07-07
**Severity**: P1 (would cause total outage on restart after crash)
**Discovered by**: chaos experiment `chaos/wal_corruption.py`

**Root cause**: `WALManager.__init__` reads all records eagerly. A truncated trailing record raises `ValueError` before `recover()` is called. The database cannot restart after a mid-write crash.

**Contributing factors**:
- Unit tests only test clean WAL files — no test for truncated records
- The `_read_all()` method has no error handling for corrupt records

**What went well**:
- Chaos experiment caught the bug before it reached production
- The fix is small and well-understood

**Action items**:
- Wrap `_read_all()` record parsing in `try/except (struct.error, ValueError)`, stop at first corrupt record
- Add unit test: write WAL, truncate last N bytes, verify recovery succeeds

**Lessons learned**:
- Unit tests prove correctness on happy paths. Chaos tests prove correctness on failure paths. Both are required.
- WAL correctness requires hardening both the write path (fsync) and the read path (corrupt record tolerance).
