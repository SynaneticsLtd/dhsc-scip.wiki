## Overview

This page describes how to construct and use **JSON Web Tokens (JWTs)** correctly depending on the **operational context**.

While the process for requesting a token is consistent, the **claims included within the token must reflect the purpose of the request**. These claims are validated by the platform and form part of the **Role‑Based Access Control (RBAC)** model.

Two primary contexts are supported:

1. **In patient context (direct care)**  
2. **Not in patient context (system or administrative operations)**  

Using the correct token structure is essential, as tokens are validated against API requests and audited accordingly.

⚠️ **Important:**   
The use of access tokens outside of patient context is restricted to non‑production environments and is intended only for connection testing purposes. Hack attendees/non-production platform data consumers may use tokens outside of patient context for some operations, e.g. Registering a Subject of Care, publishing an About Me.

## In Patient Context

### When to Use

Use an **in patient context token** when performing actions on behalf of a user **in the context of a specific Subject of Care**, for example:

- Retrieving an About Me  
- Tracing a patient (production)  
- Querying FHIR resources for a specific individual  

### Required Claims

| Claim | Requirement |
|------|-----------|
| `usr.rol` | `1` |
| `rsn` | `1.1` (Direct Care) |
| `pat` | **Must be present** |

### Patient (`pat`) Claim Requirements

The `pat` property represents the **Subject of Care currently in context**.

Example:

```json
"pat": {
  "nhs": "9449304920",
  "fam": "Jinen",
  "giv": "Amberley",
  "dob": "1944-06-28"
}
```

Key rules:

- The values must be **derived from the Subject of Care the user is actively viewing or interacting with**
- The `pat` claim must be **consistent with all downstream requests**
- The platform **validates requests against the token**

In **non‑production environments** (e.g. hackdays, testing):

*   The `pat` claim **may use fixed or hard‑coded values**
*   These values should still be **consistent and well-formed**
*   You should avoid changing them unnecessarily during a session to simplify debugging

This allows teams to focus on:

*   Connectivity
*   Integration behaviour
*   Token structure and validation

Without needing full system integration.

### Important Validation Behaviour

If a request contains patient identifiers, they must match the `pat` claim.

For example:

```http
GET /fhir/r4/Patient?identifier=https://fhir.nhs.uk/Id/nhs-number|9999999999
```

Then:

```json
"pat": {
  "nhs": "9999999999"
}
```

✅ Valid: request and token match  
❌ Invalid: mismatch between request and `pat.nhs`

Requests will be rejected if the token and query context do not align.

## Not in Patient Context

### When to Use

Use a **non‑patient context token** when performing **system‑level or administrative operations**, where no specific Subject of Care is in scope.

Typical examples:

- Registering a Subject of Care  
- Pre‑loading or updating records  
- System‑initiated processes  

### Required Claims

| Claim | Requirement |
|------|-----------|
| `usr.rol` | `4` (system / robot) or `5` (writer / manager) |
| `rsn` | Appropriate reason for access (context‑dependent) |
| `pat` | **Must NOT be present** |

### Key Behaviour

- These tokens represent **non‑interactive operations**
- No patient context is assumed or enforced
- Requests must not include patient‑specific validation tied to a `pat` claim

## User (`usr`) Claim Guidance

The `usr` claim represents the **end user on whose behalf the request is being made**. It is used for **auditing** and must accurately reflect the consuming system’s user context.

### Structure

```json
"usr": {
  "rol": "string",  // role code
  "giv": "string",  // user's given name
  "fam": "string",  // user's family name
  "org": "string",  // ODS code of the organisation operating the system
  "ids": [
    {
      "sys": "string", // use LCL:{odsCode}
      "idc": "string"  // unique identifier for the user (e.g. email or system ID)
    }
  ]
}
```

### Field Guidance

*   **rol**  
    Must align with the role requirements defined for the token context (see sections above).

*   **giv / fam**  
    Should reflect the **actual user’s name** where available. These are used for audit and traceability.

*   **org**  
    Must be the **ODS code of the organisation operating the system** making the request (not necessarily the user’s employer, if different).

*   **ids.sys**  
    Must follow the format:
    ```text
    LCL:{odsCode}
    ```

*   **ids.idc**  
    Must be a **unique identifier for the user within the system**.  
    Examples:
    *   Email address
    *   Username
    *   Internal system ID

### Production Requirements

In **production environments**, the `usr` claim **must be populated with real user data**:

*   It must represent the **actual user performing the action** in the consuming system
*   It must not contain shared, generic, or system-level identities
*   It must align with the **active session and audit trail** in the calling application

This ensures:

*   Accurate attribution of actions
*   Correct enforcement of access controls
*   Reliable auditability across organisations

### Non‑Production Guidance

In **non‑production environments** (e.g. hackdays, testing):

*   The `usr` claim **may use fixed or hard‑coded values**
*   These values should still be **consistent and well-formed**
*   You should avoid changing them unnecessarily during a session to simplify debugging

This allows teams to focus on:

*   Connectivity
*   Integration behaviour
*   Token structure and validation

Without needing full user identity integration.

### Summary

*   `usr` always represents the **actor behind the request**
*   In **production**, it must reflect the **real end user**
*   In **non‑production**, **static test values are acceptable**
*   All fields must remain **internally consistent** (especially ODS codes and identifiers)

## Choosing the Correct Token

| Scenario | Token Type |
|--------|----------|
| Viewing or retrieving patient data from the platform | ✅ In patient context |
| Tracing or validating NHS Numbers in non production environments | ✅ Not in patient context |
| System‑driven updates or provisioning (e.g publishing data to a MODS Adapter) | can use ✅ Not in patient context or In patient context |
| Patient registration in non-production environments | can use ✅ Not in patient context or In patient context |
| Connectivity testing | ✅ Not in patient context |

> General advice is to follow the code examples which include token acquisition snippets that will work in non-production environments

## Summary of Rules

### In Patient Context

✅ `usr.rol = 1`  
✅ `rsn = 1.1`  
✅ `pat` **must be present**  
✅ `pat` must match request data  

### Not in Patient Context

✅ `usr.rol = 4` or `5`  
✅ `pat` **must not be present**  
✅ Used for system or administrative operations.

## Why This Matters

Tokens are validated:

- At the point of issuance  
- On every API request  

They determine:
- Whether a request is allowed  
- Whether it is correctly scoped  
- How it is audited  

Incorrect token usage can result in:

- Request rejection  
- Audit inconsistencies  
- Violations of access control policy

## Related Pages

- [[Authentication – Getting a JSON Web Token]]  
- [[Authentication – Configuring Mutual TLS]]  
- [[Examples – MODS Adapter – Retrieving an About Me]] 
- [[Examples – MODS Adapter – Publishing an About Me]] 
- [[Examples – MODS Adapter – Registering a Patient]]
