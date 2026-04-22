## Overview

This page provides an illustrative example of how a consuming organisation might **register a Subject of Care (SoC)** using the **MODS Adapter** and the Social Care Interoperability Platform.

Registering a Subject of Care allows the **central platform to know that an organisation may have data about a given person**.  
**No care data is moved into the platform as part of registration.** Instead, the operation creates a **linkage** between a centrally held **master patient index (MPI)** record and the Subject of Care being registered by the organisation.

This registration process underpins the platform’s **federated data architecture** by:

*   Establishing which organisations may hold data for a person
*   Enabling the platform to determine, *in advance of dispatching requests*, which data providers might be able to fulfil them
*   Supporting efficient, targeted data access without centralising content

📢 **All Person related information, including NHS Numbers, Demographics etc. in this document are SYNTHETIC**

## Related Documentation and Resources

The following documentation and resources are relevant to this example:

*   **Platform Endpoints**  
    [[Endpoints]]

*   **FHIR API documentation**  
    [SCIP FHIR Implementation Guide](https://ig.phase2.scip.synanetics.cloud/)

*   **MODS API Documentation**  
    [MODS Swagger API Specification](https://mods.phase2.scip.synanetics.cloud/v1/)

*   **Test data sets**  
    [[Data – Hackday Test Data]]

Before attempting this example, ensure you are familiar with onboarding, authentication, and the MODS data model.

## Example Flow (High Level)

This example follows the sequence below:

1.  Confirm onboarding and connectivity
2.  Obtain an access token
3.  Execute the MODS Adapter registration request
4.  Process the registration result in the application (with example responses)
5.  Retrieve and interpret registration statuses

## Step‑by‑Step Example

### Step 1: Confirm Onboarding and Connectivity

Before attempting to register a Subject of Care, ensure that:

*   Your organisation has completed onboarding
*   Client certificates have been issued
*   Mutual TLS (mTLS) is correctly configured
*   Your system can establish a trusted HTTPS connection to the platform

Without successful onboarding and mTLS, the registration request will not reach the adapter.

📖 Related pages:

*   [[Getting Started]]
*   [[Authentication – Configuring Mutual TLS]]

### Step 2: Obtain an Access Token

Once connectivity is confirmed, your application must obtain a **JSON Web Token (JWT)**.

At a high level, this involves:

*   Authenticating using client credentials
*   Providing the required user, role, and reason for access
*   Receiving a short‑lived access token

The token is used for application‑level authorisation when calling the MODS Adapter.

📖 Related page:

*   [[Authentication – Getting a JSON Web Token]]

*(Insert token request code example here)*

### Step 3: Execute the MODS Adapter Registration Request

With a valid access token, the application can invoke the **MODS Adapter registration endpoint** to register a Subject of Care.

This request typically:

*   Uses Mutual TLS at the transport layer
*   Supplies the access token in the `Authorization` header
*   Includes the Subject of Care demographic details required for registration

The adapter processes the request and associates the Subject of Care with the organisation in the platform’s linkage model.

*(Insert MODS Adapter registration request example here)*

### Step 4: Process the Registration Result in the Application

After the registration request is processed, the application receives a response indicating the outcome of the operation.

At this stage, the consuming application might:

*   Confirm successful registration to the user
*   Record identifiers or correlation IDs for audit purposes
*   Proceed with subsequent workflows (for example, publishing About Me data)

#### Example Responses

The examples below show simplified response shapes to illustrate typical outcomes. Actual responses may vary by environment and configuration.

<details>
<summary><b></b>
</details>

Applications should be prepared to handle each outcome appropriately and avoid assuming immediate completion in all cases.


### Step 5: Retrieve Registration Statuses

In some scenarios, registration may be **asynchronous** or subject to validation. Applications may therefore need to retrieve the **current registration status** for a Subject of Care.

This typically involves:

*   Calling a MODS Adapter or platform endpoint
*   Supplying the Subject of Care identifier
*   Interpreting the returned status and any associated metadata

Use this step to:

*   Confirm that linkage has been fully established
*   Detect failures or validation issues
*   Drive subsequent processing or user messaging

*(Insert registration status retrieval example here)*

## Troubleshooting

The sections below outline common issues encountered when implementing Subject of Care registration.

### Mutual TLS Issues

Common symptoms:

*   TLS handshake failures
*   Requests failing before reaching the adapter

Checks to perform:

*   Client certificate and private key are correctly paired
*   Issuer CA certificate is trusted
*   Certificates are valid and not expired

📖 See:

*   [[Authentication – Configuring Mutual TLS]]

***

### Token Errors

Common symptoms:

*   Token request failures
*   `401` or `403` responses when calling the adapter

Checks to perform:

*   Mutual TLS is working before requesting a token
*   Client ID and secret are correct
*   Token has not expired
*   Requested role and reason for access are valid

📖 See:

*   [[Authentication – Getting a JSON Web Token]]

### Platform or Adapter Error Responses

Common symptoms:

*   `4xx` or `5xx` responses from the MODS Adapter
*   Validation or processing errors

Checks to perform:

*   Request payload conforms to adapter documentation
*   Required demographic fields are present
*   Test data matches the supplied synthetic datasets

If issues persist, request support:

> **<scip@synanetics.com>**

### Errors During Transformation or Linkage

Common symptoms:

*   Unexpected registration status
*   Failure to create or recognise a linkage
*   Inconsistent identifiers returned

Checks to perform:

*   Input data aligns with MODS Subject of Care definitions
*   Adapter configuration is correct
*   Application logic handles pending or duplicate outcomes correctly

For support with transformation or linkage behaviour, contact:

> **<scip@synanetics.com>**

## Notes for Hackdays and Connectathons

This example is intended to support exploration and learning during hackdays and connectathons.

Teams are encouraged to:

*   Treat this flow as illustrative rather than definitive
*   Be explicit about assumptions and constraints
*   Capture learnings, limitations, and potential improvements for follow‑up