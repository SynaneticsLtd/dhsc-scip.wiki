## Overview

This page describes how connecting systems obtain a **JSON Web Token (JWT)** for authenticating requests to the Social Care Interoperability Platform (SCIP).

JSON Web Tokens are used for **application‑level authentication and authorisation** and are required for all protected platform API requests.

The platform uses a **two‑stage authentication model**:

1.  **Mutual TLS (mTLS)**  
    Establishes trust between the client system and the platform using client certificates.

2.  **JSON Web Token (JWT)**  
    Represents the authenticated identity, role, and permitted reason for access for a specific request context.

A JWT can only be requested once Mutual TLS has been successfully established.

## Token Usage

Connecting systems use JWTs to access platform APIs for the purpose of **direct care**, in compliance with the platform’s Identity and Access Management (IAM) model.

Each JWT:

*   Is short‑lived
*   Is scoped to a specific organisation
*   Encodes role and reason for access
*   Must be included with each API request

Tokens are validated on every request and are subject to auditing.

## Access Control Model

For connecting systems, the platform enforces **Role‑Based Access Control (RBAC)** using claims embedded within the JWT.

### Supported Roles

For all system-platform interactions, the platform uses:

*   **National RBAC Role 4**
*   **System/Robot**

This role reflects access to extended information within a shared care context.

### Supported Reasons for Access

JWTs requested by connecting systems must include **one of the permitted reasons for access**:

*   **1.1 Direct Care (Emergency)**
*   **1.2 Direct Care (Non‑Emergency)**
*   **5 Management/Writing Data** (only used with System/Robot role) 

All access requests made to the platform to retrieve data:

*   Must be made **in the context of a specific patient**
*   Must adhere to the **principle of minimum necessary access**
*   Are audited by the platform

> See [[Authentication – Using Tokens in Context]] for more information

## Token Claims (High Level)

A connecting system JWT includes claims that identify:

*   The issuing platform
*   The target audience
*   The requesting organisation (ODS code)
*   The requesting user or system
*   The role and reason for access
*   The token issue and expiry times
*   The patient context

These claims are validated during token issuance and again on each API request.

> A detailed breakdown of all supported claims and validation rules is provided in the IAM design documentation (see References). Token requirements are **always** provided on pages that demonstrate specific API requests.

## Requesting a JSON Web Token

To request a token, your system must:

1.  Establish a Mutual TLS connection using the issued client certificate
2.  Submit an authentication request using your client credentials
3.  Receive a signed JWT from the platform

The required client credentials are supplied during onboarding and retrieved from your organisation’s secrets record.

## Examples: Requesting a Token

The following examples demonstrate how to request a JSON Web Token using `Typescript/Node`, `C# (.NET)`, `Python` and `Go`. Each includes **client certificate configuration (Mutual TLS)**.

> The examples assume Mutual TLS is already configured and working [[Authentication – Configuring Mutual TLS]].

Each request:

*   Uses Mutual TLS at the transport layer
*   Includes the client identifier and authentication secret
*   Returns a JWT on successful authentication

### The JWT Response (JSON)
```json
{
    "valid": true,
    "access_token": "BASE_64_ACCESS_TOKEN",
    "expires_in": 900,
    "token_type": "bearer"
}
```

<details>
<summary><b>Typescript/Node</b></summary>

```typescript
// Example - get a token to retrieve an About Me from the platform in patient context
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
  pat?: { // required for patient context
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
    "pat": {
        "fam": "Jinen",
        "giv": "Amberley",
        "nhs": "9449304920",
        "dob": "1944-06-28"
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

## Using the Token

Once issued, the JWT must be included with all subsequent platform requests using the `Authorization` header:

```http
Authorization: Bearer ACCESS_TOKEN
```

Tokens are:

*   Valid only for a limited period
*   Not transferable between organisations
*   Invalid outside the permitted role and reason claims

Expired tokens must be replaced by requesting a new token.

## Common Failure Scenarios

Token requests may fail if:

*   Mutual TLS is not correctly configured
*   Client certificates are expired or invalid
*   Incorrect client credentials are supplied
*   Unsupported roles or reasons are requested
*   Required patient context is missing

Ensure Mutual TLS has been validated before troubleshooting token‑level issues.

## Token Caching and Reuse

JSON Web Tokens are **short‑lived** and may be cached and reused by client applications to avoid requesting a new token for every API call.

However, caching must be implemented **carefully**.

### User‑Scoped Tokens

Each token:

*   Carries **user‑specific state**, including identity, role, reason for access, and patient context
*   Represents an access decision made **for a specific user and request context**

As a result:

⚠️ **Tokens must be cached and reused only at a user level.**

A token issued for one user:

*   **Must not** be reused for another user
*   **Must not** be shared across sessions or identities
*   **Must not** be treated as an organisation‑wide or system‑wide credential

Enforcing correct token scope is the **responsibility of the consuming application**.

### Recommended Caching Approach

When caching tokens, applications should:

*   Cache tokens **per authenticated user**
*   Associate the token with:
    *   The user identity
    *   The permitted role
    *   The reason for access
*   Discard cached tokens when:
    *   The token expires
    *   The user session ends
    *   The access context changes (for example, a different patient or reason)

Applications should always check token expiry before reuse and request a new token as required.

### Why This Matters

Incorrect token reuse can result in:

*   Users operating with inappropriate access rights
*   Actions being incorrectly attributed during audit
*   Breaches of the platform’s access control model

The platform validates tokens on each request, but **correct token lifecycle management must be enforced by the client application**.

### Summary

✅ Tokens may be cached to improve performance  
✅ Caching must be **user‑scoped**  
❌ Tokens must not be shared between users  
❌ Tokens must not be reused outside their original access context

## References

*   **Identity and Access Management**  
    [Interweave Digital - Identity and Access Management](https://interweavedigital.com/wp-content/uploads/2024/06/YHCR-Design-Paper-005-Identity-and-Access-Management-v1.7.pdf)

This document contains:

*   Full JWT claim definitions
*   Role and reason matrices
*   Validation and auditing rules
*   Design rationale for the IAM model
