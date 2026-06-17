## Overview

This page provides an illustrative example of how a system might **create or publish an “About Me” record** using the Social Care Interoperability Platform and a **MODS Adapter**.

The example demonstrates the **end‑to‑end flow** from preparing data within a source system, through authentication and submission to the platform, to confirmation of successful persistence. It is intended to show the *shape* of the interaction rather than a single mandated implementation.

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
3.  Prepare a MODS About Me payload
4.  Submit the payload via the platform API
5.  Process the authoritative response

Each step is described in more detail below.

### Sequence - Upsert a MODS About Me (store in FHIR Cache)

```mermaid
sequenceDiagram
    autonumber
    actor Client as Consuming Application
    participant IAM as SCIP Token Endpoint (IAM)
    participant MODS as MODS Adapter
    participant FHIR as FHIR Store Cache

    Note over Client,IAM: 1) Obtain access token over mTLS
    Client->>IAM: POST token request (mTLS + client credentials + signed assertion)
    IAM-->>Client: 200 OK + access_token (JWT)

    Note over Client,MODS: 2) Submit MODS About Me payload over mTLS
    Client->>MODS: PUT /assessment-and-planning/about-me/{id}\nAuthorization: Bearer access_token\nBody: MODS About Me JSON

    Note over MODS,FHIR: 3) Transform and persist
    MODS->>MODS: Transform MODS payload -> FHIR resource(s)
    MODS->>FHIR: Upsert FHIR resource(s) into FHIR store cache
    FHIR-->>MODS: Persisted FHIR resource(s) / operation result

    Note over MODS,Client: 4) Return authoritative MODS response
    MODS->>MODS: Map persisted FHIR resource(s) -> MODS response shape
    MODS-->>Client: 200 OK + MODS About Me response

    Note over Client: 5) Process response in application
    Client->>Client: Log/audit, store identifiers, continue workflow
```

## Step‑by‑Step Example

### Step 1: Confirm Onboarding and Connectivity

Before attempting to create an About Me record, ensure that:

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

### Step 3: Prepare the MODS About Me Payload

The About Me data must be prepared in a **MODS‑compliant structure**.

This typically involves:

*   Extracting or assembling person‑centred information from the source system
*   Populating all mandatory MODS fields
*   Including relevant identifiers to associate the record with an existing Subject of Care

The payload is constructed **before** any platform/MODS Adapter interaction and should be validated locally where possible.

*(Insert example MODS About Me payload here)*

### Step 4: Submit the About Me to the Platform

The prepared MODS About Me payload is submitted to the MODS Adapter using the appropriate API endpoint.

Key characteristics of this step include:

*   HTTPS request secured using mutual TLS
*   `Authorization: Bearer <token>` header
*   MODS payload in the request body
*   Use of a create or upsert operation, depending on context

The MODS Adapter:

*   Transforms the MODS payload into FHIR
*   Persists the data in the FHIR store
*   Produces an authoritative stored version of the record

#### Code Examples

##### Example MODS About Me (Request Body)

The following MODS About Me is used throughout the following code examples. It is included once to save repetition and is referenced by the variable/constant MODS_ABOUT_ME

```json
{
    "id": "50063347-8c0e-4997-a812-52f9d39f533b", // see https://bit.ly/mods-api -> Schemas -> Id
    "subjectOfCare": {
        "id": "5662b4ad-b076-4239-8767-5ad625c9151a",
        "type": "SubjectOfCare",
        "display": "Amberley Jinen"
    },
    "careWorker": {
        "id": "800b48d8-5cd0-4f29-beaa-d34302efd8b5",
        "type": "CareWorker",
        "display": "Emma Wright"
    },
    "date": "2025-05-04T08:45:00+01:00",
    "sections": [
        {
            "title": {
                "code": "people-who-are-important-to-me",
                "display": "People who are important to me"
            },
            "content": "My husband is the most important person in my life. We live together at home, and he has been my main source of emotional support, especially during recent changes to my health and following my hospital stay. Being close to him and knowing how he is doing helps me feel settled and reassured. I may speak about him often, particularly if I am feeling uncertain or tired.Family relationships are very important to me, and although not all relatives live nearby, staying connected to them matters a great deal. I value regular contact, whether through visits, phone calls, or messages passed on by staff. Knowing that people I care about are aware of how I am doing helps me feel supported and less anxious in unfamiliar environments.I appreciate staff taking the time to understand who is important to me and to involve them where appropriate, especially when decisions are being made or when I need reassurance."
        },
        {
            "title": {
                "code": "my-wellness",
                "display": "My wellness"
            },
            "content": "My wellbeing is closely linked to feeling safe, understood, and respected. After my recent hospital discharge, I may feel more tired than usual and need time to adjust to a new routine in a short-term residential setting. Familiar patterns, clear explanations, and a calm environment all help me feel more comfortable and supported.Emotionally, I feel most well when I am treated with kindness and patience. Changes, particularly when they happen quickly or without explanation, can be unsettling for me. Having time to process information and ask questions helps me feel more in control of my situation.Rest, good nutrition, and gentle encouragement to take part in daily activities all contribute positively to my sense of wellness. I value being supported at my own pace and in a way that recognises my individuality."
        },
        {
            "title": {
                "code": "supported-to-write-this-by",
                "display": "Supported to write this by"
            },
            "content": "This About Me record has been written with support from Emma Wright, a care worker involved in my assessment following my recent hospital discharge.While I may not have written every word myself, the content is intended to reflect what matters to me and how I wish to be understood by those supporting my care. I have been involved as much as possible, with information explained clearly so that I could confirm whether it felt accurate and appropriate.Where there are gaps or uncertainties, I welcome gentle conversations to help clarify my views and preferences. This record should be seen as something that can change and develop over time as people get to know me better."
        },
        {
            "title": {
                "code": "please-do-and-please-dont",
                "display": "Please do and please don't"
            },
            "content": "Please do speak to me respectfully and directly, even if others are present. I appreciate being included in conversations about my care and having things explained clearly, without rushing. Taking a calm and friendly approach helps me feel at ease.Please don’t assume that I have understood everything straight away. English is my second language, and while I manage well, I may need information repeated or explained in a different way. Avoid using unfamiliar terms without explanation, and please check that I am comfortable before moving on.Please do be patient if I need extra time to respond or make decisions. Please don’t make changes without letting me know, as unexpected changes can make me feel unsettled."
        },
        {
            "title": {
                "code": "how-i-communicate",
                "display": "How I communicate and how to communicate with me"
            },
            "content": "I communicate best through clear, simple spoken English, supported by a calm tone and unhurried pace. I may need time to process what is being said, particularly if the information is new or complex. It helps when staff check my understanding rather than assuming I have followed everything.I appreciate being given opportunities to ask questions and to express how I am feeling. Non-verbal communication, such as facial expressions and body language, is important to me, and I respond well to warmth and reassurance.If I seem quiet or unsure, it may be because I need encouragement or a different way of explaining things. Gentle prompts and reassurance can help me feel more confident in expressing myself"
        },
        {
            "title": {
                "code": "also-worth-knowing-about-me",
                "display": "Also worth knowing about me"
            },
            "content": "My background and life experiences are important to who I am. I identify as a Bangladeshi / British Asian woman, and while my religion is currently recorded as not known, this is something I may wish to discuss further as part of my care planning. Being asked respectfully about what matters to me culturally is important.Because of previous changes of address, some of my personal details have not always been recorded consistently across systems. This can be frustrating, and I appreciate staff taking care to check information with me rather than relying solely on records.I value dignity, privacy, and being treated as an individual rather than just a patient or resident."
        },
        {
            "title": {
                "code": "what-is-most-important-to-me",
                "display": "What is most important to me"
            },
            "content": "What matters most to me is feeling respected, safe, and listened to. I want to feel that my views and preferences are taken seriously and that I am involved in decisions about my care wherever possible.Maintaining a sense of independence is important to me, even when I need support. I appreciate encouragement to do things for myself, with help offered in a way that feels supportive rather than taking over.Staying connected to my husband and family, and knowing that my cultural background and personal values are acknowledged, are central to my sense of wellbeing."
        },
        {
            "title": {
                "code": "how-and-when-to-support-me",
                "display": "How and when to support me"
            },
            "content": "I benefit most from support that is calm, consistent, and clearly explained. When offering help, it is important to tell me what is going to happen and why, and to give me time to prepare. This is especially helpful during personal care, changes to routine, or when attending appointments.I may need additional reassurance in unfamiliar environments or when there are lots of people around. Support that is offered gently and respectfully helps me feel more confident and reduces anxiety. If I appear hesitant, encouragement and clear explanations can help me engage.My support needs may change depending on how tired or settled I feel. Paying attention to how I am responding and adapting support accordingly helps me feel understood and well cared for."
        }
    ]
}
```

<details>
<summary><b>Typescript/Node</b></summary>

```typescript
import { Agent } from 'undici';

const modsAboutMe = JSON.parse(MODS_ABOUT_ME);

const url = `https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/assessment-and-planning/about-me/${modsAboutMe.id}`; // the ID must match the payload ID

const putAboutMeResponse = await fetch(url, {
    method: 'PUT',
    headers: {
        Authorization: 'Bearer ACCESS_TOKEN', // token from previous step
        Accept: 'application/json',
        'Content-Type': 'application/json'
    },
    body: JSON.stringify(modsAboutMe),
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

if (!putAboutMeResponse.ok) {
    throw new Error(`Request to ${url} returned an error`);
}

const upsertedAboutMe = await putAboutMeResponse.json();

```

</details>

<details>
<summary><b>C# (.NET)</b></summary>

```csharp
using System.Net.Http.Headers;
using System.Security.Cryptography.X509Certificates;
using System.Text;
using System.Text.Json;

var modsAboutMeJson = JsonDocument.Parse(MODS_ABOUT_ME);
var aboutMeId = modsAboutMeJson.RootElement.GetProperty("id").GetString();
var url = $"https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/assessment-and-planning/about-me/{aboutMeId}";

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
request.Content = new StringContent(MODS_ABOUT_ME, Encoding.UTF8, "application/json");

using var putAboutMeResponse = await httpClient.SendAsync(request);
if (!putAboutMeResponse.IsSuccessStatusCode)
{
    throw new Exception($"Request to {url} returned an error");
}

var upsertedAboutMe = await putAboutMeResponse.Content.ReadAsStringAsync();
```

</details>

<details>
<summary><b>Python</b></summary>

```python
import json
import ssl
import httpx

mods_about_me_json = json.loads(MODS_ABOUT_ME)
url = f"https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/assessment-and-planning/about-me/{mods_about_me_json['id']}"

ssl_context = ssl.create_default_context(cadata="ISSUER_CA_PEM")
ssl_context.load_cert_chain(
    certfile="CLIENT_CERT_PEM_PATH",
    keyfile="CLIENT_KEY_PEM_PATH",
    password="CLIENT_KEY_PASSPHRASE",
)

with httpx.Client(verify=ssl_context) as client:
    put_about_me_response = client.put(
        url,
        headers={
            # Token from previous step.
            "Authorization": "Bearer ACCESS_TOKEN",
            "Accept": "application/json",
            "Content-Type": "application/json",
        },
        json=mods_about_me_json,
    )

    if not put_about_me_response.is_success:
        raise RuntimeError(f"Request to {url} returned an error")

    upserted_about_me = put_about_me_response.json()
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
    var modsAboutMeJSON map[string]any
    if err := json.Unmarshal([]byte(MODS_ABOUT_ME), &modsAboutMeJSON); err != nil {
        panic(err)
    }

    aboutMeID, ok := modsAboutMeJSON["id"].(string)
    if !ok || aboutMeID == "" {
        panic("MODS_ABOUT_ME.id is missing")
    }

    url := fmt.Sprintf("https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/assessment-and-planning/about-me/%s", aboutMeID)

    payload, err := json.Marshal(modsAboutMeJSON)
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

    putAboutMeResponse, err := client.Do(req)
    if err != nil {
        panic(err)
    }
    defer putAboutMeResponse.Body.Close()

    if putAboutMeResponse.StatusCode < 200 || putAboutMeResponse.StatusCode >= 300 {
        panic(fmt.Sprintf("request to %s returned an error", url))
    }

    var upsertedAboutMe map[string]any
    if err := json.NewDecoder(putAboutMeResponse.Body).Decode(&upsertedAboutMe); err != nil {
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

#### Example Responses

💡**HTTP Response Status Code:**  
*   If a record is created: **201**
*   If a record is updated: **200**

<details>
<summary><b>Success - MODS About Me</b></summary>

```json
{
    "id": "50063347-8c0e-4997-a812-52f9d39f533b",
    "meta": {
        "dataClass": {
            "name": "About Me"
        }
    },
    "subjectOfCare": {
        "id": "5662b4ad-b076-4239-8767-5ad625c9151a",
        "type": "SubjectOfCare",
        "display": "Amberley Jinen"
    },
    "careWorker": {
        "id": "800b48d8-5cd0-4f29-beaa-d34302efd8b5",
        "type": "CareWorker",
        "display": "Emma Wright"
    },
    "date": "2025-05-04T08:45:00+01:00",
    "sections": [
        {
            "title": {
                "code": "people-who-are-important-to-me",
                "display": "People who are important to me"
            },
            "content": "My husband is the most important person in my life. We live together at home, and he has been my main source of emotional support, especially during recent changes to my health and following my hospital stay. Being close to him and knowing how he is doing helps me feel settled and reassured. I may speak about him often, particularly if I am feeling uncertain or tired.Family relationships are very important to me, and although not all relatives live nearby, staying connected to them matters a great deal. I value regular contact, whether through visits, phone calls, or messages passed on by staff. Knowing that people I care about are aware of how I am doing helps me feel supported and less anxious in unfamiliar environments.I appreciate staff taking the time to understand who is important to me and to involve them where appropriate, especially when decisions are being made or when I need reassurance."
        },
        {
            "title": {
                "code": "my-wellness",
                "display": "My wellness"
            },
            "content": "My wellbeing is closely linked to feeling safe, understood, and respected. After my recent hospital discharge, I may feel more tired than usual and need time to adjust to a new routine in a short-term residential setting. Familiar patterns, clear explanations, and a calm environment all help me feel more comfortable and supported.Emotionally, I feel most well when I am treated with kindness and patience. Changes, particularly when they happen quickly or without explanation, can be unsettling for me. Having time to process information and ask questions helps me feel more in control of my situation.Rest, good nutrition, and gentle encouragement to take part in daily activities all contribute positively to my sense of wellness. I value being supported at my own pace and in a way that recognises my individuality."
        },
        {
            "title": {
                "code": "supported-to-write-this-by",
                "display": "Supported to write this by"
            },
            "content": "This About Me record has been written with support from Emma Wright, a care worker involved in my assessment following my recent hospital discharge.While I may not have written every word myself, the content is intended to reflect what matters to me and how I wish to be understood by those supporting my care. I have been involved as much as possible, with information explained clearly so that I could confirm whether it felt accurate and appropriate.Where there are gaps or uncertainties, I welcome gentle conversations to help clarify my views and preferences. This record should be seen as something that can change and develop over time as people get to know me better."
        },
        {
            "title": {
                "code": "please-do-and-please-dont",
                "display": "Please do and please dont"
            },
            "content": "Please do speak to me respectfully and directly, even if others are present. I appreciate being included in conversations about my care and having things explained clearly, without rushing. Taking a calm and friendly approach helps me feel at ease.Please don’t assume that I have understood everything straight away. English is my second language, and while I manage well, I may need information repeated or explained in a different way. Avoid using unfamiliar terms without explanation, and please check that I am comfortable before moving on.Please do be patient if I need extra time to respond or make decisions. Please don’t make changes without letting me know, as unexpected changes can make me feel unsettled."
        },
        {
            "title": {
                "code": "how-i-communicate",
                "display": "How I communicate and how to communicate with me"
            },
            "content": "I communicate best through clear, simple spoken English, supported by a calm tone and unhurried pace. I may need time to process what is being said, particularly if the information is new or complex. It helps when staff check my understanding rather than assuming I have followed everything.I appreciate being given opportunities to ask questions and to express how I am feeling. Non-verbal communication, such as facial expressions and body language, is important to me, and I respond well to warmth and reassurance.If I seem quiet or unsure, it may be because I need encouragement or a different way of explaining things. Gentle prompts and reassurance can help me feel more confident in expressing myself"
        },
        {
            "title": {
                "code": "also-worth-knowing-about-me",
                "display": "Also worth knowing about me"
            },
            "content": "My background and life experiences are important to who I am. I identify as a Bangladeshi / British Asian woman, and while my religion is currently recorded as not known, this is something I may wish to discuss further as part of my care planning. Being asked respectfully about what matters to me culturally is important.Because of previous changes of address, some of my personal details have not always been recorded consistently across systems. This can be frustrating, and I appreciate staff taking care to check information with me rather than relying solely on records.I value dignity, privacy, and being treated as an individual rather than just a patient or resident."
        },
        {
            "title": {
                "code": "what-is-most-important-to-me",
                "display": "What is most important to me"
            },
            "content": "What matters most to me is feeling respected, safe, and listened to. I want to feel that my views and preferences are taken seriously and that I am involved in decisions about my care wherever possible.Maintaining a sense of independence is important to me, even when I need support. I appreciate encouragement to do things for myself, with help offered in a way that feels supportive rather than taking over.Staying connected to my husband and family, and knowing that my cultural background and personal values are acknowledged, are central to my sense of wellbeing."
        },
        {
            "title": {
                "code": "how-and-when-to-support-me",
                "display": "How and when to support me"
            },
            "content": "I benefit most from support that is calm, consistent, and clearly explained. When offering help, it is important to tell me what is going to happen and why, and to give me time to prepare. This is especially helpful during personal care, changes to routine, or when attending appointments.I may need additional reassurance in unfamiliar environments or when there are lots of people around. Support that is offered gently and respectfully helps me feel more confident and reduces anxiety. If I appear hesitant, encouragement and clear explanations can help me engage.My support needs may change depending on how tired or settled I feel. Paying attention to how I am responding and adapting support accordingly helps me feel understood and well cared for."
        }
    ]
}
```

</details>

## Troubleshooting

The following sections outline common issues encountered when creating About Me records.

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