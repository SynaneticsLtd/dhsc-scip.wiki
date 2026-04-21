## Overview

This page provides an illustrative example of how a consuming application might retrieve an **“About Me”** record via the Social Care Interoperability Platform and process the result using a **MODS Adapter**.

The example is intended to demonstrate the **shape of an end‑to‑end interaction**, from authentication through to application‑level processing. It does not mandate a specific architecture, programming language, or user interface, and alternative approaches are equally valid.

## Related Documentation and Resources

The following documentation and resources are relevant to this example:

*   **FHIR API documentation**  
    [SCIP FHIR Implementation Guide](https://ig.phase2.scip.synanetics.cloud/)

*   **MODS API Documentation**  
    [MODS Swagger API Specification](https://mods.phase2.scip.synanetics.cloud/v1/)

*   **Test data sets**  
    [[Data – Hackday Test Data]]

Before attempting this example, ensure you are familiar with the platform authentication and onboarding processes.

## Example Flow (High Level)

This example follows the sequence below:

1.  Confirm onboarding and connectivity
2.  Obtain an access token
3.  Execute a Platform FHIR API request
4.  Transform the response using a MODS Adapter
5.  Process the transformed result in the consuming application

Each step is outlined in more detail in the sections that follow.

## Step‑by‑Step Example

### Step 1: Confirm Onboarding and Connectivity

Before making any API calls, ensure that:

*   Your organisation has completed onboarding
*   Client certificates have been issued
*   Mutual TLS (mTLS) is correctly configured
*   You can successfully establish a TLS connection to the platform

If onboarding or mTLS is not complete, this example will not work.

📖 Related pages:

*   [[Getting Started]]
*   [[Authentication – Configuring Mutual TLS]]

### Step 2: Obtain an Access Token

Once Mutual TLS is working, your application must obtain a **JSON Web Token (JWT)**.

At a high level, this involves:

*   Authenticating using client credentials
*   Providing the required user, role, and reason context
*   Receiving a short‑lived access token

The token is used for application‑level authentication and must be included with subsequent API requests.

📖 Related page:

*   [[Authentication – Getting a JSON Web Token]]

#### Code Examples

<display>
<summary><b>TypeScript/Node</b></summary>

```ts

```

</display>

### Step 3: Execute the Platform FHIR API Request

With a valid access token, the application can call the platform’s FHIR API to retrieve the relevant **About Me** data.

Typical characteristics of this step include:

*   HTTPS request secured with Mutual TLS
*   `Authorization: Bearer <token>` header
*   FHIR‑compliant request parameters

The platform returns a FHIR response containing the relevant About Me components.

#### Code Examples

<display>
<summary><b>TypeScript/Node</b></summary>

```ts
```

</display>

### Step 4: Transform the Response Using the MODS Adapter

The raw FHIR response can then be passed to a **MODS Adapter** for transformation.

In this step, the adapter:

*   Interprets the platform FHIR response
*   Maps relevant fields into a MODS About Me representation
*   Produces a consistent, domain‑specific output structure

This transformation may occur:

*   Within the consuming application
*   Within a dedicated integration layer
*   As a separate service

#### Code Examples

<display>
<summary><b>TypeScript/Node</b></summary>

</display>

### Step 5: Process the Result in the Application

Finally, the transformed About Me data can be processed by the consuming application.

Examples include:

*   Rendering the information in a user interface
*   Using the data as part of a wider workflow
*   Logging or auditing access for operational purposes

The exact handling of the result is application‑specific and outside the scope of this example.

## Troubleshooting

The following sections outline common issues encountered when implementing this flow.

### Mutual TLS Issues

Common symptoms:

*   TLS handshake failures
*   Connection termination before request processing

Checks to perform:

*   Client certificate and private key are correctly configured
*   Issuer CA certificate is trusted
*   Certificates have not expired or been revoked

📖 See:

*   [[Authentication – Configuring Mutual TLS]]

### Token Errors

Common symptoms:

*   Token request failures
*   `401` or `403` responses from platform endpoints

Checks to perform:

*   Mutual TLS is working before requesting a token
*   Client credentials are correct
*   Requested role and reason for access are supported
*   Tokens have not expired

📖 See:

*   [[Authentication – Getting a JSON Web Token]]

### Platform API Error Responses

Common symptoms:

*   FHIR validation errors
*   `4xx` or `5xx` responses from the platform

Checks to perform:

*   Request structure conforms to API documentation
*   Required parameters and headers are present
*   The requested data exists in the test data set

### MODS Adapter Transformation Errors

Common symptoms:

*   Mapping failures
*   Missing or unexpected fields in output
*   Validation errors in transformed data

Checks to perform:

*   FHIR response matches expected profiles
*   Adapter configuration is correct
*   Transformation logic aligns with the current MODS specification

## Support

If you encounter issues that cannot be resolved using the guidance above, request support by contacting:

> **<scip@synanetics.com>**

When raising an issue, include:

*   A description of the problem
*   The URL/endpoint(s) that you are making API requests 
*   The step at which the error occurs
*   Relevant error messages or logs
*   Confirmation that onboarding and mTLS are complete

## Notes for Hackdays

This example is intended to support learning and experimentation during hackdays and connectathons.

Teams are encouraged to:

*   Adapt the flow to suit their architecture
*   Be explicit about assumptions and limitations
*   Capture learnings and gaps for follow‑up
