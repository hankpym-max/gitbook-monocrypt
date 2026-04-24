# Создать контрагента

Создает нового клиента (контрагента) в системе. Контрагент привязывается к конкретному юниту и создается **без кошельков**. Для работы с валютами необходимо создать кошелек отдельным [запросом](dobavit-koshelek-kontragenta.md).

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

**Пояснения:**

| Поле              | Тип     | Обязательное | Описание                                                                                                   |
| ----------------- | ------- | ------------ | ---------------------------------------------------------------------------------------------------------- |
| `name`            | string  | да           | Имя клиента/контрагента                                                                                    |
| `email`           | string  | да           | Электронная почта клиента                                                                                  |
| `unitId`          | integer | да           | **ID юнита**, к которому будет привязан клиент. Нужно знать заранее для правильного распределения средств. |
| `isExternalParam` | boolean | нет          | Используется для интеграций или маркировки клиентов сторонними системами.                                  |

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
<pre class="language-json"><code class="lang-json"><strong>{
</strong>  "statusCode": 400,
  "message": "Counterparty already exists"
}
</code></pre>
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
