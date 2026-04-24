# Создать юнит

Эндпоинт позволяет **создавать новый юнит (отдел/департамент/команду) в структуре бизнеса**. Юнит может быть **корневым или вложенным**, в зависимости от того, указан ли родительский юнит.

💡 **Пример использования:**

* Создание нового отдела в бизнес-структуре, например "iGaming", "Маркетинг" или "Е-коммерс".
* В дальнейшем можно создавать **клиентов и инвойсы** в этом юните, привязывать кошельки и отслеживать транзакции.

💡 **Важно:**

* **Юнит создается без кошельков.** Для работы с определенными валютами и сетями необходимо выполнить отдельный запрос на добавление кошельков.
* Перед созданием юнита уточните **parent ID**, если хотите вложить юнит в существующий отдел.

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

<table><thead><tr><th width="215">Name</th><th width="128">Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code></td><td>string</td><td>Имя юнта</td></tr><tr><td><code>parent</code></td><td>integer</td><td>Идентификатор родительского юнита, можно указать <code>null</code>, если хотите создать юнит 1 ровня</td></tr><tr><td><code>description</code></td><td>string</td><td>Описание</td></tr></tbody></table>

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

💡 **Примечание:**

* После создания юнита можно использовать его **ID** для привязки **клиентов, инвойсов и кошельков**, а также для просмотра транзакций в рамках этого юнита.
* Добавление кошельков выполняется отдельным запросом, что позволяет оптимизировать структуру и создавать только нужные валюты и сети.
