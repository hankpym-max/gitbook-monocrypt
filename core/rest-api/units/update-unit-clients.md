# Update unit clients

Updates the list of clients linked to a unit. You can **add new clients and remove existing ones in the same request**.

💡 **Important:** Before calling this endpoint, it is recommended to fetch the current client list through `/v1/clients` so you know which clients should be added and which should be removed.

<mark style="color:blue;">**`PUT`**</mark>`/v1/units/:uuid/clients`

**Headers**

<details>

<summary>Example of x-api-key</summary>

74364121-2fb8-4e06-b093-7b1f83f0d5a8

</details>

{% hint style="info" %}
Please note: the x-api-key is unique and provided to each client individually by Monocrypt.
{% endhint %}

**Body**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `added` | `object[]` | Array of clients to add, for example `{ id, email }` |
| `removed` | `object[]` | Array of clients to remove, for example `{ id, email }` |

**Request**

{% code overflow="wrap" lineNumbers="true" %}
```json
{
  "added": [
    {
      "id": 1,
      "email": "test@test.com"
    }
  ],
  "removed": [
    {
      "id": 2,
      "email": "test2@test.com"
    }
  ]
}
```
{% endcode %}

**Response**

{% tabs %}
{% tab title="200 OK" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
```
{% endcode %}
{% endtab %}
{% endtabs %}
