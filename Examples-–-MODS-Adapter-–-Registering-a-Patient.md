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

### Sequence - Registering a Subject of Care

```mermaid
sequenceDiagram
    autonumber
    actor U as Calling Client/Application
    participant IAM as SCIP Token Endpoint (IAM)
    participant MODS as MODS Adapter Registration API

    Note over U,IAM: 1) Obtain access token (mTLS)
    U->>IAM: POST token request (mTLS + client credentials + signed assertion)
    IAM-->>U: 200 OK + access_token (JWT)

    Note over U,MODS: 2) Submit registration request (mTLS)
    alt Canonical endpoint
        U->>MODS: POST /care-actors/subjects-of-care/{subjectOfCareId}/registration\nAuthorization: Bearer access_token
    else Alias endpoint
        U->>MODS: POST /care-actors/subjects-of-care/register\n(subjectOfCareId in body)\nAuthorization: Bearer access_token
    end

    MODS-->>U: 202 Accepted + registration object\nLocation: /care-actors/subjects-of-care/{subjectOfCareId}/registration
    Note over U: Store Location for status checks
```

### Sequence - Getting a Subject of Care registration status

```mermaid
sequenceDiagram
    autonumber
    actor U as Calling Client/Application
    participant IAM as SCIP Token Endpoint (IAM)
    participant MODS as MODS Adapter Registration API

    Note over U,IAM: 1) Obtain access token (mTLS)
    U->>IAM: POST token request (mTLS + client credentials + signed assertion)
    IAM-->>U: 200 OK + access_token (JWT)

    Note over U,MODS: 2) Retrieve registration status (mTLS)
    U->>MODS: GET {Location from registration response}\nAuthorization: Bearer access_token
    MODS-->>U: 200 OK + registration status object\n(status: accepted|processing|success|fail|error)

    Note over U: 3) Interpret status and return result to caller/UI
    U-->>U: Return current registration result
```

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
    rsn: '1.1', // a valid reason for access code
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
    new("usr", "{\"rol\":\"1\",\"fam\":\"USER_FAMILY_NAME\",\"giv\":\"USER_GIVEN_NAME\",\"org\":\"ODS_CODE\",\"ids\":[{\"sys\":\"LCL:ODS_CODE\",\"idc\":\"USER_ID\"}]}")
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

### Step 3: Execute the MODS Adapter Registration Request

With a valid access token, the application can invoke the **MODS Adapter registration endpoint** to submit a registration request for a Subject of Care.

This request typically:

*   Uses Mutual TLS at the transport layer
*   Supplies the access token in the `Authorization` header
*   Uses a singular Subject of Care registration endpoint
*   Includes the Subject of Care demographic details required for registration

The adapter accepts the request for asynchronous processing and returns `202 Accepted` with a registration object payload.

💡**Note:**  
The `POST` response indicates that the registration request has been accepted. Callers may use the singular registration read endpoint in Step 5 to check current status.

#### Code Examples

The primary (canonical) endpoint for registering a Subject of Care is: `POST /care-actors/subjects-of-care/{subjectOfCareId}/registration`. In this form, the `subjectOfCareId` is supplied as a path parameter.

An alternative alias endpoint is also available: (`POST /care-actors/subjects-of-care/register`). When using the alias endpoint, the only API‑facing difference is that `subjectOfCareId` is provided in the request body rather than in the URL. All other request and response semantics are identical.

Both endpoints return the same response payloads and can be used interchangeably depending on what best fits the calling application’s design.

<details>
<summary><b>Typescript/Node - Canonical</b></summary>

```typescript
import { Agent } from 'undici';

const subjectOfCareId = '6df5b694-b871-427c-86f8-b09ba54f9770'; // see https://bit.ly/mods-api -> Schemas -> Id
const url = `https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/care-actors/subjects-of-care/${subjectOfCareId}/registration`;

const registerRequestBody = {
    subjectOfCareId: "7250cf6a-b028-4eee-8c10-402f13a6e4c6",
    name: {
        given: "MIKE",
        family: "MEAKIN"
    },
    sex: {
        code: "1",
        display: "Male"
    },
    maritalStatus: {
        system: "https://data.digitisingsocialcare.co.uk/mods/v1/person-marital-status",
        code: "9",
        display: "Not known"
    },
    ethnicity: {
        system: "https://data.digitisingsocialcare.co.uk/mods/v1/person-ethnicity",
        code: "A",
        display: "White - British"
    },
    religion: {
        code: "N1",
        display: "PATIENT Religion Unknown",
        system: "https://data.digitisingsocialcare.co.uk/mods/v1/person-religion"
    },
    sexualOrientation: {
        code: "20430005",
        display: "Heterosexual",
        system: "https://data.digitisingsocialcare.co.uk/mods/v1/person-sexual-orientation"
    },
    dateOfBirth: "1970-01-01",
    homeAddress: {
        addressEntry1: "8 Box Road",
        addressEntry2: "London",
        postCode: "W3 7JF",
        country: {
            code: "GB",
            display: "United Kingdom of Great Britain and Northern Ireland"
        }
    },
    nhsNumber: {
        value: "9658218873",
        statusIndicator: {
            system: "https://fhir.hl7.org.uk/CodeSystem/UKCore-NHSNumberVerificationStatusEngland",
            code: "01",
            display: "Number present and verified"
        }
    },
    nationalInsuranceNumber: "AA998877BB",
    otherIdentifier: [
        {
            system: "https://example.org/Id/client-id",
            value: "00125791"
        }
    ]
};

const postRegisterResponse = await fetch(url, {
    method: 'POST',
    headers: {
        Authorization: 'Bearer ACCESS_TOKEN', // token from previous step
        Accept: 'application/json',
        'Content-Type': 'application/json'
    },
    body: JSON.stringify(registerRequestBody),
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

if (postRegisterResponse.status !== 202) {
    throw new Error(`Request to ${url} returned HTTP ${postRegisterResponse.status}`);
}

const acceptedRegistration = await postRegisterResponse.json();
const registrationStatusLocation = postRegisterResponse.headers.get('Location');

if (!registrationStatusLocation) {
    throw new Error('Registration accepted but no Location header was returned');
}

```
</details>

<details>
<summary><b>C# (.NET)</b></summary>

```csharp
using System.Net.Http.Headers;
using System.Security.Cryptography.X509Certificates;
using System.Text;
using System.Text.Json;

var subjectOfCareId = "6df5b694-b871-427c-86f8-b09ba54f9770";
var url = $"https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/care-actors/subjects-of-care/{subjectOfCareId}/registration";

var registerRequestBody = new
{
    subjectOfCareId = "6df5b694-b871-427c-86f8-b09ba54f9770",
    name = new { given = "MIKE", family = "MEAKIN" },
    sex = new { code = "1", display = "Male" },
    maritalStatus = new { system = "https://data.digitisingsocialcare.co.uk/mods/v1/person-marital-status", code = "9", display = "Not known" },
    ethnicity = new { system = "https://data.digitisingsocialcare.co.uk/mods/v1/person-ethnicity", code = "A", display = "White - British" },
    religion = new { code = "N1", display = "PATIENT Religion Unknown", system = "https://data.digitisingsocialcare.co.uk/mods/v1/person-religion" },
    sexualOrientation = new { code = "20430005", display = "Heterosexual", system = "https://data.digitisingsocialcare.co.uk/mods/v1/person-sexual-orientation" },
    dateOfBirth = "1970-01-01",
    homeAddress = new
    {
        addressEntry1 = "8 Box Road",
        addressEntry2 = "London",
        postCode = "W3 7JF",
        country = new { code = "GB", display = "United Kingdom of Great Britain and Northern Ireland" }
    },
    nhsNumber = new
    {
        value = "9658218873",
        statusIndicator = new { system = "https://fhir.hl7.org.uk/CodeSystem/UKCore-NHSNumberVerificationStatusEngland", code = "01", display = "Number present and verified" }
    },
    nationalInsuranceNumber = "AA998877BB",
    otherIdentifier = new[] { new { system = "https://example.org/Id/client-id", value = "00125791" } }
};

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
using var request = new HttpRequestMessage(HttpMethod.Post, url);
request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", "ACCESS_TOKEN");
request.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
request.Content = new StringContent(JsonSerializer.Serialize(registerRequestBody), Encoding.UTF8, "application/json");

using var postRegisterResponse = await httpClient.SendAsync(request);
if ((int)postRegisterResponse.StatusCode != 202)
{
    throw new Exception($"Request to {url} returned HTTP {(int)postRegisterResponse.StatusCode}");
}

var acceptedRegistration = await postRegisterResponse.Content.ReadAsStringAsync();
var registrationStatusLocation = postRegisterResponse.Headers.Location?.ToString();

if (string.IsNullOrWhiteSpace(registrationStatusLocation))
{
    throw new Exception("Registration accepted but no Location header was returned");
}
```

</details>

<details>
<summary><b>Python</b></summary>

```python
import ssl
import httpx

subject_of_care_id = "6df5b694-b871-427c-86f8-b09ba54f9770"
url = f"https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/care-actors/subjects-of-care/{subject_of_care_id}/registration"

register_request_body = {
    "subjectOfCareId": "6df5b694-b871-427c-86f8-b09ba54f9770",
    "name": {"given": "MIKE", "family": "MEAKIN"},
    "sex": {"code": "1", "display": "Male"},
    "maritalStatus": {"system": "https://data.digitisingsocialcare.co.uk/mods/v1/person-marital-status", "code": "9", "display": "Not known"},
    "ethnicity": {"system": "https://data.digitisingsocialcare.co.uk/mods/v1/person-ethnicity", "code": "A", "display": "White - British"},
    "religion": {"code": "N1", "display": "PATIENT Religion Unknown", "system": "https://data.digitisingsocialcare.co.uk/mods/v1/person-religion"},
    "sexualOrientation": {"code": "20430005", "display": "Heterosexual", "system": "https://data.digitisingsocialcare.co.uk/mods/v1/person-sexual-orientation"},
    "dateOfBirth": "1970-01-01",
    "homeAddress": {
        "addressEntry1": "8 Box Road",
        "addressEntry2": "London",
        "postCode": "W3 7JF",
        "country": {"code": "GB", "display": "United Kingdom of Great Britain and Northern Ireland"},
    },
    "nhsNumber": {
        "value": "9658218873",
        "statusIndicator": {"system": "https://fhir.hl7.org.uk/CodeSystem/UKCore-NHSNumberVerificationStatusEngland", "code": "01", "display": "Number present and verified"},
    },
    "nationalInsuranceNumber": "AA998877BB",
    "otherIdentifier": [
        {"system": "https://example.org/Id/client-id", "value": "00125791"}
    ],
}

ssl_context = ssl.create_default_context(cadata="ISSUER_CA_PEM")
ssl_context.load_cert_chain(
    certfile="CLIENT_CERT_PEM_PATH",
    keyfile="CLIENT_KEY_PEM_PATH",
    password="CLIENT_KEY_PASSPHRASE",
)

with httpx.Client(verify=ssl_context) as client:
    post_register_response = client.post(
        url,
        headers={
            "Authorization": "Bearer ACCESS_TOKEN",
            "Accept": "application/json",
            "Content-Type": "application/json",
        },
        json=register_request_body,
    )

    if post_register_response.status_code != 202:
        raise RuntimeError(f"Request to {url} returned HTTP {post_register_response.status_code}")

    accepted_registration = post_register_response.json()
    registration_status_location = post_register_response.headers.get("Location")

    if not registration_status_location:
        raise RuntimeError("Registration accepted but no Location header was returned")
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
    subjectOfCareID := "6df5b694-b871-427c-86f8-b09ba54f9770"
    url := fmt.Sprintf("https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/care-actors/subjects-of-care/%s/registration", subjectOfCareID)

    registerRequestBody := map[string]any{
        "subjectOfCareId": "6df5b694-b871-427c-86f8-b09ba54f9770",
        "name": map[string]string{"given": "MIKE", "family": "MEAKIN"},
        "sex": map[string]string{"code": "1", "display": "Male"},
        "maritalStatus": map[string]string{"system": "https://data.digitisingsocialcare.co.uk/mods/v1/person-marital-status", "code": "9", "display": "Not known"},
        "ethnicity": map[string]string{"system": "https://data.digitisingsocialcare.co.uk/mods/v1/person-ethnicity", "code": "A", "display": "White - British"},
        "religion": map[string]string{"code": "N1", "display": "PATIENT Religion Unknown", "system": "https://data.digitisingsocialcare.co.uk/mods/v1/person-religion"},
        "sexualOrientation": map[string]string{"code": "20430005", "display": "Heterosexual", "system": "https://data.digitisingsocialcare.co.uk/mods/v1/person-sexual-orientation"},
        "dateOfBirth": "1970-01-01",
        "homeAddress": map[string]any{
            "addressEntry1": "8 Box Road",
            "addressEntry2": "London",
            "postCode":     "W3 7JF",
            "country": map[string]string{"code": "GB", "display": "United Kingdom of Great Britain and Northern Ireland"},
        },
        "nhsNumber": map[string]any{
            "value": "9658218873",
            "statusIndicator": map[string]string{"system": "https://fhir.hl7.org.uk/CodeSystem/UKCore-NHSNumberVerificationStatusEngland", "code": "01", "display": "Number present and verified"},
        },
        "nationalInsuranceNumber": "AA998877BB",
        "otherIdentifier": []map[string]string{{"system": "https://example.org/Id/client-id", "value": "00125791"}},
    }

    payload, err := json.Marshal(registerRequestBody)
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

    req, err := http.NewRequest(http.MethodPost, url, bytes.NewReader(payload))
    if err != nil {
        panic(err)
    }

    req.Header.Set("Authorization", "Bearer ACCESS_TOKEN")
    req.Header.Set("Accept", "application/json")
    req.Header.Set("Content-Type", "application/json")

    postRegisterResponse, err := client.Do(req)
    if err != nil {
        panic(err)
    }
    defer postRegisterResponse.Body.Close()

    if postRegisterResponse.StatusCode != http.StatusAccepted {
        panic(fmt.Sprintf("request to %s returned HTTP %d", url, postRegisterResponse.StatusCode))
    }

    var acceptedRegistration map[string]any
    if err := json.NewDecoder(postRegisterResponse.Body).Decode(&acceptedRegistration); err != nil {
        panic(err)
    }

    registrationStatusLocation := postRegisterResponse.Header.Get("Location")
    if registrationStatusLocation == "" {
        panic("registration accepted but no Location header was returned")
    }
}
```

</details>

<details>
<summary><b>Typescript/Node (Alias)</b></summary>

```typescript
import { Agent } from 'undici';

const url = `https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/care-actors/subjects-of-care/register`;

const registerRequestBody = {
    subjectOfCareId: '6df5b694-b871-427c-86f8-b09ba54f9770',
    name: {
        given: 'MIKE',
        family: 'MEAKIN'
    },
    sex: {
        code: '1',
        display: 'Male'
    },
    maritalStatus: {
        system: 'https://data.digitisingsocialcare.co.uk/mods/v1/person-marital-status',
        code: '9',
        display: 'Not known'
    },
    ethnicity: {
        system: 'https://data.digitisingsocialcare.co.uk/mods/v1/person-ethnicity',
        code: 'A',
        display: 'White - British'
    },
    religion: {
        code: 'N1',
        display: 'PATIENT Religion Unknown',
        system: 'https://data.digitisingsocialcare.co.uk/mods/v1/person-religion'
    },
    sexualOrientation: {
        code: '20430005',
        display: 'Heterosexual',
        system: 'https://data.digitisingsocialcare.co.uk/mods/v1/person-sexual-orientation'
    },
    dateOfBirth: '1970-01-01',
    homeAddress: {
        addressEntry1: '8 Box Road',
        addressEntry2: 'London',
        postCode: 'W3 7JF',
        country: {
            code: 'GB',
            display: 'United Kingdom of Great Britain and Northern Ireland'
        }
    },
    nhsNumber: {
        value: '9658218873',
        statusIndicator: {
            system: 'https://fhir.hl7.org.uk/CodeSystem/UKCore-NHSNumberVerificationStatusEngland',
            code: '01',
            display: 'Number present and verified'
        }
    },
    nationalInsuranceNumber: 'AA998877BB',
    otherIdentifier: [
        {
            system: 'https://example.org/Id/client-id',
            value: '00125791'
        }
    ]
};

const postRegisterResponse = await fetch(url, {
    method: 'POST',
    headers: {
        Authorization: 'Bearer ACCESS_TOKEN', // token from previous step
        Accept: 'application/json',
        'Content-Type': 'application/json'
    },
    body: JSON.stringify(registerRequestBody),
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

if (postRegisterResponse.status !== 202) {
    throw new Error(`Request to ${url} returned HTTP ${postRegisterResponse.status}`);
}

const acceptedRegistration = await postRegisterResponse.json();
const registrationStatusLocation = postRegisterResponse.headers.get('Location');

if (!registrationStatusLocation) {
    throw new Error('Registration accepted but no Location header was returned');
}
```

</details>

### Step 4: Process the Registration Result in the Application

Registration is asynchronous, so callers should treat the `POST` response as an acknowledgement (`202 Accepted`) and use the registration read endpoint to check current status whenever needed.

At this stage, the consuming application might:

*   Show status in a user interface by calling `GET /care-actors/subjects-of-care/{subjectOfCareId}/registration`
*   Perform manual checks on demand (for example, from an admin screen)
*   Run automatic background checks until a terminal status is reached
*   Record identifiers, status changes, and reasons for audit/support workflows

#### Example Responses

The examples below show simplified registration status responses that may be returned from `GET /care-actors/subjects-of-care/{subjectOfCareId}/registration`.

<details>
<summary><b>Successful Registration</b></summary>

```json
{
    "subjectOfCareId": "6df5b694-b871-427c-86f8-b09ba54f9770",
    "status": "success",
    "updatedAt": "2026-04-22T10:17:12Z"
}
```

</details>

<details>
<summary><b>Registration Error</b></summary>

```json
{
    "subjectOfCareId": "6df5b694-b871-427c-86f8-b09ba54f9770",
    "status": "error",
    "reason": "Patient is already registered for this provider",
    "updatedAt": "2026-04-22T10:17:44Z"
}
```

</details>

<details>
<summary><b>Registration Fail</b></summary>

```json
{
    "subjectOfCareId": "6df5b694-b871-427c-86f8-b09ba54f9770",
    "status": "fail",
    "reason": "Subject of Care trace did not return a unique match",
    "updatedAt": "2026-04-22T10:18:12Z"
}
```

</details>

Applications should be prepared to handle each outcome appropriately and avoid assuming immediate completion.

### Step 5: Retrieve Registration Status (Optional)

Registration is **asynchronous** and subject to platform validation. Applications may therefore need to retrieve the **current registration status** for a Subject of Care.

This typically involves:

*   Reading the `Location` header returned from the `POST` response in Step 3
*   Calling that registration URL with `GET`
*   Interpreting the returned status and any associated metadata

Use this step to:

*   Confirm that linkage has been fully established
*   Detect failures or validation issues
*   Drive subsequent processing or user messaging

#### Code Examples

<details>
<summary><b>Typescript/Node</b></summary>

```typescript
import { Agent } from 'undici';

const registrationStatusUrl = 'REGISTRATION_STATUS_LOCATION_FROM_STEP_3';

const getRegistrationStatus = await fetch(registrationStatusUrl, {
    method: 'GET',
    headers: {
        Authorization: 'Bearer ACCESS_TOKEN', // token from previous step
        Accept: 'application/json',
        'Content-Type': 'application/json'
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

if (!getRegistrationStatus.ok) {
    throw new Error(`Request to ${registrationStatusUrl} returned an error`);
}

const registrationStatusResponse = await getRegistrationStatus.json();

```
</details>

<details>
<summary><b>C# (.NET)</b></summary>

```csharp
using System.Net.Http.Headers;
using System.Security.Cryptography.X509Certificates;

var registrationStatusUrl = "REGISTRATION_STATUS_LOCATION_FROM_STEP_3";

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
using var request = new HttpRequestMessage(HttpMethod.Get, registrationStatusUrl);
request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", "ACCESS_TOKEN");
request.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));

using var getRegistrationStatus = await httpClient.SendAsync(request);
if (!getRegistrationStatus.IsSuccessStatusCode)
{
    throw new Exception($"Request to {registrationStatusUrl} returned an error");
}

var registrationStatusResponse = await getRegistrationStatus.Content.ReadAsStringAsync();
```

</details>

<details>
<summary><b>Python</b></summary>

```python
import ssl
import httpx

registration_status_url = "REGISTRATION_STATUS_LOCATION_FROM_STEP_3"

ssl_context = ssl.create_default_context(cadata="ISSUER_CA_PEM")
ssl_context.load_cert_chain(
    certfile="CLIENT_CERT_PEM_PATH",
    keyfile="CLIENT_KEY_PEM_PATH",
    password="CLIENT_KEY_PASSPHRASE",
)

with httpx.Client(verify=ssl_context) as client:
    get_registration_status = client.get(
        registration_status_url,
        headers={
            "Authorization": "Bearer ACCESS_TOKEN",
            "Accept": "application/json",
            "Content-Type": "application/json",
        },
    )

    if not get_registration_status.is_success:
        raise RuntimeError(f"Request to {registration_status_url} returned an error")

    registration_status_response = get_registration_status.json()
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
    registrationStatusURL := "REGISTRATION_STATUS_LOCATION_FROM_STEP_3"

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

    req, err := http.NewRequest(http.MethodGet, registrationStatusURL, nil)
    if err != nil {
        panic(err)
    }

    req.Header.Set("Authorization", "Bearer ACCESS_TOKEN")
    req.Header.Set("Accept", "application/json")
    req.Header.Set("Content-Type", "application/json")

    getRegistrationStatus, err := client.Do(req)
    if err != nil {
        panic(err)
    }
    defer getRegistrationStatus.Body.Close()

    if getRegistrationStatus.StatusCode < 200 || getRegistrationStatus.StatusCode >= 300 {
        panic(fmt.Sprintf("request to %s returned an error", registrationStatusURL))
    }

    var registrationStatusResponse map[string]any
    if err := json.NewDecoder(getRegistrationStatus.Body).Decode(&registrationStatusResponse); err != nil {
        panic(err)
    }
}
```

</details>

#### Example Responses

<details>
<summary><b>Registration Failure/Error</b></summary>

```json
{
    "subjectOfCareId": "6df5b694-b871-427c-86f8-b09ba54f9770",
    "status": "error",
    "reason": "Patient is already registered for this provider",
    "updatedAt": "2026-04-22T10:17:44Z"
}

```

</details>

<details>
<summary><b>Successful Registration</b></summary>

```json
{
    "subjectOfCareId": "6df5b694-b871-427c-86f8-b09ba54f9770",
    "status": "success",
    "updatedAt": "2026-04-22T10:17:12Z"
}
```

</details>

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