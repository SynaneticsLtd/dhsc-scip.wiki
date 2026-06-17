## Overview

The pages in this section provide **illustrative examples** of how a consuming system may interact with the Social Care Interoperability Platform using a **MODS Adapter** or using **FHIR**.

Each example demonstrates the *shape of an end‑to‑end interaction*, from authentication through to application‑level handling of results. They are intended to support understanding, exploration, and learning, particularly in the context of hackdays and connectathons, rather than to prescribe a single correct implementation.

📢 **All person‑related information used in the examples (including NHS Numbers and demographics) is synthetic and provided solely for testing and demonstration purposes.**

## Purpose of the Examples

Collectively, these examples show how the platform supports a **federated approach to data access** across health and adult social care. They illustrate how organisations can:

*   Declare their relationship to a person through registration
*   Resolve identifiers such as NHS Numbers when required
*   Retrieve and interpret person‑centred information, such as an “About Me” record

Taken together, the examples demonstrate how the platform can enable **targeted, secure data exchange without centralising care records**, relying instead on registration, discovery, and request‑based access.

## How to Use These Examples

Each example follows a broadly consistent structure:

*   Confirm onboarding and secure connectivity (Mutual TLS)
*   Obtain an access token
*   Execute one or more platform or MODS Adapter requests
*   Process and interpret the result within the consuming application
*   Handle errors and edge cases appropriately

This consistency is intentional and reflects common integration patterns across the platform, while still allowing teams to adapt the approach to their own architectures and technology stacks.

## Overview of Available Examples

### Registering a Subject of Care

This example demonstrates how an organisation registers a **Subject of Care** via the MODS Adapter.

Registration does **not** move care data into the platform. Instead, it creates a **linkage** between a centrally held master patient index record and the organisation’s local subject of care, allowing the platform to understand which organisations may hold data for a given person. This registration process underpins the platform’s federated data model and informs future routing of data requests.

👉 See: [[Examples – MODS Adapter – Registering a Patient]]

### Tracing a Patient’s NHS Number

This example shows how a consuming application may perform a **patient trace** via the MODS Adapter to resolve an NHS Number from demographic details.

The flow demonstrates how trace requests are authenticated, processed, and returned, including scenarios where a unique match is found, no match is returned, or results are ambiguous. It highlights the need for applications to handle trace outcomes cautiously and in context, rather than assuming a single definitive result.

👉 See: [[Examples – MODS Adapter – Tracing a Patient's NHS Number]]

### Retrieving an “About Me” Record

This example illustrates how a consuming application retrieves an **“About Me”** record via the platform’s FHIR APIs and, where required, transforms the response using a MODS Adapter.

The example shows both direct consumption of FHIR responses and optional transformation into a MODS‑aligned structure, emphasising flexibility in how consuming systems choose to work with platform data depending on their needs and capabilities.

👉 See: [[Examples – MODS Adapter – Retrieving an About Me]]

### Registering a Patient (FHIR native Data Provider)

This example demonstrates how an organisation registers a patient (or patient contact) with SCIP using FHIR-native interactions.

Registration does not move care data into the platform. Instead, it establishes a linkage between a centrally managed master patient record and the organisation’s local patient record, enabling the platform to identify which organisations may hold data for a given individual. This underpins accurate identity matching and supports SCIP’s federated data model.

The interaction is implemented via a RESTful FHIR API and requires compliance with the SCIP FHIR Patient Profile. It is also used by the MODS Adapter, which abstracts FHIR complexity from DSCR systems, and occurs automatically for participants using Interweave Connect.

👉 See: [[Examples – Data Provider – Registering a Patient]]

### Urgent Care Home to Hospital Referral

This example demonstrates how a referral is created and sent from a Digital Social Care Record (DSCR) system to a hospital provider via SCIP using a MODS Adapter.

The interaction shows how care data is exchanged across organisational boundaries without being centrally stored. SCIP acts as a mediator, enabling secure, standardised data sharing between social care and secondary care systems while maintaining clear separation of responsibilities.

It highlights the end‑to‑end flow of a referral, including creation, submission, transformation between MODS and FHIR formats, and receipt by the hospital system. This illustrates how the platform supports interoperability, traceability, and coordinated care across organisations.

👉 See: [[Examples – MODS Adapter – Urgent Care Home to Hospital Referral]]

### Retrieving Patient Documents

This example demonstrates how a consuming application retrieves document metadata and content via SCIP.

The interaction shows how documents are accessed across organisational boundaries without being centrally stored. SCIP acts as a broker, federating requests to onboarded Data Providers and enabling secure, standardised access to records such as Hospital Passports and other documents.

It highlights the end‑to‑end flow of document retrieval, including querying for DocumentReference resources and retrieving associated Binary content. This illustrates how the platform supports a federated data model, enabling interoperability while allowing organisations to retain control of their data.

The example also reflects how the central platform exposes FHIR R4 APIs, while Data Providers may offer FHIR STU3 endpoints that can be queried directly, supporting flexible integration approaches.

👉 See: [[Examples – Data Consumer – Retrieving Patient Documents]]

### Retrieving FHIR Resources

This example demonstrates how a consuming application retrieves FHIR R4 resources via SCIP.

The interaction shows how data is accessed across organisational boundaries using a federated model, without being centrally stored. SCIP acts as a broker, enabling secure and standardised querying of data held by onboarded Data Providers using native FHIR semantics.

It highlights the end‑to‑end flow of resource retrieval, including the use of standard FHIR search parameters to filter results, and advanced query capabilities such as _include and _revinclude to retrieve related resources in a single interaction. This illustrates how the platform supports flexible, scalable data access patterns across multiple organisations.

The example also reflects how these search patterns can be applied consistently across different FHIR resource types, supporting interoperability and efficient data retrieval across the platform.

👉 See: [[Examples – Data Consumer – Retrieving FHIR Resources]]

## What These Examples Are (and Are Not)

These examples:

✅ Demonstrate supported capabilities and integration patterns  
✅ Show realistic end‑to‑end flows using synthetic data  
✅ Highlight areas requiring application‑level decision‑making

They do **not**:

❌ Define mandatory implementation approaches  
❌ Provide exhaustive API reference documentation  
❌ Replace formal specifications or onboarding guidance

Teams are encouraged to treat the examples as **starting points** and to adapt them as appropriate for their own systems and use cases.

## Relationship to Hackdays and Connectathons

The examples in this section are particularly relevant to hackdays and connectathon‑style events. They provide a shared reference for discussing capability, feasibility, and readiness, while still leaving space for experimentation and alternative approaches.

Participants are encouraged to build on these examples, note gaps or constraints, and feed learning back into platform documentation and design discussions.