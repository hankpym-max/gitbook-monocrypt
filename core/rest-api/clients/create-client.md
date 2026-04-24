# Create client

Creates a new client in the system. The client is linked to a specific unit and is created **without wallets**. To work with currencies and networks, create a wallet with a separate [request](add-client-wallet.md).

<mark style="color:yellow;">**`POST`**</mark>`/v1/clients`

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
  "name": "John Doe",
  "email": "test@test.com",
  "unitId": 1,
  "isExternalParam": false
}
```

**Field descriptions:**

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `name` | `string` | yes | Client or counterparty name |
| `email` | `string` | yes | Client email address |
| `unitId` | `integer` | yes | **Unit ID** the client will be linked to. This should be known in advance so funds are routed correctly |
| `isExternalParam` | `boolean` | no | Used for integrations or for marking clients imported from external systems |

***

**Response**

{% tabs %}
{% tab title="201 Created" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
{
    "id": 432,
    "createdAt": "2024-04-09T11:43:18.461Z",
    "updatedAt": "2024-04-09T11:43:18.461Z",
    "clientId": 458,
    "uuid": "8b4dc367-25d0-42cb-ab1a-a97ee739c572",
    "email": "test123@test.com",
    "phone": null,
    "name": "John Doe",
    "rootUnitId": 102,
    "unitId": 635,
    "wallets": [],
    "labels": []
}
```
{% endcode %}
{% endtab %}

{% tab title="400 BadRequest" %}
```json
{
  "statusCode": 400,
  "message": "Counterparty already exists"
}
```
{% endtab %}

{% tab title="404 NotFound" %}
```json
{
  "statusCode": 404,
  "message": "Unit not found"
}
```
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
