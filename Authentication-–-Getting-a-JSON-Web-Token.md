## Overview

This page describes how **Data Consumer systems** obtain a **JSON Web Token (JWT)** for authenticating requests to the Social Care Interoperability Platform (SCIP).

JSON Web Tokens are used for **application‑level authentication and authorisation** and are required for all protected platform API requests.

The platform uses a **two‑stage authentication model**:

1.  **Mutual TLS (mTLS)**  
    Establishes trust between the client system and the platform using client certificates.

2.  **JSON Web Token (JWT)**  
    Represents the authenticated identity, role, and permitted reason for access for a specific request context.

A JWT can only be requested once Mutual TLS has been successfully established.

## Token Usage for Data Consumers

This section applies **only to Data Consumers**.

Data Consumers use JWTs to access platform APIs for the purpose of **direct care**, in compliance with the platform’s Identity and Access Management (IAM) model.

Each JWT:

*   Is short‑lived
*   Is scoped to a specific organisation
*   Encodes role and reason for access
*   Must be included with each API request

Tokens are validated on every request and are subject to auditing.

## Access Control Model (Data Consumers)

For Data Consumers, the platform enforces **Role‑Based Access Control (RBAC)** using claims embedded within the JWT.

### Supported Roles

For Data Consumers, the platform uses:

*   **National RBAC Role 4**

This role reflects access to extended information within a shared care context.

### Supported Reasons for Access

JWTs requested by Data Consumers must include **one of the permitted reasons for access**:

*   **1.1 Direct Care (Emergency)**
*   **1.2 Direct Care (Non‑Emergency)**

All access requests:

*   Must be made **in the context of a specific patient**
*   Must adhere to the **principle of minimum necessary access**
*   Are audited by the platform

## Token Claims (High Level)

A Data Consumer JWT includes claims that identify:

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

The following examples demonstrate how to request a JSON Web Token using `Typescript/Node`, `C# (.NET)`, `Python` and `Go`. Each includes **client certificate configuration**.

> The examples assume Mutual TLS is already configured and working [[Authentication - Configuring Mutual TLS]].

Each request:

*   Uses Mutual TLS at the transport layer
*   Includes the client identifier and authentication secret
*   Returns a JWT on successful authentication

<details>
<summary><b>Typescript/Node</b></summary>

```ts
// Example to be provided 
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

## References

*   **Identity and Access Management**  
    [Interweave Digital - Identity and Access Management](https://interweavedigital.com/wp-content/uploads/2024/06/YHCR-Design-Paper-005-Identity-and-Access-Management-v1.7.pdf)

This document contains:

*   Full JWT claim definitions
*   Role and reason matrices
*   Validation and auditing rules
*   Design rationale for the IAM model