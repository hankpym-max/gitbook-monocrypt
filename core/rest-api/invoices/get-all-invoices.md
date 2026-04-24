# Get all invoices

Returns a list of invoices with filtering, sorting, and pagination. This endpoint is used to find a specific invoice or analyze the complete invoice set.

💡 **Important:** You can pass complex filters with `and` and `or` logic to combine multiple conditions.

<mark style="color:green;">**`GET`**</mark>`/v1/invoices`

**Headers**

<details>

<summary>Example of x-api-key</summary>

74364121-2fb8-4e06-b093-7b1f83f0d5a8

</details>

{% hint style="info" %}
Please note: the x-api-key is unique and provided to each client individually by Monocrypt.
{% endhint %}

***

### **Query Parameters** 📝

Filters are passed to the backend in JSON form, but **under the hood they are converted into query parameters**.

Example JSON filter:

```json
{
  "and": [
    { "or": [{ "currency": { "eq": "USDT" } }, { "currency": { "eq": "USDC" } }] },
    { "or": [{ "network": { "eq": "TRC20" } }, { "network": { "eq": "ERC20" } }] },
    { "or": [{ "status": { "eq": "settled" } }] }
  ]
}
```

***

#### **How it looks in a browser or URL** 🌐

When sending a `GET` request, the JSON is converted into a URL-encoded string:

```
paging[limit]=100&
paging[offset]=0&
sorting[0][field]=createdAt&
sorting[0][direction]=DESC&
filter[and][0][or][0][currency][eq]=USDT&
filter[and][0][or][1][currency][eq]=USDC&
filter[and][1][or][0][network][eq]=TRC20&
filter[and][1][or][1][network][eq]=ERC20&
filter[and][2][or][0][status][eq]=settled
```

💡 **Important:**

* Nested `and` and `or` objects become **square-bracketed query keys**.
* `%25` is the encoded form of `%`, which is commonly used in `iLike` filters.
* In browsers and tools such as Axios or Postman, the filter is ultimately sent as a query string rather than raw JSON.

### **Axios request example** ⚡

```js
const response = await axios.get('/v1/invoices', {
  headers: { 'x-api-key': 'YOUR_API_KEY' },
  params: {
    paging: { limit: 100, offset: 0 },
    sorting: [{ field: 'createdAt', direction: 'DESC' }],
    filter: {
      and: [
        { or: [{ currency: { eq: "USDT" } }, { currency: { eq: "USDC" } }] },
        { or: [{ network: { eq: "TRC20" } }, { network: { eq: "ERC20" } }] },
        { or: [{ status: { eq: "settled" } }] }
      ]
    }
  }
});
```

***

### **Endpoint characteristics** ⚡

* Supports **filtering**, **pagination**, and **sorting**.
* Use `and` and `or` combinations for more advanced matching logic.
* Filter fields must correspond to the **invoice entity** and its related fields.
* For complete filter syntax, operators, and examples, see [Filtering](../../introduction/filtering.md).

***

**Response**

{% tabs %}
{% tab title="200 OK" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
{
    "nodes": [
        {
            "id": 33,
            "createdAt": "2024-12-13T17:09:05.076Z",
            "updatedAt": "2024-12-13T17:11:45.077Z",
            "uuid": "376479f1-d78e-432c-a115-782f39056cbe",
            "status": "settled",
            "title": "",
            "description": null,
            "amount": "0",
            "total_available_amount": "0.03",
            "total_received_amount": "0.3",
            "total_fee_paid": "0.003",
            "unitId": 5,
            "currency": "TRX",
            "network": "TRC20",
            "customerEmail": null,
            "manager": null,
            "unit": {
                "id": 5,
                "createdAt": "2024-11-26T08:16:49.423Z",
                "updatedAt": "2025-11-03T10:13:56.307Z",
                "uuid": "a5f0e33e-362c-44b0-9085-412f28253c6e",
                "name": "Main Unit",
                "rootUnitId": 7,
                "parentId": null,
                "adminIds": [10, 49],
                "description": "main business unit",
                "isActive": true,
                "logo": "/static/7/units/5/logo.png?hash=1762164836307",
                "wallets": [
                    {
                        "id": 12,
                        "createdAt": "2024-11-26T09:23:31.164Z",
                        "updatedAt": "2025-11-03T14:15:33.937Z",
                        "subId": null,
                        "clientId": null,
                        "unitId": 5,
                        "invoiceId": null,
                        "name": null,
                        "currency": "TRX",
                        "network": "TRC20",
                        "balance": "1502820052",
                        "transit_balance": "0",
                        "service_fee_balance": "14010000",
                        "walletAddress": "TL81465pss6JaVM1tseYBExiuGsD5LhT7Z",
                        "riskScore": 0.1641438402078489,
                        "total_deposits": "11696616000"
                    }
                ]
            },
            "wallets": [
                {
                    "id": 300,
                    "createdAt": "2024-12-13T17:09:05.076Z",
                    "updatedAt": "2024-12-13T17:12:50.175Z",
                    "subId": null,
                    "clientId": null,
                    "unitId": null,
                    "invoiceId": 33,
                    "name": null,
                    "currency": "TRX",
                    "network": "TRC20",
                    "balance": 0,
                    "transit_balance": 0,
                    "service_fee_balance": 0,
                    "walletAddress": "TVJjwz9wHgNpzyEa79NXk9RMk6my3MgyLq",
                    "riskScore": 0,
                    "total_deposits": "300000"
                }
            ],
            "transactions": [
                {
                    "id": 777,
                    "createdAt": "2024-12-13T17:10:38.598Z",
                    "updatedAt": "2024-12-13T17:12:50.175Z",
                    "amount": "-0.033",
                    "availableAmount": "-0.033",
                    "serviceFee": null,
                    "fee": "0.267",
                    "refillFee": "0.267",
                    "paymentOrderId": 320,
                    "externalPaymentOrderId": "cb1d5098-55fc-4754-a7c8-b9365103b9b4",
                    "currency": "TRX",
                    "network": "TRC20",
                    "type": "WITHDRAWALS",
                    "status": "completed",
                    "txId": "de707a7c6dbcdf078d2fe911b120cd405718bdf938f4e5d5996710ae63c89192",
                    "addressTo": "TL81465pss6JaVM1tseYBExiuGsD5LhT7Z",
                    "addressFrom": "TVJjwz9wHgNpzyEa79NXk9RMk6my3MgyLq",
                    "riskScore": 0,
                    "direction": "payout",
                    "origin": null,
                    "confirmations": 19,
                    "payload": {
                        "crystalTransferId": "Error",
                        "signals": {
                            "message": "Something went wrong. Please contact support!"
                        }
                    },
                    "externalId": null,
                    "manager": null,
                    "clientId": null,
                    "unitId": null,
                    "invoiceId": 33,
                    "exchangeId": null,
                    "nativeRate": "1",
                    "usdtRate": "0.2881",
                    "annotation": null,
                    "subId": null,
                    "errorText": null,
                    "change": null,
                    "remainingBalance": "0",
                    "massPayoutId": null
                },
                {
                    "id": 776,
                    "createdAt": "2024-12-13T17:09:30.746Z",
                    "updatedAt": "2024-12-13T17:10:36.343Z",
                    "amount": "0.3",
                    "availableAmount": "0.3",
                    "serviceFee": null,
                    "fee": null,
                    "refillFee": null,
                    "paymentOrderId": null,
                    "externalPaymentOrderId": null,
                    "currency": "TRX",
                    "network": "TRC20",
                    "type": "REFILL",
                    "status": "completed",
                    "txId": "68589e12318bc79d41b4b8a5c22549530db86ac85ecf4e518e6d44522d9d32e1",
                    "addressTo": "TVJjwz9wHgNpzyEa79NXk9RMk6my3MgyLq",
                    "addressFrom": "TRTrns29TM4t7V9veeCEtTwS23fv9RZUHo",
                    "riskScore": 0,
                    "direction": "payin",
                    "origin": "outside_topup",
                    "confirmations": 19,
                    "payload": {
                        "crystalTransferId": "Error",
                        "signals": {
                            "message": "Something went wrong. Please contact support!"
                        }
                    },
                    "externalId": 918,
                    "manager": null,
                    "clientId": null,
                    "unitId": null,
                    "invoiceId": 33,
                    "exchangeId": null,
                    "nativeRate": "1",
                    "usdtRate": "0.2881",
                    "annotation": null,
                    "subId": null,
                    "errorText": null,
                    "change": null,
                    "remainingBalance": "0.3",
                    "massPayoutId": null
                }
            ]
        }
    ],
    "totalCount": 583
}
```
{% endcode %}
{% endtab %}
{% endtabs %}
