# 📄 Transaction

A **transaction** is a record of a financial event on the platform, reflecting **incoming funds, payouts, transfers between wallets**, or interactions with external payment systems.

💡 **Operational characteristics:**

* A transaction records the **source and destination of funds** such as a client, invoice, unit, or sub-account.
* It may include **fee information**, exchange-rate data, and processing status.
* Every transaction has a **unique system identifier** and may also have a **blockchain identifier (`txId`)**.
* Transactions can represent **incoming payments (`payin`)**, **outgoing payouts (`payout`)**, or **internal transfers**.

***

### 📘 General structure

```json
{
    "id": 32942,
    "createdAt": "2025-11-04T14:29:12.727Z",
    "updatedAt": "2025-11-04T14:29:12.772Z",
    "amount": "11",
    "availableAmount": 10,
    "serviceFee": 1,
    "remainingBalance": "254372.674654",
    "fee": null,
    "refillFee": null,
    "paymentOrderId": null,
    "externalPaymentOrderId": null,
    "currency": "USDT",
    "network": "ERC20",
    "type": "REFILL",
    "status": "completed",
    "txId": "0xf986b22ac71da277b8fc49f4870185cc3b592ceca372a954a4de023654de971f",
    "addressTo": "0xF45049b86A3dB4310CFC12eE6d25C4B60f95489f",
    "addressFrom": "0x7A6D2ac37c43ECd60eF0b14765588BB4481B8514",
    "walletFromName": "walletA",
    "walletToName": "walletB",
    "riskScore": 0.38,
    "direction": "payin",
    "origin": "outside_our_topup",
    "confirmations": 43,
    "payload": {},
    "externalId": 2193,
    "manager": null,
    "clientId": null,
    "unitId": 99,
    "invoiceId": null,
    "exchangeId": null,
    "nativeRate": "0.0002858674289798",
    "usdtRate": "1",
    "annotation": null,
    "subId": null,
    "errorText": null,
    "change": null,
    "remainingBalance": "11",
    "massPayoutId": null,
    "client": null,
    "invoice": null,
    "category": {},
    "unit": {},
    "exchange": null,
    "totalFee": "0"
}
```

### 🔹 Transaction statuses

| Status | Description |
| ------ | ----------- |
| `created` | The transaction has been created but processing has not started yet |
| `pending` | The transaction is waiting for confirmation or execution |
| `processing` | The transaction is being processed |
| `completed` | The transaction has completed successfully |
| `failed` | The transaction has failed |

***

### 🔹 Transaction types

| Type | Description |
| ---- | ----------- |
| `REFILL` | Wallet or account top-up |
| `WITHDRAWALS` | Payout or withdrawal |
| `FEE` | Processing or transfer fee |

***

### 🔹 Direction

| Direction | Description |
| --------- | ----------- |
| `payin` | Funds were credited to a wallet |
| `payout` | Funds were debited from a wallet |

***

### 🔹 Origin

Origin is recorded only for incoming transactions.

| Origin | Description |
| ------ | ----------- |
| `outside_topup` | Top-up coming from an external address |
| `outside_our_topup` | Top-up from addresses within the system, used for internal movement |

### 🧩 Entity fields

| Field | Type | Description |
| ----- | ---- | ----------- |
| **id** | `number` | Unique transaction identifier |
| **createdAt** | `string` | Transaction creation date and time |
| **updatedAt** | `string` | Last update date and time |
| **amount** | `string` | Transaction amount. It may be negative for payouts |
| **availableAmount** | `string` | Amount available for use or transfer after fees |
| **serviceFee** | `string` | Platform service fee for processing the transaction |
| **fee** | `string` | Network fee |
| **refillFee** | `string` | Deposit fee, if applicable |
| **paymentOrderId** | `number` | Internal payment order identifier |
| **externalPaymentOrderId** | `string` | External payment identifier |
| **currency** | `string` | Transaction currency |
| **network** | `string` | Transaction network such as `Bitcoin`, `ERC20`, or `TRC20` |
| **type** | `string` | Transaction type such as `REFILL`, `WITHDRAWALS`, or `FEE` |
| **status** | `string` | Transaction status such as `CREATED`, `PENDING`, `PROCESSING`, `COMPLETED`, or `FAILED` |
| **txId** | `string` | Blockchain transaction hash |
| **addressFrom** | `string` | Sender address |
| **addressTo** | `string` | Recipient address |
| **direction** | `string` | Transaction direction: `payin` or `payout` |
| **confirmations** | `number` | Number of blockchain confirmations |
| **payload** | `object` | Additional transaction data, for example provider signals |
| **manager** | `object` | Manager who initiated the transaction |
| **unitId/unit** | `number` | ID of the unit associated with the transaction |
| **clientId** | `number` | ID of the client associated with the transaction |
| **invoiceId** | `number` | ID of the invoice associated with the transaction |
| **exchangeId** | `number` | Exchange ID if the transaction is related to a currency exchange |
| **nativeRate** | `string` | Asset rate against the platform’s native reference currency |
| **usdtRate** | `string` | Asset rate against USDT |
| **annotation** | `string` | Transaction comment or note |
| **subId** | `number` | Sub-account ID if the transaction is tied to one |
| **errorText** | `string` | Error text when the transaction fails |
| **change** | `string` | Balance delta after the transaction |
| **remainingBalance** | `string` | Remaining wallet balance after the transaction |
| **massPayoutId** | `number` | Bulk payout ID when the transaction is part of a mass payout |
| **category** | `object` | Transaction category used for grouping operations |
| **walletFromName** | `string` | Source wallet name |
| **walletToName** | `string` | Destination wallet name |
| **riskScore** | `string` | Transaction risk score assessed by an AML provider |
| **externalId** | `string` | Identifier of any linked internal entity |

***
