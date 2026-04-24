# Payout fee estimate

Estimates the network fee before a payout request is created.\
Use this endpoint to populate `feeValue` correctly when creating a payout and avoid overpaying network fees.

💡 **Example use cases:**

* Estimating the fee before withdrawing funds from a unit.
* Preparing the correct `feeValue` for the **`POST /v1/units/withdraw/:uuid`** request.

***

<mark style="color:green;">**`GET`**</mark>`/v1/units/estimate-fee`

**Headers**

<details>

<summary>Example of x-api-key</summary>

74364121-2fb8-4e06-b093-7b1f83f0d5a8

</details>

{% hint style="info" %}
Please note: the x-api-key is unique and provided to each client individually by Monocrypt.
{% endhint %}

***

### **Request Body**

```json
{
  "network": "TRC20",
  "currency": "USDT",
  "amount": "120",
  "addressFrom": "TXeLzMxaLMZ5GMANoLM3asuYCJwP8cnZu2",
  "addressTo": "TXeLzMxaLMZ5GMANoLM3asuYCJwP8cnZu2"
}
```

| Field | Type | Description |
| ----- | ---- | ----------- |
| `network` | `WalletNetworkEnum` | Transfer network such as `TRC20` or `ERC20` |
| `currency` | `WalletCurrencyEnum` | Payout currency such as `USDT` or `ETH` |
| `amount` | `string` | Payout amount |
| `addressFrom` | `string` | **Monocrypt system wallet** from which funds will be debited. Fee estimation is not available for arbitrary third-party source addresses |
| `addressTo` | `string` | Recipient payout address |

💡 **Important:**

* This endpoint works **only with wallets managed by our system** through `addressFrom`.
* The final fee depends on the **network and asset**, as well as current blockchain congestion.

***

### **Response**

{% tabs %}
{% tab title="200 OK" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
{
    "feeValue": 0.000052,
    "totalFee": 0.000052,
    "gasPrice": 1100013,
    "serviceFee": 0.005000023100273 
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

***

💡 **Note:**

* Use this endpoint before creating a payout so `feeValue` is set correctly and network fees are not overstated.
* It is recommended to re-check the estimated fee for every transaction, especially on networks with volatile gas prices such as Ethereum.
