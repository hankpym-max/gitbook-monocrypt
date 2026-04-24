# 🔑 Авторизация

Все приватные endpoints требуют подписи запроса и передачи публичного ключа.

### 📌 Заголовки для запроса

Каждый защищённый запрос должен содержать:

| Заголовок       | Описание                                         |
| --------------- | ------------------------------------------------ |
| `X-M-APIKEY`    | **Публичный** API ключ клиента                   |
| `X-M-PAYLOAD`   | Payload запроса, закодированный в Base64         |
| `X-M-SIGNATURE` | HMAC-SHA512 подпись payload **приватным** ключом |

> ⚠️ Важно: **payload всегда содержит `nonce` и `request`**.\
> Тело запроса (`body`) добавляется только для запросов с телом (POST, PUT, PATCH).

***

### ⚙️ Формирование payload

#### Структура payload

```json
{
  "nonce": 1699981234567,
  "request": "v1/units/withdraw",
  "amount": 100, // body
  "currency": "USDT" // body
}
```

* **`nonce`** — уникальный идентификатор запроса. Обычно `Date.now()`.
* **`request`** — путь эндпоинта без ведущего слеша (`v1/units/withdraw`).
* Остальные поля — параметры запроса (для POST, PUT, PATCH).

> 🔹 Для GET-запросов достаточно только `nonce` и `request`.

***

#### Канонизация полей

Перед отправкой payload на клиенте **обязательно сортировать поля**:

```typescript
function preparePayload(payload: Record<string, any>) {
  const sorted: Record<string, any> = {};
  Object.keys(payload)
    .sort()
    .forEach((k) => (sorted[k] = payload[k]));
  return sorted;
}
```

> Сервер проверяет порядок полей. Чтобы тело запроса не было перехвачено и не было изменено. Несоответствие приводит к ошибке `403 Invalid payload parameters`.

***

#### Пример генерации заголовков

```typescript
import crypto from 'crypto';

function signPayload(payload: string, secret: string): string {
  return crypto.createHmac('sha512', secret).update(payload).digest('hex');
}

function generateNonce(): string {
  return Date.now().toString();
}

function generateHeaders(apiKey: string, secret: string, body: Record<any, unknow>) {
  const payloadObj = {
    request: 'v1/units/withdraw',
    nonce: generateNonce(),
    ...body,
  };

  const canonicalPayload = preparePayload(payloadObj); // сортируем ключи
  const payloadStr = JSON.stringify(canonicalPayload);
  const payloadB64 = Buffer.from(payloadStr).toString('base64');
  const signature = signPayload(payloadB64, secret);

  return {
    headers: {
      'Content-Type': 'application/json',
      'X-M-APIKEY': apiKey,
      'X-M-PAYLOAD': payloadB64,
      'X-M-SIGNATURE': signature
    },
    payload: canonicalPayload
  };
}
```

***

### ⏱ Nonce

* `nonce` предотвращает повторные запросы (replay attack).
* Сервер проверяет уникальность и допустимое время запроса.
* Допустимое отклонение: ±5 минут.
* Ошибки при нарушении:
  * `403 Nonce not provided`
  * `403 Replay detected`
  * `403 Your nonce is more than X seconds greater or less than the current nonce`

***

### ⚡ Рейтлимит

* Ограничение количества запросов за интервал времени.
* Идентификация пользователя через `X-M-APIKEY` или IP.
* Ошибка при превышении лимита: **429 Too Many Requests**

```json
{
  "statusCode": 429,
  "message": "Request limit exceeded. Please try again later."
}
```

***

### ❌ Возможные ошибки

<table><thead><tr><th width="115.69921875">Код</th><th width="320.2109375">Ошибка</th><th>Описание</th></tr></thead><tbody><tr><td>400</td><td>Invalid payload</td><td>Payload невалиден (не Base64 или некорректный JSON)</td></tr><tr><td>400</td><td>Request not provided</td><td>Поле <code>request</code> отсутствует в payload</td></tr><tr><td>401</td><td>Required headers not provided</td><td>Отсутствует один из заголовков (<code>X-M-APIKEY</code>, <code>X-M-PAYLOAD</code>, <code>X-M-SIGNATURE</code>)</td></tr><tr><td>401</td><td>Invalid API key</td><td>Недействительный апи-ключ</td></tr><tr><td>401</td><td>Invalid signature</td><td>HMAC-подпись не совпадает с payload</td></tr><tr><td>403</td><td>Request does not match the endpoint</td><td>Поле <code>request</code> не соответствует фактическому пути запроса</td></tr><tr><td>403</td><td>Invalid payload parameters</td><td>Параметры запроса или порядок ключей нарушен</td></tr><tr><td>403</td><td>Nonce not provided</td><td>Отсутствует <code>nonce</code></td></tr><tr><td>403</td><td>Replay detected</td><td>Повторное использование <code>nonce</code></td></tr><tr><td>403</td><td>Your nonce is more than X seconds greater or less than the current nonce</td><td>Время запроса слишком далеко от текущего времени сервера</td></tr><tr><td>403</td><td>You don’t have permission to use this endpoint</td><td>Недостаточно прав для выполнения операции</td></tr><tr><td>429</td><td>Request limit exceeded. Please try again later.</td><td>Превышен рейтлимит</td></tr></tbody></table>

***

### 🔗 Примеры запросов

{% tabs %}
{% tab title="GET" %}
```javascript
const payload = preparePayload({
  nonce: Date.now(),
  request: "v1/units"
});

const { data } = await axios.get("https://api.example.com/v1/units", {
  headers: generateHeaders(payload, API_KEY, SECRET_KEY);
});

```
{% endtab %}

{% tab title="POST" %}
```javascript
const body = { amount: 100, currency: "USDT" };

const payload = preparePayload({
  nonce: Date.now(),
  request: "v1/units/withdraw",
  ...body,
});

const { data } = await axios.post("https://api.example.com/v1/units", body, {
  headers: generateHeaders(payload, API_KEY, SECRET_KEY),
});

```
{% endtab %}
{% endtabs %}



