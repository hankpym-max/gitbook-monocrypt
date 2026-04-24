# Создать кошелек юнита

Эндпоинт позволяет **добавить новый кошелек к юниту**.\
💡 Используется для расширения набора валют и сетей, с которыми юнит может работать.

<mark style="color:yellow;">**`POST`**</mark>`/v1/units/:uuid/wallets`

**Headers**

<details>

<summary>Example of x-api-key</summary>

74364121-2fb8-4e06-b093-7b1f83f0d5a8

</details>

{% hint style="info" %}
Please note: the x-api-key is unique and provided to each client individually by Monocrypt.
{% endhint %}

### **Request Body**

```json
{
  "currency": "USDT",
  "network": "TRC20",
  "name": "wallet-name"
}
```

| Поле       | Тип      | Описание                                                   |
| ---------- | -------- | ---------------------------------------------------------- |
| `currency` | `string` | Валюта кошелька (`USDT`, `ETH`, `BTC`, и т.д.).            |
| `network`  | `string` | Сеть/стандарт токена (`TRC20`, `ERC20`, `Bitcoin` и т.д.). |
| `name`     | `string` | Необязательное название кошелька для удобства.             |

💡 **Важно:**

* Юнит создается **без кошельков по умолчанию**, чтобы оптимизировать структуру.
* Кошельки добавляются отдельно для каждой валюты/сети, которые нужны юниту.

***

**Response**

{% tabs %}
{% tab title="201 Created" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
{
    "currency": "ETH",
    "network": "ERC20",
    "subId": null,
    "name": null,
    "unit": {
        "id": 223,
        "createdAt": "2025-10-10T12:45:50.785Z",
        "updatedAt": "2025-10-10T12:45:50.785Z",
        "uuid": "d9d72eff-d749-4e2f-99a3-b106a466faca",
        "name": "lvl2",
        "rootUnitId": 44,
        "parentId": null,
        "adminIds": [],
        "description": null,
        "isActive": true,
        "logo": null,
        "wallets": []
    },
    "walletAddress": "0xF37bC8d9012325F3e76F9B3E0263425a54a146Fe",
    "unitId": 223,
    "clientId": null,
    "invoiceId": null,
    "id": 2667,
    "createdAt": "2025-11-03T12:14:48.260Z",
    "updatedAt": "2025-11-03T12:14:48.260Z",
    "balance": "0",
    "transit_balance": "0",
    "service_fee_balance": "0",
    "riskScore": 0,
    "total_deposits": "0"
}
```
{% endcode %}
{% endtab %}

{% tab title="401 Unauthorized" %}
```json
{
  "statusCode": 401,
  "message": "ApiKey: undefined unauthorized",
  "error": "Unauthorized"
}
```
{% endtab %}

{% tab title="500 Internal Server Error" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
{
    "statusCode": 500,
    "message": "Internal server error"
}
```
{% endcode %}
{% endtab %}
{% endtabs %}
