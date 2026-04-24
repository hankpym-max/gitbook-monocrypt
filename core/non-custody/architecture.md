# 🏗️ Architecture

### General architecture

In **Non-Custody** mode, Monocrypt separates the platform business layer from the client-owned key-management layer.

#### On the Monocrypt side

Monocrypt continues to handle:

* platform business logic;
* the role model and access control;
* operational workflows;
* transaction processing;
* integrations through APIs and webhook notifications.

#### On the client side

The client deploys a dedicated `KeyService`, responsible for:

* storing encrypted private keys;
* decrypting key material at signing time;
* signing transactions;
* performing recovery procedures within the client's own infrastructure.

This keeps the platform business flow unchanged while moving the **signing boundary** into the client's environment.

***

### Network interaction

Communication between Monocrypt Processing and the client-hosted `KeyService` runs over a dedicated secure channel.

In a typical setup:

* the client provisions a dedicated server for `KeyService`;
* a private tunnel is established between Monocrypt and the client server;
* Monocrypt calls `KeyService` through its internal VPN address;
* `KeyService` returns the signed transaction to the Monocrypt processing layer.

This allows you to:

* avoid exposing `KeyService` to the public internet;
* restrict network access to the internal VPN channel only;
* isolate the client's signing infrastructure from the public SaaS perimeter.

***

### Transaction signing flow

Below is the general signing flow in Non-Custody mode:

1. A client user initiates an operation in Monocrypt.
2. Monocrypt validates business rules, roles, and permissions.
3. The processing layer constructs the transaction payload for the target blockchain network.
4. Processing sends a signing request to the client-hosted `KeyService` over the secure channel.
5. `KeyService` retrieves the encrypted private key for the relevant wallet.
6. `KeyService` decrypts the key material and signs the transaction.
7. The signed transaction is returned to the Monocrypt processing layer.
8. Monocrypt broadcasts the transaction to the blockchain network.

***

### Key storage and protection

In Non-Custody mode, private keys are stored in the client's infrastructure in **encrypted form**.

The protection scheme is based on:

**Password-based AES encryption/decryption**

#### Characteristics of the scheme

* each wallet uses its **own encryption key**;
* key material is never stored in plain text;
* decryption happens only at signing time inside `KeyService`;
* private keys and recovery procedures remain under the client's control.

#### Wallet-level isolation

Each wallet uses a **separate encryption key**, which avoids sharing a single encryption key across all wallet records.

This improves isolation and reduces the blast radius if a single wallet context is compromised.

***

### Responsibility boundaries

#### Monocrypt is responsible for:

* platform business logic;
* role and access management;
* transaction processing;
* API and webhook integrations;
* orchestration of the signing flow.

#### The client is responsible for:

* the server hosting `KeyService`;
* the secure network channel;
* access to `KeyService`;
* secrets and recovery procedures;
* control over the key-management perimeter.

***

### What remains unchanged

Switching to Non-Custody does not change:

* Monocrypt business objects;
* the platform API model;
* the role structure;
* the webhook mechanism;
* the overall processing flow.

Only one part of the system changes:\
**key storage and signing operations are moved into the client's infrastructure.**
