---
icon: spider-web
---

# Webhooks

### 📦 What webhooks are

A **webhook** is the mechanism **Monocrypt** uses to notify your server about incoming events in real time.\
For example, when a deposit reaches a client or unit address, Monocrypt sends a **POST request** to your API endpoint with transaction details.

***

### ⚙️ Setup

To receive notifications, you need to provide Monocrypt with your **API route (endpoint)**, for example:

```
https://your-domain.com/api/monocrypt/webhook
```

Monocrypt will send **incoming deposit notifications** to this address in `application/json` format.

***

### 📨 Request example

```json
{
  "id": 32918,
  "txId": "d0e6bfa202c796190aec43071d268e24c506d139339d1a07f5dccbebc65eb09a",
  "amount": "10",
  "fee": null,
  "serviceFee": null,
  "addressFrom": "TEH22JTjF76B81XosER3wKSDB2s7DB3rWm",
  "walletFromName": null,
  "addressTo": "TW2BRbWXPa4C2L5Ax8aJY1oeMYf9aAhD46",
  "walletToName": null,
  "currency": "TRX",
  "network": "TRC20",
  "direction": "payin",
  "status": "submitted",
  "invoice": null,
  "client": {
    "id": 361,
    "createdAt": "2025-11-04T09:04:22.723Z",
    "updatedAt": "2025-11-04T09:04:22.723Z",
    "clientId": 361,
    "uuid": "28320c04-a687-4af2-8e47-1b30e747ed82",
    "email": "test@test123.test",
    "name": "test",
    "rootUnitId": 49,
    "unitId": 239,
    "isExternalParam": false,
    "unit": {}
  },
  "unit": null,
  "riskScore": 0,
  "createdAt": "2025-11-04T09:04:42.855Z",
  "updatedAt": "2025-11-04T09:05:19.075Z"
}
```

***

### 🧠 Payload structure logic

* If the transaction arrives **to a client**, the payload will contain the [`client`](../data-objects/client.md) field.
* If the transaction arrives **to a unit**, the payload will contain the [`unit`](../data-objects/unit.md) field.
* If the transaction arrives **to an invoice**, the payload will contain the [`invoice`](../data-objects/invoice.md) field.
* If the transaction moves **from a client or invoice to a unit**, for example an invoice payment, both `client` and `unit` may be present.

This makes it possible to accurately determine the source and destination of each transaction.\
All related structures are described in the corresponding documentation sections for `client`, `unit`, and `invoice`.

***

### 🚀 Example processing on your side

It is recommended to accept the webhook as quickly as possible\
and return `HTTP 200 OK` without waiting for internal processing to finish.\
The actual business logic can then be executed **asynchronously** through a queue, worker, or similar mechanism.

```js
// Express.js example
app.post("/api/monocrypt/webhook", async (req, res) => {
  const payload = req.body;

  // Confirm receipt so Monocrypt does not retry the request
  res.sendStatus(200);

  // Continue processing asynchronously
  await processDeposit(payload);
});
```

***

### 📡 Webhook delivery policy

**Monocrypt** guarantees reliable delivery of event notifications.\
The system expects your server to respond with **HTTP 200 OK**.\
Any other response code, timeout, or network error is treated as a **delivery failure**.

If delivery fails, Monocrypt retries with exponential backoff:

| Attempt | Delay |
| ------- | ----- |
| 1 | 30 seconds |
| 2 | 1 minute |
| 3 | 2 minutes |
| 4 | 4 minutes |
| 5 | 8 minutes |

***

### 📎 Important notes

⚠️ **Request type:**\
All webhooks are sent via `POST` with `Content-Type: application/json`.

⚠️ **Duplicates:**\
The same event may be delivered more than once, for example during network issues.\
Your server should therefore be **idempotent**, meaning repeated delivery of the same webhook must not create side effects.\
In practice, you can check a unique `txId` or `id`.

⚠️ **Processing time:**\
Return `200 OK` as quickly as possible.\
If the operation is long-running, put the event into a queue such as RabbitMQ, Redis, or Kafka and process it later.

⚠️ **Recovery:**\
If your server fails to receive or process the webhook during all retry attempts,\
you must **request the transaction history for the missed period yourself** using `GET /v1/transactions`\
and restore the missing events manually.

This approach ensures data integrity and prevents loss of deposit information.
