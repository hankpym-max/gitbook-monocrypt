# 🏦 Wallet

A **wallet** is the core entity through which financial operations are executed: receiving deposits, sending funds, charging fees, and similar actions.\
Each wallet can belong to a **unit**, **client**, or **invoice**, depending on how it is used.

***

### 📘 General structure

```json
{
  "id": 2629,
  "createdAt": "2025-10-16T12:18:59.252Z",
  "updatedAt": "2025-10-30T15:15:20.705Z",
  "subId": null,
  "clientId": null,
  "unitId": 239,
  "invoiceId": null,
  "name": null,
  "currency": "USDT",
  "network": "ERC20",
  "balance": 79.999381,
  "transit_balance": 0,
  "service_fee_balance": 0,
  "walletAddress": "0x42E22919D1133cea77c23e29e05a63787044ebf1",
  "riskScore": 0.64,
  "total_deposits": "100000000"
}
```

***

#### 💱 Supported currencies and networks

| Currency | Network | Example address | Note |
| -------- | ------- | --------------- | ---- |
| **USDT** | **TRC20** | `TNfJbJrL5b4oRVLhU3Gz6rj2qg4U5Kk5Uv` | Primary low-fee network for stablecoins |
| **USDT** | **ERC20** | `0xA9F9a81A624d2C18c57E5e1A2C7b9fB8F10D7E89` | Ethereum network, often used for DeFi integrations |
| **USDC** | **ERC20** | `0x7E62e5cDfB2Cf3E2f6bDdD3928eF4f8211A5c7b1` | Circle stablecoin on Ethereum |
| **BTC** | **Bitcoin** | `bc1qxy2kgdygjrsqtzq2n0yrf2493p83kkfjhx0wlh` | Standard Bitcoin network |
| **ETH** | **ERC20** | `0xF67eDe3b8421f438C21bD46C84515f78F90E9A34` | Native Ethereum asset used for gas payments |
| **TRX** | **TRC20** | `TX8ZKzyAqD7TTS7ZT6X1a1YqkAF8KWWU77` | Native TRON asset used for TRC20 fees |

***

#### 🧩 Enums

> To keep integrations consistent and reduce errors, use the fixed currency and network values shown below.

**💰 WalletCurrencyEnum**

```typescript
enum WalletCurrencyEnum {
  BTC = 'BTC',
  ETH = 'ETH',
  TRX = 'TRX',
  USDT = 'USDT',
  USDC = 'USDC',
}
```

**🌐 WalletNetworkEnum**

```typescript
enum WalletNetworkEnum {
  BITCOIN = 'Bitcoin',
  ERC20 = 'ERC20',
  TRC20 = 'TRC20',
}
```

🧠 **Note:**

* The `currency` field should always contain one of the values from `WalletCurrencyEnum`.
* The `network` field should always contain one of the values from `WalletNetworkEnum`.

### 🧩 Entity fields

| Field | Type | Nullable | Description |
| ----- | ---- | -------- | ----------- |
| **id** | `number` | ❌ | Unique wallet identifier in the system |
| **createdAt** | `string (ISO 8601)` | ❌ | Wallet creation timestamp |
| **updatedAt** | `string (ISO 8601)` | ❌ | Wallet update timestamp |
| **subId** | `string \| null` | ✅ | Auxiliary identifier for nested systems such as sub-accounts |
| **clientId** | `number \| null` | ✅ | Present when the wallet belongs to a client |
| **unitId** | `number \| null` | ✅ | Present when the wallet belongs to a unit |
| **invoiceId** | `number \| null` | ✅ | Present when the wallet is created for an invoice |
| **name** | `string \| null` | ✅ | Optional custom wallet name |
| **currency** | `WalletCurrencyEnum` | ✅ | Wallet currency such as `BTC`, `ETH`, `USDT`, or `USDC` |
| **network** | `WalletNetworkEnum` | ✅ | Network of the wallet such as `Bitcoin`, `TRC20`, or `ERC20` |
| **balance** | `number` | ✅ | Current available wallet balance |
| **transit_balance** | `number` | ✅ | Balance that is still in transit, for example unconfirmed transactions |
| **service_fee_balance** | `number` | ✅ | Balance reserved for service fees |
| **walletAddress** | `string` | ✅ | Public wallet address |
| **riskScore** | `number` | ✅ | Address risk score, for example from AML providers |
| **total_deposits** | `string` | ✅ | Total amount ever received by the wallet |

***

### 🔗 Relationships with other entities

| Entity | Relationship field | Description |
| ------ | ------------------ | ----------- |
| **Unit** | [`unitId`](unit.md) | The wallet belongs to a business unit |
| **Client** | [`clientId`](client.md) | The wallet is assigned to a specific client or counterparty |
| **Invoice** | [`invoiceId`](invoice.md) | The wallet was created specifically for invoice payments |

***

### ⚙️ Usage

Wallets are used for:

* receiving deposits, for example when a client pays an invoice;
* executing outgoing transactions;
* accounting for fees and risk signals;
* grouping funds within units and clients.

***
