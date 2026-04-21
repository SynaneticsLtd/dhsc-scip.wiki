## Overview

This page describes how connecting systems obtain a **JSON Web Token (JWT)** for authenticating requests to the Social Care Interoperability Platform (SCIP).

JSON Web Tokens are used for **application‑level authentication and authorisation** and are required for all protected platform API requests.

The platform uses a **two‑stage authentication model**:

1.  **Mutual TLS (mTLS)**  
    Establishes trust between the client system and the platform using client certificates.

2.  **JSON Web Token (JWT)**  
    Represents the authenticated identity, role, and permitted reason for access for a specific request context.

A JWT can only be requested once Mutual TLS has been successfully established.

## Token Usage

Connecting systems use JWTs to access platform APIs for the purpose of **direct care**, in compliance with the platform’s Identity and Access Management (IAM) model.

Each JWT:

*   Is short‑lived
*   Is scoped to a specific organisation
*   Encodes role and reason for access
*   Must be included with each API request

Tokens are validated on every request and are subject to auditing.

## Access Control Model

For connecting systems, the platform enforces **Role‑Based Access Control (RBAC)** using claims embedded within the JWT.

### Supported Roles

For all system-platform interactions, the platform uses:

*   **National RBAC Role 4**

This role reflects access to extended information within a shared care context.

### Supported Reasons for Access

JWTs requested by connecting systems must include **one of the permitted reasons for access**:

*   **1.1 Direct Care (Emergency)**
*   **1.2 Direct Care (Non‑Emergency)**

All access requests:

*   Must be made **in the context of a specific patient**
*   Must adhere to the **principle of minimum necessary access**
*   Are audited by the platform

## Token Claims (High Level)

A connecting system JWT includes claims that identify:

*   The issuing platform
*   The target audience
*   The requesting organisation (ODS code)
*   The requesting user or system
*   The role and reason for access
*   The token issue and expiry times
*   The patient context

These claims are validated during token issuance and again on each API request.

> A detailed breakdown of all supported claims and validation rules is provided in the IAM design documentation (see References).

## Requesting a JSON Web Token

To request a token, your system must:

1.  Establish a Mutual TLS connection using the issued client certificate
2.  Submit an authentication request using your client credentials
3.  Receive a signed JWT from the platform

The required client credentials are supplied during onboarding and retrieved from your organisation’s secrets record.

## Example: Requesting a Token (TypeScript)

The following examples demonstrate how to request a JSON Web Token using `Typescript/Node`, `C# (.NET)`, `Python` and `Go`. Each includes **client certificate configuration (Mutual TLS)**.

> The examples assume Mutual TLS is already configured and working [[Authentication - Configuring Mutual TLS]].

Each request:

*   Uses Mutual TLS at the transport layer
*   Includes the client identifier and authentication secret
*   Returns a JWT on successful authentication

<details>
<summary><b>Typescript/Node</b></summary>

```ts
// Example - get a token to trace/validate a subject of care's NHS Number
// Using node fetch (node.js v21 or higher) with undici Agent and jsonwebtoken: npm install undici jsonwebtoken

import { Agent } from 'undici';

const response = await fetch('https://PLATFORM_ENDPOINT_URL', {
    method: 'GET',
    headers: {
        authorization: 'Bearer ACCESS_TOKEN',
        'content-type': 'application/json'
    },
    dispatcher: new Agent({
        connect: {
            ca: 'ISSUER_CA_PEM',
            cert: 'CLIENT_CERT_PEM',
            key: 'CLIENT_KEY_PEM',
            passphrase: 'CLIENT_KEY_PASSPHRASE',
            rejectUnauthorized: true
        }
    })
} as RequestInit)
```

```

</details>

<details>
<summary><b>C# (.NET)</b></summary>

```csharp
```
</details>

## Using the Token

Once issued, the JWT must be included with all subsequent platform requests using the `Authorization` header:

```http
Authorization: Bearer {ACCESS_TOKEN}
```

Tokens are:

*   Valid only for a limited period
*   Not transferable between organisations
*   Invalid outside the permitted role and reason claims

Expired tokens must be replaced by requesting a new token.

## Common Failure Scenarios

Token requests may fail if:

*   Mutual TLS is not correctly configured
*   Client certificates are expired or invalid
*   Incorrect client credentials are supplied
*   Unsupported roles or reasons are requested
*   Required patient context is missing

Ensure Mutual TLS has been validated before troubleshooting token‑level issues.

## Token Caching and Reuse

JSON Web Tokens are **short‑lived** and may be cached and reused by client applications to avoid requesting a new token for every API call.

However, caching must be implemented **carefully**.

### User‑Scoped Tokens

Each token:

*   Carries **user‑specific state**, including identity, role, reason for access, and patient context
*   Represents an access decision made **for a specific user and request context**

As a result:

⚠️ **Tokens must be cached and reused only at a user level.**

A token issued for one user:

*   **Must not** be reused for another user
*   **Must not** be shared across sessions or identities
*   **Must not** be treated as an organisation‑wide or system‑wide credential

Enforcing correct token scope is the **responsibility of the consuming application**.

### Recommended Caching Approach

When caching tokens, applications should:

*   Cache tokens **per authenticated user**
*   Associate the token with:
    *   The user identity
    *   The permitted role
    *   The reason for access
*   Discard cached tokens when:
    *   The token expires
    *   The user session ends
    *   The access context changes (for example, a different patient or reason)

Applications should always check token expiry before reuse and request a new token as required.

### Why This Matters

Incorrect token reuse can result in:

*   Users operating with inappropriate access rights
*   Actions being incorrectly attributed during audit
*   Breaches of the platform’s access control model

The platform validates tokens on each request, but **correct token lifecycle management must be enforced by the client application**.

### Summary

✅ Tokens may be cached to improve performance  
✅ Caching must be **user‑scoped**  
❌ Tokens must not be shared between users  
❌ Tokens must not be reused outside their original access context

## References

*   **Identity and Access Management**  
    [Interweave Digital - Identity and Access Management](https://interweavedigital.com/wp-content/uploads/2024/06/YHCR-Design-Paper-005-Identity-and-Access-Management-v1.7.pdf)

This document contains:

*   Full JWT claim definitions
*   Role and reason matrices
*   Validation and auditing rules
*   Design rationale for the IAM model
