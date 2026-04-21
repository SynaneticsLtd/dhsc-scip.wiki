# Overview

This page provides a high‑level guide to getting started with the Social Care Interoperability Platform (SCIP).

It outlines the end‑to‑end onboarding and authentication process for connecting systems, from initial contact through to making authenticated API requests. Detailed instructions are linked from each step.

To connect to the SCIP platform, organisations must:

1. Request access and onboarding
2. Generate and submit a Certificate Signing Request (CSR)
3. Receive platform credentials and certificates
4. Configure Mutual TLS (mTLS)
5. Obtain a JSON Web Token (JWT)
6. Make authenticated requests to the platform

Each step builds on the previous one and must be completed in order.

## Step 1: Request Access Credentials

The onboarding process starts by contacting the SCIP team.

To begin onboarding, email:

> **<scip@synanetics.com>**

Include the following information:

*   Your **Organisation ODS Code**
*   Your **organisation name**, exactly as recorded against the ODS code

This information is used to uniquely identify your organisation within the platform and initiate credential provisioning.

📖 See: [[Onboarding – Access and Credentials]]

## Step 2: Receive OpenSSL Configuration File

Once your request has been reviewed, the SCIP team will provide:

*   A platform‑specific **OpenSSL configuration file (`.cnf`)**

This file is required to generate a Certificate Signing Request and **must be used to ensure certificate consistency and correct extensions**.

You should not generate a CSR until you have received this file.

## Step 3: Generate a Certificate Signing Request (CSR)

Client certificates used for Mutual TLS are issued by the central platform.  
To request a certificate, you must generate and submit a **Certificate Signing Request (CSR)**.

At a high level, this involves:

*   Generating a private key
*   Generating a CSR using the provided `.cnf` file
*   Submitting the CSR to the platform as part of onboarding

⚠️ **Important:** 
The private key generated during this process **must never be shared**. SCIP will never ask you for private keys, passphrases or other credentials required to access the platform.

Detailed, OpenSSL‑only instructions are provided separately.

📖 See: [[Onboarding – Generating a Certificate Signing Request]]

## Step 4: Submit the CSR and Complete Onboarding

Once generated:

*   Submit the **`.csr` file** to the SCIP onboarding team (scip@synanetics.com)
*   Retain the **`.key` file** securely within your organisation

After processing, the platform will complete onboarding and provision credentials.

### Recommended Email Handling

When submitting a CSR by email:

*   Attach the .csr file as a file attachment
*   Do not paste CSR contents into the email body unless explicitly requested
*   Use a clear and unambiguous filename (for example including your ODS code)
*   Send the email only to the official onboarding address

> **Onboarding email address**
    scip@synanetics.com

## Step 5: Receive Platform Credentials and Certificates

When onboarding is complete, you will receive a **secure link** to a secrets record for your organisation.

This record will contain:

*   Client public certificate
*   Issuer CA certificate
*   Client ID
*   Authentication secret
*   JWT signing key

These materials are required for both transport‑level and application‑level authentication.

📖 See: [[Onboarding – Access and Credentials]]

## Step 6: Configure Mutual TLS (mTLS)

Mutual TLS is required for **all connections** to protected platform endpoints.

You must configure your system to:

*   Present the issued client certificate and private key
*   Trust the platform’s issuer CA certificate

Mutual TLS must be successfully configured **before requesting a token**.

📖 See: [[Authentication – Configuring Mutual TLS]]

## Step 7: Obtain a JSON Web Token (JWT)

Once Mutual TLS is working, your system can request a **JSON Web Token (JWT)**.

JWTs are required for:

*   Application‑level authentication
*   Role‑based and reason‑based access control

Each token is short‑lived and must be included with every protected API request.

📖 See: [[Authentication – Getting a JSON Web Token]]

***

## Step 8: Make Authenticated Requests

With Mutual TLS configured and a valid JWT obtained:

*   All requests must be made over HTTPS
*   The client certificate is presented at the TLS layer
*   The JWT is supplied in the `Authorization` header

```http
Authorization: Bearer <access_token>
```

Both mechanisms are required for requests to succeed.

## Summary

To get started with the SCIP platform:

✅ Email **<scip@synanetics.com>** to request access  
✅ Generate and submit a CSR using the provided `.cnf` file  
✅ Receive credentials and certificates  
✅ Configure Mutual TLS  
✅ Request a JSON Web Token  
✅ Begin making authenticated requests

All steps are mandatory and must be completed in sequence.