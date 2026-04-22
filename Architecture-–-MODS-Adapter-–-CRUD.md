## Overview

This page describes how the **Social Care Interoperability Platform (SCIP)** supports the **creation, retrieval, and updating of data** using a consistent, standards‑aligned approach.

The platform enables systems using **MODS‑based representations** to interact with a **FHIR‑backed data store** without being exposed to underlying interoperability complexity. All operations follow a predictable, traceable pattern that preserves standards compliance, observability, and data consistency.

At the time of writing, SCIP supports **read** and **upsert (create or update)** operations through a common interaction model:

*   Requests enter the platform via the **MODS API**
*   MODS‑shaped payloads are **translated into FHIR**
*   Data is stored or retrieved from the **FHIR Store**
*   Responses are **translated back into MODS** before being returned to the caller

This approach allows partner systems to work with familiar MODS structures while benefiting from a **standards‑based FHIR data store** underneath. All requests are stamped with tracking identifiers to ensure end‑to‑end traceability.

## Design Principles

The read and upsert flows are built around the following principles:

*   **Standards alignment** – FHIR is used as the canonical data representation
*   **Separation of concerns** – MODS clients are insulated from FHIR internals
*   **Consistency** – Read and write flows use the same transformation mechanics
*   **Traceability** – Correlation and request identifiers are preserved throughout
*   **Deterministic transformation** – Explicit ConceptMap and StructureMap usage

Together, these principles provide a stable, predictable integration model across organisations.

## Read Data Flow

```mermaid
sequenceDiagram
    autonumber
    participant Client as MODS API Client
    participant Gateway as API Gateway
    participant Mods as MODS Service
    participant Fhir as FHIR Service
    participant Transform as Transform Service
    participant FHIRSTORE as FHIRSTORE

    Client->>Gateway: GET /mods/v1/:parent/:dataClass/:id
    Gateway->>Mods: mods.read (correlation + request IDs)
    Mods->>Fhir: fhir.read (id, parent/data class metadata)
    activate Fhir
    Fhir->>Transform: transform.apply (MODS payload → FHIR resource)
    Transform-->>Fhir: FHIR resource staged in ctx.locals.transformed
    Fhir->>FHIRSTORE: fhirstore.read(resourceType, resourceID)
    FHIRSTORE-->>Fhir: FHIR resource
    deactivate Fhir
    Fhir-->>Mods: FHIR resource
    Mods->>Transform: transform.apply (FHIR resource → MODS data class)
    Transform-->>Mods: MODS-formatted payload
    Mods-->>Gateway: MODS response (resourceType/meta stripped)
    Gateway-->>Client: HTTP 200 + tracking headers
```

### Summary

Read requests retrieve data from the platform while maintaining consistent identifiers and mappings.

At a high level:

1.  A client requests a record using the **MODS API**
2.  The request is labelled for correlation and tracking
3.  The MODS service prepares a FHIR‑shaped lookup
4.  The FHIR Store retrieves the canonical record
5.  The response is translated back into MODS and returned

This ensures clients always receive data in the expected MODS format, even though the platform operates on FHIR internally.

## Upsert (Create or Update) Data Flow

```mermaid
sequenceDiagram
    autonumber
    participant Client as MODS API Client
    participant Gateway as API Gateway
    participant Mods as MODS Service
    participant Fhir as FHIR Service
    participant Transform as Transform Service
    participant FHIRSTORE as FHIRSTORE

    Client->>Gateway: PUT /mods/v1/:parent/:dataClass/:id (MODS payload)
    Gateway->>Mods: mods.upsert (correlation/request IDs)
    Mods->>Fhir: fhir.upsert (MODS payload + metadata)
    activate Fhir
    Fhir->>Transform: transform.apply (MODS → FHIR resource)
    Transform-->>Fhir: FHIR payload stored in ctx.locals.transformed
    Fhir->>FHIRSTORE: fhirstore.update(resourceType, resourceID, body)
    FHIRSTORE-->>Fhir: Updated FHIR resource
    deactivate Fhir
    Fhir-->>Mods: FHIR resource
    Mods->>Transform: transform.apply (FHIR → MODS)
    Transform-->>Mods: MODS-formatted response
    Mods-->>Gateway: MODS payload (resourceType/meta removed)
    Gateway-->>Client: HTTP 200 + tracking headers
```

### Summary

Upsert operations allow DSCR participant systems to **create or update records** using MODS payloads, while ensuring the **FHIR Store remains the authoritative source of truth**.

At a high level:

1.  A DSCR participant submits a MODS document
2.  The payload is translated into FHIR
3.  The FHIR Store persists the resource
4.  The stored record is translated back into MODS
5.  The authoritative version is returned to the caller

This guarantees that all participants see the same stored representation of data.

## Transformation and Mapping

Both read and upsert flows rely on the same transformation mechanics:

*   **ConceptMap** – determines which mapping applies for the context
*   **StructureMap** – defines field‑level transformations
*   **Transform Service** – executes versioned, explicit transformations

This ensures symmetry between read and write operations and avoids drift between representations.

## Observability and Traceability

Across all operations:

*   Correlation IDs are applied at the Gateway
*   Identifiers are preserved through MODS, FHIR, and storage layers
*   Responses are returned with the same tracking metadata
*   All operations are auditable end‑to‑end

This supports debugging, monitoring, and cross‑organisation assurance.

## Outcome

The creates, reads, and updates model provides:

*   A **single, consistent integration pattern**
*   A **FHIR‑based canonical store**
*   MODS‑friendly interfaces for partner systems
*   Deterministic, auditable data exchange

The result is a reliable foundation for cross‑boundary information sharing that avoids bespoke integrations while remaining flexible for future extension.

## Supporting Documentation

*   [MODS API](https://bit.ly/mods-api)
*   [FHIR Implementation Guide](https://bit.ly/scip-fhir)
*   [[Architecture – MODS Adapter – Data Transformation]]
*   Authoritative mapping artefacts: [FHIR StructureMap Resources](https://ig.phase2.scip.synanetics.cloud/artifacts.html#terminology-structure-maps), [FHIR ConceptMap Resources](https://ig.phase2.scip.synanetics.cloud/artifacts.html#terminology-structure-maps)