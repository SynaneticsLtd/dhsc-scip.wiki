## Overview

This page provides an illustrative example of how a consuming application can retrieve FHIR R4 resources via the Social Care Interoperability Platform (SCIP).

The example demonstrates the shape of an **end‑to‑end interaction**, from authentication through to application‑level processing. It does not mandate a specific architecture, programming language, or user interface, and alternative approaches are equally valid.

SCIP exposes a **federated FHIR R4 API** that supports all common FHIR search parameters, enabling queries across resource types and data providers. The platform brokers requests to onboarded Data Providers and returns results using standard FHIR semantics.

Key capabilities demonstrated in this example:

*   **Standard FHIR search parameters** — filter by patient, code, date, and other resource-specific criteria
*   **_include parameter** — retrieve related resources in a single query (e.g., fetch Patient alongside Observation)
*   **_revinclude parameter** — retrieve resources that reference the target resource (reverse relationships)

This example uses an **About Me (Observation) retrieval** as a concrete demonstration, but the search parameter patterns apply to all FHIR resources available on the platform. See the [SCIP FHIR Implementation Guide](https://ig.phase2.scip.synanetics.cloud/artifacts.html) for more information.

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

*   **FHIR R4 Specification**  
    [HL7 FHIR R4 Search](https://www.hl7.org/fhir/R4/search.html)

Before attempting this example, ensure you are familiar with the platform authentication and onboarding processes.

## Example Flow (High Level)

This example follows the sequence below:

1.  Confirm onboarding and connectivity
2.  Obtain an access token
3.  Execute a Platform FHIR API request with search parameters and _include

Each step is outlined in more detail in the sections that follow.

### Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Client as Consuming Application
    participant IAM as SCIP Token Endpoint (IAM)
    participant SCIP as SCIP FHIR Platform API

    Note over Client,IAM: Step 2: Obtain access token over mTLS
    Client->>IAM: POST token request (mTLS + client credentials + signed assertion)
    IAM-->>Client: 200 OK + access_token (JWT)

    Note over Client,SCIP: Step 3: Execute FHIR query with search parameters and _include
    Client->>SCIP: GET /fhir/r4/Observation?patient.identifier=...&code=...&_include=Observation:subject (mTLS + Authorization: Bearer access_token)
    SCIP-->>Client: FHIR R4 Bundle with Observation + included Patient resource
```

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

For detailed code examples on token acquisition, please refer to [Examples – MODS Adapter – Retrieving an About Me](Examples-–-MODS-Adapter-–-Retrieving-an-About-Me#step-2-obtain-an-access-token).

### Step 3: Execute FHIR Query with Search Parameters

With a valid access token, the application can query the platform's FHIR API using standard FHIR search parameters.

#### Query Structure

SCIP supports the following query patterns:

**Basic Search by Patient:**

```
GET /fhir/r4/{ResourceType}?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|{NHS_NUMBER}
```

**Search by Resource Type and Code:**

```
GET /fhir/r4/Observation?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|{NHS_NUMBER}&code=https://metadata.phase2.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCode-1|4
```

**Search with Date Range:**

```
GET /fhir/r4/Observation?patient.identifier=...&date=ge2025-01-01&date=le2026-12-31
```

**Search with Include (Related Resources):**

```
GET /fhir/r4/Observation?patient.identifier=...&code=...&_include=Observation:subject
```

The `_include=Observation:subject` parameter instructs SCIP to include the referenced Patient resource in the response Bundle.

#### Common Search Parameters

| Resource Type | Common Parameters | Example |
|---|---|---|
| **Observation** | `patient.identifier`, `code`, `date`, `status` | `?patient.identifier=https://fhir.nhs.uk/Id/nhs-number\|9658218873&code=https://...code...\|4` |
| **Patient** | `identifier`, `name`, `birthdate` | `?identifier=https://fhir.nhs.uk/Id/nhs-number\|9658218873` |
| **ServiceRequest** | `patient.identifier`, `code`, `authored` | `?patient.identifier=...&code=...` |
| **Encounter** | `patient.identifier`, `status`, `date` | `?patient.identifier=...&status=in-progress` |

#### _include and _revinclude Parameters

**_include:** Retrieve related resources referenced by the primary resource.

```
_include=Observation:subject         # Include Patient referenced by Observation.subject
_include=ServiceRequest:based-on     # Include Observations that this ServiceRequest is based on
_include=Encounter:subject           # Include Patient referenced by Encounter.subject
```

**_revinclude:** Retrieve resources that reference the primary resource (reverse relationships).

```
_revinclude=Observation:based-on     # Include Observations based on this ServiceRequest
_revinclude=ServiceRequest:patient   # Include ServiceRequests referencing this Patient
```

#### Code Example

<details>
<summary><b>Typescript/Node</b></summary>

```typescript
// Example - Query FHIR resources with search parameters and _include
// Using node fetch (node.js v21 or higher) with undici Agent

import { Agent } from 'undici';

// TARGET_NHS_NUMBER === pat.nhs (in token claim)
const targetNhsNumber = '9658218873';
const targetCode = '4'; // About Me observation code

// Build FHIR search URL with parameters and _include
const url = new URL('https://PLATFORM_FHIR_ENDPOINT_URL/fhir/r4/Observation');
url.searchParams.append('patient.identifier', `https://fhir.nhs.uk/Id/nhs-number|${targetNhsNumber}`);
url.searchParams.append('code', `https://metadata.phase2.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCode-1|${targetCode}`);
url.searchParams.append('_include', 'Observation:subject'); // Include the Patient resource

const queryUrl = url.toString();

const getFhirResourceResponse = await fetch(queryUrl, {
    method: 'GET',
    headers: {
        Authorization: 'Bearer ACCESS_TOKEN', // token from previous step
        Accept: 'application/fhir+json'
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
} as RequestInit);

if (!getFhirResourceResponse.ok) {
    throw new Error(`Request to ${queryUrl} returned an error`);
}

const fhirBundle = await getFhirResourceResponse.json();

// The response is a Bundle containing:
// - Observation resource(s) matching the search criteria
// - Patient resource(s) included via _include parameter
console.log(`Found ${fhirBundle.entry.length} resources in response`);

// Iterate through bundle entries
fhirBundle.entry.forEach((entry: any) => {
    if (entry.resource.resourceType === 'Observation') {
        console.log(`Observation: ${entry.resource.id}`);
    } else if (entry.resource.resourceType === 'Patient') {
        console.log(`Patient: ${entry.resource.id} (${entry.resource.name?.[0]?.given?.[0]} ${entry.resource.name?.[0]?.family})`);
    }
});
```
</details>

### Step 4: Process the Response

The SCIP platform returns results in a **FHIR Bundle** containing:

1.  **Primary resources** matching your search criteria (e.g., Observation)
2.  **Included resources** specified via `_include` parameter (e.g., Patient)

The Bundle structure is:

```json
{
  "resourceType": "Bundle",
  "type": "searchset",
  "total": 1,
  "entry": [
    {
      "search": {
        "mode": "match"
      },
      "resource": {
        "resourceType": "Observation",
        "id": "...",
        "subject": { "reference": "Patient/..." },
        ...
      }
    },
    {
      "search": {
        "mode": "include"
      },
      "resource": {
        "resourceType": "Patient",
        "id": "...",
        "name": [ { "given": ["..."], "family": "..." } ],
        ...
      }
    }
  ]
}
```

#### Processing Included Resources

When using `_include`, the consuming application should:

1.  Iterate through Bundle entries
2.  Identify resource types (Observation, Patient, etc.)
3.  Build a local index of included resources by ID
4.  Resolve references from primary resources using the index

This avoids additional API calls for related data and improves application performance.

## Query Examples & Patterns

### Example 1: Retrieve About Me for a Patient

**Scenario:** Fetch the About Me (Observation) record for a patient, including their demographic data.

```
GET /fhir/r4/Observation
  ?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|9658218873
  &code=https://metadata.phase2.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCode-1|4
  &_include=Observation:subject
```

**Response:** Bundle containing one Observation (About Me) and one Patient resource.

### Example 2: Retrieve Recent Observations

**Scenario:** Fetch all observations recorded in the last 12 months.

```
GET /fhir/r4/Observation
  ?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|9658218873
  &date=ge2025-01-01
  &date=le2026-12-31
  &_include=Observation:subject
```

**Response:** Bundle containing multiple Observation resources and one Patient resource.

### Example 3: Reverse Include — Find ServiceRequest Resources for a Patient

**Scenario:** Fetch all ServiceRequests (referrals) that reference a specific patient.

```
GET /fhir/r4/ServiceRequest
  ?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|9658218873
  &_include=ServiceRequest:subject
```

**Response:** Bundle containing ServiceRequest resources and the referenced Patient.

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

### Query Syntax Errors

Common symptoms:

*   `400 Bad Request` responses
*   Invalid parameter errors in response

Checks to perform:

*   Search parameter names are correct and spell exactly
*   Parameter values are URL-encoded (spaces as %20, pipes as %7C)
*   Identifier system URIs are complete and correct
*   Code system URIs match the platform's canonical URLs

**Example of URL encoding:**
```
// Correct
?patient.identifier=https://fhir.nhs.uk/Id/nhs-number%7C9658218873

// Incorrect (unencoded pipe)
?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|9658218873
```

### Include Parameter Not Working

Common symptoms:

*   Related resources are not returned in Bundle
*   Bundle contains only primary resources

Checks to perform:

*   The `_include` parameter name is spelled correctly
*   The reference path exists on the target resource (e.g., `Observation:subject` is valid for Observation resources)
*   The referenced resource exists in the platform
*   Platform's FHIR IG documents supported _include paths for the resource

**Consult the SCIP FHIR Implementation Guide** for definitive list of supported _include paths per resource type.

### Empty or No Results

Common symptoms:

*   Bundle contains zero entries
*   Query executes but returns no matching resources

Checks to perform:

*   Patient exists in the platform with the specified NHS number
*   The code or other filter parameters match actual data in the system
*   The test data set contains the resource type being queried
*   No typos in search parameter values

📖 See:

*   [[Data – Hackday Test Data]] for available test patients and resources

## Support

If you encounter issues that cannot be resolved using the guidance above, request support by contacting:

> **<scip@synanetics.com>**

When raising an issue, include:

*   A description of the problem
*   The FHIR query URL (without sensitive credentials)
*   The HTTP status code and error message returned by the platform
*   The step at which the error occurs
*   Confirmation that onboarding and mTLS are complete

## Notes for Hackdays

This example is intended to support learning and experimentation during hackdays and connectathons.

Teams are encouraged to:

*   Adapt the query patterns to suit their use cases
*   Experiment with different search parameters and filters
*   Use the platform's Capability Statement to discover all supported parameters
*   Be explicit about assumptions and limitations in their implementations
*   Capture learnings and gaps for follow‑up
