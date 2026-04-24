# 👤 Client

A **client** is the end counterparty within a unit.\
Clients are created inside a specific **unit** and can have their own **wallets** and **transactions**.

💡 **How it differs from an invoice:**

* A client does not expire, unlike an invoice, and can be used to receive deposits repeatedly.
* A client acts as a persistent entity for receiving funds and routing them into the unit.
* Unlike an invoice, a client can have **multiple wallets in the same currency** including a primary wallet set and sub-wallets, which allows more flexible fund allocation.

***

### 📘 General structure

```json
{
    "id": 432,
    "uuid": "8b4dc367-25d0-42cb-ab1a-a97ee739c572",
    "clientId": 458,
    "name": "John Doe",
    "email": "test123@test.com",
    "unitId": 635,
    "rootUnitId": 102,
    "wallets": [ /* Wallet objects */ ],
    "labels": [],
    "createdAt": "2024-04-09T11:43:18.461Z",
    "updatedAt": "2024-04-09T11:43:18.461Z"
}
```

***

### 🧩 Entity fields

| Field | Type | Nullable | Description |
| ----- | ---- | -------- | ----------- |
| **id** | `number` | ❌ | Unique client identifier in the system |
| **uuid** | `string` | ❌ | Unique client UUID |
| **clientId** | `number` | ❌ | Internal client identifier |
| **name** | `string` | ❌ | Client or counterparty name |
| **email** | `string` | ✅ | Client email address |
| **unitId** | `number` | ❌ | Identifier of the unit the client belongs to |
| **rootUnitId** | `number` | ❌ | Identifier of the company's root unit |
| **wallets** | `array<`[`Wallet`](wallet.md)`>` | ✅ | List of wallets assigned to the client |
| **labels** | `array<string>` | ✅ | Additional labels or tags associated with the client |
| **createdAt** | `string (ISO 8601)` | ❌ | Client creation timestamp |
| **updatedAt** | `string (ISO 8601)` | ❌ | Client update timestamp |

***

### 🔗 Related entities

| Field | Relationship | Entity | Relation type |
| ----- | ------------ | ------ | ------------- |
| `wallets` | contains | [Wallet](wallet.md) | One-to-Many |
| `unitId` | belongs to | [Unit](unit.md) | Many-to-One |

***

### ⚙️ Usage

Clients are used for:

* creating **individual wallets** in different currencies;
* receiving deposits;
* maintaining transaction history and a complete financial trail;
* grouping funds by business subdivision through units.

***
