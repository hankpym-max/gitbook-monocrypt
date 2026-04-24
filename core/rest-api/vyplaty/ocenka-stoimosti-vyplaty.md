# Оценка стоимости выплаты

Эндпоинт позволяет **оценить размер комиссии сети** перед созданием платежного ордера.\
Используется для того, чтобы корректно указать `feeValue` при создании выплаты и избежать слишком высокой комиссии.

💡 **Пример использования:**

* Оценка комиссии перед выводом средств с юнита.
* Подготовка корректного `feeValue` для запроса **POST /v1/units/withdraw/:uuid**.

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

| Поле          | Тип                  | Описание                                                                                                  |
| ------------- | -------------------- | --------------------------------------------------------------------------------------------------------- |
| `network`     | `WalletNetworkEnum`  | Сеть для перевода (`TRC20`, `ERC20`, и т.д.).                                                             |
| `currency`    | `WalletCurrencyEnum` | Валюта выплаты (`USDT`, `ETH`, и т.д.).                                                                   |
| `amount`      | `string`             | Сумма выплаты.                                                                                            |
| `addressFrom` | `string`             | Кошелек **системы Monocrypt**, с которого будут списаны средства. Эстимация для чужих адресов невозможна. |
| `addressTo`   | `string`             | Адрес получателя выплаты.                                                                                 |

💡 **Важно:**

* Эндпоинт работает **только с кошельками нашей системы** (`addressFrom`).
* На величину комиссии влияет **сеть и токен**, а также загруженность блокчейна.

***

### **Response**

{% tabs %}
{% tab title="200 OK" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
{
    "feeValue": 0.000052,
    "totalFee": 0.000052,
    "gasPrice": 1100013, // ethereum only
    "serviceFee": 0.005000023100273 
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

***

💡 **Примечание:**

* Используйте этот эндпоинт перед созданием выплаты, чтобы корректно указать `feeValue` и избежать переплаты комиссии.
* Рекомендуется всегда проверять эстимированную комиссию для каждой транзакции, особенно в сетях с высокой волатильностью газа (например, Ethereum).
