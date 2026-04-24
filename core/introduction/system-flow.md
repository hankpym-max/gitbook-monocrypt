# 🔄 System Flow

**Monocrypt** is a platform that lets businesses build a flexible organizational structure and manage corporate crypto accounts.\
The system is based on a hierarchical model where everything starts with a **Unit**, the core organizational entity.\
Each unit can create **clients**, **invoices**, and perform **transactions** while managing its own **wallets**.

***

#### 1️⃣ Creating a unit

A **unit** is the basic building block of the business structure.\
It can represent:

* a department or business subdivision;
* a regional team;
* a business line such as `"Europe"`, `"Slots"`, or `"Sports Betting"`;
* or a standalone project.

💡 **Examples:**

* **iGaming**: a unit such as `"Slots"` or `"Sportsbook"` to separate product lines.
* **Affiliate Marketing**: a unit such as `"Affiliate Program"` to manage partner payouts.
* **E-commerce**: units such as `"Shop A"` and `"Shop B"` for different online stores in the same group.

***

#### 2️⃣ Creating a client

To create a client, you must know **which unit the client belongs to** because `unitId` is required.\
After creation, the client appears **without wallets**, and they must be added with a separate request.

1. First, create the **main wallets** such as `USDT TRC20`.
2. Then you can create **additional wallets (`subWallets`)** for separate gaming accounts, partner lines, or CRM markers.

🧩 The `name` field on a wallet can be used for **additional identification**, for example:

* `Affiliate #145`
* `Gaming account 777`
* `Slot traffic payment`

💡 This is useful for integration with external CRM, billing, or ERP systems.

***

#### 3️⃣ Deposits and fund flow logic

When a client makes a deposit, the funds arrive **to the client's wallet**, but they are effectively **aggregated at the unit level**, similar to an exchange model.\
In other words, the client wallet is the entry point, while the actual funds are accounted for on the unit wallet.

📥 **Example flow:**

* The client, player, partner, or buyer sends crypto to their wallet.
* The system records the transaction.
* Funds are credited to the unit that owns the client.
* A webhook notifies you about the incoming deposit.

📤 Through the API, you can also perform a **payout to the client** using the client's address, for example for refunds or winnings.

***

#### 4️⃣ Working with invoices

An **invoice** is a **one-time deposit address** for receiving a specific payment.\
Once paid, the invoice is closed.\
If a client accidentally sends a repeated payment, the funds can be returned only through support or an administrator.

***

#### 5️⃣ Transactions and audit

All operations such as deposits, payouts, fees, and transfers are recorded as **transactions**.\
Each transaction has a status, type, and direction such as `payin` or `payout`.

This provides a complete audit trail and transparent tracking of fund movement inside the system.

***

#### 6️⃣ Notifications and webhooks

After funds arrive on a unit wallet, the system sends a **webhook** confirmation.\
This ensures that the funds have actually reached the blockchain before they are shown in the panel or downstream systems.

***

#### 💡 Key principles of the Monocrypt architecture

* **Unit** is the central point for all operations. Without it, you cannot create a client, invoice, or payout.
* [**Client**](../data-objects/client.md) is a persistent counterparty that can have multiple wallets.
* [**Invoice**](../data-objects/invoice.md) is a one-time payment instrument.
* [**Wallet**](../data-objects/wallet.md) is a specific blockchain address such as `TRC20` or `ERC20`.
* [**Transaction**](../data-objects/transaction.md) is a record of any fund movement.
