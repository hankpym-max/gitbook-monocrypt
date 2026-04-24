---
icon: money-simple-from-bracket
---

# Transactions

Returns the list of transactions associated with a unit, client, or the system as a whole.\
The request supports filtering transactions by parameters such as status, type, network, currency, dates, and addresses.

💡 **Why it matters:**\
This endpoint is used for **analytics**, **tracking incoming and outgoing flows**, **status monitoring**, and for **integration into finance dashboards or CRM systems** where a full transaction history is required.

<mark style="color:green;">**`GET`**</mark>`/v1/transactions`

**Headers**

<details>

<summary>Example of x-api-key</summary>

74364121-2fb8-4e06-b093-7b1f83f0d5a8

</details>

{% hint style="info" %}
Please note: the x-api-key is unique and provided to each client individually by Monocrypt.
{% endhint %}

### **Query Parameters** 📝

Filters are passed to the backend in JSON form, but **under the hood they are converted into query parameters**.

Example JSON filter:

```json
{
  "and": [
    { "or": [{ "txId": { "iLike": "%5fe07d8de..." } }] },
    { "or": [{ "currency": { "eq": "USDT" } }, { "currency": { "eq": "USDC" } }] },
    { "or": [{ "network": { "eq": "TRC20" } }, { "network": { "eq": "ERC20" } }] },
    { "or": [{ "status": { "eq": "completed" } }] }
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
filter[and][0][or][0][txId][iLike]=%255fe07d8de...
&filter[and][1][or][0][currency][eq]=USDT
&filter[and][1][or][1][currency][eq]=USDC
&filter[and][2][or][0][network][eq]=TRC20
&filter[and][2][or][1][network][eq]=ERC20
&filter[and][3][or][0][status][eq]=completed
```

💡 **Important:**

* Nested `and` and `or` objects become **square-bracketed query keys**.
* `%25` is the encoded form of `%`, which is commonly used in `iLike` filters.
* In browsers and tools such as Axios or Postman, the filter is ultimately sent as a query string rather than raw JSON.

### **Axios request example** ⚡

```js
const response = await axios.get('/v1/transactions', {
  headers: { 'x-api-key': 'YOUR_API_KEY' },
  params: {
    paging: { limit: 100, offset: 0 },
    sorting: [{ field: 'createdAt', direction: 'DESC' }],
    filter: {
      and: [
        { or: [{ txId: { iLike: "%5fe07d8de..." } }] },
        { or: [{ currency: { eq: "USDT" } }, { currency: { eq: "USDC" } }] },
        { or: [{ network: { eq: "TRC20" } }, { network: { eq: "ERC20" } }] },
        { or: [{ status: { eq: "completed" } }] }
      ]
    }
  }
});
```

***

### **Endpoint characteristics** ⚡

* Supports **filtering**, **pagination**, and **sorting**.
* Use `and` and `or` combinations for more advanced matching logic.
* Filter fields must match the **transaction entity** and related data.

***

**Response**

{% code lineNumbers="true" %}
```json
[
   {
      "id":284191,
      "createdAt":"2025-05-20T08:28:01.599Z",
      "updatedAt":"2025-05-20T08:28:01.655Z",
      "amount":"5310.596903",
      "availableAmount":"5257.316709",
      "refillFee":null,
      "paymentOrderId":null,
      "externalPaymentOrderId":null,
      "currency":"USDC",
      "network":"ERC20",
      "type":"REFILL",
      "status":"completed",
      "txId":"",
      "addressTo":"",
      "addressFrom":"",
      "riskScore":0,
      "direction":"payin",
      "origin":"outside_our_topup",
      "confirmations":12,
      "payload":{},
      "externalId":19924,
      "manager":null,
      "clientId":15029,
      "unitId":58,
      "invoiceId":null,
      "exchangeId":null,
      "nativeRate":"0.0003957613954547",
      "usdtRate":"0.9997",
      "annotation":null,
      "subId":null,
      "errorText":null,
      "change":null,
      "remainingBalance":"42713.931612",
      "massPayoutId":null,
      "client":{
         "id":15029,
         "createdAt":"2025-04-23T14:42:08.288Z",
         "updatedAt":"2025-04-23T14:42:08.288Z",
         "clientId":15029,
         "uuid":"5a438a82-d267-41a5-b60c-30cdf745ccc3",
         "email":"myriam_astier@yahoo.fr",
         "name":"PLcbdefbafa",
         "rootUnitId":4,
         "unitId":58,
         "isExternalParam":false,
         "wallets":[
            
         ]
      },
      "category":{
         "id":1,
         "createdAt":"2023-08-18T10:49:34.615Z",
         "updatedAt":"2023-08-18T10:49:34.615Z",
         "name":"Not Assigned",
         "color":null,
         "description":null,
         "group":{
            "id":1,
            "createdAt":"2023-08-18T10:49:34.615Z",
            "updatedAt":"2023-08-18T10:49:34.615Z",
            "name":"Not Assigned",
            "rootUnitId":null,
            "color":null,
            "description":null
         }
      },
      "unit":{
         "id":58,
         "createdAt":"2024-12-16T10:52:56.455Z",
         "updatedAt":"2025-02-25T00:43:57.414Z",
         "uuid":"68ef436c-a070-4e4f-b028-8457cad9f5fa",
         "name":"Tyrion Capital",
         "rootUnitId":4,
         "parentId":8,
         "adminIds":[
            17,
            18,
            5,
            38
         ],
         "description":null,
         "isActive":true,
         "logo":null
      },
      "invoice":null,
      "exchange":null,
      "totalFee":"53.280194",
      "walletName":""
   }
]
```
{% endcode %}

***
