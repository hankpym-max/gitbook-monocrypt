---
description: 'Monocrypt supports two deployment modes: Custody and Non-Custody.'
---

# ⚙️ Operating Mode

#### Custody

In Custody mode, **Monocrypt** provides hosted infrastructure for wallets, transaction processing, and signing flows.

This mode is suitable for clients who prioritize:

* fast onboarding;
* minimal infrastructure overhead;
* no need to deploy a separate key-management perimeter on their side.

#### Non-Custody

In Non-Custody mode, the client deploys `KeyService` in its own infrastructure.

In this model:

* private keys are stored on the client's side;
* signing operations are executed on the client's side;
* recovery procedures and access to the key perimeter remain under the client's control;
* backup and server maintenance become the client's responsibility;
* **Monocrypt** uses the client-hosted `KeyService` within the platform's standard business flow.

#### What stays the same

Regardless of the deployment model, **Monocrypt** keeps a unified approach to:

* API integration;
* the role model;
* system objects;
* webhook notifications;
* platform business processes.

#### What changes

In Non-Custody mode, only the **signing boundary** changes:

* key management and signing run in the client's infrastructure;
* a separate network integration and `KeyService` installation scheme is used;
* the client needs additional server and secure-channel configuration.

#### How to choose the right mode

**Custody** is the right fit when launch speed and minimal infrastructure requirements are the main priority.

**Non-Custody** is the right fit when the client requires:

* full control over the key perimeter;
* self-hosted `KeyService`;
* internal security and compliance requirements;
* an independent recovery path.

The technical guide for deploying the client-hosted key service is available in the [**Non-Custody**](../non-custody/README.md) section.
