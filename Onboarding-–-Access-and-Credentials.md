# Overview

This page describes the information required to onboard an organisation to the Social Care Interoperability Platform (SCIP) and outlines what will be provided once onboarding is complete.

Onboarding establishes organisational identity, enables secure authentication, and ensures that systems can interact with the platform in a trusted and controlled way.

## Onboarding

To access the platform, organisations must complete a short onboarding process. This allows the platform to:

*   Identify the consuming organisation
*   Issue client certificates for Mutual TLS (mTLS)
*   Provision credentials required to obtain access tokens
*   Enable secure access to platform APIs and services

Once onboarding is complete, your organisation will receive a set of credentials and key material that can be used to authenticate and make requests to the platform.

### Process

```mermaid
---
config:
  layout: dagre
  theme: neo
  fontFamily: '''Open Sans Variable'', sans-serif'
  themeVariables:
    fontFamily: '''Open Sans Variable'', sans-serif'
---
flowchart TB
    A(["Start - Begin Onboarding"]) --> B["Send ODS Information"]
    B --> C["Receive .cnf"]
    C --> D["Generate CSR"]
    D --> E["Send CSR"]
    E --> F["Receive secrets"]
    F --> G(["End - Onboarding Complete"])
    noteB[/"send to scip@synanetics.com"/] -.-> B
```

> To start the process, simply email scip@synanetics.com with your **Organisation ODS Code** and **Organisation Name**

### What We Need From You

To complete onboarding, the following information and artefacts are required.

#### "Official" Organisation Details

We require:

*   **ODS Code**  
    The Organisation Data Service (ODS) code for your organisation

*   **Organisation name**  
    The organisation name **as recorded against the ODS code**

This information is used to uniquely identify your organisation within the platform.

#### Certificate Signing Request (CSR)

Client certificates used for Mutual TLS are issued by the central platform. To request a certificate, you must provide a **Certificate Signing Request (CSR)**.

The CSR must be generated using the **provided OpenSSL configuration (`.cnf`) file** to ensure consistency and the correct certificate extensions.

You will need to:

1.  Generate a private key (to be retained securely by your organisation)
2.  Generate a CSR using the supplied OpenSSL configuration file
3.  Submit the CSR as part of the onboarding process (scip@synanetics.com)

> You can find instructions for generating the CSR using the provided `.cnf` file on the [[Onboarding – Generating a Certificate Signing Request]] page.

#### Recommended Email Handling

When submitting a CSR by email:

*   Attach the .csr file as a file attachment
*   Do not paste CSR contents into the email body unless explicitly requested
*   Use a clear and unambiguous filename (for example including your ODS code)
*   Send the email only to the official onboarding address

> **Onboarding email address**
    scip@synanetics.com

⚠️ **Important:**  
The private key and/or passphrase (if used) associated with the CSR must never be shared with the platform. SCIP will never ask you for private keys, passphrases or other credentials required to access the platform.

#### What We Will Provide

Once onboarding is complete and your CSR has been processed, we will provide a **secure link** to a secrets record for your organisation.

This secrets record will contain the credentials and materials required to access the platform.

##### Secrets Record Contents

The secrets record will include:

*   **Client public certificate**  
    The signed client certificate issued by the platform

*   **Issuer CA certificate**  
    The certificate authority used to validate the client certificate chain

*   **Client ID**  
    An identifier associated with your organisation’s client registration

*   **Authentication secret**  
    A secret used when requesting access tokens

*   **JSON Web Token signing key**  
    A `.pem` formatted private key that will be used to sign JWT claims/assertions.

All credentials should be handled securely and accessed only by systems or individuals who require them.

> `.pem` formatted content (certificates and keys) may be Base64 encoded. This will be indicated in the record - Base64 encoded data will require decoding before use.

⚠️ **Important:**  
Secrets are shared via NordPass and you will receive a link from `support@nordpass.com` containing the details. You will need to create a NordPass account to access the record.

## Using the Provided Credentials

The materials in the secrets record are required to:

*   [[Authentication – Getting a JSON Web Token]]
*   Try out any of the Examples: [[Examples – Overview]]

Mutual TLS must be configured using the issued client certificate before attempting to request a token.

Application‑level requests to the platform require both:

*   A successful mTLS connection
*   A valid access token included with each request

## Security Responsibilities

Organisations are responsible for:

*   Secure storage of private keys, certificates, and secrets
*   Preventing unauthorised access to credentials
*   Rotating or revoking credentials when instructed or if compromise is suspected

If any credential is believed to be compromised, this should be reported immediately.

## Next Steps

1.  Generate your Certificate Signing Request  
    See [[Onboarding – Generating a Certificate Signing Request]]

After onboarding is complete:

2.  Configure Mutual TLS  
    See [[Authentication – Configuring Mutual TLS]]

3.  Request an access token  
    See [[Authentication – Getting a JSON Web Token]]

4.  Begin making authenticated requests to the platform
