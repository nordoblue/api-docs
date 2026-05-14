# Transactions and accounts API

Accounts, balances, transactions, and read-only portfolio analytics under `/v1`.

---

## Conventions

| Item | Value |
|------|--------|
| Base path | `/v1` |
| Media type | `application/json; charset=utf-8` |
| Money | Decimal **string** + ISO 4217 `currency` |
| Times | RFC 3339 UTC |

**Hosts**

- Sandbox: `https://api.sandbox.orion-ledger.example`
- Production: `https://api.orion-ledger.example`

Examples below use sandbox.

---

## Accounts

### List accounts

```http
GET /v1/accounts
```

| Query | Type | Description |
|-------|------|-------------|
| `status` | string | `active`, `frozen`, `closed` |
| `type` | string | `cash`, `credit`, `investment` |
| `limit` | integer | ≤ **100** |
| `starting_after` | string | Cursor |

```bash
curl -sS -G "https://api.sandbox.orion-ledger.example/v1/accounts" \
  --data-urlencode "status=active" \
  --data-urlencode "limit=25" \
  -H "Authorization: Bearer $ORION_API_KEY" \
  -H "X-Orion-Request-Id: $(uuidgen)"
```

**`200 OK`**

```json
{
  "object": "list",
  "data": [
    {
      "id": "acct_01HABC",
      "object": "account",
      "status": "active",
      "type": "cash",
      "currency": "USD",
      "label": "Operating",
      "created_at": "2026-04-01T12:00:00.000Z"
    }
  ],
  "has_more": false,
  "next_cursor": null
}
```

---

### Retrieve account

```http
GET /v1/accounts/{account_id}
```

```bash
curl -sS "https://api.sandbox.orion-ledger.example/v1/accounts/acct_01HABC" \
  -H "Authorization: Bearer $ORION_API_KEY" \
  -H "X-Orion-Request-Id: $(uuidgen)"
```

**`200 OK`**

```json
{
  "id": "acct_01HABC",
  "object": "account",
  "status": "active",
  "type": "cash",
  "currency": "USD",
  "label": "Operating",
  "metadata": {
    "cost_center": "FIN-01"
  },
  "created_at": "2026-04-01T12:00:00.000Z"
}
```

---

## Balances

### Account balance

```http
GET /v1/accounts/{account_id}/balance
```

| Field | Meaning |
|-------|---------|
| `posted` | Ledger total |
| `available` | Spendable / transferable now |

```bash
curl -sS "https://api.sandbox.orion-ledger.example/v1/accounts/acct_01HABC/balance" \
  -H "Authorization: Bearer $ORION_API_KEY" \
  -H "X-Orion-Request-Id: $(uuidgen)"
```

**`200 OK`**

```json
{
  "object": "balance",
  "account_id": "acct_01HABC",
  "currency": "USD",
  "posted": {
    "value": "15432.77",
    "as_of": "2026-05-14T18:00:00.000Z"
  },
  "available": {
    "value": "15200.00",
    "as_of": "2026-05-14T18:00:00.000Z"
  }
}
```

---

## Transactions

### List transactions

```http
GET /v1/transactions
```

| Query | Type | Description |
|-------|------|-------------|
| `account_id` | string | Touches this account |
| `status` | string | `pending`, `posted`, `failed`, `reversed` |
| `type` | string | `transfer`, `fee`, `fx`, `adjustment` |
| `created_gte` | timestamp | Inclusive lower bound |
| `created_lte` | timestamp | Inclusive upper bound |
| `limit` | integer | Page size |
| `starting_after` | string | Cursor |

```bash
curl -sS -G "https://api.sandbox.orion-ledger.example/v1/transactions" \
  --data-urlencode "account_id=acct_01HABC" \
  --data-urlencode "limit=25" \
  -H "Authorization: Bearer $ORION_API_KEY" \
  -H "X-Orion-Request-Id: $(uuidgen)"
```

**`200 OK`**

```json
{
  "object": "list",
  "data": [
    {
      "id": "txn_01HJ89ABCDEF",
      "object": "transaction",
      "status": "posted",
      "type": "transfer",
      "amount": { "value": "250.00", "currency": "USD" },
      "from_account_id": "acct_01HABC",
      "to_account_id": "acct_01HDEF",
      "reference": "payroll-batch-14",
      "created_at": "2026-05-14T19:01:02.010Z",
      "posted_at": "2026-05-14T19:01:02.055Z"
    }
  ],
  "has_more": true,
  "next_cursor": "txn_01HJ89ABCDEF"
}
```

---

### Create transaction

```http
POST /v1/transactions
```

| Header | Required |
|--------|----------|
| `Authorization` | Yes |
| `Content-Type: application/json` | Yes |
| `Idempotency-Key` | Yes |

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `type` | string | Yes | `transfer`, `fee`, `adjustment` |
| `amount` | object | Yes | `value`, `currency` |
| `from_account_id` | string | Conditional | Debit source |
| `to_account_id` | string | Conditional | Credit destination |
| `reference` | string | No | Appears in exports |
| `metadata` | object | No | ≤ 16 keys |

```bash
curl -sS -X POST "https://api.sandbox.orion-ledger.example/v1/transactions" \
  -H "Authorization: Bearer $ORION_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "X-Orion-Request-Id: $(uuidgen)" \
  -d '{
    "type": "transfer",
    "amount": { "value": "100.00", "currency": "USD" },
    "from_account_id": "acct_01HABC",
    "to_account_id": "acct_01HDEF",
    "reference": "invoice-4421"
  }'
```

**`201 Created`**

```json
{
  "id": "txn_01HJ89ABCDEF",
  "object": "transaction",
  "status": "posted",
  "type": "transfer",
  "amount": { "value": "100.00", "currency": "USD" },
  "from_account_id": "acct_01HABC",
  "to_account_id": "acct_01HDEF",
  "reference": "invoice-4421",
  "created_at": "2026-05-14T18:22:11.003Z",
  "posted_at": "2026-05-14T18:22:11.047Z"
}
```

---

### Retrieve transaction

```http
GET /v1/transactions/{transaction_id}
```

```bash
curl -sS "https://api.sandbox.orion-ledger.example/v1/transactions/txn_01HJ89ABCDEF" \
  -H "Authorization: Bearer $ORION_API_KEY" \
  -H "X-Orion-Request-Id: $(uuidgen)"
```

---

## Portfolio analytics

Summary responses are cached briefly; treat timestamps on the payload as authoritative for that response.

### Summary

```http
GET /v1/analytics/portfolio/summary
```

| Query | Type | Description |
|-------|------|-------------|
| `base_currency` | string | Reporting currency |
| `as_of` | timestamp | Valuation time |

```bash
curl -sS -G "https://api.sandbox.orion-ledger.example/v1/analytics/portfolio/summary" \
  --data-urlencode "base_currency=USD" \
  -H "Authorization: Bearer $ORION_API_KEY" \
  -H "X-Orion-Request-Id: $(uuidgen)"
```

**`200 OK`**

```json
{
  "object": "portfolio_summary",
  "base_currency": "USD",
  "as_of": "2026-05-14T18:00:00.000Z",
  "total_market_value": { "value": "482910.12", "currency": "USD" },
  "day_pnl": { "value": "1240.55", "currency": "USD" },
  "allocation": [
    { "asset_class": "equity", "weight": "0.52" },
    { "asset_class": "fixed_income", "weight": "0.31" },
    { "asset_class": "cash", "weight": "0.17" }
  ]
}
```

---

## Route summary

| Route | Method | Success |
|-------|--------|---------|
| `/v1/accounts` | GET | `200` |
| `/v1/accounts/{id}` | GET | `200` |
| `/v1/accounts/{id}/balance` | GET | `200` |
| `/v1/transactions` | GET | `200` |
| `/v1/transactions` | POST | `201` |
| `/v1/transactions/{id}` | GET | `200` |
| `/v1/analytics/portfolio/summary` | GET | `200` |

---

## See also

- [Authentication](authentication.md)
- [Errors](errors.md)
- [Rate limits](rate-limits.md)
- [Quickstart](quickstart.md)
