# 🏦 Кошелек

Кошелёк — это базовая сущность, через которую происходят все финансовые операции: приём депозитов, отправка средств, списания комиссий и т.д.\
Каждый кошелёк может принадлежать **юниту**, **контрагенту** или **инвойсу** (в зависимости от контекста использования).

***

### 📘 Общая структура

```json
{
  "id": 2629,
  "createdAt": "2025-10-16T12:18:59.252Z",
  "updatedAt": "2025-10-30T15:15:20.705Z",
  "subId": null,
  "clientId": null,
  "unitId": 239,
  "invoiceId": null,
  "name": null,
  "currency": "USDT",
  "network": "ERC20",
  "balance": 79.999381,
  "transit_balance": 0,
  "service_fee_balance": 0,
  "walletAddress": "0x42E22919D1133cea77c23e29e05a63787044ebf1",
  "riskScore": 0.64,
  "total_deposits": "100000000"
}
```

***

#### 💱 Поддерживаемые валюты и сети

| Валюта   | Сеть        | Пример адреса                                | Примечание                                              |
| -------- | ----------- | -------------------------------------------- | ------------------------------------------------------- |
| **USDT** | **TRC20**   | `TNfJbJrL5b4oRVLhU3Gz6rj2qg4U5Kk5Uv`         | Основная сеть для стабильных монет. Низкая комиссия.    |
| **USDT** | **ERC20**   | `0xA9F9a81A624d2C18c57E5e1A2C7b9fB8F10D7E89` | Сеть Ethereum, используется для интеграций с DeFi.      |
| **USDC** | **ERC20**   | `0x7E62e5cDfB2Cf3E2f6bDdD3928eF4f8211A5c7b1` | Стейблкоин от Circle, эквивалент доллара США.           |
| **BTC**  | **Bitcoin** | `bc1qxy2kgdygjrsqtzq2n0yrf2493p83kkfjhx0wlh` | Классическая сеть Bitcoin.                              |
| **ETH**  | **ERC20**   | `0xF67eDe3b8421f438C21bD46C84515f78F90E9A34` | Нативная валюта Ethereum, используется для оплаты газа. |
| **TRX**  | **TRC20**   | `TX8ZKzyAqD7TTS7ZT6X1a1YqkAF8KWWU77`         | Нативная монета TRON, используется для комиссий TRC20.  |

***

#### 🧩 Перечисления (Enums)

> Для унификации и предотвращения ошибок при интеграции рекомендуется использовать фиксированные значения валют и сетей из перечислений ниже 👇

**💰 WalletCurrencyEnum**

```typescript
enum WalletCurrencyEnum {
  BTC = 'BTC',
  ETH = 'ETH',
  TRX = 'TRX',
  USDT = 'USDT',
  USDC = 'USDC',
}
```

**🌐 WalletNetworkEnum**

```typescript
enum WalletNetworkEnum {
  BITCOIN = 'Bitcoin',
  ERC20 = 'ERC20',
  TRC20 = 'TRC20',
}
```

🧠 **Примечание:**

* Поле `currency` всегда должно принимать одно из значений `WalletCurrencyEnum`.
* Поле `network` — одно из `WalletNetworkEnum`.



### 🧩 Поля сущности

<table><thead><tr><th>Поле</th><th>Тип</th><th width="143.37109375">Nullable</th><th>Описание</th></tr></thead><tbody><tr><td><strong>id</strong></td><td><code>number</code></td><td>❌</td><td>Уникальный идентификатор кошелька в системе.</td></tr><tr><td><strong>createdAt</strong></td><td><code>string (ISO 8601)</code></td><td>❌</td><td>Дата создания кошелька.</td></tr><tr><td><strong>updatedAt</strong></td><td><code>string (ISO 8601)</code></td><td>❌</td><td>Дата последнего обновления кошелька.</td></tr><tr><td><strong>subId</strong></td><td><code>string | null</code></td><td>✅</td><td>Вспомогательный идентификатор для вложенных систем (например, суб-аккаунтов).</td></tr><tr><td><strong>clientId</strong></td><td><code>number | null</code></td><td>✅</td><td>Если кошелёк принадлежит клиенту — указывается <code>clientId</code>.</td></tr><tr><td><strong>unitId</strong></td><td><code>number | null</code></td><td>✅</td><td>Если кошелёк принадлежит юниту — указывается <code>unitId</code>.</td></tr><tr><td><strong>invoiceId</strong></td><td><code>number | null</code></td><td>✅</td><td>Если кошелёк создан для приёма оплаты по инвойсу — указывается <code>invoiceId</code>.</td></tr><tr><td><strong>name</strong></td><td><code>string | null</code></td><td>✅</td><td>Пользовательское имя кошелька (опционально).</td></tr><tr><td><strong>currency</strong></td><td><code>WalletCurrencyEnum</code></td><td>✅</td><td>Валюта кошелька. Может быть <code>BTC</code>, <code>ETH</code>, <code>USDT</code>, <code>USDC</code> и т.д.</td></tr><tr><td><strong>network</strong></td><td><code>WalletNetworkEnum</code></td><td>✅</td><td>Сеть, в которой находится кошелёк (например, <code>Bitcoin</code>, <code>TRC20</code>, <code>ERC20</code>).</td></tr><tr><td><strong>balance</strong></td><td><code>number</code></td><td>✅</td><td>Текущий доступный баланс кошелька.</td></tr><tr><td><strong>transit_balance</strong></td><td><code>number</code></td><td>✅</td><td>Баланс, находящийся "в пути" (например, неподтверждённые транзакции).</td></tr><tr><td><strong>service_fee_balance</strong></td><td><code>number</code></td><td>✅</td><td>Баланс, зарезервированный под сервисные комиссии.</td></tr><tr><td><strong>walletAddress</strong></td><td><code>string</code></td><td>✅</td><td>Публичный адрес кошелька.</td></tr><tr><td><strong>riskScore</strong></td><td><code>number</code></td><td>✅</td><td>Риск-оценка адреса (например, по данным AML-сервисов).</td></tr><tr><td><strong>total_deposits</strong></td><td><code>string</code></td><td>✅</td><td>Суммарная сумма всех поступлений на кошелёк.</td></tr></tbody></table>

***

### 🔗 Связи с другими сущностями

| Сущность    | Поле связи                  | Описание                                                   |
| ----------- | --------------------------- | ---------------------------------------------------------- |
| **Unit**    | [`unitId`](yunit.md)        | Кошелёк принадлежит бизнес-юниту.                          |
| **Client**  | [`clientId`](kontragent.md) | Кошелёк закреплён за конкретным клиентом или контрагентом. |
| **Invoice** | [`invoiceId`](invois.md)    | Кошелёк создан специально под оплату инвойса.              |

***

### ⚙️ Использование

Кошельки используются для:

* Приёма депозитов (например, клиент оплачивает инвойс);
* Выполнения исходящих транзакций;
* Учёта комиссий и рисков;
* Группировки средств внутри юнитов и клиентов.

***
