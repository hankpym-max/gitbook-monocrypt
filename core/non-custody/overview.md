---
description: >-
  Monocrypt supports a Non-Custody mode in which the key-management perimeter
  is deployed inside the client's infrastructure.
---

# 🧾 Overview

In this model, the client deploys `KeyService` on its own server. Private keys, signing operations, and recovery procedures remain on the client side, while **Monocrypt** uses the client-hosted `KeyService` within the platform's standard processing flow.

Non-Custody mode is suitable for clients who require:

* control over the key-management perimeter;
* signing infrastructure hosted in their own environment;
* internal security and compliance requirements;
* an independent recovery path.

Regardless of the deployment model, **Monocrypt** preserves the same API, business logic, role model, operation audit trail, and webhook integrations.
