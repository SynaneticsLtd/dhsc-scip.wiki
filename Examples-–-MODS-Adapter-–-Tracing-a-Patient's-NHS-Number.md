## Overview

This page provides an illustrative example of how a consuming application might **trace a patient’s NHS Number** using the **MODS Adapter** and the Social Care Interoperability Platform.

The example demonstrates the end‑to‑end flow from authentication through to application‑level handling of the trace result. It focuses on *how the capability may be exercised*, rather than prescribing a specific implementation, technology stack, or user interface.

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

Ensure you are familiar with platform onboarding and authentication before attempting this example.

## Example Flow (High Level)

This example follows the sequence below:

1.  Confirm onboarding and connectivity
2.  Obtain an access token
3.  Execute a MODS Adapter patient trace request
4.  Process the trace result within the application

### Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Client as Consuming Application
    participant IAM as SCIP Token Endpoint (IAM)
    participant MODS as MODS Adapter Trace API

    Note over Client,IAM: Step 1 - Obtain access token over mTLS
    Client->>IAM: POST token request (mTLS + client credentials + signed assertion)
    IAM-->>Client: 200 OK + access_token (JWT)

    Note over Client,MODS: Step 2 - Submit patient trace request over mTLS
    Client->>MODS: POST patient trace request (mTLS + Authorization: Bearer access_token + demographics)
    MODS-->>Client: 200 OK + trace result (resolved NHS number or no/ambiguous match)

    Note over Client: Step 3 - Process and return result
    Client->>Client: Validate and handle trace outcome
    Client-->>Client: Return final result to caller/UI
```

## Step‑by‑Step Example

### Step 1: Confirm Onboarding and Connectivity

Before initiating a patient trace operation, ensure that:

*   Your organisation has completed onboarding
*   Client certificates have been issued
*   Mutual TLS (mTLS) has been successfully configured
*   Your system can establish a trusted HTTPS connection to the platform

Without successful onboarding and mTLS, requests will fail before reaching application‑level logic.

📖 Related pages:

*   [[Getting Started]]
*   [[Authentication – Configuring Mutual TLS]]

### Step 2: Obtain an Access Token

Once connectivity is confirmed, your application must obtain a **JSON Web Token (JWT)**.

This step typically involves:

*   Authenticating using client credentials
*   Providing the required user context
*   Requesting a token for an appropriate role and reason for access

The issued token will be used for authorisation when calling the MODS Adapter.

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
    rsn: '5', // a valid reason for access code (non patient context example for non production environments only)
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

### Step 3: Execute the MODS Adapter Patient Trace Request

With a valid access token, the application can invoke the **MODS Adapter subject of care trace endpoint**.

This request typically:

*   Uses Mutual TLS at the transport layer
*   Supplies the access token in the `Authorization` header
*   Includes the identifying demographic data required for a trace

The adapter processes the request and returns the trace result, which may include:

*   A resolved NHS Number
*   No match or ambiguous results, depending on the scenario

#### Code Examples

<details>
<summary><b>Typescript/Node</b></summary>

```typescript

import { Agent } from 'undici';

const url = `https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/care-actors/subjects-of-care/trace`;

const traceRequestBody = {
    name: {
        given: "AMBERLEY",
        family: "JINEN"
    },
    sex: {
        code: "2",
        display: "Female"
    },
    dateOfBirth: "1944-06-28",
    postCode: "KT17 4HY"
};

const postTraceResponse = await fetch(url, {
    method: 'POST',
    headers: {
        Authorization: 'Bearer ACCESS_TOKEN', // token from previous step
        Accept: 'application/json',
        'Content-Type': 'application/json'
    },
    body: JSON.stringify(traceRequestBody),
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

if (!postTraceResponse.ok) {
    throw new Error(`Request to ${url} returned an error`);
}

const traceResponse = await postTraceResponse.json();

```

</details>

<details>
<summary><b>C# (.NET)</b></summary>

```csharp
using System.Net.Http.Headers;
using System.Security.Cryptography.X509Certificates;
using System.Text;
using System.Text.Json;

var url = "https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/care-actors/subjects-of-care/trace";

var traceRequestBody = new
{
    name = new { given = "AMBERLEY", family = "JINEN" },
    sex = new { code = "2", display = "Female" },
    dateOfBirth = "1944-06-28",
    postCode = "KT17 4HY"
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
request.Content = new StringContent(
    JsonSerializer.Serialize(traceRequestBody),
    Encoding.UTF8,
    "application/json"
);

using var response = await httpClient.SendAsync(request);
response.EnsureSuccessStatusCode();
var traceResponse = await response.Content.ReadAsStringAsync();
```

</details>

<details>
<summary><b>Python</b></summary>

```python
import ssl
import httpx

url = "https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/care-actors/subjects-of-care/trace"

trace_request_body = {
    "name": {"given": "AMBERLEY", "family": "JINEN"},
    "sex": {"code": "2", "display": "Female"},
    "dateOfBirth": "1944-06-28",
    "postCode": "KT17 4HY",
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
            "Accept": "application/json",
            "Content-Type": "application/json",
        },
        json=trace_request_body,
    )
    response.raise_for_status()
    trace_response = response.json()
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
    url := "https://MODS_ADAPTER_ENDPOINT_URL/ODS_CODE/mods/v1/care-actors/subjects-of-care/trace"

    traceRequestBody := map[string]any{
        "name": map[string]string{
            "given":  "AMBERLEY",
            "family": "JINEN",
        },
        "sex": map[string]string{
            "code":    "2",
            "display": "Female",
        },
        "dateOfBirth": "1944-06-28",
        "postCode":    "KT17 4HY",
    }

    payload, err := json.Marshal(traceRequestBody)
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

    resp, err := client.Do(req)
    if err != nil {
        panic(err)
    }
    defer resp.Body.Close()

    if resp.StatusCode < 200 || resp.StatusCode >= 300 {
        panic(fmt.Sprintf("request failed: %s", resp.Status))
    }

    var traceResponse map[string]any
    if err := json.NewDecoder(resp.Body).Decode(&traceResponse); err != nil {
        panic(err)
    }
}
```

</details>

### Step 4: Process the Result in the Application

Once a response is received, the consuming application is responsible for handling the result appropriately.

Examples include:

*   Displaying the traced NHS Number in a user interface
*   Prompting a user to confirm results in the case of ambiguity
*   Storing the identifier for subsequent workflows
*   Recording audit information where required

The exact behaviour will depend on the application’s purpose and user context.

#### Example Responses

<details>
<summary><b>Success (MODS)</b></summary>

```json
{
    "name": {
        "given": "AMBERLEY",
        "family": "JINEN"
    },
    "sex": {
        "system": "https://data.digitisingsocialcare.co.uk/mods/v1/person-sex",
        "code": "2",
        "display": "Female"
    },
    "nhsNumber": {
        "value": "9449304920",
        "statusIndicator": {
            "code": "01",
            "display": "Number present and verified"
        }
    },
    "dateOfBirth": "1944-06-28",
    "homeAddress": {
        "addressEntry1": "101 COLLEGE ROAD",
        "addressEntry2": "EPSOM",
        "addressEntry3": "SURREY",
        "postCode": "KT17 4HY"
    }
}
```

</details>

<details>
<summary><b>Failure - NHS Spine Error (MODS)</b></summary>

```json
{
    "name": "Error",
    "message": "Patient 9449310424 trace operation failed. Personal Demographics Service (Spine) returned the following response: undefined - Patient has a permanently failed PDS trace status - not tracing - Previous failure details: NHS Number Superseded  error type: permanent",
    "code": "INTERNAL_SERVER_ERROR"
}
```

</details>

## Troubleshooting

The following sections outline common issues that may arise when implementing this flow.

### Mutual TLS Issues

Common symptoms:

*   TLS handshake failures
*   Requests failing before reaching the adapter

Checks to perform:

*   Client certificate and private key are correctly paired
*   Issuer CA certificate is trusted
*   Certificate validity and expiry

📖 See:

*   [[Authentication – Configuring Mutual TLS]]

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
*   Required patient identifiers are present
*   The test data being used matches the expected format

### Errors During Transformation or Matching

Common symptoms:

*   Unexpected or incomplete trace results
*   Errors when interpreting adapter responses

Checks to perform:

*   Supplied demographic data matches the synthetic test data
*   Adapter configuration is correct
*   Application logic correctly handles partial or ambiguous matches

## Support

If issues persist after following the troubleshooting guidance above, request support by contacting:

> **<scip@synanetics.com>**

When requesting support, include:

*   A description of the issue
*   The stage of the flow where the issue occurs
*   Relevant error messages or logs (excluding sensitive data)
*   Confirmation that onboarding and mTLS are complete

## Notes for Hackdays and Connectathons

This example is provided to support exploration and learning during hackdays and connectathon‑style events.

Teams are encouraged to:

*   Treat the example as illustrative, not definitive
*   Adapt the approach to suit their system architecture
*   Capture assumptions, limitations, and learnings for follow‑up