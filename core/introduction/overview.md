# 📖 Overview

**Monocrypt** is a business platform for building a **flexible organizational structure**, managing corporate crypto accounts, and automating operations through APIs and webhook notifications.

At the core of the platform is a hierarchical model that helps separate business processes, roles, and fund flows inside the company. **Monocrypt** is suitable for scenarios where it is important to centrally manage incoming and outgoing crypto payments, control access, and maintain transparency across all financial operations.

The platform supports two [operating modes](operating-mode.md):

* **Custody**: **Monocrypt** provides hosted infrastructure for wallets, transaction processing, and signing flows.
* **Non-Custody**: `KeyService` is deployed in the client's infrastructure, while private keys and signing operations remain on the client's side.

Regardless of the deployment model, **Monocrypt** provides a unified business layer, API, role model, operation audit trail, webhook notifications, and entity hierarchy.

The **hierarchical model** includes:

* 🧩 [**Unit**](../data-objects/unit.md): an organizational entity such as a department, team, or business line.
* 👤 [**Client**](../data-objects/client.md): a customer or counterparty that can have one or more wallets.
* 📄 [**Invoice**](../data-objects/invoice.md): a one-time deposit or billing instrument for receiving funds.
* 💸 [**Transaction**](../data-objects/transaction.md): a record of all financial events in the system.

***

Each **unit** can:

* create [**clients**](../rest-api/clients/create-client.md) and [**invoices**](../rest-api/invoices/create-invoice.md);
* [**receive**](../rest-api/units/create-unit-wallet.md) and [**send**](../rest-api/payouts/create-payout-from-unit.md) cryptocurrency payments;
* control internal fund movements across the structure;
* record all actions as transactions.

***

💡 **Monocrypt** also provides:

* 🔧 the ability to build a flexible organizational structure through unit hierarchies;
* 💰 controlled payouts to clients and business subdivisions with precise access management;
* 🎯 a [**powerful filtering system**](filtering.md) for search, analytics, and operational audit;
* 🧠 API-based integrations and automation powered by [webhooks](../rest-api/webhooks.md).
