## Overview

The Social Care Interoperability Platform uses Mutual TLS (mTLS) to establish trust between client systems and the central platform.

Mutual TLS ensures that:

- The client can verify it is communicating with the genuine platform
- The platform can verify the identity of the client system making requests

This page describes how client certificates are issued and how they are used when making HTTP requests.

## What is Mutual TLS?

Mutual TLS is an extension of standard TLS where both parties present X.509 certificates during the TLS handshake.

In addition to the platform presenting its server certificate, client systems must present a client certificate that uniquely identifies the consuming system or organisation.

Requests that are not made using a valid client certificate will be rejected at the transport layer and will not reach application‑level authentication.

## Client Certificates

### Certificate Issuance Model

Client certificates are issued by the central platform.

To request a client certificate, clients must generate and submit a Certificate Signing Request (CSR). The CSR is used by the platform to create and sign a certificate that is trusted by platform services.

The private key associated with the CSR remains with the client and must be kept secure.

### Generating a Certificate Signing Request (CSR)

To standardise certificate requests, the platform provides an OpenSSL configuration file for use when generating CSRs. This ensures required fields, extensions, and key usage settings are applied consistently.
The process is broadly:

1. Generate a private key
2. Generate a CSR using the provided OpenSSL configuration file
3. Submit the CSR to the platform onboarding or support process
4. Receive a signed client certificate from the platform

> The exact submission mechanism and points of contact are described in [[Onboarding – Access and Credentials]]

## Using Client Certificates with HTTPS Requests

Once issued, the client certificate must be presented during the TLS handshake for all HTTPS requests to protected platform endpoints.

## General Behaviour

- The client certificate is presented at the transport layer, before any HTTP headers are processed. 
- If a valid certificate is not provided:
  - The TLS handshake will fail, or
  - The connection will be terminated before request processing
- Mutual TLS alone does not provide authorisation; it establishes trust and identity only

Application‑level authentication (for example, JSON Web Tokens) is performed after mTLS has succeeded.

### Example Usage

Client certificates are typically configured:

- At the HTTP client level (e.g. libraries, SDKs)
- In API gateways or reverse proxies
- In container or platform‑specific networking configurations

The exact configuration will vary depending on the technology stack, but all clients must:

- Present the issued client certificate
- Present the corresponding private key
- Trust the platform’s server certificate chain

In all of the following examples, replace placeholder values (for example, PLATFORM_ENDPOINT_URL, ACCESS_TOKEN, and certificate/key values or paths) before running code. 

Other pertinent information:

- Key material is issued by the platform in `.pem` format. 
- Private key passphrases are optional but encouraged.
- The platform CA (ISSUER_CA_PEM) certificate will be provided.

<details>
<summary><b>Typescript/Node</b></summary>

```typescript
// Using node fetch (node.js v21 or higher) with undici Agent: npm install undici

import { Agent } from 'undici';

const response = await fetch('https://PLATFORM_ENDPOINT_URL', {
    method: 'GET',
    headers: {
        authorization: 'Bearer ACCESS_TOKEN',
        'content-type': 'application/json'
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
} as RequestInit)
```

Global Undici agent variant:

```typescript
// Configure once at application startup, then reuse for all fetch calls.
import { Agent, setGlobalDispatcher } from 'undici';

setGlobalDispatcher(
    new Agent({
        connect: {
            ca: 'ISSUER_CA_PEM',
            cert: 'CLIENT_CERT_PEM',
            key: 'CLIENT_KEY_PEM',
            passphrase: 'CLIENT_KEY_PASSPHRASE',
            rejectUnauthorized: true
        }
    })
);

const response = await fetch('https://PLATFORM_ENDPOINT_URL', {
    method: 'GET',
    headers: {
        authorization: 'Bearer ACCESS_TOKEN',
        'content-type': 'application/json'
    }
} as RequestInit);
```

</details>

<details>
<summary><b>C# (.NET)</b></summary>

```csharp
using System.Net.Http;
using System.Net.Http.Headers;
using System.Security.Cryptography.X509Certificates;

var url = "https://PLATFORM_ENDPOINT_URL";
var accessToken = "ACCESS_TOKEN";

var caCertificate = X509Certificate2.CreateFromPemFile("ISSUER_CA_PEM_PATH");
var clientCertificate = X509Certificate2.CreateFromEncryptedPemFile(
    "CLIENT_CERT_PEM_PATH",
    "CLIENT_KEY_PEM_PATH",
    "CLIENT_KEY_PASSPHRASE");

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
request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);
request.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));

using var response = await httpClient.SendAsync(request);
response.EnsureSuccessStatusCode();
```

</details>

<details>
<summary><b>Python</b></summary>

```python
import httpx
import ssl

url = "https://PLATFORM_ENDPOINT_URL"
access_token = "ACCESS_TOKEN"

ssl_context = ssl.create_default_context(cafile="ISSUER_CA_PEM_PATH")
ssl_context.load_cert_chain(
    certfile="CLIENT_CERT_PEM_PATH",
    keyfile="CLIENT_KEY_PEM_PATH",
    password="CLIENT_KEY_PASSPHRASE",
)

with httpx.Client(verify=ssl_context) as client:
    response = client.get(
        url,
        headers={
            "Authorization": f"Bearer {access_token}",
            "Content-Type": "application/json",
        },
    )
    response.raise_for_status()
```

</details>

<details>
<summary><b>Go</b></summary>

```go
package main

import (
    "crypto/tls"
    "crypto/x509"
    "fmt"
    "io"
    "net/http"
    "os"
)

func main() {
    caPEM, err := os.ReadFile("ISSUER_CA_PEM_PATH")
    if err != nil {
        panic(err)
    }

    rootCAs := x509.NewCertPool()
    if ok := rootCAs.AppendCertsFromPEM(caPEM); !ok {
        panic("failed to parse issuer CA")
    }

    cert, err := tls.LoadX509KeyPair(
        "CLIENT_CERT_PEM_PATH",
        "CLIENT_KEY_PEM_PATH",
    )
    if err != nil {
        panic(err)
    }

    client := &http.Client{
        Transport: &http.Transport{
            TLSClientConfig: &tls.Config{
                RootCAs:      rootCAs,
                Certificates: []tls.Certificate{cert},
                MinVersion:   tls.VersionTLS12,
            },
        },
    }

    req, err := http.NewRequest("GET", "https://PLATFORM_ENDPOINT_URL", nil)
    if err != nil {
        panic(err)
    }

    req.Header.Set("Authorization", "Bearer ACCESS_TOKEN")
    req.Header.Set("Content-Type", "application/json")

    resp, err := client.Do(req)
    if err != nil {
        panic(err)
    }
    defer resp.Body.Close()

    body, _ := io.ReadAll(resp.Body)
    fmt.Println(resp.Status)
    fmt.Println(string(body))
}
```

</details>

## Relationship to Token-Based Authentication

Mutual TLS is a prerequisite for obtaining and using access tokens.

Once mTLS is correctly configured:

- The client can request a JSON Web Token (JWT)
- The token is then included in HTTP requests for application‑level authentication and authorisation

For details, see: [[Authentication – Getting a JSON Web Token]]

## Security Considerations

- Private keys must be stored securely and never shared
- Certificates should be rotated in line with platform guidance
- Compromised certificates must be reported and revoked as soon as possible
- Client certificates should not be embedded directly in application source code

## Troubleshooting

Common issues when configuring Mutual TLS include:

- Incorrect certificate chain or missing intermediates
- Mismatched private key and certificate
- Expired or revoked certificates
- TLS configuration that does not present the client certificate

If you encounter issues during setup, ensure onboarding steps have been completed and refer to the credential management guidance.


