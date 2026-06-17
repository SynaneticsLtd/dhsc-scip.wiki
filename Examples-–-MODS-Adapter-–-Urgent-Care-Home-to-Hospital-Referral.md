## Overview

This page provides an illustrative example of how a system might **create and send a referral request from a Digital Social Care Record (DSCR) system to a hospital provider** using the Social Care Interoperability Platform and a **MODS Adapter**.

The example demonstrates the **end‑to‑end referral flow** from initiating a referral within a DSCR system, through authentication and submission to the platform, to consumption and acknowledgement by a hospital participant. It is intended to show the *shape of the interaction* across organisational boundaries rather than prescribe a single implementation approach.

This scenario focuses on:

* Cross‑organisation data sharing between social care and secondary care
* Use of the platform as a mediator for secure, standardised exchange
* Transformation between MODS and FHIR representations to support interoperability
* End‑to‑end traceability of a referral from creation to receipt and processing

📢 **All Person related information, including NHS Numbers, Demographics etc. in this document are SYNTHETIC**

## 2. Related Documentation and Resources

The following documentation and resources are relevant to this example:

*   **Platform Endpoints**  
    [[Endpoints]]

*   **FHIR API documentation**  
    [SCIP FHIR Implementation Guide](https://ig.phase2.scip.synanetics.cloud/)

*   **MODS API Documentation**  
    [MODS Swagger API Specification](https://mods.phase2.scip.synanetics.cloud/v1/)

*   **Test data sets**  
    [[Data – Hackday Test Data]]

Before attempting this example, ensure onboarding and authentication prerequisites are complete.

## Example Flow (High Level)

At a high level, the flow includes the following activities across participating systems:

### Both Participants (DSCR and Hospital System)

* Confirm onboarding and connectivity

### DSCR System (Referrer)

* Obtain an access token
* Prepare a referral payload within the DSCR system
* **Register FHIR Subscriptions with the platform** to receive asynchronous updates from the hospital system, including:
  * Referral status changes
  * Admission events
  * Discharge events
* Submit the referral via the platform API to the target Data Provider (acting as a Hospital System)
* Process the synchronous (authoritative) response
* **Consume subscription notifications** to:
  * Track referral progress
  * Monitor admission and discharge events
  * Update the originating DSCR workflow

### Hospital System Data Provider (Referral Recipient)

* Process received referrals from the platform via a `$process-message` endpoint
* Obtain an access token (for outbound interactions)
* **Persist and manage the referral within the hospital system** (e.g. a PAS or PAS simulator/integration engine)
* **Publish events back to the platform** that meet registered subscription criteria, including:
  * Referral updates (e.g. accepted, rejected, in progress)
  * Admission events for the subject of care
  * Discharge events for the subject of care

### Sequence - Send a Referral and Subscribe to Updates

```mermaid
sequenceDiagram
    autonumber
    actor Client as Referrer
    participant IAM as SCIP Token Endpoint (IAM)
    participant MODS as MODS Adapter
    participant FHIR as FHIR Store Cache
    participant SCIP as SCIP
    participant RECEIVER as Referral Recipient (Data Provider)

    Note over Client,IAM: 1) Obtain access token over mTLS
    Client->>IAM: POST token request (mTLS + client credentials + signed assertion)
    IAM-->>Client: 200 OK + access_token (JWT)

    Note over Client,MODS: 2) Submit referral request to MODS Adapter
    Client->>MODS: POST /activities/referrals/request

    Note over MODS,FHIR: 3) Invoke FHIR sendReferral
    MODS->>FHIR: sendReferral

    Note over FHIR,FHIR: 4) Internal processing
    FHIR->>FHIR: fhir.graph (internal - collect referral data)

    Note over FHIR,SCIP: 5) Send referral message to SCIP
    FHIR->>SCIP: POST /$process-message
    SCIP-->>FHIR: 200 OK (message received)

    Note over SCIP,RECEIVER: 6) Forward to receiver
    SCIP->>RECEIVER: POST /$process-message
    RECEIVER-->>SCIP: 200 OK (message processed)

    Note over FHIR,SCIP: 7) Register subscription for referral response updates\ncriteria: ServiceRequest?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|xxxxxx&_id=service provision id
    FHIR->>SCIP: POST /Subscription
    Note over SCIP,RECEIVER: 7a) Forward subscription to referral recipient
    SCIP->>RECEIVER: POST /Subscription
    RECEIVER-->>SCIP: 200 OK (subscription accepted)
    SCIP-->>FHIR: 200 OK (Subscription)

    Note over FHIR,SCIP: 8) Register subscription for encounter updates\ncriteria: Encounter?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|xxxxxx&basedOn=ServiceRequest/service request id
    FHIR->>SCIP: POST /Subscription
    Note over SCIP,RECEIVER: 8a) Forward subscription to referral recipient
    SCIP->>RECEIVER: POST /Subscription
    RECEIVER-->>SCIP: 200 OK (subscription accepted)
    SCIP-->>FHIR: 200 OK (Subscription)
```

### Sequence - Send Encounter and ServiceRequest Update Events

```mermaid
sequenceDiagram
    autonumber
    actor RECEIVER as Referral Recipient (Data Provider)
    participant IAM as SCIP Token Endpoint (IAM)
    participant SCIP as Social Care Interoperability Platform
    participant REFERRER as Referrer

    Note over RECEIVER,IAM: 1) Obtain access token over mTLS (Referral Recipient)
    RECEIVER->>IAM: POST token request (mTLS + client credentials + signed assertion)
    IAM-->>RECEIVER: 200 OK + access_token (JWT)

    Note over RECEIVER,SCIP: 2) Publish Encounter update event
    RECEIVER->>SCIP: PUT /Encounter/:id
    SCIP-->>RECEIVER: 200 OK

    Note over SCIP,REFERRER: 3) Forward Encounter update event to referrer
    SCIP->>REFERRER: PUT /Encounter/:id
    REFERRER-->>SCIP: 200 OK

    Note over RECEIVER,SCIP: 4) Publish ServiceRequest update event
    RECEIVER->>SCIP: PUT /ServiceRequest/:id
    SCIP-->>RECEIVER: 200 OK

    Note over SCIP,REFERRER: 5) Forward ServiceRequest update event to referrer
    SCIP->>REFERRER: PUT /ServiceRequest/:id
    REFERRER-->>SCIP: 200 OK
```

## Step‑by‑Step Example - Sending a Referral (Referrer)

### Step 1: Confirm Onboarding and Connectivity

Before attempting to send a Referral Request, ensure that:

*   Your organisation has completed onboarding
*   Client certificates have been issued
*   Mutual TLS (mTLS) is correctly configured
*   Secure connectivity to platform endpoints has been validated

If mutual TLS or onboarding is incomplete, requests will be rejected before application‑level processing.

📖 Related pages:

*   [[Getting Started]]
*   [[Authentication – Configuring Mutual TLS]]

### Step 2: Obtain an Access Token

Your application must obtain a **JSON Web Token (JWT)** before interacting with protected platform APIs.

At a high level:

*   The system authenticates using issued client credentials
*   A user and organisational context is asserted
*   A short‑lived access token is returned

This token must be included in all subsequent API requests.

📖 Related page:

*   [[Authentication – Getting a JSON Web Token]]

#### Code Examples

<details>
<summary><b>Typescript/Node</b></summary>

```typescript
// Example - get a token
// Using node fetch (node.js v21 or higher) with undici Agent and jsonwebtoken: npm install undici jsonwebtoken

import { Agent } from 'undici';
import jwt from 'jsonwebtoken';
import { randomUUID } from 'node:crypto';

interface TokenPayload {
  iss: string;
  scope: string;
  aud: string;
  sub: string;
  ods: string;
  rsn: string;
  azp?: string;
  usr: {
    rol: string;
    giv: string;
    fam: string;
    org: string;
    ids: [
      {
        sys: string;
        idc: string;
      },
    ];
  };
}

type TokenAssertion = TokenPayload & {
  exp: number;
  iat: number;
  jti: string;
};

const CLIENT_ID = 'CLIENT_ID';
const CLIENT_SECRET = 'CLIENT_SECRET';
const JWT_SIGNING_KEY_PEM = 'JWT_SIGNING_KEY_PEM';

const now = Math.floor(Date.now() / 1000);

const tokenAssertion: TokenAssertion = {
    iss: CLIENT_ID,
    scope: 'fhir.*',
    aud: 'IAM', // constant
    sub: 'yhcr-sos', // constant
    ods: 'ODS_CODE',
    rsn: '5', // a valid reason for access code
    usr: {
        rol: '4',
        fam: 'USER_FAMILY_NAME',
        giv: 'USER_GIVEN_NAME',
        org: 'ODS_CODE',
        ids: [
            {
                sys: 'LCL:ODS_CODE',
                idc: 'USER_ID' // can be email address
            }
        ]
    },
    exp: now + 300,
    iat: now,
    jti: randomUUID()
};

const signedAssertion = jwt.sign(tokenAssertion, JWT_SIGNING_KEY_PEM, {
    algorithm: 'RS256'
});

const basicCredentials = `Basic ${Buffer.from(`${CLIENT_ID}:${CLIENT_SECRET}`).toString('base64')}`;
const tokenRequestBody = new URLSearchParams({
    grant_type: 'urn:ietf:params:oauth:grant-type:jwt-bearer',
    assertion: signedAssertion
});

const getTokenResponse = await fetch('https://PLATFORM_TOKEN_ENDPOINT_URL', {
    method: 'POST',
    headers: {
        Accept: 'application/json',
        'Content-Type': 'application/x-www-form-urlencoded',
        Authorization: basicCredentials
    },
    body: tokenRequestBody.toString(),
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

if (getTokenResponse.ok) {
    const tokenResponse = await getTokenResponse.json();
    return tokenResponse;
}

```
</details>

<details>
<summary><b>C# (.NET)</b></summary>

```csharp
// Using .NET with System.IdentityModel.Tokens.Jwt and mTLS client certificate auth.

using System.IdentityModel.Tokens.Jwt;
using System.Net.Http.Headers;
using System.Security.Claims;
using System.Security.Cryptography;
using System.Security.Cryptography.X509Certificates;
using Microsoft.IdentityModel.Tokens;

var now = DateTimeOffset.UtcNow;
var jti = Guid.NewGuid().ToString();

using var rsa = RSA.Create();
rsa.ImportFromPem("""
JWT_SIGNING_KEY_PEM
""");

var credentials = new SigningCredentials(new RsaSecurityKey(rsa), SecurityAlgorithms.RsaSha256);

var claims = new List<Claim>
{
    new("scope", "fhir.*"),
    new("aud", "IAM"),
    new("sub", "yhcr-sos"),
    new("ods", "ODS_CODE"),
    new("rsn", "5"),
    new("usr", "{\"rol\":\"4\",\"fam\":\"USER_FAMILY_NAME\",\"giv\":\"USER_GIVEN_NAME\",\"org\":\"ODS_CODE\",\"ids\":[{\"sys\":\"LCL:ODS_CODE\",\"idc\":\"USER_ID\"}]}")
};

var jwt = new JwtSecurityToken(
    issuer: "CLIENT_ID",
    claims: claims,
    notBefore: now.UtcDateTime,
    expires: now.AddMinutes(5).UtcDateTime,
    signingCredentials: credentials
);

jwt.Payload["iat"] = now.ToUnixTimeSeconds();
jwt.Payload["jti"] = jti;

var signedAssertion = new JwtSecurityTokenHandler().WriteToken(jwt);

var caCertificate = X509Certificate2.CreateFromPem("ISSUER_CA_PEM");
var clientCertificate = X509Certificate2.CreateFromEncryptedPem(
    "CLIENT_CERT_PEM",
    "CLIENT_KEY_PEM",
    "CLIENT_KEY_PASSPHRASE"
);

var handler = new HttpClientHandler();
handler.ClientCertificates.Add(clientCertificate);
handler.ServerCertificateCustomValidationCallback = (_, serverCert, _, _) =>
{
    if (serverCert is null) return false;

    using var chain = new X509Chain();
    chain.ChainPolicy.RevocationMode = X509RevocationMode.NoCheck;
    chain.ChainPolicy.TrustMode = X509ChainTrustMode.CustomRootTrust;
    chain.ChainPolicy.CustomTrustStore.Add(caCertificate);
    return chain.Build(serverCert);
};

using var httpClient = new HttpClient(handler);
var basicCredentials = Convert.ToBase64String(
    System.Text.Encoding.UTF8.GetBytes("CLIENT_ID:CLIENT_SECRET")
);

using var request = new HttpRequestMessage(HttpMethod.Post, "https://PLATFORM_TOKEN_ENDPOINT_URL");
request.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
request.Headers.Authorization = new AuthenticationHeaderValue("Basic", basicCredentials);
request.Content = new FormUrlEncodedContent(new Dictionary<string, string>
{
    ["grant_type"] = "urn:ietf:params:oauth:grant-type:jwt-bearer",
    ["assertion"] = signedAssertion
});

using var response = await httpClient.SendAsync(request);
response.EnsureSuccessStatusCode();
var tokenResponse = await response.Content.ReadAsStringAsync();
```
</details>

<details>
<summary><b>Python</b></summary>

```python
# Using Python with httpx and PyJWT: pip install httpx pyjwt cryptography

import base64
import time
import uuid
import ssl
import jwt
import httpx

now = int(time.time())

token_assertion = {
    "iss": "CLIENT_ID",
    "scope": "fhir.*",
    "aud": "IAM",
    "sub": "yhcr-sos",
    "ods": "ODS_CODE",
    "rsn": "5",
    "usr": {
        "rol": "4",
        "fam": "USER_FAMILY_NAME",
        "giv": "USER_GIVEN_NAME",
        "org": "ODS_CODE",
        "ids": [{"sys": "LCL:ODS_CODE", "idc": "USER_ID"}],
    },
    "iat": now,
    "exp": now + 300,
    "jti": str(uuid.uuid4()),
}

signed_assertion = jwt.encode(
    token_assertion,
    "JWT_SIGNING_KEY_PEM",
    algorithm="RS256",
)

basic_credentials = base64.b64encode(
    b"CLIENT_ID:CLIENT_SECRET"
).decode("utf-8")

ssl_context = ssl.create_default_context(cadata="ISSUER_CA_PEM")
ssl_context.load_cert_chain(
    certfile="CLIENT_CERT_PEM_PATH",
    keyfile="CLIENT_KEY_PEM_PATH",
    password="CLIENT_KEY_PASSPHRASE",
)

with httpx.Client(verify=ssl_context) as client:
    response = client.post(
        "https://PLATFORM_TOKEN_ENDPOINT_URL",
        headers={
            "Accept": "application/json",
            "Content-Type": "application/x-www-form-urlencoded",
            "Authorization": f"Basic {basic_credentials}",
        },
        data={
            "grant_type": "urn:ietf:params:oauth:grant-type:jwt-bearer",
            "assertion": signed_assertion,
        },
    )
    response.raise_for_status()
    token_response = response.json()
```

</details>

<details>
<summary><b>Go</b></summary>

```go
// Using Go with github.com/golang-jwt/jwt/v5.

package main

import (
    "crypto/rsa"
    "crypto/tls"
    "crypto/x509"
    "encoding/base64"
    "encoding/json"
    "encoding/pem"
    "fmt"
    "net/http"
    "net/url"
    "os"
    "strings"
    "time"

    "github.com/golang-jwt/jwt/v5"
)

func main() {
    now := time.Now().UTC()

    claims := jwt.MapClaims{
        "iss":   "CLIENT_ID",
        "scope": "fhir.*",
        "aud":   "IAM",
        "sub":   "yhcr-sos",
        "ods":   "ODS_CODE",
        "rsn":   "5",
        "usr": map[string]any{
            "rol": "4",
            "fam": "USER_FAMILY_NAME",
            "giv": "USER_GIVEN_NAME",
            "org": "ODS_CODE",
            "ids": []map[string]string{{
                "sys": "LCL:ODS_CODE",
                "idc": "USER_ID",
            }},
        },
        "iat": now.Unix(),
        "exp": now.Add(5 * time.Minute).Unix(),
        "jti": "UNIQUE_REQUEST_ID",
    }

    token := jwt.NewWithClaims(jwt.SigningMethodRS256, claims)

    signingKeyPEM := []byte("JWT_SIGNING_KEY_PEM")
    block, _ := pem.Decode(signingKeyPEM)
    if block == nil {
        panic("failed to parse signing key PEM")
    }

    privateKey, err := x509.ParsePKCS8PrivateKey(block.Bytes)
    if err != nil {
        panic(err)
    }

    rsaPrivateKey, ok := privateKey.(*rsa.PrivateKey)
    if !ok {
        panic("signing key is not RSA")
    }

    signedAssertion, err := token.SignedString(rsaPrivateKey)
    if err != nil {
        panic(err)
    }

    cert, err := tls.LoadX509KeyPair("CLIENT_CERT_PEM_PATH", "CLIENT_KEY_PEM_PATH")
    if err != nil {
        panic(err)
    }

    rootCAs := x509.NewCertPool()
    if ok := rootCAs.AppendCertsFromPEM([]byte("ISSUER_CA_PEM")); !ok {
        panic("failed to parse issuer CA")
    }

    httpClient := &http.Client{
        Transport: &http.Transport{
            TLSClientConfig: &tls.Config{
                Certificates: []tls.Certificate{cert},
                RootCAs:      rootCAs,
                MinVersion:   tls.VersionTLS12,
            },
        },
    }

    form := url.Values{}
    form.Set("grant_type", "urn:ietf:params:oauth:grant-type:jwt-bearer")
    form.Set("assertion", signedAssertion)

    req, err := http.NewRequest(http.MethodPost, "https://PLATFORM_TOKEN_ENDPOINT_URL", strings.NewReader(form.Encode()))
    if err != nil {
        panic(err)
    }

    req.Header.Set("Accept", "application/json")
    req.Header.Set("Content-Type", "application/x-www-form-urlencoded")

    basicCredentials := base64.StdEncoding.EncodeToString([]byte("CLIENT_ID:CLIENT_SECRET"))
    req.Header.Set("Authorization", "Basic "+basicCredentials)

    resp, err := httpClient.Do(req)
    if err != nil {
        panic(err)
    }
    defer resp.Body.Close()

    var tokenResponse map[string]any
    if err := json.NewDecoder(resp.Body).Decode(&tokenResponse); err != nil {
        panic(err)
    }

    fmt.Println(tokenResponse)
}
```

</details>

### Step 3: Prepare the MODS Referral Request Payload

The Referral Request data must be prepared in a **MODS‑compliant structure**.

This typically involves:

*   Extracting or assembling person‑centred information from the source system
*   Populating all mandatory MODS fields
*   Including relevant identifiers to associate the record with an existing Subject of Care

The payload is constructed **before** any platform/MODS Adapter interaction and should be validated locally where possible.

### Step 4: Submit the Referral to the Platform

The prepared MODS Referral Request payload is submitted to the MODS Adapter using the `POST /activities/referrals/request` API endpoint.

Key characteristics of this step include:

*   HTTPS request secured using mutual TLS
*   `Authorization: Bearer <token>` header
*   MODS payload in the request body
*   Use of a create or upsert operation, depending on context

The MODS Adapter:

*   Transforms the MODS payload into a FHIR ServiceRequest resource
*   Persists the FHIR ServiceRequest in the FHIR store
*   Retrieves the FHIR Resource Graph associated with the type of referral
*   Builds a MODS Referral FHIR Message Bundle using the FHIR ServiceRequest and Resource Graph
*   Sends the Referral to SCIP's synchronous `$process-message` endpoint
*   Constructs two FHIR Subscription resources with the following criteria:  
    *   `ServiceRequest?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|:nhsNumber&_id=:serviceRequestId`
    *   `Encounter?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|:nhsNumber&basedOn=ServiceRequest/:serviceRequestId`
* Sends each Subscription to SCIP's `Subscription` endpoint

#### Code Examples

##### Example MODS Referral Request

The following MODS Referral Request is used throughout the following code examples. It is included once to save repetition and is referenced by the variable/constant MODS_REFERRAL_REQUEST

<details>
<summary><b>MODS Referral Request (JSON)</b></summary>
```json
{
    "id": "50063347-8c0e-4997-a812-52f9d39f533b", // see https://bit.ly/mods-api -> Schemas -> Id
    "meta": {
        "dataClass": {
            "name": "Referral Request"
        }
    },
    "type": {
        "code": "urgent-care-home-hospital",
        "display": "Urgent care home to hospital"
    },
    "requestorTrackingId": "REF-01",
    "referral": {
        "id": "1e8d86bc-1fe8-44f9-9c6b-e43a3038736b",
        "meta": {
            "dataClass": {
                "name": "Referral"
            }
        },
        "subjectOfCare": {
            "id": "5662b4ad-b076-4239-8767-5ad625c9151a",
            "type": "SubjectOfCare",
            "display": "Saura Swanimathan"
        },
        "careWorker": [
            {
                "id": "800b48d8-5cd0-4f29-beaa-d34302efd8b5",
                "type": "CareWorker",
                "display": "Emma Wright"
            },
            {
                "id": "3f6c2e15-9c4b-45ee-9b57-1d9b2dff6a18",
                "type": "CareWorker",
                "display": "Daniel Morgan"
            }
        ],
        "reason": {
            "coded": {
                "code": "781091000000100",
                "display": "Worsening balance"
            },
            "text": "Over the past week, we have observed a noticeable worsening in Saura’s balance following their recent hip replacement. They appear less steady on their feet when mobilising, even with their usual walking aid, and require increased support from staff to prevent the risk of falls.\r\nThis change represents a decline from their previous baseline, where they were able to mobilise with minimal assistance."
        },
        "clinicalUrgency": {
            "urgency": {
                "code": "urgent",
                "display": "Urgent within 4 hours"
            }
        },
        "datetime": "2025-05-04T08:45:00+01:00",
        "medium": {
            "code": "ELECTRONIC",
            "display": "electronic data"
        },
        "criteria": "Suara has experienced a recent decline in mobility and balance following their hip replacement, with increased unsteadiness and risk of falls despite usual support. Given this change from baseline and their overall frailty, they meet criteria for referral to the community frailty pathway for multidisciplinary assessment.\r\nWe are seeking input to review their mobility, strength, and care needs to prevent further deterioration and reduce the risk of hospital admission.",
        "referrer": {
            "id": "3f6c2e15-9c4b-45ee-9b57-1d9b2dff6a18",
            "type": "CareWorker",
            "display": "Daniel Morgan"
        },
        "responseTo": {
            "id": "b7c9b3fa-0b7e-49ab-9c3d-7d4ea5db8a21",
            "type": "CareWorker",
            "display": "Sophie Patel"
        },
        "referralTo": {
            "service": {
                "id": "8f55f918-df48-4087-8743-2ee0e868d60c",
                "type": "Service",
                "display": "Frailty Service at St. Mungo's NHS Foundation Trust"
            }
        }
    }
}
```
</details>

<details>
<summary><b>Typescript/Node</b></summary>

```typescript
import { Agent } from 'undici';

const modsReferralRequest = JSON.parse(MODS_REFERRAL_REQUEST);

const url = `https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/activities/referrals/request`

const postReferralRequestResponse = await fetch(url, {
    method: 'PUT',
    headers: {
        Authorization: 'Bearer ACCESS_TOKEN', // token from previous step
        Accept: 'application/json',
        'Content-Type': 'application/json'
    },
    body: JSON.stringify(modsReferralRequest),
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

if (!postReferralRequestResponse.ok) {
    throw new Error(`Request to ${url} returned an error`);
}

const sentReferralRequest = await postReferralRequestResponse.json();

```

</details>

<details>
<summary><b>C# (.NET)</b></summary>

```csharp
using System.Net.Http.Headers;
using System.Security.Cryptography.X509Certificates;
using System.Text;
using System.Text.Json;

var modsReferralRequestJson = JsonDocument.Parse(MODS_REFERRAL_REQUEST);
var url = $"https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/activities/referrals/request";

var caCertificate = X509Certificate2.CreateFromPem("ISSUER_CA_PEM");
var clientCertificate = X509Certificate2.CreateFromEncryptedPem(
    "CLIENT_CERT_PEM",
    "CLIENT_KEY_PEM",
    "CLIENT_KEY_PASSPHRASE"
);

var handler = new HttpClientHandler();
handler.ClientCertificates.Add(clientCertificate);
handler.ServerCertificateCustomValidationCallback = (_, serverCert, _, _) =>
{
    if (serverCert is null) return false;

    using var chain = new X509Chain();
    chain.ChainPolicy.RevocationMode = X509RevocationMode.NoCheck;
    chain.ChainPolicy.TrustMode = X509ChainTrustMode.CustomRootTrust;
    chain.ChainPolicy.CustomTrustStore.Add(caCertificate);
    return chain.Build(serverCert);
};

using var httpClient = new HttpClient(handler);
using var request = new HttpRequestMessage(HttpMethod.Put, url);
request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", "ACCESS_TOKEN");
// Token from previous step.
request.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
request.Content = new StringContent(MODS_REFERRAL_REQUEST, Encoding.UTF8, "application/json");

using var putReferralRequestResponse = await httpClient.SendAsync(request);
if (!putReferralRequestResponse.IsSuccessStatusCode)
{
    throw new Exception($"Request to {url} returned an error");
}

var sentReferralRequest = await putReferralRequestResponse.Content.ReadAsStringAsync();
```

</details>

<details>
<summary><b>Python</b></summary>

```python
import json
import ssl
import httpx

mods_referral_request_json = json.loads(MODS_REFERRAL_REQUEST)
url = f"https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/activities/referrals/request"

ssl_context = ssl.create_default_context(cadata="ISSUER_CA_PEM")
ssl_context.load_cert_chain(
    certfile="CLIENT_CERT_PEM_PATH",
    keyfile="CLIENT_KEY_PEM_PATH",
    password="CLIENT_KEY_PASSPHRASE",
)

with httpx.Client(verify=ssl_context) as client:
    put_referral_request_response = client.put(
        url,
        headers={
            # Token from previous step.
            "Authorization": "Bearer ACCESS_TOKEN",
            "Accept": "application/json",
            "Content-Type": "application/json",
        },
        json=mods_referral_request_json,
    )

    if not put_referral_request_response.is_success:
        raise RuntimeError(f"Request to {url} returned an error")

    sent_referral_request = put_referral_request_response.json()
```

</details>

<details>
<summary><b>Go</b></summary>

```go
package main

import (
    "bytes"
    "crypto/tls"
    "crypto/x509"
    "encoding/json"
    "fmt"
    "net/http"
)

func main() {
    var modsReferralRequestJSON map[string]any
    if err := json.Unmarshal([]byte(MODS_REFERRAL_REQUEST), &modsReferralRequestJSON); err != nil {
        panic(err)
    }

    url := "https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/activities/referrals/request"

    payload, err := json.Marshal(modsReferralRequestJSON)
    if err != nil {
        panic(err)
    }

    caPool := x509.NewCertPool()
    if ok := caPool.AppendCertsFromPEM([]byte("ISSUER_CA_PEM")); !ok {
        panic("failed to parse issuer CA")
    }

    cert, err := tls.LoadX509KeyPair("CLIENT_CERT_PEM_PATH", "CLIENT_KEY_PEM_PATH")
    if err != nil {
        panic(err)
    }

    client := &http.Client{
        Transport: &http.Transport{
            TLSClientConfig: &tls.Config{
                Certificates: []tls.Certificate{cert},
                RootCAs:      caPool,
                MinVersion:   tls.VersionTLS12,
            },
        },
    }

    req, err := http.NewRequest(http.MethodPut, url, bytes.NewReader(payload))
    if err != nil {
        panic(err)
    }

    // Token from previous step.
    req.Header.Set("Authorization", "Bearer ACCESS_TOKEN")
    req.Header.Set("Accept", "application/json")
    req.Header.Set("Content-Type", "application/json")

    putReferralRequestResponse, err := client.Do(req)
    if err != nil {
        panic(err)
    }
    defer putReferralRequestResponse.Body.Close()

    if putReferralRequestResponse.StatusCode < 200 || putReferralRequestResponse.StatusCode >= 300 {
        panic(fmt.Sprintf("request to %s returned an error", url))
    }

    var sentReferralRequest map[string]any
    if err := json.NewDecoder(putReferralRequestResponse.Body).Decode(&sentReferralRequest); err != nil {
        panic(err)
    }
}
```

</details>

### Step 5: Process the Response

On successful completion, the MODS Adapter returns a response shaped back into **MODS format**.

This response represents:

*   The authoritative stored version of the data
*   Any normalisation or validation applied during persistence
*   Confirmation that the record has been successfully created or updated

The consuming application may:

*   Log the result for audit purposes
*   Store returned identifiers or metadata
*   Continue with subsequent workflows

## Step‑by‑Step Example - Receiving a Referral (Referral Recipient)

### Step 1: Confirm Onboarding and Connectivity

Before attempting to receive a ServiceRequest, ensure that:

*   Your organisation has completed onboarding (as a Data Provider and/or a Data Consumer)
*   Client certificates have been issued
*   Mutual TLS (mTLS) is correctly configured
*   Secure connectivity to platform endpoints has been validated
*   **Your endpoint has [$process-message](https://hl7.org/fhir/R4/messageheader-operation-process-message.html) capability and supports the synchronous messaging pattern**
*   **Your endpoint supports [FHIR Resource Subscriptions](https://hl7.org/fhir/R4/subscription.html) and can publish notifications via `rest-hook` channels**  

If mutual TLS or onboarding is incomplete, requests will be rejected before application‑level processing.

📖 Related pages:

*   [[Getting Started]]
*   [[Authentication – Configuring Mutual TLS]]

### Step 2: Receiving a Referral (FHIR MessageBundle)

> The primary focus of the hack day is validating the workflow. The minimum requirement is to demonstrate that messages are successfully received, for example within an integration engine or similar service. Displaying referrals in an upstream system is optional.

Your onboarded FHIR message receiver service will receive a FHIR **MessageBundle** and **MUST** provide a synchronous response. 

The way in which messages are processed will vary depending on the recipient system. For this reason, implementation-specific code examples are not provided.

An example of a MODS Referral Request FHIR `MessageBundle` is included in the following section.

#### Example MODS Referral Request Message Bundle (FHIR)

> For brevity, this example `MessageBundle` includes only a subset of the resources that may be present in a complete payload. The canonical message definition is available [here](https://ig.phase2.scip.synanetics.cloud/OperationDefinition-Operation-MODSUrgentReferralFromCareHome.html) 

<details>
<summary><b>MODS Referral Request Message Bundle (FHIR)</b></summary>

```json
{
    "id": "b9c6e636-04ad-43cf-822e-7efed3f342b4",
    "resourceType": "Bundle",
    "type": "message",
    "timestamp": "2025-05-04T08:45:00+01:00",
    "entry": [
        {
            "fullUrl": "urn:uuid:dea47283-54d0-4b21-af85-4deda04e46c1",
            "resource": {
                "id": "dea47283-54d0-4b21-af85-4deda04e46c1",
                "resourceType": "MessageHeader",
                "timestamp": "2025-05-04T08:45:00+01:00",
                "eventCoding": {
                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-MessageEventCode-1",
                    "code": "urgent-care-home-hospital-referral"
                },
                "sender": {
                    "reference": "Organization/SCIP.ef0f57ec-cf80-4b1f-a888-46ac3302eb4c",
                    "display": "Rosebridge Residential Care"
                },
                "receiver": {
                    "reference": "Organization/SCIP.abc5a631-eaf4-44b0-acb4-fbe326864211",
                    "display": "St. Mungo's NHS Foundation Trust"
                },
                "source": {
                    "endpoint": "PLATFORM_FHIR_ENDPOINT_URL/fhir/r4/$process-message"
                },
                "focus": [
                    {
                        "reference": "Patient/766f6271-ec1f-476b-a720-34a2b1dec5a5"
                    }
                ]
            }
        },
        {
            "fullUrl": "urn:uuid:e59d5365-eecc-43a7-927e-cbc2abb2cd84",
            "resource": {
                "id": "e59d5365-eecc-43a7-927e-cbc2abb2cd84",
                "extension": [
                    {
                        "url": "https://fhir.hl7.org.uk/StructureDefinition/Extension-UKCore-BirthSex",
                        "valueCodeableConcept": {
                            "coding": [
                                {
                                    "system": "http://terminology.hl7.org/CodeSystem/v3-AdministrativeGender",
                                    "code": "M",
                                    "display": "Male"
                                }
                            ]
                        }
                    },
                    {
                        "url": "https://fhir.hl7.org.uk/StructureDefinition/Extension-UKCore-EthnicCategory",
                        "valueCodeableConcept": {
                            "coding": [
                                {
                                    "system": "https://fhir.hl7.org.uk/CodeSystem/UKCore-EthnicCategoryEngland",
                                    "code": "A",
                                    "display": "White - British"
                                }
                            ]
                        }
                    },
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-PersonReligiousAffiliation",
                        "valueCodeableConcept": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-PersonReligionCode-1",
                                    "code": "N1",
                                    "display": "PATIENT Religion Unknown"
                                }
                            ]
                        }
                    },
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-PersonSexualOrientation",
                        "valueCodeableConcept": {
                            "coding": [
                                {
                                    "system": "http://snomed.info/ct",
                                    "code": "20430005",
                                    "display": "Heterosexual"
                                }
                            ]
                        }
                    },
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-PersonGenderIdentity",
                        "valueCodeableConcept": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-PersonGenderIdentityCode-1",
                                    "code": "1",
                                    "display": "Male (including trans man)"
                                }
                            ]
                        }
                    },
                    {
                        "url": "http://hl7.org/fhir/StructureDefinition/patient-interpreterRequired",
                        "valueBoolean": false
                    },
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-PersonCareProvider",
                        "valueReference": {
                            "reference": "Organization/A30045",
                            "display": "Rosebridge Residential Care",
                            "identifier": {
                                "value": "A30045"
                            }
                        }
                    }
                ],
                "name": [
                    {
                        "given": [
                            "Mike"
                        ],
                        "family": "Meakin"
                    }
                ],
                "identifier": [
                    {
                        "use": "official",
                        "system": "https://fhir.nhs.uk/Id/nhs-number",
                        "value": "9658218873",
                        "extension": [
                            {
                                "url": "https://fhir.hl7.org.uk/StructureDefinition/Extension-UKCore-NHSNumberVerificationStatus",
                                "valueCodeableConcept": {
                                    "coding": [
                                        {
                                            "system": "https://fhir.hl7.org.uk/CodeSystem/UKCore-NHSNumberVerificationStatusEngland",
                                            "code": "01",
                                            "display": "Number present and verified"
                                        }
                                    ]
                                }
                            }
                        ]
                    },
                    {
                        "system": "https://example.org/Id/client-id",
                        "value": "00125791"
                    },
                    {
                        "system": "https://example.org/Id/prospect-id",
                        "value": "9874560000"
                    }
                ],
                "birthDate": "1940-01-01",
                "gender": "male",
                "address": [
                    {
                        "line": [
                            "8 Box Road",
                            "London"
                        ],
                        "postalCode": "W3 7JF",
                        "country": "United Kingdom of Great Britain and Northern Ireland",
                        "extension": [
                            {
                                "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-AddressCountry",
                                "valueCoding": {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-Country-1",
                                    "code": "GB",
                                    "display": "United Kingdom of Great Britain and Northern Ireland"
                                }
                            }
                        ]
                    },
                    {
                        "line": [
                            "7 Trinity Way",
                            "London"
                        ],
                        "postalCode": "W3 7JF"
                    }
                ],
                "maritalStatus": {
                    "coding": [
                        {
                            "system": "https://fhir.hl7.org.uk/CodeSystem/UKCore-PersonMaritalStatusEngland",
                            "code": "9",
                            "display": "Not known"
                        }
                    ]
                },
                "communication": [
                    {
                        "language": {
                            "coding": [
                                {
                                    "system": "urn:ietf:bcp:47",
                                    "code": "en",
                                    "display": "English"
                                }
                            ]
                        },
                        "preferred": true
                    },
                    {
                        "language": {
                            "coding": [
                                {
                                    "system": "urn:ietf:bcp:47",
                                    "code": "es",
                                    "display": "Spanish; Castilian"
                                }
                            ]
                        }
                    }
                ],
                "telecom": [
                    {
                        "system": "email",
                        "value": "themeakster@example.com",
                        "rank": 2,
                        "use": "home",
                        "extension": [
                            {
                                "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-PersonEmailAddressType",
                                "valueCoding": {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-EmailAddressType-1",
                                    "code": "Home",
                                    "display": "A communication contact point at a home"
                                }
                            }
                        ]
                    },
                    {
                        "system": "email",
                        "value": "meaksters.carer@example.com",
                        "use": "work",
                        "extension": [
                            {
                                "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-PersonEmailAddressType",
                                "valueCoding": {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-EmailAddressType-1",
                                    "code": "Carer",
                                    "display": "A communication contact point for a carer"
                                }
                            }
                        ]
                    },
                    {
                        "system": "phone",
                        "value": "+4407654321123",
                        "rank": 2,
                        "use": "mobile",
                        "extension": [
                            {
                                "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-PersonTelephoneNumberType",
                                "valueCoding": {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-TelephoneNumberType-1",
                                    "code": "Mobile",
                                    "display": "A telecommunication device that moves and stays with its owner."
                                }
                            }
                        ]
                    },
                    {
                        "system": "phone",
                        "value": "0207 654 789",
                        "rank": 1,
                        "use": "home",
                        "extension": [
                            {
                                "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-PersonTelephoneNumberType",
                                "valueCoding": {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-TelephoneNumberType-1",
                                    "code": "Home",
                                    "display": "A communication contact point at a home"
                                }
                            }
                        ]
                    },
                    {
                        "system": "phone",
                        "value": "+440767123456",
                        "rank": 1,
                        "use": "work",
                        "extension": [
                            {
                                "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-PersonTelephoneNumberType",
                                "valueCoding": {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-TelephoneNumberType-1",
                                    "code": "Carer",
                                    "display": "A communication contact point for a carer"
                                }
                            }
                        ]
                    }
                ],
                "generalPractitioner": [
                    {
                        "identifier": {
                            "use": "official",
                            "system": "https://fhir.nhs.uk/Id/ods-organization-code",
                            "value": "A20047"
                        },
                        "display": "Dr Legg's Surgery"
                    }
                ],
                "resourceType": "Patient",
                "meta": {
                    "profile": [
                        "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/MODS-Patient"
                    ]
                }
            }
        },
        {
            "fullUrl": "urn:uuid:1e8d86bc-1fe8-44f9-9c6b-e43a3038736b",
            "resource": {
                "id": "1e8d86bc-1fe8-44f9-9c6b-e43a3038736b",
                "resourceType": "ServiceRequest",
                "meta": {
                    "tag": [
                        {
                            "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-FhirStructureMapCatalog-1",
                            "code": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureMap/ServiceRequest-Referral"
                        }
                    ],
                    "profile": [
                        "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/MODS-ServiceRequest"
                    ]
                },
                "extension": [
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ReferralResponseTo",
                        "valueReference": {
                            "reference": "Practitioner/b7c9b3fa-0b7e-49ab-9c3d-7d4ea5db8a21",
                            "display": "Sophie Patel"
                        }
                    },
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ParticipantCareActor",
                        "extension": [
                            {
                                "url": "participantRole",
                                "valueCode": "performer"
                            },
                            {
                                "url": "participantReference",
                                "valueReference": {
                                    "reference": "Practitioner/800b48d8-5cd0-4f29-beaa-d34302efd8b5",
                                    "display": "Emma Wright"
                                }
                            }
                        ]
                    },
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ParticipantCareActor",
                        "extension": [
                            {
                                "url": "participantRole",
                                "valueCode": "performer"
                            },
                            {
                                "url": "participantReference",
                                "valueReference": {
                                    "reference": "Practitioner/3f6c2e15-9c4b-45ee-9b57-1d9b2dff6a18",
                                    "display": "Daniel Morgan"
                                }
                            }
                        ]
                    },
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ReferralMedium",
                        "valueCoding": {
                            "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ReferralMedium-1",
                            "code": "ELECTRONIC",
                            "display": "electronic data"
                        }
                    },
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ReferralType",
                        "valueCoding": {
                            "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ReferralType-1",
                            "code": "urgent-care-home-hospital",
                            "display": "Urgent care home to hospital"
                        }
                    }
                ],
                "identifier": [
                    {
                        "system": "https://metadata.phase2.scip.synanetics.cloud/referral-tracking/referral-request-id",
                        "value": "e7714ad6-fa42-477e-91da-ac79d04fadfc"
                    },
                    {
                        "system": "https://metadata.phase2.scip.synanetics.cloud/referral-tracking/requestor-tracking-id",
                        "value": "REF-01"
                    }
                ],
                "priority": "urgent",
                "status": "active",
                "intent": "proposal",
                "authoredOn": "2025-05-04T08:45:00+01:00",
                "subject": {
                    "reference": "Patient/e59d5365-eecc-43a7-927e-cbc2abb2cd84",
                    "display": "Mike Meakin"
                },
                "requestor": [
                    {
                        "reference": "Practitioner/3f6c2e15-9c4b-45ee-9b57-1d9b2dff6a18",
                        "display": "Daniel Morgan"
                    }
                ],
                "reasonCode": [
                    {
                        "system": "http://snomed.info/sct",
                        "code": "781091000000100",
                        "display": "Worsening balance"
                    }
                ],
                "performer": [
                    {
                        "reference": "HealthcareService/8f55f918-df48-4087-8743-2ee0e868d60c",
                        "display": "Frailty Service at St. Mungo's NHS Foundation Trust"
                    }
                ],
                "note": [
                    {
                        "text": "Over the past week, we have observed a noticeable worsening in Mike’s balance following their recent hip replacement. They appear less steady on their feet when mobilising, even with their usual walking aid, and require increased support from staff to prevent the risk of falls.\r\nThis change represents a decline from their previous baseline, where they were able to mobilise with minimal assistance."
                    },
                    {
                        "text": "Mike has experienced a recent decline in mobility and balance following their hip replacement, with increased unsteadiness and risk of falls despite usual support. Given this change from baseline and their overall frailty, they meet criteria for referral to the community frailty pathway for multidisciplinary assessment.\r\nWe are seeking input to review their mobility, strength, and care needs to prevent further deterioration and reduce the risk of hospital admission."
                    }
                ]
            }
        },
        {
            "fullUrl": "urn:uuid:038e44d9-4f10-465f-b576-211c2039b32a",
            "resource": {
                "id": "038e44d9-4f10-465f-b576-211c2039b32a",
                "resourceType": "Observation",
                "status": "final",
                "subject": {
                    "reference": "Patient/e59d5365-eecc-43a7-927e-cbc2abb2cd84",
                    "display": "Mike Meakin"
                },
                "performer": [
                    {
                        "reference": "Practitioner/800b48d8-5cd0-4f29-beaa-d34302efd8b5",
                        "display": "Emma Wright"
                    }
                ],
                "category": [
                    {
                        "coding": [
                            {
                                "system": "https://metadata.phase2.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCategory-1",
                                "code": "1",
                                "display": "Assessment and Planning"
                            }
                        ]
                    }
                ],
                "code": {
                    "coding": [
                        {
                            "system": "https://metadata.phase2.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCode-1",
                            "code": "4",
                            "display": "About me"
                        }
                    ]
                },
                "effectiveDateTime": "2025-05-04T08:45:00+01:00",
                "component": [
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.synanetics.cloud/fhir/r4/CodeSystem/MODS-AboutMeSectionCode-1",
                                    "code": "people-who-are-important-to-me",
                                    "display": "People who are important to me"
                                }
                            ]
                        },
                        "valueString": "My late wife was very important to me. I value time with my children and grandchildren. I appreciate regular contact with my family."
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.synanetics.cloud/fhir/r4/CodeSystem/MODS-AboutMeSectionCode-1",
                                    "code": "my-wellness",
                                    "display": "My wellness"
                                }
                            ]
                        },
                        "valueString": "I feel best when I am comfortable and well rested. I can tire easily and need time to recover. A calm and familiar environment helps me feel at ease."
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.synanetics.cloud/fhir/r4/CodeSystem/MODS-AboutMeSectionCode-1",
                                    "code": "supported-to-write-this-by",
                                    "display": "Supported to write this by"
                                }
                            ]
                        },
                        "valueString": "This record has been written with support from a care worker. The information reflects my views and preferences. I am happy for this to be updated over time."
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.synanetics.cloud/fhir/r4/CodeSystem/MODS-AboutMeSectionCode-1",
                                    "code": "please-do-and-please-dont",
                                    "display": "Please do and please don't"
                                }
                            ]
                        },
                        "valueString": "Please speak clearly and give me time to respond. I appreciate being kept informed about my care. Please do not rush me or make sudden changes without explaining."
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.synanetics.cloud/fhir/r4/CodeSystem/MODS-AboutMeSectionCode-1",
                                    "code": "how-i-communicate",
                                    "display": "How I communicate and how to communicate with me"
                                }
                            ]
                        },
                        "valueString": "I prefer clear and simple spoken English. I may need things repeated or explained slowly. A calm and patient approach helps me understand."
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.synanetics.cloud/fhir/r4/CodeSystem/MODS-AboutMeSectionCode-1",
                                    "code": "also-worth-knowing-about-me",
                                    "display": "Also worth knowing about me"
                                }
                            ]
                        },
                        "valueString": "I am a White British man and have lived in the UK all my life. I value routine and familiarity. I appreciate being treated with dignity and respect."
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.synanetics.cloud/fhir/r4/CodeSystem/MODS-AboutMeSectionCode-1",
                                    "code": "what-is-most-important-to-me",
                                    "display": "What is most important to me"
                                }
                            ]
                        },
                        "valueString": "Being comfortable and treated with respect matters most to me. I want to stay as independent as possible. Keeping in touch with my family is very important."
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.synanetics.cloud/fhir/r4/CodeSystem/MODS-AboutMeSectionCode-1",
                                    "code": "how-and-when-to-support-me",
                                    "display": "How and when to support me"
                                }
                            ]
                        },
                        "valueString": "Please explain what you are doing before helping me. I may need extra time and gentle support. I respond well to a calm and respectful approach."
                    }
                ],
                "meta": {
                    "tag": [
                        {
                            "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-FhirStructureMapCatalog-1",
                            "code": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureMap/Observation-AboutMe-AboutMe"
                        }
                    ],
                    "profile": [
                        "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/MODS-AboutMeObservation"
                    ]
                }
            }
        },
        {
            "fullUrl": "urn:uuid:ec31eb4e-058d-45ff-ac28-ab9fa01f4d23",
            "resource": {
                "id": "ec31eb4e-058d-45ff-ac28-ab9fa01f4d23",
                "resourceType": "Observation",
                "meta": {
                    "tag": [
                        {
                            "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-FhirStructureMapCatalog-1",
                            "code": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureMap/Observation-DailyLiving-DailyLiving"
                        }
                    ],
                    "profile": [
                        "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/MODS-DailyLivingObservation"
                    ]
                },
                "extension": [
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ParticipantCareActor",
                        "extension": [
                            {
                                "url": "participantRole",
                                "valueCode": "performer"
                            },
                            {
                                "url": "participantReference",
                                "valueReference": {
                                    "reference": "Practitioner/3f6c2e15-9c4b-45ee-9b57-1d9b2dff6a18",
                                    "display": "Daniel Morgan"
                                }
                            }
                        ]
                    },
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ParticipantCareActor",
                        "extension": [
                            {
                                "url": "participantRole",
                                "valueCode": "performer"
                            },
                            {
                                "url": "participantReference",
                                "valueReference": {
                                    "reference": "Practitioner/b7c9b3fa-0b7e-49ab-9c3d-7d4ea5db8a21",
                                    "display": "Sophie Patel"
                                }
                            }
                        ]
                    }
                ],
                "subject": {
                    "reference": "Patient/038e44d9-4f10-465f-b576-211c2039b32a",
                    "display": "Mike Meakin"
                },
                "status": "final",
                "category": [
                    {
                        "coding": [
                            {
                                "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCategory-1",
                                "code": "3",
                                "display": "Observations"
                            }
                        ]
                    }
                ],
                "code": {
                    "coding": [
                        {
                            "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCode-1",
                            "code": "9",
                            "display": "Daily Living"
                        }
                    ]
                },
                "effectiveDateTime": "2025-05-04T08:45:00+01:00",
                "component": [
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationComponentCode-1",
                                    "code": "coded",
                                    "display": "Coded"
                                }
                            ]
                        },
                        "valueCodeableConcept": {
                            "coding": [
                                {
                                    "system": "http://snomed.info/sct",
                                    "code": "702975009",
                                    "display": "Ex-tobacco user"
                                }
                            ]
                        }
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationComponentCode-1",
                                    "code": "text",
                                    "display": "Free-text"
                                }
                            ]
                        },
                        "valueString": "Smoked around 20 a day for 30 years. Ceased smoking approximately 25 years ago."
                    }
                ]
            }
        },
        {
            "fullUrl": "urn:uuid:a1961661-a4f8-4925-b969-6e8d49c4895d",
            "resource": {
                "id": "a1961661-a4f8-4925-b969-6e8d49c4895d",
                "resourceType": "Observation",
                "meta": {
                    "tag": [
                        {
                            "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-FhirStructureMapCatalog-1",
                            "code": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureMap/Observation-Safeguarding-Safeguarding"
                        }
                    ],
                    "profile": [
                        "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/MODS-SafeguardingObservation"
                    ]
                },
                "extension": [
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ParticipantCareActor",
                        "extension": [
                            {
                                "url": "participantRole",
                                "valueCode": "performer"
                            },
                            {
                                "url": "participantReference",
                                "valueReference": {
                                    "reference": "Practitioner/3f6c2e15-9c4b-45ee-9b57-1d9b2dff6a18",
                                    "display": "Daniel Morgan"
                                }
                            }
                        ]
                    },
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ParticipantCareActor",
                        "extension": [
                            {
                                "url": "participantRole",
                                "valueCode": "performer"
                            },
                            {
                                "url": "participantReference",
                                "valueReference": {
                                    "reference": "Practitioner/b7c9b3fa-0b7e-49ab-9c3d-7d4ea5db8a21",
                                    "display": "Sophie Patel"
                                }
                            }
                        ]
                    }
                ],
                "subject": {
                    "reference": "Patient/4262416e-b333-4a7e-b3f2-5d5edd7e7fd5",
                    "display": "Mike Meakin"
                },
                "category": [
                    {
                        "coding": [
                            {
                                "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCategory-1",
                                "code": "3",
                                "display": "Observations"
                            }
                        ]
                    }
                ],
                "code": {
                    "coding": [
                        {
                            "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCode-1",
                            "code": "10",
                            "display": "Safeguarding Concern"
                        }
                    ]
                },
                "status": "final",
                "effectivePeriod": {
                    "start": "2025-05-04T08:45:00+01:00",
                    "end": "2025-05-04T08:45:00+01:00"
                },
                "component": [
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationComponentCode-1",
                                    "code": "coded",
                                    "display": "Coded"
                                }
                            ]
                        },
                        "valueCodeableConcept": {
                            "coding": [
                                {
                                    "system": "http://snomed.info/sct",
                                    "code": "247811000000108",
                                    "display": "Vulnerable elderly person"
                                }
                            ]
                        }
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationComponentCode-1",
                                    "code": "text",
                                    "display": "Free-text"
                                }
                            ]
                        },
                        "valueString": "Lives alone - known relatives live a great distance away."
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-SafeguardingComponentCode-1",
                                    "code": "gp-informed",
                                    "display": "GP Informed"
                                }
                            ]
                        },
                        "valueCodeableConcept": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-AgenciesInformed-1",
                                    "code": "yes",
                                    "display": "Yes"
                                }
                            ]
                        }
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-SafeguardingComponentCode-1",
                                    "code": "police-aware",
                                    "display": "Police Aware"
                                }
                            ]
                        },
                        "valueCodeableConcept": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-AgenciesInformed-1",
                                    "code": "unknown",
                                    "display": "Unknown"
                                }
                            ]
                        }
                    }
                ]
            }
        },
        {
            "fullUrl": "urn:uuid:83b5e3f4-aa7e-4f8f-b607-76ca28b147aa",
            "resource": {
                "id": "83b5e3f4-aa7e-4f8f-b607-76ca28b147aa",
                "extension": [
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-PersonCareProvider",
                        "valueReference": {
                            "reference": "Organization/A30045",
                            "display": "Rosebridge Residential Care",
                            "identifier": {
                                "value": "A30045"
                            }
                        }
                    }
                ],
                "patient": {
                    "reference": "Patient/4262416e-b333-4a7e-b3f2-5d5edd7e7fd5",
                    "display": "Mike Meakin"
                },
                "relationship": [
                    {
                        "coding": [
                            {
                                "system": "https://fhir.hl7.org.uk/CodeSystem/UKCore-AdditionalPersonRelationshipRole",
                                "code": "C",
                                "display": "Emergency Contact"
                            }
                        ]
                    }
                ],
                "name": [
                    {
                        "given": [
                            "Saura"
                        ],
                        "family": "Swanimathan"
                    }
                ],
                "telecom": [
                    {
                        "system": "email",
                        "value": "saura@example.com",
                        "rank": 2,
                        "use": "home",
                        "extension": [
                            {
                                "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-PersonEmailAddressType",
                                "valueCoding": {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-EmailAddressType-1",
                                    "code": "Home",
                                    "display": "A communication contact point at a home"
                                }
                            }
                        ]
                    },
                    {
                        "system": "phone",
                        "value": "+4407654321123",
                        "rank": 2,
                        "use": "mobile",
                        "extension": [
                            {
                                "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-PersonTelephoneNumberType",
                                "valueCoding": {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-TelephoneNumberType-1",
                                    "code": "Mobile",
                                    "display": "A telecommunication device that moves and stays with its owner."
                                }
                            }
                        ]
                    }
                ],
                "address": [
                    {
                        "line": [
                            "8 Box Road",
                            "London"
                        ],
                        "postalCode": "W3 7JF",
                        "country": "United Kingdom of Great Britain and Northern Ireland",
                        "extension": [
                            {
                                "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-AddressCountry",
                                "valueCoding": {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-Country-1",
                                    "code": "GB",
                                    "display": "United Kingdom of Great Britain and Northern Ireland"
                                }
                            }
                        ]
                    }
                ],
                "resourceType": "RelatedPerson",
                "meta": {
                    "profile": [
                        "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/MODS-RelatedPerson"
                    ]
                }
            }
        },
        {
            "fullUrl":"urn:uuid:d7c2bbea-efd6-4b10-8e67-3f4bfc9fad38",
            "resource": {
                "id": "d7c2bbea-efd6-4b10-8e67-3f4bfc9fad38",
                "resourceType": "Observation",
                "meta": {
                    "tag": [
                        {
                            "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-FhirStructureMapCatalog-1",
                            "code": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureMap/Observation-SocialCircumstance-SocialCircumstance"
                        }
                    ],
                    "profile": [
                        "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/MODS-SocialCircumstanceObservation"
                    ]
                },
                "extension": [
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ParticipantCareActor",
                        "extension": [
                            {
                                "url": "participantRole",
                                "valueCode": "performer"
                            },
                            {
                                "url": "participantReference",
                                "valueReference": {
                                    "reference": "Practitioner/3f6c2e15-9c4b-45ee-9b57-1d9b2dff6a18",
                                    "display": "Daniel Morgan"
                                }
                            }
                        ]
                    },
                    {
                        "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ParticipantCareActor",
                        "extension": [
                            {
                                "url": "participantRole",
                                "valueCode": "performer"
                            },
                            {
                                "url": "participantReference",
                                "valueReference": {
                                    "reference": "Practitioner/b7c9b3fa-0b7e-49ab-9c3d-7d4ea5db8a21",
                                    "display": "Sophie Patel"
                                }
                            }
                        ]
                    }
                ],
                "subject": {
                    "reference": "Patient/4262416e-b333-4a7e-b3f2-5d5edd7e7fd5",
                    "display": "Mike Meakin"
                },
                "category": [
                    {
                        "coding": [
                            {
                                "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCategory-1",
                                "code": "3",
                                "display": "Observations"
                            }
                        ]
                    }
                ],
                "code": {
                    "coding": [
                        {
                            "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCode-1",
                            "code": "11",
                            "display": "Social Circumstance"
                        }
                    ]
                },
                "status": "final",
                "effectiveDateTime": "2025-05-04T08:45:00+01:00",
                "component": [
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationComponentCode-1",
                                    "code": "text",
                                    "display": "Free-text"
                                }
                            ]
                        },
                        "valueString": "Mike is a widowed gentleman who previously lived with his wife prior to her passing several years ago. He reports a stable and settled home life during his working years. Following retirement, Mike remained living independently in his own accommodation, which he managed without formal support for a significant period of time.\r\nMike describes having a small but meaningful social network, including friends from his previous career and some contact with neighbours. Family support is limited but present to a degree, with occasional contact reported. He values his independence and has been accustomed to managing his own affairs, including finances, household tasks, and healthcare needs.\r\nOverall, Mike’s social background reflects a stable, independent lifestyle, with modest social connections and a history of professional engagement within the healthcare sector."
                    }
                ]
            }
        },
        {
            "fullUrl":"",
            "resource": {
                "id": "a62383d3-0eca-4f4c-93eb-c1000216f82d",
                "resourceType": "AllergyIntolerance",
                "meta": {
                    "tag": [
                        {
                            "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-FhirStructureMapCatalog-1",
                            "code": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureMap/AllergyIntolerance-Allergy"
                        }
                    ],
                    "profile": [
                        "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/MODS-AllergyIntolerance"
                    ]
                },
                "type": "allergy",
                "code": {
                    "coding": [
                        {
                            "system": "http://snomed.info/sct",
                            "code": "227493005",
                            "display": "Cashew nuts"
                        }
                    ]
                },
                "patient": {
                    "reference": "Patient/4262416e-b333-4a7e-b3f2-5d5edd7e7fd5",
                    "display": "Mike Meakin"
                },
                "recorder": {
                    "reference": "Practitioner/800b48d8-5cd0-4f29-beaa-d34302efd8b5",
                    "display": "Emma Wright"
                },
                "onsetPeriod": {
                    "start": "1970-01-01T09:20:00Z",
                    "end": "2005-01-01T09:20:00Z"
                },
                "note": [
                    {
                        "text": "Mike has a known allergy to cashew nuts and cashew nut-derived products."
                    },
                    {
                        "text": "Allergy information confirmed from care records and discussed with Saura; reports swelling and difficulty breathing after exposure."
                    }
                ],
                "reaction": [
                    {
                        "substance": {
                            "coding": [
                                {
                                    "system": "http://snomed.info/sct",
                                    "code": "227495003",
                                    "display": "Roasted and salted cashew nuts"
                                }
                            ]
                        },
                        "manifestation": [
                            {
                                "coding": [
                                    {
                                        "system": "http://snomed.info/sct",
                                        "code": "39579001",
                                        "display": "Anaphylactic reaction"
                                    }
                                ]
                            }
                        ],
                        "exposureRoute": {
                            "coding": [
                                {
                                    "system": "http://snomed.info/sct",
                                    "code": "26643006",
                                    "display": "Oral"
                                }
                            ]
                        },
                        "severity": "severe"
                    },
                    {
                        "substance": {
                            "coding": [
                                {
                                    "system": "http://snomed.info/sct",
                                    "code": "227495003",
                                    "display": "Roasted and salted cashew nuts"
                                }
                            ]
                        },
                        "manifestation": [
                            {
                                "coding": [
                                    {
                                        "system": "http://snomed.info/sct",
                                        "code": "39579001",
                                        "display": "Anaphylactic reaction"
                                    }
                                ]
                            }
                        ],
                        "exposureRoute": {
                            "coding": [
                                {
                                    "system": "http://snomed.info/sct",
                                    "code": "46713006",
                                    "display": "Nasal route"
                                }
                            ]
                        },
                        "severity": "severe"
                    }
                ]
            }
        }
    ]
}
```
</details>

<details>
<summary><b>MODS Referral Request Response Message Bundle (FHIR)</b></summary>

```json
{
  "resourceType": "Bundle",
  "type": "message",
  "id": "b7a1f6c2-3a9d-4f57-8c9a-2c7d1e5e4f11",
  "timestamp": "2026-06-16T09:00:00+01:00",
  "entry": [
    {
      "fullUrl": "urn:uuid:9d2c4b84-6e35-4b52-9c6e-1d3a2f7c8b22",
      "resource": {
        "resourceType": "MessageHeader",
        "id": "9d2c4b84-6e35-4b52-9c6e-1d3a2f7c8b22",
        "eventCoding": {
          "system": "https://example.org/fhir/message-events",
          "code": "urgent-care-home-hospital-referral"
        },
        "response": {
          "identifier": "urn:uuid:b9c6e636-04ad-43cf-822e-7efed3f342b4",
          "code": "ok"
        },
        "source": {
          "name": "St. Mungo's NHS Foundation Trust",
          "endpoint": "https://DATA_PROVIDERS_FHIR_ENDPOINT_URL/fhir/r4/$process-message"
        }
      }
    }
  ]
}
```
</details>

## Step 3: Placing a Subscription (Referrer)

> The primary focus of the hack day is validating the workflow. The minimum requirement is to demonstrate that requested, active subscription notifications are successfully published by a Data Provider and consumed by a Data Consumer. Subscription notifications can be manually triggered using an integration engine or similar service.

Your onboarded FHIR service will receive FHIR **Subscription** resources at `DATA_PROVIDERS_FHIR_ENDPOINT_URL/fhir/r4/Subscription` (either `POST` or `PUT`)

The way in which subscription resources are handled will vary depending on the recipient system. For this reason, implementation-specific code examples are not provided.

### Example FHIR Subscription Resources

> The following FHIR Subscription resources will be sent by the DSCR system following successful submission of a referral request. Criteria (nhs number, identifiers) are expressed based on the Referral Request example above.

<details>
<summary><b>ServiceProvision Subscription (FHIR)</b></summary>

```json
{
    "id":"3c351cd2-b727-4b98-bbab-88e7e9db5346",
    "resourceType":"Subscription",
    "status": "requested",
    "reason": "To receive status updates/change updates to the Patient's ServiceRequest (Referral)",
    "criteria": "ServiceRequest?identifier=https://metadata.phase2.scip.synanetics.cloud/referral-tracking/requestor-tracking-id|REF-01&patient.identifier=https://fhir.nhs.uk/Id/nhs-number|9658218873",
    "channel": {
        "type": "rest-hook",
        "endpoint": "PLATFORM_FHIR_ENDPOINT_URL/fhir/notify/subscription/onPublished",
        "payload": "application/fhir+json"
    }
}
```

</details>

<details>
<summary><b>Encounter Subscription (FHIR)</b></summary>

```json
{
    "id":"2c2327ce-0e33-432f-b957-52a5bb8e37c2",
    "resourceType":"Subscription",
    "status": "requested",
    "reason": "To receive status updates/change updates to the Patient's Encounter(s) that are based on the referral",
    "criteria": "Encounter?based-on.identifier=https://metadata.phase2.scip.synanetics.cloud/referral-tracking/requestor-tracking-id|REF-01&patient.identifier=https://fhir.nhs.uk/Id/nhs-number|9658218873",
    "channel": {
        "type": "rest-hook",
        "endpoint": "PLATFORM_FHIR_ENDPOINT_URL/fhir/notify/subscription/onPublished",
        "payload": "application/fhir+json"
    }
}
```

</details>

## Step 4: Sending a Subscription Notification (Referral Recipient)

> The primary focus of the hack day is validating the workflow. The minimum requirement is to demonstrate that requested, active subscription notifications are successfully published by a Data Provider and consumed by a Data Consumer. Subscription notifications can be manually triggered using an integration engine or similar service.

Your onboarded FHIR service will receive FHIR **Subscription** [resources](#step-3-placing-a-subscription-referrer) and is expected to send notifications via a `HTTP PUT` back to the HTTPs endpoint defined in the `channel.endpoint` property (a `rest-hook`). 

The way in which subscription notifications are published will vary depending on the recipient system. For this reason, implementation-specific code examples are not provided.

<details>
<summary><b>Sending a Service Request Update</b></summary>

|HTTP Method|Endpoint|
|-----------|--------|
|`PUT`|`PLATFORM_FHIR_ENDPOINT_URL/fhir/notify/subscription/onPublished/ServiceRequest/1e8d86bc-1fe8-44f9-9c6b-e43a3038736b`|

The `ServiceRequest` id path parameter is based on the [ServiceRequest subscription example](#example-fhir-subscription-resources) and will always need to [acquire an access token](#step-2-obtain-an-access-token) to send Subscription notifications.

```json
{
    "id": "1e8d86bc-1fe8-44f9-9c6b-e43a3038736b",
    "resourceType": "ServiceRequest",
    "meta": {
        "tag": [
            {
                "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-FhirStructureMapCatalog-1",
                "code": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureMap/ServiceRequest-Referral"
            }
        ],
        "profile": [
            "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/MODS-ServiceRequest"
        ]
    },
    "extension": [
        {
            "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ReferralResponseTo",
            "valueReference": {
                "reference": "Practitioner/b7c9b3fa-0b7e-49ab-9c3d-7d4ea5db8a21",
                "display": "Sophie Patel"
            }
        },
        {
            "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ParticipantCareActor",
            "extension": [
                {
                    "url": "participantRole",
                    "valueCode": "performer"
                },
                {
                    "url": "participantReference",
                    "valueReference": {
                        "reference": "Practitioner/800b48d8-5cd0-4f29-beaa-d34302efd8b5",
                        "display": "Emma Wright"
                    }
                }
            ]
        },
        {
            "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ParticipantCareActor",
            "extension": [
                {
                    "url": "participantRole",
                    "valueCode": "performer"
                },
                {
                    "url": "participantReference",
                    "valueReference": {
                        "reference": "Practitioner/3f6c2e15-9c4b-45ee-9b57-1d9b2dff6a18",
                        "display": "Daniel Morgan"
                    }
                }
            ]
        },
        {
            "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ReferralMedium",
            "valueCoding": {
                "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ReferralMedium-1",
                "code": "ELECTRONIC",
                "display": "electronic data"
            }
        },
        {
            "url": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/Extension-MODS-ReferralType",
            "valueCoding": {
                "system": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ReferralType-1",
                "code": "urgent-care-home-hospital",
                "display": "Urgent care home to hospital"
            }
        }
    ],
    "identifier": [
        {
            "system": "https://metadata.phase2.scip.synanetics.cloud/referral-tracking/referral-request-id",
            "value": "e7714ad6-fa42-477e-91da-ac79d04fadfc"
        },
        {
            "system": "https://metadata.phase2.scip.synanetics.cloud/referral-tracking/requestor-tracking-id",
            "value": "REF-01"
        }
    ],
    "priority": "urgent",
    "status": "active",
    "intent": "plan",
    "authoredOn": "2025-05-04T08:45:00+01:00",
    "subject": {
        "reference": "Patient/e59d5365-eecc-43a7-927e-cbc2abb2cd84",
        "display": "Mike Meakin"
    },
    "requestor": [
        {
            "reference": "Practitioner/3f6c2e15-9c4b-45ee-9b57-1d9b2dff6a18",
            "display": "Daniel Morgan"
        }
    ],
    "reasonCode": [
        {
            "system": "http://snomed.info/sct",
            "code": "781091000000100",
            "display": "Worsening balance"
        }
    ],
    "performer": [
        {
            "reference": "HealthcareService/8f55f918-df48-4087-8743-2ee0e868d60c",
            "display": "Frailty Service at St. Mungo's NHS Foundation Trust"
        }
    ],
    "note": [
        {
            "text": "Over the past week, we have observed a noticeable worsening in Mike’s balance following their recent hip replacement. They appear less steady on their feet when mobilising, even with their usual walking aid, and require increased support from staff to prevent the risk of falls.\r\nThis change represents a decline from their previous baseline, where they were able to mobilise with minimal assistance."
        },
        {
            "text": "Mike has experienced a recent decline in mobility and balance following their hip replacement, with increased unsteadiness and risk of falls despite usual support. Given this change from baseline and their overall frailty, they meet criteria for referral to the community frailty pathway for multidisciplinary assessment.\r\nWe are seeking input to review their mobility, strength, and care needs to prevent further deterioration and reduce the risk of hospital admission."
        }
    ]
}
```
</details>

<details>
<summary><b>Sending an Encounter Update</b></summary>

|HTTP Method|Endpoint|
|-----------|--------|
|`PUT`|`PLATFORM_FHIR_ENDPOINT_URL/fhir/notify/subscription/onPublished/Encounter/2787c23f-665f-4712-ad7e-49daf8ec3fbf`|


```json
{
    "id": "2787c23f-665f-4712-ad7e-49daf8ec3fbf",
    "resourceType": "Encounter",
    "status": "in-progress",
    "class": {
        "system":"http://terminology.hl7.org/CodeSystem/v3-ActCode",
        "code": "IMP",
        "display": "inpatient encounter"
    },
    "subject": {
        "reference": "Patient/e59d5365-eecc-43a7-927e-cbc2abb2cd84",
        "display": "Mike Meakin"
    },
    "basedOn": [
        {
            "reference": "ServiceRequest/1e8d86bc-1fe8-44f9-9c6b-e43a3038736b",
            "display": "Urgent Care Home to Hospital Referral - 2025-05-04T08:45:00+01:00"
        }
    ],
    "period": {
        "start": "2025-05-04T08:45:00+01:00"
    },
    "location": [
        {
            "location": { 
                "reference": "Location/99e8ba54-5547-454e-86da-f6d73aae9fac",
                "display": "Ward 9"
            },
            "status": "active"
        }
    ]
}
```
</details>

## Troubleshooting 
The following sections outline common issues encountered when sending and receiving referral messages.

### Mutual TLS Issues

Common symptoms:

*   TLS handshake failures
*   Requests rejected before reaching application logic

Checks to perform:

*   Client certificate and private key are correctly configured
*   Issuer CA certificate is trusted
*   Certificates are valid and unexpired

📖 See:

*   [[Authentication – Configuring Mutual TLS]]

### Token Errors

Common symptoms:

*   Failed token requests
*   `401` or `403` responses when submitting data

Checks to perform:

*   Mutual TLS is functioning before requesting a token
*   Client credentials are correct
*   Roles and reasons for access are supported
*   Token has not expired

📖 See:

*   [[Authentication – Getting a JSON Web Token]]

### Platform API Errors

Common symptoms:

*   Validation errors
*   `4xx` or `5xx` responses from the platform

Checks to perform:

*   MODS payload conforms to expected structure
*   Required identifiers are present
*   The target Subject of Care exists

Inspect error responses (for example FHIR `OperationOutcome`) for details.

### Transformation Errors

Common symptoms:

*   Mapping failures
*   Missing or unexpected fields in the response

Checks to perform:

*   Input MODS payload matches current specification
*   Adapter configuration is up to date
*   Transformation logic aligns with supported MODS profiles

## Support

If issues cannot be resolved using the guidance above, request support by contacting:

> **<scip@synanetics.com>**

When raising an issue, include:

*   A description of the problem
*   The stage at which the error occurs
*   Relevant error messages or logs
*   Confirmation that onboarding and mTLS are complete

## Notes for Hackdays and Connectathons

This example is intended to support **learning and experimentation** during hackdays and connectathons.

Teams are encouraged to:

*   Adapt this flow to suit their own system architecture
*   Be explicit about assumptions and limitations
*   Capture learnings and issues for follow‑up
