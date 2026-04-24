# Создать выплату с юнита

Эндпоинт позволяет **создать выплату (withdrawal) с кошелька юнита**, используя UUID юнита.

💡 **Пример использования:**

* Вывод средств с юнита на любой внешний или внутренний кошелек
* Выплаты могут быть в любой поддерживаемой валюте и сети, для которых у юнита есть кошелек.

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

| Поле            | Тип                                                                           | Описание                                                                                                                                                          |
| --------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `currency`      | [`WalletCurrencyEnum`](../../obekty-dannykh/koshelek.md#perechisleniya-enums) | Валюта выплаты (например, `USDT`, `ETH`). Смотреть в документации [кошелька](../../obekty-dannykh/koshelek.md#podderzhivaemye-valyuty-i-seti).                    |
| `network`       | [`WalletNetworkEnum`](../../obekty-dannykh/koshelek.md#perechisleniya-enums)  | Сеть перевода (например, `TRC20`, `ERC20`).  Смотреть в документации [кошелька](../../obekty-dannykh/koshelek.md#podderzhivaemye-valyuty-i-seti).                 |
| `walletAddress` | `string`                                                                      | Адрес кошелька получателя.                                                                                                                                        |
| `amount`        | `string`                                                                      | Сумма выплаты.                                                                                                                                                    |
| `feeValue`      | `string`                                                                      | Комиссия сети, рассчитанная заранее через отдельный запрос на эстимацию. Не указывайте случайные значения, так как это может привести к слишком высокой комиссии. |
| `gasPrice`      | `string`                                                                      | GasPrice, рассчитанная заранее через отдельный запрос на эстимацию. Опционально для Ethereum, цена газа.                                                          |

**Request**

<pre class="language-json" data-overflow="wrap" data-line-numbers><code class="lang-json"><strong>{
</strong><strong>    "currency": "USDT",
</strong><strong>    "network": "TRC20",
</strong><strong>    "walletAddress": "TXeLzMxaLMZ5GMANoLM3asuYCJwP8cnZu2",
</strong><strong>    "amount": "120",
</strong><strong>    "feeValue": "0.00001",
</strong><strong>    "gasPrice": "0" // only for ethereum
</strong>}
</code></pre>

💡 **Важно:**

* `feeValue/gasPrice` нужно получать через **отдельный запрос на эстимацию комиссии**.
* **Комиссия списывается в валюте выплаты**, и на её величину влияет комиссия блокчейна (сеть и токен).
* Указание произвольного `feeValue/gasPrice` (например, 300 для ERC20) может привести к слишком высокой комиссии.

***

**Response**

{% tabs %}
{% tab title="200 OK" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
{
  "id" 1,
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
Ошибка валидации:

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

Ошибка выполнения выплаты:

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
