# 🔑 Authorization

All private endpoints require the request to be signed and the public API key to be included.

### 📌 Request headers

Every protected request must contain:

| Header | Description |
| ------ | ----------- |
| `X-M-APIKEY` | The client's **public** API key |
| `X-M-PAYLOAD` | The request payload encoded in Base64 |
| `X-M-SIGNATURE` | The HMAC-SHA512 signature of the payload generated with the **private** key |

> ⚠️ Important: the **payload always contains `nonce` and `request`**.\
> The request body (`body`) is added only for requests that actually have a body (`POST`, `PUT`, `PATCH`).

***

### ⚙️ Building the payload

#### Payload structure

```json
{
  "nonce": 1699981234567,
  "request": "v1/units/withdraw",
  "amount": 100,
  "currency": "USDT"
}
```

* **`nonce`** is a unique request identifier, usually `Date.now()`.
* **`request`** is the endpoint path without the leading slash, for example `v1/units/withdraw`.
* All remaining fields are request parameters for `POST`, `PUT`, and `PATCH`.

> 🔹 For `GET` requests, only `nonce` and `request` are required.

***

#### Field canonicalization

Before sending the payload, the client **must sort the fields**:

```typescript
function preparePayload(payload: Record<string, any>) {
  const sorted: Record<string, any> = {};
  Object.keys(payload)
    .sort()
    .forEach((k) => (sorted[k] = payload[k]));
  return sorted;
}
```

> The server validates field order. A mismatch results in `403 Invalid payload parameters`.

***

#### Example header generation

```typescript
import crypto from "crypto";

function signPayload(payload: string, secret: string): string {
  return crypto.createHmac("sha512", secret).update(payload).digest("hex");
}

function generateNonce(): string {
  return Date.now().toString();
}

function generateHeaders(apiKey: string, secret: string, body: Record<string, unknown>) {
  const payloadObj = {
    request: "v1/units/withdraw",
    nonce: generateNonce(),
    ...body,
  };

  const canonicalPayload = preparePayload(payloadObj);
  const payloadStr = JSON.stringify(canonicalPayload);
  const payloadB64 = Buffer.from(payloadStr).toString("base64");
  const signature = signPayload(payloadB64, secret);

  return {
    headers: {
      "Content-Type": "application/json",
      "X-M-APIKEY": apiKey,
      "X-M-PAYLOAD": payloadB64,
      "X-M-SIGNATURE": signature
    },
    payload: canonicalPayload
  };
}
```

***

### ⏱ Nonce

* `nonce` protects against replay attacks.
* The server validates uniqueness and acceptable request time.
* Allowed drift: ±5 minutes.
* Violations can result in:
* `403 Nonce not provided`
* `403 Replay detected`
* `403 Your nonce is more than X seconds greater or less than the current nonce`

***

### ⚡ Rate limiting

* The API limits the number of requests per time window.
* Clients are identified by `X-M-APIKEY` or IP address.
* When the limit is exceeded, the server returns **429 Too Many Requests**.

```json
{
  "statusCode": 429,
  "message": "Request limit exceeded. Please try again later."
}
```

***

### ❌ Possible errors

| Code | Error | Description |
| ---- | ----- | ----------- |
| 400 | `Invalid payload` | The payload is invalid, for example not Base64 or not valid JSON |
| 400 | `Request not provided` | The `request` field is missing from the payload |
| 401 | `Required headers not provided` | One of the required headers is missing: `X-M-APIKEY`, `X-M-PAYLOAD`, or `X-M-SIGNATURE` |
| 401 | `Invalid API key` | The API key is invalid |
| 401 | `Invalid signature` | The HMAC signature does not match the payload |
| 403 | `Request does not match the endpoint` | The `request` field does not match the actual request path |
| 403 | `Invalid payload parameters` | Request parameters are invalid or the key order is incorrect |
| 403 | `Nonce not provided` | The `nonce` field is missing |
| 403 | `Replay detected` | The `nonce` value has already been used |
| 403 | `Your nonce is more than X seconds greater or less than the current nonce` | The request timestamp is too far from the server time |
| 403 | `You don’t have permission to use this endpoint` | The client does not have permission to call this endpoint |
| 429 | `Request limit exceeded. Please try again later.` | The rate limit has been exceeded |

***

### 🔗 Request examples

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
