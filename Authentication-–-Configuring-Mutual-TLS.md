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

<details open>
<summary><b>Typescript/Node</b></summary>

```typescript
interface example {
   cert: 'test'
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


