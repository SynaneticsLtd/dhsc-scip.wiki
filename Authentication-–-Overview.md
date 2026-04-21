## Overview

This page provides a high‑level overview of the steps required to connect to the **Social Care Interoperability Platform (SCIP)**.

Connecting systems must complete onboarding, configure transport‑level security, and implement token‑based authentication before making requests to the platform. Each step builds on the previous one and must be completed in sequence.

## Overview of the Connection Flow

Connecting to the platform involves the following stages:

1.  **Onboarding and credential provisioning**
2.  **Configuring Mutual TLS (mTLS)**
3.  **Requesting a JSON Web Token (JWT)**
4.  **Making authenticated platform requests**

These steps apply to **Data Consumer systems** and are required for all protected platform APIs.

## Step 1: Onboarding and Credentials

Before any technical integration can begin, organisations must complete onboarding.

As part of onboarding:

*   The organisation is identified using its **ODS code**
*   Client credentials are provisioned
*   A client certificate is issued for Mutual TLS
*   A secure secrets record is created for the organisation

The secrets record contains the materials required for authentication, including client certificates and credentials used to request access tokens.

📖 See: [[Onboarding – Access and Credentials]]

## Step 2: Configure Mutual TLS (mTLS)

All connections to the platform use **Mutual TLS** to establish trust between the client system and the platform.

With mTLS:

*   The platform presents its server certificate
*   The client presents an issued client certificate
*   Trust is established before any HTTP request is processed

Mutual TLS is enforced at the transport layer and **must be working** before attempting to request a token or call platform APIs.

📖 See: [[Authentication – Configuring Mutual TLS]]

## Step 3: Obtain a JSON Web Token (JWT)

Once Mutual TLS is configured, connecting systems must obtain a **JSON Web Token (JWT)**.

JWTs are used for:

*   Application‑level authentication
*   Representing user and organisational identity
*   Enforcing role‑based access control and permitted reasons for access

Each token:

*   Is short‑lived
*   Is scoped to a specific user context
*   Must be included with every protected API request

📖 See: [[Authentication – Getting a JSON Web Token]]

## Step 4: Make Authenticated Requests

With Mutual TLS configured and a valid JWT issued:

*   All requests must be made over HTTPS
*   The client certificate is presented during the TLS handshake
*   The JWT is supplied in the `Authorization` header

```http
Authorization: Bearer <access_token>
```

Both mTLS and a valid JWT are required for requests to be accepted.

## Token Lifecycle and Responsibilities

While tokens may be cached for short periods to reduce overhead:

*   Tokens **must be scoped and reused at a user level only**
*   Tokens must never be shared between users or sessions
*   Token lifecycle management is the responsibility of the consuming application

Incorrect token handling may result in access failures or audit issues.

## Summary

To connect to the platform, a Data Consumer must:

✅ Complete onboarding and receive credentials  
✅ Configure Mutual TLS using issued certificates  
✅ Request a JSON Web Token  
✅ Include both mTLS and JWTs in all platform requests

Each step is mandatory and builds on the previous one.