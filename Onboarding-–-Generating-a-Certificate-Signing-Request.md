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
