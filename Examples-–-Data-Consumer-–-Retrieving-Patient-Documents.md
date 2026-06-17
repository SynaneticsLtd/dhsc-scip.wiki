## Overview

This page provides an illustrative example of how a consuming application can retrieve document metadata and associated content via the Social Care Interoperability Platform (SCIP).

The example demonstrates the shape of an **end‑to‑end interaction**, from authentication through to application‑level processing. It does not mandate a specific architecture, programming language, or user interface, and alternative approaches are equally valid.

Document retrieval within SCIP follows a federated model. Document metadata (**DocumentReference** resources) and associated content (**Binary** resources) are retrieved by making requests to the SCIP platform APIs, which broker and federate queries to onboarded Data Providers. This enables documents—such as Hospital Passports or other records—to be accessed without being centrally stored on the platform.

The central SCIP platform exposes **FHIR R4 endpoints** for DocumentReference queries. However, individual Data Providers may also expose **FHIR STU3 endpoints**, which can be queried directly where appropriate, providing additional flexibility in integration approaches.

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

Before attempting this example, ensure you are familiar with the platform authentication and onboarding processes.

## Example Flow (High Level)

This example follows the sequence below:

1.  Confirm onboarding and connectivity
2.  Obtain an access token
3.  Execute a Platform FHIR API request (FHIR R4 DocumentReference)
4.  Execute a FHIR API request directly against the Data Provider (FHIR STU3 DocumentReference)
5.  Execute a request to fetch the document content.

Each step is outlined in more detail in the sections that follow.

### Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Client as Consuming Application
    participant IAM as SCIP Token Endpoint (IAM)
    participant SCIP as SCIP (Social Care Interoperability Platform)
    participant Provider as Data Provider FHIR API

    Note over Client,IAM: Step 2: Obtain access token over mTLS
    Client->>IAM: POST token request (mTLS + client credentials + signed assertion)
    IAM-->>Client: 200 OK + access_token (JWT)

    alt Step 3: Platform FHIR API request (FHIR R4 DocumentReference)
        Client->>SCIP: GET /fhir/r4/DocumentReference (mTLS + Authorization: Bearer access_token)
        SCIP-->>Client: FHIR R4 DocumentReference response
    else Step 4: Direct Data Provider FHIR API request (FHIR STU3 DocumentReference)
        Client->>Provider: GET /fhir/STU3/DocumentReference (mTLS + Authorization: Bearer access_token)
        Provider-->>Client: FHIR STU3 DocumentReference response
    end

    Note over Client,SCIP: Step 5: Fetch document content via platform (Binary)
    alt Retrieve the Binary Resource (FHIR JSON)
        Client->>SCIP: GET /fhir/r4/Binary/{id} (mTLS + Authorization: Bearer access_token + Content-Type: application/fhir+json)
        SCIP-->>Client: FHIR Binary resource response
    else Retrieve the binary/file itself
        Client->>SCIP: GET /fhir/r4/Binary/{id} (mTLS + Authorization: Bearer access_token)
        SCIP-->>Client: Raw binary/file response
    end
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
  pat: { // required for patient context
    nhs: string;
    fam: string;
    giv: string;
    dob: string; // YYYY-MM-DD
  }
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
    rsn: '1.1', // a valid reason for access code (patient context)
    usr: {
        rol: '1',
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
    pat: {
        fam: "Jinen",
        giv: "Amberley",
        nhs: "9449304920",
        dob: "1944-06-28"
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
    new("rsn", "1.1"),
    new("usr", "{\"rol\":\"1\",\"fam\":\"USER_FAMILY_NAME\",\"giv\":\"USER_GIVEN_NAME\",\"org\":\"ODS_CODE\",\"ids\":[{\"sys\":\"LCL:ODS_CODE\",\"idc\":\"USER_ID\"}]}"),
    new("pat", "{\"fam\":\"Jinen\",\"giv\":\"Amberley\",\"nhs\":\"9449304920\",\"dob\":\"1944-06-28\"}")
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
    "rsn": "1.1",
    "usr": {
        "rol": "1",
        "fam": "USER_FAMILY_NAME",
        "giv": "USER_GIVEN_NAME",
        "org": "ODS_CODE",
        "ids": [{"sys": "LCL:ODS_CODE", "idc": "USER_ID"}],
    },
    "pat": {
        "fam": "Jinen",
        "giv": "Amberley",
        "nhs": "9449304920",
        "dob": "1944-06-28",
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
        "rsn":   "1.1",
        "usr": map[string]any{
            "rol": "1",
            "fam": "USER_FAMILY_NAME",
            "giv": "USER_GIVEN_NAME",
            "org": "ODS_CODE",
            "ids": []map[string]string{{
                "sys": "LCL:ODS_CODE",
                "idc": "USER_ID",
            }},
        },
        "pat": map[string]string{
            "fam": "Jinen",
            "giv": "Amberley",
            "nhs": "9449304920",
            "dob": "1944-06-28",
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

### Step 3: Execute the Platform FHIR API Request (R4)

With a valid access token, the application can call the platform’s FHIR API to retrieve the relevant **DocumentReference** data.

Typical characteristics of this step include:

*   HTTPS request secured with Mutual TLS
*   `Authorization: Bearer <token>` header
*   FHIR‑compliant request parameters

The platform returns a FHIR response containing the relevant DocumentReference resources.

#### Code Examples

<details>
<summary><b>Typescript/Node</b></summary>

```typescript

import { Agent } from 'undici';

// TARGET_NHS_NUMBER === pat.nhs (in token claim)

const url = `https://PLATFORM_FHIR_ENDPOINT_URL/fhir/r4/DocumentReference?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|${TARGET_NHS_NUMBER}`;

const getFhirDocumentReferenceResponse = await fetch(url, {
    method: 'GET',
    headers: {
        Authorization: 'Bearer ACCESS_TOKEN', // token from previous step
        Accept: 'application/fhir+json'
        // 'allow-invalid-resources': 'true' 💡 sometimes it is helpful to use this custom http header in non-production environments, especially if you get FHIR responses that suggest data could not be served from a data provider because it is invalid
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

if (!getFhirDocumentReferenceResponse.ok) {
    throw new Error(`Request to ${url} returned an error`);
}

const fhirDocumentReferences = await getFhirDocumentReferenceResponse.json();
```
</details>

<details>
<summary><b>C# (.NET)</b></summary>

```csharp
using System.Net.Http.Headers;
using System.Security.Cryptography.X509Certificates;

var url = $"https://PLATFORM_FHIR_ENDPOINT_URL/fhir/r4/DocumentReference?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|{TARGET_NHS_NUMBER}";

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
using var request = new HttpRequestMessage(HttpMethod.Get, url);
request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", "ACCESS_TOKEN");
request.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/fhir+json"));
// request.Headers.TryAddWithoutValidation("allow-invalid-resources", "true"); // 💡 sometimes it is helpful to use this custom http header in non-production environments, especially if you get FHIR responses that suggest data could not be served from a data provider because it is invalid

using var response = await httpClient.SendAsync(request);
response.EnsureSuccessStatusCode();
var fhirDocumentReferences = await response.Content.ReadAsStringAsync();
```

</details>

<details>
<summary><b>Python</b></summary>

```python
import ssl
import httpx

url = f"https://PLATFORM_FHIR_ENDPOINT_URL/fhir/r4/DocumentReference?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|{TARGET_NHS_NUMBER}"

ssl_context = ssl.create_default_context(cadata="ISSUER_CA_PEM")
ssl_context.load_cert_chain(
    certfile="CLIENT_CERT_PEM_PATH",
    keyfile="CLIENT_KEY_PEM_PATH",
    password="CLIENT_KEY_PASSPHRASE",
)

with httpx.Client(verify=ssl_context) as client:
    get_fhir_document_reference_response = client.get(
        url,
        headers={
            "Authorization": "Bearer ACCESS_TOKEN",
            "Accept": "application/fhir+json",
            # "allow-invalid-resources": "true",  # 💡 sometimes it is helpful to use this custom http header in non-production environments, especially if you get FHIR responses that suggest data could not be served from a data provider because it is invalid
        },
    )
    get_fhir_document_reference_response.raise_for_status()
    fhir_document_references = get_fhir_document_reference_response.json()
```

</details>

<details>
<summary><b>Go</b></summary>

```go
package main

import (
    "crypto/tls"
    "crypto/x509"
    "encoding/json"
    "fmt"
    "net/http"
)

func main() {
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

    url := "https://PLATFORM_FHIR_ENDPOINT_URL/fhir/r4/DocumentReference?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|TARGET_NHS_NUMBER"
    
    req, err := http.NewRequest(http.MethodGet, url, nil)
    if err != nil {
        panic(err)
    }

    req.Header.Set("Authorization", "Bearer ACCESS_TOKEN")
    req.Header.Set("Accept", "application/fhir+json")
    // req.Header.Set("allow-invalid-resources", "true") // 💡 sometimes it is helpful to use this custom http header in non-production environments, especially if you get FHIR responses that suggest data could not be served from a data provider because it is invalid

    resp, err := client.Do(req)
    if err != nil {
        panic(err)
    }
    defer resp.Body.Close()

    if resp.StatusCode < 200 || resp.StatusCode >= 300 {
        panic(fmt.Sprintf("request failed: %s", resp.Status))
    }

    var fhirDocumentReferences map[string]any
    if err := json.NewDecoder(resp.Body).Decode(&fhirDocumentReferences); err != nil {
        panic(err)
    }
}
```

</details>

### Step 3 (alternative): Execute the FHIR API Request directly (STU3)

> This step is useful if the consuming system does not support R4

The only difference between this and [R4](#step-3-execute-the-platform-fhir-api-request-r4) is to use the following endpoint:

`https://DATA_PROVIDERS_FHIR_ENDPOINT_URL/fhir/stu3/DocumentReference`

### Step 4: Retrieve the Document/File Content (Binary)

**Note**: The steps to [obtain an access token](#step-2-obtain-an-access-token) are omitted for brevity.

Use the Binary endpoint on SCIP to retrieve content using one of the following patterns:

1.  **Retrieve the Binary resource (FHIR JSON metadata wrapper)**
    *   Endpoint: `GET PLATFORM_DOCUMENT_ENDPOINT_URL/{id}`
    *   Headers:
        *   `Authorization: Bearer <token>`
        *   `Content-Type: application/fhir+json`
    *   Returns a FHIR `Binary` resource representation.

2.  **Retrieve the raw binary/file content**
    *   Endpoint: `GET PLATFORM_DOCUMENT_ENDPOINT_URL/{id}`
    *   Headers:
        *   `Authorization: Bearer <token>`
    *   Do **not** set a `Content-Type` request header.
    *   Returns the document/file bytes.

#### Example Responses

<details>
<summary><b>FHIR R4 DocumentReference</b></summary>

```json
{
  "resourceType": "DocumentReference",
  "id": "a7ef9f1a-d2ac-4704-bb40-32880a021341",
  "status": "current",
  "docStatus": "final",
  "type": {
    "coding": [
      {
        "system": "http://snomed.info/sct",
        "code": "2181441000000107",
        "display": "Personalised Care and Support Plan"
      }
    ]
  },
  "subject": {
    "reference": "Patient/7a588a5a-7be6-413f-a461-42bf5865e4c5",
    "display": "Mr Fred BLOGGS"
  },
  "indexed": "2022-01-09T00:00:00Z",
  "author": [
    {
      "reference": "Practitioner/34fdddea-843b-4855-bae8-499fc5dd61e2",
      "display": "Dr Jane BLOGGS"
    }
  ],
  "content": [
    {
      "attachment": {
        "contentType": "application/pdf",
        "url": "PLATFORM_DOCUMENT_ENDPOINT_URL/21f51e78-a46d-402c-aa22-dd43e0fec530"
      }
    }
  ]
}
```
</details>

<details>
<summary><b>FHIR STU3 DocumentReference</b></summary>

```json
{
  "resourceType": "DocumentReference",
  "id": "a7ef9f1a-d2ac-4704-bb40-32880a021341",
  "status": "current",
  "docStatus": "final",
  "type": {
    "coding": [
      {
        "system": "http://snomed.info/sct",
        "code": "2181441000000107",
        "display": "Personalised Care and Support Plan"
      }
    ]
  },
  "subject": {
    "reference": "Patient/7a588a5a-7be6-413f-a461-42bf5865e4c5",
    "display": "Mr Fred BLOGGS"
  },
  "indexed": "2022-01-09T00:00:00Z",
  "author": [
    {
      "reference": "Practitioner/34fdddea-843b-4855-bae8-499fc5dd61e2",
      "display": "Dr Jane BLOGGS"
    }
  ],
  "content": [
    {
      "attachment": {
        "contentType": "text/html",
        "url": "PLATFORM_DOCUMENT_ENDPOINT_URL/21f51e78-a46d-402c-aa22-dd43e0fec530"
      }
    }
  ]
}
```

</details>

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
