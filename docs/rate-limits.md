# Rate limits

Limits are enforced per **API key** and per **OAuth client** using token buckets. Headers on every response expose remaining capacity so clients can slow down before hitting `429`.

---

## Quotas

Figures are **requests per rolling minute** unless your order form states otherwise. **Your dashboard is the source of truth** for contracted production limits.

| Tier | `GET` | Writes (`POST`, `PATCH`, `DELETE`) | Burst |
|------|-------|--------------------------------------|--------|
| Sandbox (default) | 120 | 60 | Within bucket |
| Standard production | 600 | 120 | Per agreement |

---

## Headers

| Header | Meaning |
|--------|---------|
| `X-Orion-RateLimit-Limit` | Ceiling for this window |
| `X-Orion-RateLimit-Remaining` | Estimated remaining |
| `X-Orion-RateLimit-Reset` | Unix time when the bucket refills |
| `Retry-After` | Seconds to wait (on `429`) |

**`200` excerpt**

```http
HTTP/1.1 200 OK
X-Orion-RateLimit-Limit: 120
X-Orion-RateLimit-Remaining: 84
X-Orion-RateLimit-Reset: 1747846920
```

**`429` excerpt**

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 3
X-Orion-RateLimit-Limit: 120
X-Orion-RateLimit-Remaining: 0
X-Orion-RateLimit-Reset: 1747846920
```

```json
{
  "error": {
    "type": "rate_limit_error",
    "code": "too_many_requests",
    "message": "Rate limit exceeded. Retry after the time indicated in Retry-After.",
    "request_id": "req_01HR4T3L1M1T"
  }
}
```

---

## Retries

| Response | Action |
|----------|--------|
| `429` | Sleep `Retry-After` (or ≥ **1s** with jitter if absent) |
| `503` | Exponential backoff + jitter; cap per your SLO |
| `500` | Few retries; confirm side effects on writes |

```text
delay = min(cap, base * 2^attempt) + random_jitter(0, 250ms)
```

Cache seldom-changing reads for short intervals. Prefer push or scheduled pulls over hot polling. Parallelism should stay within your allocated RPS.

---

## Usage patterns

| Workload | Guidance |
|----------|-----------|
| Transaction history | `limit` ≤ **100**; one cursor chain per export |
| Balances | Avoid > **1/s** per account unless contracted |
| Analytics | Align batch jobs to a single `as_of`; responses may be cached |

---

## Increases

Share expected peak RPS, endpoint mix, and regions with your account manager. Uplifts sometimes need a short architecture review.

---

## See also

- [Errors](errors.md)
- [Quickstart](quickstart.md)
- [Authentication](authentication.md)
