# Обновить клиентов в юните

Эндпоинт позволяет **изменять список клиентов, привязанных к юниту**. Можно одновременно **добавлять новых клиентов и удалять существующих**.

💡 **Важно:** Перед вызовом запроса рекомендуется получить список всех клиентов через `/v1/clients`, чтобы понимать, кого нужно добавить, а кого удалить.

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

<table><thead><tr><th width="215">Имя</th><th width="128">Тип</th><th>Описание</th></tr></thead><tbody><tr><td><code>added</code></td><td>object</td><td>Массив клиентов (id, email)</td></tr><tr><td><code>removed</code></td><td>object</td><td>Массив клиентов (id, email)</td></tr></tbody></table>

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
