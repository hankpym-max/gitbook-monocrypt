---
icon: filter
---

# Filtering

#### 🧩 What filters are

Many `GET` requests in the **Monocrypt API** use a flexible data filtering system.\
It is based on a **JSON structure** that describes search conditions (`and`, `or`, operators such as `eq`, `iLike`, `gte`, and others).\
On the frontend or in an SDK, the filter is passed as JSON,\
but under the hood it is converted into a **query string** that can also be used manually in tools such as `curl` or Postman.

***

#### 🔎 JSON filter example

```json
{
  "and": [
    {
      "or": [
        { "currency": { "eq": "USDT" } },
        { "currency": { "eq": "USDC" } }
      ]
    },
    {
      "or": [
        { "status": { "eq": "completed" } },
        { "status": { "eq": "processing" } }
      ]
    }
  ]
}
```

This filter means:

> Select all transactions where the currency is **USDT or USDC**\
> and the status is **completed or processing**.

***

#### 🧠 Main logical operators

| Operator | Description | Example |
| -------- | ----------- | ------- |
| `and` | All conditions must be satisfied | `and: [ {...}, {...} ]` |
| `or` | At least one condition must be satisfied | `or: [ {...}, {...} ]` |

***

#### ⚙️ Supported comparison operators

| Operator | Description | Example |
| -------- | ----------- | ------- |
| `isNot` | Checks that a field is not `null`, `true`, or `false` | `"isNot": null` |
| `eq` | Equal to a value | `"currency": { "eq": "USDT" }` |
| `neq` | Not equal to a value | `"status": { "neq": "failed" }` |
| `gt` | Greater than | `"amount": { "gt": "100" }` |
| `gte` | Greater than or equal | `"amount": { "gte": "100" }` |
| `lt` | Less than | `"amount": { "lt": "1000" }` |
| `lte` | Less than or equal | `"amount": { "lte": "1000" }` |
| `in` | Included in a list of values | `"currency": { "in": ["USDT", "USDC"] }` |
| `notIn` | Not included in a list | `"status": { "notIn": ["failed", "pending"] }` |
| `like` | Similar to a value, case-sensitive | `"name": { "like": "%John%" }` |
| `iLike` | Similar to a value, case-insensitive | `"email": { "iLike": "%@gmail.com%" }` |
| `between` | Between a lower and upper boundary | `"amount": { "between": { "lower": 100, "upper": 500 } }` |

***

#### 🧩 JSON to query string conversion

```json
{
  "and": [
    {
      "or": [
        { "currency": { "eq": "USDT" } },
        { "currency": { "eq": "USDC" } }
      ]
    },
    {
      "or": [
        { "status": { "eq": "completed" } }
      ]
    }
  ]
}
```

It is converted into:

```
filter[and][0][or][0][currency][eq]=USDT&
filter[and][0][or][1][currency][eq]=USDC&
filter[and][1][or][0][status][eq]=completed
```

***

#### 💻 `curl` example

```bash
curl -X GET "xxx.xxx/v1/transactions?filter[and][0][or][0][currency][eq]=USDT&filter[and][0][or][1][currency][eq]=USDC&filter[and][1][or][0][status][eq]=completed" \
  -H "x-api-key: your-api-key"
```

***

### ⚡ `axios` example

> On the frontend or in Node.js, filters are easier to pass as an object because axios converts them into a query string automatically.

```js
import axios from "axios";

const filter = {
  and: [
    {
      or: [
        { currency: { eq: "USDT" } },
        { currency: { eq: "USDC" } }
      ]
    },
    {
      or: [
        { status: { eq: "completed" } },
        { status: { eq: "processing" } }
      ]
    }
  ]
};

const response = await axios.get("https://xxx.xxx/v1/transactions", {
  headers: {
    "x-api-key": "your-api-key"
  },
  params: {
    filter,
    paging: { limit: 20, offset: 0 },
    sorting: [{ field: "createdAt", direction: "DESC" }]
  }
});

console.log(response.data);
```

***

#### ⚠️ Important

* Use **URL encoding** (`%20`, `%25`, and so on) when passing filters manually.
* For complex requests, it is recommended to use **axios** instead of assembling the string by hand.
* All filtered `GET` requests also support:
* `paging[limit]` and `paging[offset]` for pagination
* `sorting[0][field]` and `sorting[0][direction]` for result ordering

***
