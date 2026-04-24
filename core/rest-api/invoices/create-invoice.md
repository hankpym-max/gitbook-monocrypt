# Create invoice

Creates a new invoice within the selected unit.\
An invoice is a **one-time payment object** that allows a client to pay a specified amount in a specific currency and network.\
After successful payment, the funds are automatically settled to the unit balance.

<mark style="color:yellow;">**`POST`**</mark>`/v1/invoices`

**Headers**

<details>

<summary>Example of x-api-key</summary>

74364121-2fb8-4e06-b093-7b1f83f0d5a8

</details>

{% hint style="info" %}
Please note: the x-api-key is unique and provided to each client individually by Monocrypt.
{% endhint %}

### **Body Parameters** 📝

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `title` | `string` | ✅ | Invoice title |
| `description` | `string` | ❌ | Invoice description, for example what the payment is for |
| `amount` | `string` | ✅ | Amount the client must pay |
| `unitId` | `number` | ✅ | Identifier of the unit the invoice is created for |
| `currency` | `string` | ✅ | Invoice currency, for example `USDT`, `BTC`, or `ETH` |
| `network` | `string` | ✅ | Network in which the payment must be made, for example `TRC20`, `ERC20`, or `Bitcoin` |
| `customerEmail` | `string` | ❌ | Client email used for notification or communication |

***

### **Request body example** 💡

```json
{
  "title": "Invoice one",
  "description": "Invoice description",
  "amount": "100",
  "expirationAt": "2024-12-31T23:59:59Z",
  "unitId": 1,
  "currency": "USDT",
  "network": "TRC20",
  "customerEmail": "customer@gmail.com"
}
```

**Response**

{% tabs %}
{% tab title="201 Created" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
{
    "amount": "100",
    "currency": "USDT",
    "network": "TRC20",
    "unitId": 6,
    "customerEmail": "test@test.com",
    "description": "payment",
    "title": "test",
    "status": "awaiting_payment",
    "manager": {
        "isAPI": true
    },
    "id": 642,
    "createdAt": "2025-11-03T15:04:54.782Z",
    "updatedAt": "2025-11-03T15:04:54.782Z",
    "uuid": "f53fbf8d-b02e-4cd9-a641-5e0307798561",
    "total_available_amount": "0",
    "total_received_amount": "0",
    "total_fee_paid": "0",
    "wallets": [
        {
            "currency": "USDT",
            "network": "TRC20",
            "subId": null,
            "name": null,
            "walletAddress": "TRSJKhJTERAmDQAkMa1Pe5zuh8GtHzEyTV",
            "invoiceId": 642,
            "clientId": null,
            "unitId": null,
            "id": 2673,
            "createdAt": "2025-11-03T15:04:54.782Z",
            "updatedAt": "2025-11-03T15:04:54.782Z",
            "balance": "0",
            "transit_balance": "0",
            "service_fee_balance": "0",
            "riskScore": 0,
            "total_deposits": "0"
        }
    ]
}
```
{% endcode %}
{% endtab %}

{% tab title="401 Unauthorized" %}
```json
{
  "statusCode": 401,
  "message": "ApiKey: undefined unauthorized",
  "error": "Unauthorized"
}
```
{% endtab %}

{% tab title="500 Internal Server Error" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
{
    "statusCode": 500,
    "message": "Internal server error"
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

### **Where to get the payment address** 💰

👉 The address for sending funds is located inside the `wallets` object returned in the response.

```json
"wallets": [
  {
    "currency": "USDT",
    "network": "TRC20",
    "walletAddress": "TRSJKhJTERAmDQAkMa1Pe5zuh8GtHzEyTV"
  }
]
```

> 💡 This `walletAddress` is **unique to this invoice**, and every transfer to it will be accounted for only within that invoice.
>
> Once the full `amount` is received, the invoice status moves through its settlement flow until the funds are credited to the unit.
