## Overview

This page provides an illustrative example of how a consuming application might retrieve an **“About Me”** record via the Social Care Interoperability Platform and process the result using a **MODS Adapter**.

The example is intended to demonstrate the **shape of an end‑to‑end interaction**, from authentication through to application‑level processing. It does not mandate a specific architecture, programming language, or user interface, and alternative approaches are equally valid.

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
3.  Execute a Platform FHIR API request
4.  Transform the response using a MODS Adapter
5.  Process the transformed result in the consuming application

Each step is outlined in more detail in the sections that follow.

### Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Client as Consuming Application
    participant IAM as SCIP Token Endpoint (IAM)
    participant Platform as SCIP FHIR Platform API
    participant MODS as MODS Adapter (Optional)

    Note over Client,IAM: Step 1: Obtain JWT over mTLS
    Client->>IAM: POST token request (mTLS + client credentials + signed assertion)
    IAM-->>Client: 200 OK + access_token (JWT)

    Note over Client,Platform: Step 2: Retrieve About Me from platform over mTLS
    Client->>Platform: GET Observation query (mTLS + Authorization: Bearer access_token)
    Platform-->>Client: FHIR About Me response

    alt Transform response via MODS Adapter
        Note over Client,MODS: Step 3 (Optional): Transform FHIR to MODS model over mTLS
        Client->>MODS: POST StructureMap/$transform (mTLS + Authorization: Bearer access_token + FHIR payload)
        MODS-->>Client: MODS About Me payload
        Note over Client: Step 4: Return transformed result to caller/UI
    else Skip transform
        Note over Client: Step 3: Use raw FHIR response directly
    end

    Client-->>Client: Return final About Me result to client application/UI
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

### Step 3: Execute the Platform FHIR API Request

With a valid access token, the application can call the platform’s FHIR API to retrieve the relevant **About Me** data.

Typical characteristics of this step include:

*   HTTPS request secured with Mutual TLS
*   `Authorization: Bearer <token>` header
*   FHIR‑compliant request parameters

The platform returns a FHIR response containing the relevant About Me components.

#### Code Examples

<details>
<summary><b>Typescript/Node</b></summary>

```typescript
// Example - get an About Me from another platform data provider

import { Agent } from 'undici';

const url = `https://PLATFORM_FHIR_ENDPOINT_URL/fhir/r4/Observation?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|${TARGET_NHS_NUMBER}&code=https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCode-1|4&_tag=https://yhcr.nhs.uk/Source|${TARGET_ODS_CODE}`;

const getFhirAboutMeResponse = await fetch(url, {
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

if (!getFhirAboutMeResponse.ok) {
    throw new Error(`Request to ${url} returned an error`);
}

const fhirAboutMe = await getFhirAboutMeResponse.json();
```
</details>

<details>
<summary><b>C# (.NET)</b></summary>

```csharp
using System.Net.Http.Headers;
using System.Security.Cryptography.X509Certificates;

var url = $"https://PLATFORM_FHIR_ENDPOINT_URL/fhir/r4/Observation?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|{TARGET_NHS_NUMBER}&code=https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCode-1|4&_tag=https://yhcr.nhs.uk/Source|{TARGET_ODS_CODE}";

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

using var response = await httpClient.SendAsync(request);
response.EnsureSuccessStatusCode();
var fhirAboutMe = await response.Content.ReadAsStringAsync();
```

</details>

<details>
<summary><b>Python</b></summary>

```python
import ssl
import httpx

url = (
    "https://PLATFORM_FHIR_ENDPOINT_URL/fhir/r4/Observation"
    "?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|TARGET_NHS_NUMBER"
    "&code=https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCode-1|4"
    "&_tag=https://yhcr.nhs.uk/Source|TARGET_ODS_CODE"
)

ssl_context = ssl.create_default_context(cadata="ISSUER_CA_PEM")
ssl_context.load_cert_chain(
    certfile="CLIENT_CERT_PEM_PATH",
    keyfile="CLIENT_KEY_PEM_PATH",
    password="CLIENT_KEY_PASSPHRASE",
)

with httpx.Client(verify=ssl_context) as client:
    response = client.get(
        url,
        headers={
            "Authorization": "Bearer ACCESS_TOKEN",
            "Accept": "application/fhir+json",
        },
    )
    response.raise_for_status()
    fhir_about_me = response.json()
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

    url := "https://PLATFORM_FHIR_ENDPOINT_URL/fhir/r4/Observation?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|TARGET_NHS_NUMBER&code=https://metadata.phase2.scip.synanetics.cloud/fhir/r4/CodeSystem/MODS-ObservationCode-1|4&_tag=https://yhcr.nhs.uk/Source|TARGET_ODS_CODE"
    req, err := http.NewRequest(http.MethodGet, url, nil)
    if err != nil {
        panic(err)
    }

    req.Header.Set("Authorization", "Bearer ACCESS_TOKEN")
    req.Header.Set("Accept", "application/fhir+json")

    resp, err := client.Do(req)
    if err != nil {
        panic(err)
    }
    defer resp.Body.Close()

    if resp.StatusCode < 200 || resp.StatusCode >= 300 {
        panic(fmt.Sprintf("request failed: %s", resp.Status))
    }

    var fhirAboutMe map[string]any
    if err := json.NewDecoder(resp.Body).Decode(&fhirAboutMe); err != nil {
        panic(err)
    }
}
```

</details>

### Step 4: Transform the Response Using the MODS Adapter (Optional)

> You can skip this step and process the FHIR response if you wish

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

<details>
<summary><b>Typescript/Node</b></summary>

```typescript
// Example - Request that your MODS Adapter transforms the FHIR resource to a MODS About Me data class instance
// The example uses both ACCESS_TOKEN and fhirAboutMe from previous step

import { Agent } from 'undici';

const url = `https://MODS_ADAPTER_ENDPOINT_URL/fhir/r4/StructureMap/$transform`;
const transformRequestBody = {
      resourceType: 'Parameters',
      parameter: [
        {
          name: 'source',
          valueUri: 'https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureMap/Observation-AboutMe-AboutMe', // this identifies the transformation map that the operation is to use to perform the transformation
        },
        {
          name: 'content',
          resource: fhirAboutMe,
        },
      ],
    };

const transformFhirAboutMeResponse = await fetch(url, {
    method: 'POST',
    headers: {
        Authorization: 'Bearer ACCESS_TOKEN',
        Accept: 'application/fhir+json',
        'Content-Type': 'application/fhir+json'
    },
    body: JSON.stringify(transformRequestBody),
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

if (!transformFhirAboutMeResponse.ok) {
    throw new Error(`Request to ${url} returned an error`);
}

const modsAboutMe = await transformFhirAboutMeResponse.json();

```
</details>

<details>
<summary><b>C# (.NET)</b></summary>

```csharp
using System.Net.Http.Headers;
using System.Security.Cryptography.X509Certificates;
using System.Text;

var url = "https://MODS_ADAPTER_ENDPOINT_URL/fhir/r4/StructureMap/$transform";
var transformRequestBody = """
{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "source",
      "valueUri": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureMap/Observation-AboutMe-AboutMe"
    },
    {
      "name": "content",
      "resource": FHIR_ABOUT_ME
    }
  ]
}
""";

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
request.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/fhir+json"));
request.Content = new StringContent(transformRequestBody, Encoding.UTF8, "application/fhir+json");

using var response = await httpClient.SendAsync(request);
response.EnsureSuccessStatusCode();
var modsAboutMe = await response.Content.ReadAsStringAsync();
```

</details>

<details>
<summary><b>Python</b></summary>

```python
import ssl
import httpx

url = "https://MODS_ADAPTER_ENDPOINT_URL/fhir/r4/StructureMap/$transform"
transform_request_body = {
    "resourceType": "Parameters",
    "parameter": [
        {
            "name": "source",
            "valueUri": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureMap/Observation-AboutMe-AboutMe",
        },
        {
            "name": "content",
            "resource": FHIR_ABOUT_ME,
        },
    ],
}

ssl_context = ssl.create_default_context(cadata="ISSUER_CA_PEM")
ssl_context.load_cert_chain(
    certfile="CLIENT_CERT_PEM_PATH",
    keyfile="CLIENT_KEY_PEM_PATH",
    password="CLIENT_KEY_PASSPHRASE",
)

with httpx.Client(verify=ssl_context) as client:
    response = client.post(
        url,
        headers={
            "Authorization": "Bearer ACCESS_TOKEN",
            "Accept": "application/fhir+json",
            "Content-Type": "application/fhir+json",
        },
        json=transform_request_body,
    )
    response.raise_for_status()
    mods_about_me = response.json()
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

    transformRequestBody := map[string]any{
        "resourceType": "Parameters",
        "parameter": []map[string]any{
            {
                "name":     "source",
                "valueUri": "https://metadata.phase2.scip.synanetics.cloud/fhir/r4/StructureMap/Observation-AboutMe-AboutMe",
            },
            {
                "name":     "content",
                "resource": FHIR_ABOUT_ME,
            },
        },
    }

    payload, err := json.Marshal(transformRequestBody)
    if err != nil {
        panic(err)
    }

    req, err := http.NewRequest(
        http.MethodPost,
        "https://MODS_ADAPTER_ENDPOINT_URL/fhir/r4/StructureMap/$transform",
        bytes.NewReader(payload),
    )
    if err != nil {
        panic(err)
    }

    req.Header.Set("Authorization", "Bearer ACCESS_TOKEN")
    req.Header.Set("Accept", "application/fhir+json")
    req.Header.Set("Content-Type", "application/fhir+json")

    resp, err := client.Do(req)
    if err != nil {
        panic(err)
    }
    defer resp.Body.Close()

    if resp.StatusCode < 200 || resp.StatusCode >= 300 {
        panic(fmt.Sprintf("request failed: %s", resp.Status))
    }

    var modsAboutMe map[string]any
    if err := json.NewDecoder(resp.Body).Decode(&modsAboutMe); err != nil {
        panic(err)
    }
}
```

</details>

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
