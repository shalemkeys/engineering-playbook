# Security Review Checklist

Used before marking any project as complete.

---

## For Every Project

- [ ] Threat model written in `security/threat-model.md`
- [ ] Known vulnerabilities documented honestly (not hidden)
- [ ] No credentials or secrets committed to the repo
- [ ] `.gitignore` excludes `.env` files
- [ ] Dependencies checked for known CVEs

---

## For HTTP APIs

- [ ] Authentication documented (implemented or explicitly out of scope)
- [ ] Input validation in place (Pydantic / Go struct tags)
- [ ] CORS policy documented
- [ ] JWT secret comes from environment variable, not hardcode
- [ ] Rate limiting in place or documented as missing

---

## For Databases

- [ ] SQL injection surface documented
- [ ] Parameterised queries or explicit note that they're not implemented
- [ ] Data at rest encryption status documented
- [ ] Authentication and privilege model documented

---

## Portfolio Security Status

| Project | Threat Model | Known Issues |
|---|---|---|
| atlas-database-engine | ✅ Written | WAL truncation bug, no auth, no SQL injection protection |
| atlas-scheduler | ✅ Written | No auth, no TLS, no rate limiting on API |
| atlas-llm-inference | Not written | No auth on serving endpoint |
| atlas-api-platform | ✅ Written | Leaky bucket off-by-one, hardcoded JWT secret |
| atlas-idp | Not written | JWT secret hardcoded, CORS allows all origins |
| atlas-shop | Partial | .env files excluded from git, JWT secret in env |

All known issues are documented in the respective `security/threat-model.md` files. None are hidden.
