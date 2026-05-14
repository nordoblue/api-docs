# Errors

Failed calls return JSON with a stable **`code`**, a **`type`** bucket, and a **`message`** you can show operators. Prefer branching logic on `code`.

---

## Shape

```json
{
  "error": {
    "type": "invalid_request",
    "code": "amount_too_small",
    "message": "Amount must be at least 0.01 in the given currency.",
    "request_id": "req_01HSUPP0RT1D",
    "doc_url": "https://docs.orion-ledger.example/errors/amount_too_small"
  }
}
```

| Field | Role |
|-------|------|
| `type` | Category for coarse handling |
| `code` | Stable for automation |
| `message` | Human-readable; wording may evolve |
| `request_id` | Echo of `X-Orion-Request-Id` when sent |
| `doc_url` | Optional deep link |

Validation:

```json
{
  "error": {
    "type": "invalid_request",
    "code": "parameter_invalid",
    "message": "One or more parameters are invalid.",
    "request_id": "req_01HVALID4T10N",
    "details": [
      {
        "field": "from_account_id",
        "issue": "must reference an active account"
      }
    ]
  }
}
```

---

## Types

| `type` | Typical HTTP | Meaning |
|--------|--------------|---------|
| `invalid_request` | `400` | Payload, parameters, or business rule |
| `authentication_error` | `401` | Credential missing or invalid |
| `permission_error` | `403` | Authenticated, not permitted |
| `not_found` | `404` | Missing or invisible resource |
| `conflict` | `409` | Idempotency or state conflict |
| `rate_limit_error` | `429` | Quota exceeded |
| `api_error` | `500` | Server fault |

---

## HTTP status

| Status | Use | Retry? |
|--------|-----|--------|
| `200` | Read success | — |
| `201` | `POST /transactions` accepted | — |
| `400` | Fix the request | No |
| `401` | Fix auth | No |
| `403` | Scope or account state | No |
| `404` | Wrong id or environment | No |
| `409` | New idempotency key | No |
| `429` | After `Retry-After` | Yes |
| `500` / `503` | Backoff, bounded | Yes |

---

## Payloads

**`409` — idempotency**

```json
{
  "error": {
    "type": "conflict",
    "code": "idempotency_key_mismatch",
    "message": "This Idempotency-Key was used with a different request body.",
    "request_id": "req_01HCONFL1CT"
  }
}
```

**`400` — insufficient funds**

```json
{
  "error": {
    "type": "invalid_request",
    "code": "insufficient_funds",
    "message": "Available balance on the source account is too low for this transfer.",
    "request_id": "req_01H1NSUFF1C1NT"
  }
}
```

**`429` — rate limit**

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

Headers (see [Rate limits](rate-limits.md)):

```http
Retry-After: 2
X-Orion-RateLimit-Remaining: 0
```

---

## Remediation

| Signal | Where to look |
|--------|----------------|
| Repeated `400` on transfers | Currency scale, account pair rules |
| `404` on a known id | Environment, tenant, soft-deleted resource |
| `409` after client retry | Idempotency key reused with altered JSON |
| `429` | Spread traffic; honor headers |
| `500` spikes | Backoff; open ticket with `request_id` |

**Client hygiene:** persist `request_id` in logs; retry **GET** freely; retry **POST** only with the same idempotency key and payload; handle unknown `code` by `type`.

---

## See also

- [Authentication](authentication.md)
- [Rate limits](rate-limits.md)
- [Transactions and accounts API](transactions-api.md)
