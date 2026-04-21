## Overview

This page describes how to generate a **Certificate Signing Request (CSR)** using **OpenSSL** and a platform‑provided OpenSSL configuration file (`.cnf`).

The generated CSR is submitted as part of the onboarding process and is used to issue a client certificate for Mutual TLS.

### Prerequisites

*   **Provide** your organisation ODS Code and organisation name.

*   **OpenSSL** must be installed on your system  
    Visit <https://www.openssl.org/> for installation instructions appropriate to your operating system.

*   A **platform‑provided OpenSSL configuration file (`.cnf`)**  
    This file must be used without modification unless explicitly instructed. 
    
    For reference, a `.cnf` file will look similar to the following example:

    ```
    [req]
    default_bits = 2048
    prompt = no
    encrypt_key = yes
    default_md = sha256
    distinguished_name = dn
    [dn]
    CN = A34005-consumer-client.dhsc.scip.phase2.synanetics.cloud
    OU = Client P7xaKQXjQfO7UkmmtlpL
    O = Rosebridge Residential
    L = London
    C = GB
    postalCode = NW1 4DJ
    emailAddress = contact.name@rosebridge.com
    ```

### Generate a Private Key and CSR

1.  Save the provided `.cnf` file to a local directory. 

2.  Open a terminal and change to that directory.

3.  Run the following command:

```bash
openssl req -new -config <<filename>>.cnf \
  -keyout <<filename>>.key \
  -out <<filename>>.csr
```

Where:

*   `<<filename>>` is the name of the `.cnf` file (without the extension)

This command will generate two files:

*   `<<filename>>.key` — **your private key**
*   `<<filename>>.csr` — **the certificate signing request**

### Verify the CSR

After generating the CSR, verify its contents by running:

```bash
openssl req -text -noout -verify -in <<filename>>.csr
```

This allows you to confirm that:

*   The CSR was generated correctly
*   The expected subject and extensions are present

### Submitting the CSR

*   **Submit the `.csr` file** as part of the onboarding process (scip@synanetics.com)
*   **Do not share the `.key` file**

#### Recommended Email Handling

When submitting a CSR by email:

*   Attach the .csr file as a file attachment
*   Do not paste CSR contents into the email body unless explicitly requested
*   Use a clear and unambiguous filename (for example including your ODS code)
*   Send the email only to the official onboarding address

> **Onboarding email address**
    scip@synanetics.com

⚠️ **Important:**  
The `.key` file contains your private key and must be stored securely. It must never be shared with the platform or any third party. SCIP will never ask you for private keys, passphrases or other credentials required to access the platform.

### Optional: Protecting the Private Key with a Passphrase

If you have a secure mechanism for storing and accessing passphrases and wish to encrypt the private key:

#### Step 1 – Update the configuration file

Edit the `.cnf` file and change:

```text
encrypt_key = no
```

to:

```text
encrypt_key = yes
```

#### Step 2 – Generate the CSR with a passphrase

Run:

```bash
openssl req -new -config <<filename>>.cnf \
  -passout pass:"<<passphrase>>" \
  -keyout <<filename>>.key \
  -out <<filename>>.csr
```

Where:

*   `<<filename>>` is the name of the `.cnf` file
*   `<<passphrase>>` is the passphrase you wish to use

This will again generate:

*   A passphrase‑protected private key (`.key`)
*   A corresponding CSR (`.csr`)

### Key Handling Summary

*   ✅ Submit the **`.csr` file**
*   ✅ Store the **`.key` file securely**
*   ❌ Do not share the private key
*   ❌ Do not commit keys to source control

## How to Confirm Mutual TLS Is Working (OpenSSL Validation Checklist)

Once your client certificate has been issued and configured, you can use **OpenSSL only** to validate that Mutual TLS is functioning correctly.

### 1. Verify the Client Certificate and Private Key Match

Confirm that the private key corresponds to the issued client certificate.

```bash
openssl x509 -noout -modulus -in client.crt | openssl md5
openssl rsa -noout -modulus -in client.key | openssl md5
```

✅ The output hashes **must match**.  
If they do not, the certificate and private key are not a valid pair.

### 2. Verify the Client Certificate Chain

Ensure the client certificate chains correctly to the issuer CA provided during onboarding.

```bash
openssl verify -CAfile issuer-ca.crt client.crt
```

✅ Expected output:

```text
client.crt: OK
```

If verification fails, check that:

*   The correct issuer CA certificate is being used
*   Any intermediate certificates are included if required

### 3. Establish an mTLS Connection Using OpenSSL

Use `openssl s_client` to perform a full TLS handshake while presenting the client certificate.

```bash
openssl s_client \
  -connect https://mods.dscrs.phase2.scip.synanetics.cloud:443 \
  -cert client.crt \
  -key client.key \
  -CAfile issuer-ca.crt
```

✅ Successful indicators:

*   The TLS handshake completes without error
*   The server certificate is verified
*   No handshake or alert failures are shown

### 4. Confirm the Client Certificate Is Presented

In the output from `openssl s_client`, check for a section similar to:

```text
Acceptable client certificate CA names
```

and confirm that:

*   The handshake does **not** terminate due to a missing client certificate
*   No messages such as `handshake failure` or `certificate required` appear

### 5. Check for Common Failure Indicators

If mTLS is **not** working, OpenSSL commonly reports:

*   `tlsv1 alert bad certificate`
*   `handshake failure`
*   `no certificate returned`
*   `unable to verify the first certificate`

These usually indicate:

*   An incorrect or missing client certificate
*   A mismatched private key
*   Incorrect CA trust configuration

### 6. Validate Before Requesting a Token

Do **not** attempt to request a JSON Web Token until:

*   The OpenSSL handshake completes successfully
*   The client certificate and key pair are verified

Once confirmed, proceed to:

*   [[Authentication – Getting a JSON Web Token]]

### Summary Checklist

✅ Client certificate and private key match  
✅ Client certificate verifies against issuer CA  
✅ OpenSSL TLS handshake completes successfully  
✅ No certificate‑related TLS alerts

If all checks pass, Mutual TLS is correctly configured.

## Troubleshooting and Common CSR Issues

Here’s a **Troubleshooting / Common CSR Issues** section you can add directly under the OpenSSL instructions. It’s written to be practical, concise, and reassuring for engineers, using British English and neutral platform language.

***

## Troubleshooting and Common CSR Issues

This section describes common issues encountered when generating Certificate Signing Requests (CSRs) and how to resolve them.

### OpenSSL Command Not Found

**Symptom**

```text
openssl: command not found
```

**Cause**  
OpenSSL is not installed or is not available on your system path.

**Resolution**

*   Confirm OpenSSL is installed by running `openssl version`
*   If not installed, follow the installation instructions at <https://www.openssl.org/>
*   On some systems, OpenSSL may be available under a versioned command (for example `openssl3`)

### Errors When Reading the `.cnf` File

**Symptom**

*   Errors such as:
    *   `unable to load config info`
    *   `error on line X of config file`

**Cause**

*   The `.cnf` file path is incorrect
*   The file has been edited incorrectly
*   Line endings or formatting issues

**Resolution**

*   Confirm the `.cnf` file is in the current directory
*   Verify the filename exactly matches what is used in the command
*   Avoid editing the file unless explicitly instructed
*   If edited, restore a clean copy and reapply only required changes

### CSR Generated but Missing or Incorrect Subject Details

**Symptom**

*   The CSR verification output does not show the expected organisation name or identifiers

**Cause**

*   The `.cnf` file was modified incorrectly
*   Prompts were overridden unintentionally at the command line

**Resolution**

*   Regenerate the CSR using the unmodified provided `.cnf` file
*   Verify the CSR using:
    ```bash
    openssl req -text -noout -in <<filename>>.csr
    ```
*   Confirm the output matches expected organisational details

### Private Key and CSR Do Not Match

**Symptom**

*   TLS handshake failures
*   Errors indicating an invalid or mismatched key

**Cause**

*   A CSR was submitted that does not correspond to the private key being used
*   Files were regenerated or mixed between environments

**Resolution**

*   Ensure the `.key` file used in your system is the one generated alongside the submitted `.csr`
*   Regenerate both the key and CSR together if unsure
*   Clearly label and store key material to avoid confusion

### Passphrase-Protected Key Causes Authentication Failures

**Symptom**

*   Client cannot present the certificate during TLS handshake
*   Errors related to loading the private key

**Cause**

*   The system or service is unable to supply the passphrase at runtime

**Resolution**

*   Confirm your runtime environment supports passphrase-protected keys
*   If not, regenerate the CSR without key encryption
*   Ensure any passphrase is stored and accessed securely

### Accidental Sharing of the Private Key

**Symptom**

*   Private key has been emailed, uploaded, or committed to source control

**Cause**

*   Misunderstanding of which file should be submitted

**Resolution**

*   Immediately revoke and regenerate the key and CSR
*   Notify the platform onboarding team
*   Replace the compromised credentials as soon as possible

### Certificate Issued but Mutual TLS Still Fails

**Symptom**

*   Connection errors despite receiving a client certificate

**Cause**

*   Incorrect trust chain configuration
*   Missing issuer CA certificate
*   Client certificate not being presented by the HTTP client

**Resolution**

*   Ensure the issuer CA certificate is trusted by your client
*   Confirm the client certificate and private key are configured correctly
*   Refer to [[Authentication – Configuring Mutual TLS]] for verification steps

### When to Seek Support

If issues persist after following the above steps:

*   Confirm onboarding has been completed fully
*   Double‑check certificate and key usage
*   Contact the platform onboarding or support team with:
    *   The CSR (not the private key)
    *   Error messages or logs
    *   Platform environment details
