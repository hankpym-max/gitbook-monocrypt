# Rename wallet

This endpoint lets you **rename a client wallet**.\
Use it when you want to change the wallet label for easier identification.

<mark style="color:blue;">**`PUT`**</mark>`/v1/clients/:uuid/wallet`

**Headers**

<details>

<summary>Example of x-api-key</summary>

74364121-2fb8-4e06-b093-7b1f83f0d5a8

</details>

{% hint style="info" %}
Please note: the x-api-key is unique and provided to each client individually by Monocrypt.
{% endhint %}

**Body**

| Field | Type | Description |
| ----- | ---- | ----------- |
| `currency` | `string` | Wallet currency |
| `network` | `string` | Wallet network |
| `walletAddress` | `string` | Wallet address |
| `name` | `string` | New wallet name |

**Request**

{% code overflow="wrap" lineNumbers="true" %}
```json
{
  "currency": "USDT",
  "network": "TRC20",
  "walletAddress": "TXeLzMxaLMZ5GMANoLM3asuYCJwP8cnZu2",
  "name": "wallet-name"
}
```
{% endcode %}

**Response**

{% tabs %}
{% tab title="200 OK" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
{
    "id": 189,
    "createdAt": "2024-12-06T14:11:02.994Z",
    "updatedAt": "2025-07-08T12:54:20.094Z",
    "subId": null,
    "clientId": 35,
    "unitId": null,
    "invoiceId": null,
    "name": "NEW NAME",
    "currency": "TRX",
    "network": "TRC20",
    "balance": "0",
    "transit_balance": "0",
    "service_fee_balance": "0",
    "walletAddress": "TTJW3idzSZ47DEdkamNXnPd1EDbfZvsSNh",
    "riskScore": 0,
    "total_deposits": "12000000"
}
```
{% endcode %}
{% endtab %}

{% tab title="404 NotFound" %}
```json
{
  "statusCode": 404,
  "message": "Wallet not found"
}
```
{% endtab %}
{% endtabs %}
