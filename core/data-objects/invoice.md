# 📄 Invoice

An **invoice** is a **one-time financial entity** used to receive funds and then settle them into a unit.

💡 **Operational characteristics:**

* An invoice is intended for a **single payment purpose**, such as a product, service, or specific operation.
* An invoice **can only have a wallet for the currency and network specified at creation time**.
* Funds received on an invoice are **forwarded to the unit wallet only after the invoice amount is fully paid**.
* If funds are sent **again by mistake**, they can only be returned through support or a business administrator.
* Unlike a client, an invoice **cannot have multiple wallets or sub-wallets**: one invoice means one wallet for one selected currency/network pair.

### 📘 General structure

```json
{
    "id": 639,
    "uuid": "ccd43456-01ce-44f6-9fcd-e30e539d2758",
    "status": "awaiting_payment",
    "title": null,
    "description": null,
    "amount": "1",
    "total_available_amount": "0",
    "total_received_amount": "0",
    "total_fee_paid": "0",
    "unitId": 5,
    "currency": "ETH",
    "network": "ERC20",
    "customerEmail": null,
    "manager": { /* Manager info */ },
    "unit": { /* Unit info */ },
    "wallets": [ /* Wallet objects */ ],
    "transactions": []
}
```

### 🧩 Entity fields

| Field | Type | Nullable | Description |
| ----- | ---- | -------- | ----------- |
| **id** | `number` | ❌ | Unique invoice identifier |
| **uuid** | `string` | ❌ | Unique invoice UUID |
| **status** | `string` | ❌ | Invoice status: `awaiting_payment`, `partially_paid`, `overpaid`, `paid`, `transferring`, `settled` |
| **title** | `string` | ✅ | Invoice title |
| **description** | `string` | ✅ | Invoice description |
| **amount** | `string` | ❌ | Invoice amount that must be received before settlement to the unit |
| **total_available_amount** | `string` | ❌ | Amount available for transfer to the unit after full payment |
| **total_received_amount** | `string` | ❌ | Amount actually received to the invoice wallet |
| **total_fee_paid** | `string` | ❌ | Total fees paid |
| **unitId** | `number` | ❌ | Identifier of the unit the invoice belongs to |
| **currency** | `string` | ❌ | Invoice currency |
| **network** | `string` | ❌ | Invoice network |
| **customerEmail** | `string` | ✅ | Payer email address |
| **manager** | `object` | ❌ | Information about the manager who created the invoice |
| **unit** | `object` | ❌ | Information about the unit the invoice belongs to |
| **wallets** | `array<Wallet>` | ❌ | Wallets associated with the invoice. One wallet per currency/network pair |
| **transactions** | `array<Transaction>` | ✅ | Transactions associated with the invoice |

### 🔗 Invoice statuses

| Status | Description |
| ------ | ----------- |
| `awaiting_payment` | The invoice has been created and is waiting for payment |
| `partially_paid` | The invoice has been partially paid |
| `overpaid` | The received amount exceeds the invoice amount |
| `paid` | The invoice has been fully paid |
| `transferring` | Funds are being transferred to the unit |
| `settled` | Funds have been successfully credited to the unit |

### 🔗 Related entities

| Field | Relationship | Entity | Relation type |
| ----- | ------------ | ------ | ------------- |
| `unitId` | belongs to | [Unit](unit.md) | Many-to-One |
| `wallets` | contains | [Wallet](wallet.md) | One-to-Many |
| `transactions` | contains | [Transaction](transaction.md) | One-to-Many |

### ⚙️ Usage

* An invoice is created for a **one-time payment** such as a product, service, or specific operation.
* Funds received to the invoice wallet **are not transferred to the unit until the invoice is fully paid**.
* An invoice stores the **amount, currency, and payment status**, which makes payment tracking and automated settlement possible.
* It is suitable for flows where a **single-purpose wallet** is needed rather than a reusable multi-wallet client entity.
