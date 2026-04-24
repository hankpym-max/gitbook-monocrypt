# Add client wallet

Creates a new wallet for a client.\
You can create either a **primary wallet** or a **sub-wallet** for an existing currency and network pair.

<mark style="color:yellow;">**`POST`**</mark>`/v1/clients/:uuid/wallets`

**Headers**

<details>

<summary>Example of x-api-key</summary>

74364121-2fb8-4e06-b093-7b1f83f0d5a8

</details>

{% hint style="info" %}
Please note: the x-api-key is unique and provided to each client individually by Monocrypt.
{% endhint %}

***

### **Path Parameters** 📌

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `uuid` | `string` | Unique client identifier |

***

### **Body Parameters** 📝

| Field | Type | Description |
| ----- | ---- | ----------- |
| `currency` | `string` | Wallet currency, for example `USDT` |
| `network` | `string` | Network bound to the wallet, for example `TRC20` |
| `name` | `string` | Wallet name used for internal labeling such as trading accounts, client names, or services |
| `isSubWallet` | `boolean` | `true` to create a sub-wallet, `false` to create a primary wallet |

💡 **Important:** to create a sub-wallet, a primary wallet with the same currency and network must already exist.

***

### **Request body example** 📝

```json
{
  "currency": "USDT",
  "network": "TRC20",
  "name": "name1",
  "isSubWallet": true
}
```

***

### **Important** ⚠️

1. A **sub-wallet** with `isSubWallet: true` can only be created if a **primary wallet** already exists for the same currency and network.
2. The wallet **`name`** is important and can be used for internal labeling in your CRM: trading accounts, clients, services, and similar entities.
3. You can create **multiple sub-wallets** for the same currency and network in order to separate operations within a single client.

***

**Response**

{% tabs %}
{% tab title="200 OK" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
{
    "currency": "TRX",
    "network": "TRC20",
    "subId": 3,
    "name": "test",
    "client": {
        "id": 35,
        "createdAt": "2024-12-06T14:11:02.675Z",
        "updatedAt": "2024-12-09T09:16:03.190Z",
        "clientId": 35,
        "uuid": "f44c3c11-f5ff-4d18-b735-d81afa1d5df3",
        "email": "olgagpanina@gmail.com",
        "name": "PLbedbedeebecffa",
        "rootUnitId": 6,
        "unitId": 4,
        "isExternalParam": false,
        "wallets": [
            {
                "id": 189,
                "createdAt": "2024-12-06T14:11:02.994Z",
                "updatedAt": "2025-07-08T12:54:20.094Z",
                "subId": null,
                "clientId": 35,
                "unitId": null,
                "invoiceId": null,
                "name": "PL-b9e0db4e-908d-4e3e-8b37-13317ec5ffa8",
                "currency": "TRX",
                "network": "TRC20",
                "balance": "0",
                "transit_balance": "0",
                "service_fee_balance": "0",
                "walletAddress": "TTJW3idzSZ47DEdkamNXnPd1EDbfZvsSNh",
                "riskScore": 0,
                "total_deposits": "12000000"
            }
        ],
        "labels": []
    },
    "walletAddress": "TWHhjRSKBuwaVHsS9onDiC8tyEdfEGNYzS",
    "clientId": 35,
    "unitId": null,
    "invoiceId": null,
    "id": 2672,
    "createdAt": "2025-11-03T14:22:16.901Z",
    "updatedAt": "2025-11-03T14:22:16.901Z",
    "balance": "0",
    "transit_balance": "0",
    "service_fee_balance": "0",
    "riskScore": 0,
    "total_deposits": "0"
}
```
{% endcode %}
{% endtab %}

{% tab title="400 BadRequest" %}
```json
{
  "statusCode": 400,
  "message": "Cannot create sub-wallet before main wallet"
}

{
  "statusCode": 400,
  "message": "Wallet {currency} {network} already exist"
}
```
{% endtab %}
{% endtabs %}
