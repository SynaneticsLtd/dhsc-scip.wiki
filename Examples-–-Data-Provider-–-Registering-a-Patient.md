## Overview

FHIR-native data providers can register patients (or patient contacts) with SCIP to make their data discoverable and linkable across the platform. Patient registration ensures that data providers only publish records for individuals with a verified NHS number, enabling accurate identity matching and interoperability.

> This interaction underpins the MODS Adapter implementation, which abstracts FHIR complexity from DSCR systems and enables patient registration using MODS Subject of Care entities. [MODS Adapter - Register a Patient](Examples-–-MODS-Adapter-–-Registering-a-Patient)

> This interaction happens automatically for participants using [Interweave Connect](https://github.com/yorkshire-and-humber-care-record/fhir-appliance)

Registration is required for any patient for whom the provider holds publishable data and a successfully traced NHS number.

SCIP supports registration via a RESTful FHIR API, enabling real-time submission of individual Patient resources.

All registration methods require compliance with the [SCIP FHIR Patient Profile](https://ig.phase2.scip.synanetics.cloud/StructureDefinition-MODS-Patient.html), ensuring consistency, data quality, and alignment with SCIP FHIR standards.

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

This example follows the sequence below:

1.  Confirm onboarding and connectivity
2.  Obtain an access token
3.  Prepare a [MODS FHIR Patient Resource](https://ig.phase2.scip.synanetics.cloud/StructureDefinition-MODS-Patient.html)
4.  Submit the payload via the platform API
5.  Process the authoritative response (optional)

### Sequence - Register a Patient

```mermaid
sequenceDiagram
    autonumber
    actor U as Calling Client/Application
    participant IAM as SCIP Token Endpoint (IAM)
    participant SCIP as SCIP Patient Registration API

    Note over U,IAM: 1) Obtain access token (mTLS)
    U->>IAM: POST token request (mTLS + client credentials + signed assertion)
    IAM-->>U: 200 OK + access_token (JWT)

    Note over U,SCIP: 2) Submit registration request (mTLS)
    U->>SCIP: POST /pix/fhir/r4/Patient\nAuthorization: Bearer access_token

    SCIP-->>U: 201 Created or 200 OK + FHIR Linkage resource
    Note over U: Store Location for status checks
```

### Step 1: Confirm Onboarding and Connectivity

Before attempting to send a Register a Patient, ensure that:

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

### Step 3: Prepare the FHIR Patient resource

The FHIR Patient resource must comply with the [SCIP Patient Resource profile](https://ig.phase2.scip.synanetics.cloud/StructureDefinition-MODS-Patient.html), ensuring consistency, data quality, and alignment with SCIP FHIR standards.

This typically involves:

*   Extracting or assembling demographic information from the source system
*   Populating all mandatory fields
*   Including the NHS Number

The payload is constructed **before** any platform interaction and should be validated locally where possible.

### Step 4: Send the FHIR Patient Resource

The prepared Patient resource payload is submitted to SCIP using the `POST /pix/fhir/r4/Patient` API endpoint.

Key characteristics of this step include:

*   HTTPS request secured using mutual TLS
*   `Authorization: Bearer <token>` header
*   FHIR Patient in the request body

#### Code Examples

##### Example Patient Registration request

The following FHIR Patient is used throughout the following code examples. It is included once to save repetition and is referenced by the variable/constant FHIR_PATIENT

<details>
<summary><b>FHIR Patient (JSON)</b></summary>

```json
{
    "id": "4262416e-b333-4a7e-b3f2-5d5edd7e7fd5",
    "resourceType": "Patient",
    "meta": {
        "profile": [
            "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureDefinition/MODS-Patient"
        ]
    },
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
        }
    ],
    "birthDate": "1970-01-01",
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
    ]
}
```
</details>

<details>
<summary><b>Typescript/Node</b></summary>

```typescript
import { Agent } from 'undici';

const registerPatientRequest = JSON.parse(FHIR_PATIENT);

const url = `https://PLATFORM_FHIR_ENDPOINT_URL/pix/fhir/r4/Patient`

const postRegisterPatientResponse = await fetch(url, {
    method: 'PUT',
    headers: {
        Authorization: 'Bearer ACCESS_TOKEN', // token from previous step
        Accept: 'application/json',
        'Content-Type': 'application/json'
    },
    body: JSON.stringify(registerPatientRequest),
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

if (!postRegisterPatientResponse.ok) {
    throw new Error(`Request to ${url} returned an error`);
}

const linkage = await postRegisterPatientResponse.json();

```

</details>

<details>
<summary><b>C# (.NET)</b></summary>

```csharp
using System.Net.Http.Headers;
using System.Security.Cryptography.X509Certificates;
using System.Text;
using System.Text.Json;

var registerPatientRequest = JsonDocument.Parse(FHIR_PATIENT);
var url = $"https://PLATFORM_FHIR_ENDPOINT_URL/pix/fhir/r4/Patient";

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
request.Content = new StringContent(FHIR_PATIENT, Encoding.UTF8, "application/json");

using var putRegisterPatientResponse = await httpClient.SendAsync(request);
if (!putRegisterPatientResponse.IsSuccessStatusCode)
{
    throw new Exception($"Request to {url} returned an error");
}

var linkage = await putRegisterPatientResponse.Content.ReadAsStringAsync();
```

</details>

<details>
<summary><b>Python</b></summary>

```python
import json
import ssl
import httpx

register_patient_request_json = json.loads(FHIR_PATIENT)
url = f"https://PLATFORM_FHIR_ENDPOINT_URL/pix/fhir/r4/Patient"

ssl_context = ssl.create_default_context(cadata="ISSUER_CA_PEM")
ssl_context.load_cert_chain(
    certfile="CLIENT_CERT_PEM_PATH",
    keyfile="CLIENT_KEY_PEM_PATH",
    password="CLIENT_KEY_PASSPHRASE",
)

with httpx.Client(verify=ssl_context) as client:
    put_register_patient_response = client.put(
        url,
        headers={
            # Token from previous step.
            "Authorization": "Bearer ACCESS_TOKEN",
            "Accept": "application/json",
            "Content-Type": "application/json",
        },
        json=register_patient_request_json,
    )

    if not put_register_patient_response.is_success:
        raise RuntimeError(f"Request to {url} returned an error")

    linkage = put_register_patient_response.json()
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
    var registerPatientRequestJSON map[string]any
    if err := json.Unmarshal([]byte(FHIR_PATIENT), &registerPatientRequestJSON); err != nil {
        panic(err)
    }

    url := "https://PLATFORM_FHIR_ENDPOINT_URL/pix/fhir/r4/Patient"

    payload, err := json.Marshal(registerPatientRequestJSON)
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

    putRegisterPatientResponse, err := client.Do(req)
    if err != nil {
        panic(err)
    }
    defer putRegisterPatientResponse.Body.Close()

    if putRegisterPatientResponse.StatusCode < 200 || putRegisterPatientResponse.StatusCode >= 300 {
        panic(fmt.Sprintf("request to %s returned an error", url))
    }

    var linkage map[string]any
    if err := json.NewDecoder(putRegisterPatientResponse.Body).Decode(&linkage); err != nil {
        panic(err)
    }
}
```

</details>

### Step 5: Process the Response (optional)

On successful completion, a FHIR [Linkage](https://hl7.org/fhir/R4/linkage.html) resource is returned in the response body (HTTP Status Code will be either `200 OK` or `201 Created`).

`Linkage` resources are administrative artifacts within the SCIP FHIR store that define the relationship between a regional master patient record and its corresponding source patient records maintained by local data providers. They do not contain clinical data, but act purely as a means of linking records for the same individual across organisations.

> SCIP does not store patient demographic data from local data providers. Linkage resources are used purely to associate the regional (master) patient record with corresponding source patient records.

The consuming application may:

*   Log the result for audit purposes
*   Store returned identifiers or metadata
*   Continue with subsequent workflows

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
