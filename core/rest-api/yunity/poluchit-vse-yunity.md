# Получить все юниты

Получение списка всех **Units** (организационных отделов) в вашей бизнес-структуре.\
Этот запрос используется для:

* визуализации иерархии подразделений;
* получения `unitId`, чтобы в дальнейшем:
  * создавать **Clients** и **Invoices**, привязанные к нужному отделу;
  * выполнять **платежи** или другие финансовые операции от имени конкретного Unit.

<mark style="color:green;">**`GET`**</mark>`/v1/units`

**Headers**

<details>

<summary>Example of x-api-key</summary>

74364121-2fb8-4e06-b093-7b1f83f0d5a8

</details>

{% hint style="info" %}
Please note: the x-api-key is unique and provided to each client individually by Monocrypt.
{% endhint %}

{% tabs %}
{% tab title="200 OK" %}
<pre class="language-json" data-overflow="wrap" data-line-numbers><code class="lang-json">{
  "49": [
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
<strong>      "wallets": [
</strong>        {
          "id": 2625,
          "createdAt": "2025-10-16T12:18:54.604Z",
          "updatedAt": "2025-10-31T04:00:21.210Z",
          "subId": null,
          "clientId": null,
          "unitId": 239,
          "invoiceId": null,
          "name": null,
          "currency": "BTC",
          "network": "Bitcoin",
          "balance": 0,
          "transit_balance": 0,
          "service_fee_balance": 0,
          "walletAddress": "tb1qvt8lytc4v6kxua42plvaq5mrlcsa8m5rjs8eca",
          "riskScore": 0,
          "total_deposits": "0"
        },
        {
          "id": 2628,
          "createdAt": "2025-10-16T12:18:59.252Z",
          "updatedAt": "2025-10-30T15:15:04.566Z",
          "subId": null,
          "clientId": null,
          "unitId": 239,
          "invoiceId": null,
          "name": null,
          "currency": "ETH",
          "network": "ERC20",
          "balance": 4.25698452e-10,
          "transit_balance": 0,
          "service_fee_balance": 0,
          "walletAddress": "0x42E22919D1133cea77c23e29e05a63787044ebf1",
          "riskScore": 0,
          "total_deposits": "0"
        },
        {
          "id": 2627,
          "createdAt": "2025-10-16T12:18:56.978Z",
          "updatedAt": "2025-10-31T04:00:31.296Z",
          "subId": null,
          "clientId": null,
          "unitId": 239,
          "invoiceId": null,
          "name": null,
          "currency": "USDT",
          "network": "TRC20",
          "balance": 3.296164,
          "transit_balance": 0,
          "service_fee_balance": 0,
          "walletAddress": "TEH22JTjF76B81XosER3wKSDB2s7DB3rWm",
          "riskScore": 0.5,
          "total_deposits": "138000000"
        },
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
        },
        {
          "id": 2626,
          "createdAt": "2025-10-16T12:18:56.978Z",
          "updatedAt": "2025-10-31T04:00:06.729Z",
          "subId": null,
          "clientId": null,
          "unitId": 239,
          "invoiceId": null,
          "name": null,
          "currency": "TRX",
          "network": "TRC20",
          "balance": 44.528,
          "transit_balance": 0,
          "service_fee_balance": 0,
          "walletAddress": "TEH22JTjF76B81XosER3wKSDB2s7DB3rWm",
          "riskScore": 0.5075,
          "total_deposits": "40000000"
        },
        {
          "id": 2630,
          "createdAt": "2025-10-16T12:18:59.252Z",
          "updatedAt": "2025-10-30T15:15:45.869Z",
          "subId": null,
          "clientId": null,
          "unitId": 239,
          "invoiceId": null,
          "name": null,
          "currency": "USDC",
          "network": "ERC20",
          "balance": 0,
          "transit_balance": 0,
          "service_fee_balance": 0,
          "walletAddress": "0x42E22919D1133cea77c23e29e05a63787044ebf1",
          "riskScore": 0,
          "total_deposits": "0"
        }
      ],
      "children": [
        {
          "id": 244,
          "createdAt": "2025-10-17T11:13:22.886Z",
          "updatedAt": "2025-10-17T11:13:22.886Z",
          "uuid": "988aa119-c1b4-4cd4-8d90-adb9a9ce0a55",
          "name": "It is API unit",
          "rootUnitId": 49,
          "parentId": 239,
          "adminIds": [],
          "description": "Trying to create unit inside root UNIT",
          "isActive": true,
          "logo": null,
          "wallets": [
            {
              "id": 2640,
              "createdAt": "2025-10-17T11:14:59.842Z",
              "updatedAt": "2025-10-31T04:00:08.115Z",
              "subId": null,
              "clientId": null,
              "unitId": 244,
              "invoiceId": null,
              "name": "wallet-name-for-API",
              "currency": "TRX",
              "network": "TRC20",
              "balance": 6.75,
              "transit_balance": 0,
              "service_fee_balance": 0,
              "walletAddress": "THioEj9NiweLjK9UgD63zpMR22H9ePfdPu",
              "riskScore": 0.1,
              "total_deposits": "50000000"
            },
            {
              "id": 2641,
              "createdAt": "2025-10-17T11:14:59.842Z",
              "updatedAt": "2025-10-31T04:00:31.695Z",
              "subId": null,
              "clientId": null,
              "unitId": 244,
              "invoiceId": null,
              "name": "wallet-name-for-API",
              "currency": "USDT",
              "network": "TRC20",
              "balance": 39.95,
              "transit_balance": 0,
              "service_fee_balance": 0,
              "walletAddress": "THioEj9NiweLjK9UgD63zpMR22H9ePfdPu",
              "riskScore": 0.6275,
              "total_deposits": "40000000"
            },
            {
              "id": 2648,
              "createdAt": "2025-10-20T08:23:09.888Z",
              "updatedAt": "2025-10-30T15:15:05.070Z",
              "subId": null,
              "clientId": null,
              "unitId": 244,
              "invoiceId": null,
              "name": null,
              "currency": "ETH",
              "network": "ERC20",
              "balance": 0,
              "transit_balance": 0,
              "service_fee_balance": 0,
              "walletAddress": "0x3435279b4FE924821291D9e68c6A12f51aBED9b1",
              "riskScore": 0,
              "total_deposits": "0"
            },
            {
              "id": 2649,
              "createdAt": "2025-10-20T08:23:09.888Z",
              "updatedAt": "2025-10-30T15:15:22.247Z",
              "subId": null,
              "clientId": null,
              "unitId": 244,
              "invoiceId": null,
              "name": null,
              "currency": "USDT",
              "network": "ERC20",
              "balance": 10,
              "transit_balance": 0,
              "service_fee_balance": 0,
              "walletAddress": "0x3435279b4FE924821291D9e68c6A12f51aBED9b1",
              "riskScore": 0.5,
              "total_deposits": "10000000"
            },
            {
              "id": 2650,
              "createdAt": "2025-10-20T08:23:09.888Z",
              "updatedAt": "2025-10-30T15:15:47.043Z",
              "subId": null,
              "clientId": null,
              "unitId": 244,
              "invoiceId": null,
              "name": null,
              "currency": "USDC",
              "network": "ERC20",
              "balance": 0,
              "transit_balance": 0,
              "service_fee_balance": 0,
              "walletAddress": "0x3435279b4FE924821291D9e68c6A12f51aBED9b1",
              "riskScore": 0,
              "total_deposits": "0"
            }
          ],
          "children": [],
          "totalBalances": {
            "TRX": "6.75",
            "USDT": "49.95",
            "ETH": "0",
            "USDC": "0"
          }
        },
        {
          "id": 245,
          "createdAt": "2025-10-27T08:24:09.579Z",
          "updatedAt": "2025-10-27T08:24:09.579Z",
          "uuid": "b99749de-8acc-47a3-ba8e-bcd502c05086",
          "name": "It is API unit second",
          "rootUnitId": 49,
          "parentId": 239,
          "adminIds": [],
          "description": "Trying to create unit inside root UNIT",
          "isActive": true,
          "logo": null,
          "wallets": [],
          "children": [],
          "totalBalances": {}
        }
      ],
      "totalBalances": {
        "TRX": "51.278",
        "USDT": "133.245545",
        "ETH": "0.000000000425698452",
        "USDC": "0",
        "BTC": "0"
      }
    }
  ]
}
</code></pre>
{% endtab %}

{% tab title="401 Unauthorized" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
{
  "statusCode": 401,
  "message": "ApiKey: undefined unauthorized",
  "error": "Unauthorized"
}
```
{% endcode %}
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
