---
title: AI Integration Skill
sidebar_label: Skills
sidebar_position: 0
---

# Bybit Pay — AI Integration Skill

> Single-file reference for AI-assisted merchant integration of Bybit Pay QR Payment APIs.

---

## Products Overview

| Product | Use Case | Key Flow |
|:--------|:---------|:---------|
| **QR Payment** | One-time scan-to-pay | Create order → Display QR → Webhook notify |

Supported currencies: **EURC and USDC only**. Set `currencyType` to `crypto` for both.

Base URL:
- Mainnet: `https://api.bybit.eu`
- Testnet: `https://api-testnet.bybit.eu`

---

## Authentication

QR Payment uses Bybit standard API authentication.

### Required Headers

```http
X-BAPI-API-KEY:     {your_api_key}
X-BAPI-TIMESTAMP:   {unix_ms}          # milliseconds, e.g. 1736233200000
X-BAPI-SIGN:        {signature}
X-BAPI-RECV-WINDOW: 5000               # default 5000ms, max 10000ms
Content-Type:       application/json
```


### Signature Construction

**Step 1 — Build the plain string:**

```
# POST request
plain = timestamp + api_key + recv_window + raw_json_body

# GET request
plain = timestamp + api_key + recv_window + raw_query_string
# raw_query_string must be unescaped: name=foo&age=18 ✓  name%3Dfoo ✗
```

**Step 2 — Sign:**

```
# HMAC_SHA256 (system-generated API key) → hex string
X-BAPI-SIGN = HEX( HMAC_SHA256(plain, api_secret) )

# RSA_SHA256 (self-generated API key) → base64 string
X-BAPI-SIGN = Base64( RSA_SHA256_Sign(plain, merchant_private_key) )
```

**Example (POST):**
```
plain = "1736233200000<api_key>5000{"merchant_id":"M123456789",...}"
```

**Timestamp constraint:** `server_time - recv_window ≤ timestamp < server_time + 1000`

> Reference implementations: https://github.com/bybit-exchange/api-usage-examples

### Common Response Envelope

```json
{
  "retCode": 100000,
  "retMsg": "success",
  "result": { },
  "retExtInfo": {},
  "time": 1736233200000
}
```

`retCode=100000` indicates success.

---

## When to Use — Business Scenarios & API Flow

### Scenario 1: E-Commerce Checkout (QR Payment)

**When:** User checks out on web/app, pays once by scanning a QR code.

```
1. POST /v5/bybitpay/create_pay       → get qrContent (base64 image) + checkoutLink
2. Display QR to user
3. POST {webhookUrl}                   ← Bybit notifies payment result (PAY_SUCCESS / PAY_FAILED)
4. GET  /v5/bybitpay/pay_result        → poll if webhook not received (fallback)
5. POST /v5/bybitpay/refund            → if refund needed (supports partial & batch)
```

> **Key fields:** `merchantTradeNo` (idempotency key) · `orderAmount` decimal string e.g. `"23.50"` · `env.ip` real user IP (required) · `orderExpireTime` Unix seconds max +1h
> See full field reference: [Create Payment API](scan-payment/create-payment) · [Refund API](scan-payment/refund)

---

### Scenario 2: Merchant Payout to User

**When:** Merchant sends crypto to a Bybit user (rewards, cashback, refund to wallet).

```
1. POST /v5/bybitpay/payout           → paymentType: MERCHANT_PAYOUT
2. GET  /v5/bybitpay/pay_result       → query status (or receive webhook)
```

**Note:** Requires `payee.uid` (Bybit user UID) and `mccCode`.

---

### Scenario 3: FX Conversion Before Payment

**When:** Merchant wants to quote exchange rate before creating an order in a different settlement currency.

```
1. POST /v5/bybitpay/fx/convert       → get quotationId + exchange rate
2. POST /v5/bybitpay/create_pay       → include quotationId to lock the rate
```

---

## API Reference Summary

### QR Payment APIs

| Method | Endpoint | Purpose |
|:-------|:---------|:--------|
| POST | `/v5/bybitpay/create_pay` | Create order, get QR code |
| GET | `/v5/bybitpay/pay_result` | Query payment/refund status |
| POST | `/v5/bybitpay/refund` | Refund (single, partial, or batch) |
| POST | `/v5/bybitpay/payout` | Payout to Bybit user |
| POST | `/v5/bybitpay/fx/convert` | Get FX quote |
| POST | `{webhookUrl}` (inbound) | Receive payment/refund result |
| POST | `/v5/bybitpay/paystatus/mock` | Mock status in sandbox only |

---

## Best Practices

### 1. Signature Verification (Webhook Authentication)

Bybit signs every webhook it sends to you. **Always verify before processing.**

#### QR Payment Webhook Verification

Headers from Bybit: `timestamp` (Unix seconds, 10 digits), `signature`

```python
# Verify incoming QR Payment webhook
def verify_qr_webhook(timestamp: str, signature: str, raw_body: str, bybit_public_key) -> bool:
    content = timestamp + raw_body          # timestamp is seconds (10 digits)
    sig_bytes = base64.b64decode(signature)
    # Verify: SHA256 + RSA PKCS1v15 (1024-bit key)
    try:
        bybit_public_key.verify(sig_bytes, content.encode(), padding.PKCS1v15(), hashes.SHA256())
        return True
    except Exception:
        return False
```

**Critical:** Use the raw request body string — do NOT re-serialize the parsed JSON.

#### QR Payment Webhook Key Fields
`status` (`PAY_SUCCESS` / `PAY_FAILED` / `REFUND_SUCCESS` / `TIMEOUT`) · `payId` (dedup + polling key) · `merchantTradeNo`
See full structure: [Payment Notify](scan-payment/payment-notify)

---

### 2. Order Result Query — Webhook vs Polling

**Primary strategy: Webhook (push)**
- Register `webhookUrl` when creating orders
- Process results asynchronously; respond `success` immediately
- Use `payId` for deduplication

**Fallback strategy: Active polling**

```
# QR Payment polling (when webhook is delayed)
Recommended interval: every 2–3 seconds
Max wait: up to order expiry (max 1 hour)
Stop on: PAY_SUCCESS, PAY_FAILED, TIMEOUT, REFUND_SUCCESS

GET /v5/bybitpay/pay_result?merchantId=...&paymentType=E_COMMERCE&payId={payId}
```

**Decision logic:**
```
On API call timeout (30s) → query once immediately → poll until a final status
On webhook not received within N seconds → trigger active poll
```

---

### 3. Idempotency — Ensuring Transaction Uniqueness

| Scenario | Idempotency Key | Behavior |
|:---------|:----------------|:---------|
| QR Payment create | `merchantTradeNo` | Same `merchantTradeNo` returns same order |
| QR Payment refund | `merchantRefundNo` | Same `merchantRefundNo` returns same refund |

**Rules:**
- Generate idempotency keys **before** sending the request; store them persistently
- After the **first** request fails: use a **new** key to retry (different from original failure)
- After a request **times out**: query first — if already succeeded, do NOT retry with the same key
- Never reuse order numbers across different orders

---

### 4. Risk & Security — Device and IP Information

Provide risk context in every payment request. This helps pass Bybit's risk control and reduces false rejections.

#### QR Payment — `env` (required) + `riskInfo` (recommended)

```json
{
  "env": {
    "terminalType": "WEB",        // APP | WEB | WAP | MINIAPP | OTHERS
    "device": "Mozilla/5.0 ...",  // device UA or device model (e.g. iPhone15,2)
    "browserVersion": "Chrome/133.0.0.0",
    "ip": "203.0.113.50"          // real user IP, not server IP
  },
  "riskInfo": {
    "terminalType": "WEB"
  }
}
```

**Key rules:**
- Always pass the **real end-user IP**, not your backend server IP
- For mobile apps: use device model as `device` (e.g., `iPhone15,2`, `Pixel 8`)

---

### 5. Common Error Handling

#### QR Payment Error Codes

| Code | Meaning | Action |
|:-----|:--------|:-------|
| `100000` | Success | — |
| `400000` | Invalid parameters | Check request fields |
| `400002` | Signature failed | Verify sign algorithm & key |
| `400003` | Timestamp timeout | Sync server clock |
| `400620` | Duplicate order number | Use unique `merchantTradeNo` |
| `500008` | Merchant not found | Check `merchantId` |
| `500100` | QR code expired | Create a new order |
| `500104` | Refund balance unavailable | Top up KYB funding account |
| `500105` | Order not paid | Cannot refund unpaid order |
| `500000` | Bybit internal error | Retry with exponential backoff |

---

## Order Status Reference

### QR Payment Order Status

```
INIT → PAY_SUCCESS → REFUND_SUCCESS
     ↘ PAY_FAILED
     ↘ TIMEOUT
```

---

## Quick Start Checklist

:::tip Before You Start
Configure your **server IP whitelist** in Bybit Merchant Portal → API Management, otherwise all API calls return `403 FORBIDDEN`.
:::

**QR Payment:**
- [ ] Generate API key + whitelist server IP in Merchant Portal (testnet first, then mainnet)
- [ ] Implement HMAC_SHA256 or RSA_SHA256 request signing
- [ ] Build `POST /v5/bybitpay/create_pay` with `env.ip` = real user IP
- [ ] Host a public `webhookUrl` endpoint; verify Bybit's RSA signature
- [ ] Store `merchantTradeNo` before calling API (idempotency)
- [ ] Implement polling fallback using `GET /v5/bybitpay/pay_result`
