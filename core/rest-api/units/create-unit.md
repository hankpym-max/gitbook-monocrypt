# Create unit

Creates a new unit within the business structure. A unit can be either a **root unit** or a **child unit**, depending on whether a parent unit is specified.

💡 **Example use cases:**

* Creating a new business department such as `"iGaming"`, `"Marketing"`, or `"E-commerce"`.
* Later using this unit to create **clients and invoices**, attach wallets, and monitor transactions.

💡 **Important:**

* A **unit is created without wallets**. To work with specific currencies and networks, add wallets with a separate request.
* Before creating a unit, determine the correct **parent ID** if the new unit should be nested under an existing one.

***

<mark style="color:yellow;">**`POST`**</mark>`/v1/units`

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
| `name` | `string` | Unit name |
| `parent` | `integer` | Parent unit identifier. Use `null` to create a top-level unit |
| `description` | `string` | Optional description |

**Request**

{% code overflow="wrap" lineNumbers="true" %}
```json
{
  "name": "Unit one",
  "parent": 1,
  "description": "Field is not required"
}
```
{% endcode %}

**Response**

{% tabs %}
{% tab title="201 Created" %}
{% code overflow="wrap" lineNumbers="true" %}
```json
{
    "name": "test api unit",
    "parent": {
        "id": 635,
        "createdAt": "2023-12-18T10:28:12.128Z",
        "updatedAt": "2023-12-18T10:28:12.128Z",
        "uuid": "a34b14bd-7904-437b-9311-1594f0019e4e",
        "name": "TestUnit",
        "rootUnitId": 102,
        "parentId": null,
        "adminIds": [],
        "description": "Some description",
        "isActive": true,
        "children": [
            {
                "id": 636,
                "createdAt": "2023-12-18T11:19:01.383Z",
                "updatedAt": "2023-12-18T11:19:01.383Z",
                "uuid": "4cedf7ab-5cff-41e2-b936-5f5225aec969",
                "name": "test",
                "rootUnitId": 102,
                "parentId": 635,
                "adminIds": [],
                "description": null,
                "isActive": true
            },
            {
                "id": 639,
                "createdAt": "2023-12-18T11:24:42.174Z",
                "updatedAt": "2023-12-18T11:24:42.174Z",
                "uuid": "f7cd11f8-859d-46e3-a5df-b892e874dc37",
                "name": "sdfghj",
                "rootUnitId": 102,
                "parentId": 635,
                "adminIds": [],
                "description": null,
                "isActive": true
            }
        ]
    },
    "clients": [],
    "description": "Field is not required",
    "rootUnitId": 102,
    "children": [],
    "parentId": 635,
    "id": 859,
    "createdAt": "2024-04-09T11:44:52.936Z",
    "updatedAt": "2024-04-09T11:44:52.936Z",
    "uuid": "c4eaf812-4a85-4bd0-8e06-6719cc7b91ab",
    "adminIds": [],
    "isActive": true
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

💡 **Note:**

* After a unit is created, its **ID** can be used to attach **clients, invoices, and wallets**, and to query transactions related to that unit.
* Wallets are added in a separate request, which keeps the structure lean and allows you to create only the currencies and networks you actually need.
