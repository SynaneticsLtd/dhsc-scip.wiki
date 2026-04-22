## Overview

All interactions between MODS‑based systems and SCIP occur through **explicit transformation steps**:

*   Incoming MODS payloads are transformed into **FHIR‑compliant structures** before any platform processing occurs.
*   Outbound FHIR responses are transformed back into **MODS‑aligned representations** before being returned to the caller.

This approach is implemented using a **shared, centrally managed catalogue** of FHIR `ConceptMap` and `StructureMap` resources. These artefacts are published as canonical FHIR resources and executed using standard FHIR operations. As a result, transformation logic is **externalised, inspectable, reusable, and consistent across the platform**. 

### In a nutshell...

![MODS Adapter Infographic](./assets/mods-adapter-infographic.png)

## Architectural Intent

The transformation architecture is designed to ensure that:

*   No service hard‑codes field mappings or value translations
*   No bespoke integration logic is required per use case
*   All participants benefit from the same governed mappings
*   Transformation rules evolve independently of application code

Transformation is therefore treated as **infrastructure capability**, not application logic.

## Shared Mapping Catalogue

At the centre of the approach is a **shared mapping catalogue**, implemented using standard FHIR resources.

### ConceptMaps

`ConceptMap` resources are used for **map discovery**. They act as lookup tables that answer the question:

> “Given this MODS data class or FHIR resource type, which StructureMap should be applied?”

ConceptMaps are resolved using the standard FHIR `$translate` operation, allowing any compliant client to discover the appropriate transformation blueprint dynamically. 

### StructureMaps

`StructureMap` resources define the **field‑level transformation logic** between structures. They are the executable blueprints that describe:

*   Source and target structures
*   Field‑by‑field mappings
*   Conditional logic and derived values

StructureMaps are executed using the standard FHIR `$transform` operation. Because they conform to the FHIR specification, **any service capable of invoking `$transform` can apply the same mappings**. Nothing is hard‑wired into the MODS Adapter itself.

### Canonical Repository

All ConceptMaps, StructureMaps, and related definitions are stored in a **central repository** and published as canonical FHIR artefacts.

Key properties of the repository:

*   Accessible over HTTPS
*   Discoverable via standard FHIR operations
*   Versioned and inspectable
*   Shared across all platform services

As long as a system can call `$translate` and `$transform`, it can execute the same transformation logic as any other component on the platform.

## Transformation Pipeline

### MODS → FHIR

```mermaid
sequenceDiagram
    participant Service as FHIR Action
    participant Before as FHIR Before Hook
    participant Translate as ConceptMap Translate
    participant Transform as transform.apply
    participant Catalog as Canonical Cache

    Service-->>Before: MODS data class request (body + dataClass metadata)
    Before->>Before: Ensure meta.attributes includes transform hints
    alt Explicit map provided
        Before->>Before: Use mad-transform-map-uri attribute
    else Resolve via ConceptMap
        Before->>Translate: translate (MODS code -> StructureMap URL)
        Translate-->>Before: StructureMap canonical URL
    end
    Before->>Transform: apply {source: StructureMap URL, content: MODS payload}
    Transform->>Catalog: Fetch/Cache canonical StructureMap/ConceptMap/StructureDefinition
    Catalog-->>Transform: Artefacts for transform engine
    Transform-->>Before: FHIR resource (Parameters/Task/etc.)
    Before-->>Service: FHIR payload stored in ctx.locals.transformed
```

When a MODS payload is received:

1.  The MODS data class code (or override attribute) is used to resolve the correct `StructureMap` via a `ConceptMap`.
2.  The Transform service builds a `$transform` request containing:
    *   The canonical StructureMap URI
    *   The MODS payload as input content
3.  The transformation engine executes the map and produces a clean FHIR resource.
4.  The transformed FHIR resource is forwarded for platform processing.

### FHIR → MODS

```mermaid
sequenceDiagram
    participant Mods as MODS Service Action
    participant After as MODS After Hook
    participant Translate as ConceptMap Translate
    participant Transform as transform.apply
    participant Catalog as Canonical Cache

    Mods-->>After: FHIR resource from action (e.g. Parameters/Patient)
    After->>After: Inspect meta.tags for StructureMap code
    alt Tag missing
        After->>Translate: translate (resourceType -> StructureMap code)
        Translate-->>After: StructureMap canonical URL
    end
    After->>Transform: apply {source: StructureMap URL, content: FHIR resource}
    Transform->>Catalog: Resolve StructureMap/ConceptMap/StructureDefinition URLs
    Catalog-->>Transform: Cached or newly fetched artefacts
    Transform-->>After: MODS data class payload
    After-->>Mods: Transformed MODS response (resourceType/meta stripped)
```

When a FHIR response is returned:

1.  The adapter determines the correct StructureMap:
    *   Via a `meta` tag on the resource, or
    *   Via ConceptMap lookup based on the FHIR resource type
2.  The Transform service executes the reverse `$transform` operation.
3.  Platform‑specific metadata is stripped where appropriate.
4.  The resulting MODS‑aligned structure is returned to the caller.

Both directions use the **same shared mapping catalogue**, ensuring symmetry and consistency.

## Transformation Execution Model

### Canonical Artefact Caching

The Transform service lazily fetches and caches:

*   `StructureMap`
*   `StructureDefinition`
*   `ConceptMap`

Artefacts are cached in memory, and resolver logic ensures that referenced artefacts are available to the transformation engine without repeated network calls. This keeps transformation fast while remaining dynamically updatable.

### Hook‑Based Invocation

Transformation is wired into request and response pipelines via **before‑hooks** and **after‑hooks**:

*   **Ingress hooks** ensure MODS payloads are transformed into FHIR before persistence or downstream calls.
*   **Egress hooks** ensure FHIR responses are normalised back into MODS before returning to callers.

This guarantees that all payloads entering or leaving the adapter boundary are in the expected representation.

## Error Handling and Diagnostics

The transformation layer applies explicit and predictable error behaviour:

*   Missing or invalid parameters result in **FHIR `OperationOutcome`‑aligned errors**
*   Transformation failures are logged and surfaced with HTTP 500 semantics
*   Canonical artefact resolution failures are raised explicitly to allow rapid diagnosis

Tracking identifiers are preserved end‑to‑end to support audit and troubleshooting across transformation boundaries.

## Standards Alignment

The transformation architecture is built entirely on recognised standards:

*   **FHIR R4** for transformation execution (`$transform`, `StructureMap`, `ConceptMap`)
*   **MODS** as the social care domain model
*   Canonical FHIR publication for governance and reuse

This avoids proprietary transformation tooling and ensures portability, transparency, and long‑term maintainability.