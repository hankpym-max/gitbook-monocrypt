# Create payout from unit

Creates a payout from a unit wallet using the unit UUID.

💡 **Example use cases:**

* Withdrawing funds from a unit to any external or internal wallet.
* Sending payouts in any supported currency and network for which the unit already has a wallet.

<mark style="color:yellow;">**`POST`**</mark>`/v1/units/withdraw/:uuid`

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
| `currency` | [`WalletCurrencyEnum`](../../data-objects/wallet.md#-enums) | Payout currency, for example `USDT` or `ETH`. See the [wallet documentation](../../data-objects/wallet.md#-supported-currencies-and-networks) |
| `network` | [`WalletNetworkEnum`](../../data-objects/wallet.md#-enums) | Transfer network, for example `TRC20` or `ERC20`. See the [wallet documentation](../../data-objects/wallet.md#-supported-currencies-and-networks) |
| `walletAddress` | `string` | Recipient wallet address |
| `amount` | `string` | Payout amount |
| `feeValue` | `string` | Network fee calculated in advance through the fee-estimation request. Do not use arbitrary values because that can result in excessive fees |
| `gasPrice` | `string` | Gas price calculated in advance through the fee-estimation request. Optional for Ethereum-style networks |

**Request**

```json
{
  "currency": "USDT",
  "network": "TRC20",
  "walletAddress": "TXeLzMxaLMZ5GMANoLM3asuYCJwP8cnZu2",
  "amount": "120",
  "feeValue": "0.00001",
  "gasPrice": "0"
}
```

💡 **Important:**

* `feeValue` and `gasPrice` should be obtained through the **separate fee estimation request**.
* The **fee is charged in the payout currency**, and the final amount depends on the blockchain fee model of the selected network and token.
* Passing arbitrary `feeValue` or `gasPrice` values can result in an excessively high fee.

***

**Response**

{% tabs %}
{% tab title="200 OK" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
{
  "id": 1,
  "currency": "USDT",
  "network": "TRC20",
  "amount": "120",
  "unitId": 4,
  "totalFee": "1.5945"
}
```
{% endcode %}
{% endtab %}

{% tab title="400 BadRequest" %}
Validation error:

```json
{
  "statusCode": 400,
  "message": [
    "currency must be a valid enum value",
    "payway must be a valid enum value"
  ],
  "error": "Bad Request"
}
```

```json
{
  "statusCode": 400,
  "message": "\"gasPrice\" is not allowed"
}
```

```json
{
  "statusCode": 400,
  "message": "\"destinationAddress\" is not allowed to be empty"
}
```

Execution error:

```json
{
  "statusCode": 400,
  "message": "Not enough funds to write off"
}
```
{% endtab %}

{% tab title="500 InternalServerError" %}
```json
{
  "statusCode": 500,
  "message": "Internal Server Error"
}
```
{% endtab %}
{% endtabs %}
