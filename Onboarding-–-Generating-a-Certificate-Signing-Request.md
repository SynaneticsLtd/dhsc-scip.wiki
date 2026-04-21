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

***

### Verify the CSR

After generating the CSR, verify its contents by running:

```bash
openssl req -text -noout -verify -in <<filename>>.csr
```

This allows you to confirm that:

*   The CSR was generated correctly
*   The expected subject and extensions are present

### Submitting the CSR

*   **Submit the `.csr` file** as part of the onboarding process
*   **Do not share the `.key` file**

⚠️ **Important:**  
The `.key` file contains your private key and must be stored securely. It must never be shared with the platform or any third party.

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
