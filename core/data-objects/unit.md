# 🧩 Unit

A **unit** is the **primary organizational entity** of your business structure in **Monocrypt**.\
A unit can represent a department, business line, regional branch, project, or any other subdivision that manages its own **wallets, clients, and financial operations**.

***

🧱 **Structure and hierarchy**\
Units can contain **nested child units**, forming a hierarchical operating model where parent units oversee subordinate ones.\
This makes it possible to model company structures such as:

* Head office → Regional office → Sales department
* Holding company → Subsidiary → Project team

***

⚙️ **Important detail**\
The unit is the **central entity in the system**.\
Almost **all API operations** such as creating clients, invoices, wallets, and payouts require a unit `id` or `uuid`.\
Without a valid `unitId`, financial operations and related records cannot be linked correctly.

***

💡 **Example:**\
Before you create a client or invoice, you must define **which unit** it belongs to.\
This ensures transparency, security, and responsibility boundaries between business subdivisions.

***

### 📘 General structure

```json
{
    "id": 239,
    "createdAt": "2025-10-16T12:18:50.778Z",
    "updatedAt": "2025-10-16T12:18:50.778Z",
    "uuid": "b8234610-677a-4e0a-814d-ebe494c15625",
    "name": "DEMO",
    "rootUnitId": 49,
    "parentId": null,
    "adminIds": [],
    "description": null,
    "isActive": true,
    "logo": null,
    "wallets": Wallet[],
    "children": Unit[],
    "totalBalances": {
      "TRX": "51.278",
      "USDT": "133.245545",
      "ETH": "0.000000000425698452",
      "USDC": "0",
      "BTC": "0"
    }
  }
```

### 🧩 Entity fields

| Field | Type | Nullable | Description |
| ----- | ---- | -------- | ----------- |
| `id` | `number` | ❌ | Unique numeric identifier of the unit |
| `uuid` | `string` | ❌ | Unique unit UUID |
| `name` | `string` | ❌ | Unit name, for example `iGaming` or `E-Commerce` |
| `description` | `string` | ✅ | Optional description or comment |
| `isActive` | `boolean` | ❌ | Unit activity status |
| `logo` | `string (URL)` | ✅ | Unit logo URL |
| `rootUnitId` | `number` | ❌ | Identifier of the company root unit |
| `parentId` | `number` | ✅ | Parent unit ID when the unit is nested |
| `adminIds` | `array<number>` | ✅ | List of administrator IDs managing the unit |
| `wallets` | `array<`[`Wallet`](wallet.md)`>` | ✅ | Wallets owned by the unit |
| `children` | `array<`[`Unit`](unit.md)`>` | ✅ | Child units nested under the unit |
| `totalBalances` | `object` | ❌ | Aggregated balances across the unit and its descendant units |
| `createdAt` | `string (ISO 8601)` | ❌ | Unit creation timestamp |
| `updatedAt` | `string (ISO 8601)` | ❌ | Unit update timestamp |

***

### 🪙 `totalBalances` structure

| Key | Type | Description |
| --- | ---- | ----------- |
| `TRX` | `string` | Total TRX balance across the unit and its child units |
| `USDT` | `string` | Total USDT balance |
| `ETH` | `string` | Total ETH balance |
| `USDC` | `string` | Total USDC balance |
| `BTC` | `string` | Total BTC balance |

> 💡 Balances are aggregated recursively. If a unit has child units, their balances are also included in `totalBalances`.

***

### 🔗 Related entities

| Field | Relationship | Entity | Relation type |
| ----- | ------------ | ------ | ------------- |
| `wallets` | contains | [Wallet](wallet.md) | One-to-Many |
| `children` | contains | [Unit](unit.md) | Recursive One-to-Many |
| `parentId` | references | [Unit](unit.md) | Many-to-One |
| `clients` | logically associated, though not returned directly here | [Client](client.md) | One-to-Many |
| `invoices` | logically associated | [Invoice](invoice.md) | One-to-Many |
