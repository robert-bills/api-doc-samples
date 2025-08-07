# PayPilot API

The **PayPilot API** is a lightweight, extensible framework for managing payments and refunds across multiple providers. Link your preferred payment methods and process transactions using clean, developer-friendly JSON payloads.

All string identifiers should be lowercase and enclosed in double quotes. Currency codes must be uppercase and enclosed in double quotes. Numbers are specified without quotes.

---

## 📘 Endpoints

- [Create Payment](#create-payment)
- [Refund Payment](#refund-payment)

---

## 🔹 Create Payment

Use the **Create Payment** endpoint to initiate a customer transaction.

**Endpoint:**
```
POST https://api.paypilot.io/v1/payments
```

### 🔸 Request Payload

| Field         | Type    | Description |
|---------------|---------|-------------|
| `amount`      | Integer | Amount in the smallest currency unit (e.g., `1999` = $19.99). Do not include symbols. |
| `currency`    | String  | 3-letter ISO currency code (e.g., `"USD"`). |
| `customer_id` | String  | Unique identifier for the paying customer. |
| `source`      | String  | Payment method or provider token. Must be active at the time of the transaction. |

**Example:**
```json
{
  "amount": 1999,
  "currency": "USD",
  "customer_id": "cus_9281snxk2",
  "source": "tok_visa"
}
```

### 🔸 Response Payload

```json
{
  "payment_id": "pay_8237xkmn",
  "status": "succeeded",
  "amount": 1999,
  "currency": "USD"
}
```

| Field         | Type    | Description |
|---------------|---------|-------------|
| `payment_id`  | String  | System-generated transaction ID. |
| `status`      | String  | Payment result. Possible values: `"succeeded"`, `"failed"`. |
| `amount`      | Integer | Final processed amount. |
| `currency`    | String  | 3-letter currency code. |

---

## 🔹 Refund Payment

Use the **Refund Payment** endpoint to return funds for a previous transaction.

**Endpoint:**
```
POST https://api.paypilot.io/v1/refunds
```

### 🔸 Request Payload

| Field        | Type   | Description |
|--------------|--------|-------------|
| `payment_id` | String | ID of the original successful transaction. |
| `reason`     | String | One-word reason code (e.g., `"duplicate"`). Refund reasons are managed by your administrator. |

**Example:**
```json
{
  "payment_id": "pay_8237xkmn",
  "reason": "duplicate"
}
```

### 🔸 Response Payload

```json
{
  "refund_id": "ref_3872mxlk",
  "status": "pending",
  "payment_id": "pay_8237xkmn"
}
```

| Field         | Type   | Description |
|---------------|--------|-------------|
| `refund_id`   | String | System-generated refund ID. |
| `status`      | String | Refund status. Refer to your provider's documentation for details. |
| `payment_id`  | String | ID of the original payment. |

---

✅ *This mock API is designed to demonstrate clear structure, logical naming, and beginner-friendly formatting. Feel free to adapt this for your own instructional or prototyping needs.*
