## Overview

This page describes the core architecture of the **Social Care Interoperability Platform (SCIP)** from a technical perspective. It focuses on the platform’s **federated design**, core services, standards alignment, and security model.

The platform is designed to enable **secure, standards‑based interoperability** between health and adult social care systems without centralising care data or tightly coupling participants. By combining strong identity controls, standards‑based transformation, and carefully scoped central services, it enables targeted data access without centralising care records or tightly coupling participant systems, via point-to-point integrations.

## Architectural Principles

The platform architecture is guided by the following principles:

*   **Federation over centralisation**  
    Care data remains in source systems wherever possible; the platform coordinates access rather than acting as a system of record.

*   **Strong trust boundaries**  
    All interactions are authenticated, authorised, and auditable at both transport and application layers.

*   **Standards first**  
    Interoperability is achieved primarily through established standards (FHIR, MODS), with explicit transformation where required.

*   **Loose coupling**  
    Participants integrate once with the platform rather than point‑to‑point with each other.

## Logical Architecture

![SCIP - C4 Context Diagram](https://github.com/SynaneticsLtd/dhsc-scip/wiki/assets/scip-context.png)

At a logical level, the platform sits between:

*   **Data Consumers** — systems that request or consume data
*   **Data Providers** — systems that hold and expose data
*   **Platform core services** — responsible for identity, routing, transformation, aggregation, and audit

The platform **does not require providers and consumers to know about each other directly**. Instead, it mediates interactions based on registration, configuration, and record location.

## Core Platform Components

![SCIP - C4 Container Diagram](https://github.com/SynaneticsLtd/dhsc-scip/wiki/assets/scip-container.png)

### API Gateway

The API Gateway is the **single ingress point** for all participant traffic. It is responsible for:

*   Enforcing mutual TLS (mTLS)
*   Validating JSON Web Tokens (JWTs)
*   Applying coarse‑grained access control
*   Routing requests to internal services

No platform services are exposed directly to participants.

### Identity and Access Management (IAM)

IAM is responsible for **participant and request‑level authorisation**. It:

*   Issues JWTs to authenticated participants
*   Validates signed authentication assertions
*   Enforces role‑ and reason‑based access controls

IAM operates as a prerequisite for all platform interactions.

### Configuration Service

The Configuration service holds **non‑secret participant metadata**, including:

*   Registered Data Consumers and Data Providers
*   Endpoint details
*   Public keys and certificate references

It underpins authentication, routing, and trust establishment while explicitly excluding shared secrets.

### MODS Adapter

The MODS Adapter provides a **boundary layer** for social care systems. Its purpose is to:

*   Accept MODS‑formatted payloads
*   Transform MODS data into FHIR resources using defined mappings
*   Abstract FHIR complexity away from upstream systems

The adapter supports both **on‑demand transformation** and **cached data access** patterns.

### FHIR Transform Service

The FHIR Transform Service performs **explicit, versioned data transformations** using FHIR `StructureMap` resources.

Key characteristics:

*   Transform logic is externalised and inspectable
*   Mappings are reusable across services
*   Transformation can evolve independently of consumers and providers

### FHIR Server

The FHIR Server acts as a **secure, platform‑managed cache** for selected FHIR resources. It:

*   Stores transformed provider data where appropriate
*   Enables controlled access without direct coupling to provider systems
*   Acts as a proxy to cached data when fulfilling requests

The server is not intended as a long‑term clinical record store.

### Master Data Management and Record Location

These services manage **centrally held reference information**, including:

*   Master patient records
*   Links or pointers to data held by providers

They allow the platform to determine **which providers may hold data** for a given subject of care, without storing the care data itself.

### Aggregation and Dispatch

Aggregation services coordinate requests that need to be fulfilled by multiple providers. They:

*   Resolve relevant providers using record location and configuration
*   Dispatch requests accordingly
*   Aggregate responses into a single result when required

This capability underpins request fan‑out while preserving provider autonomy.

### Metadata and Terminology Services

The Metadata service provides a **central source of truth** for:

*   FHIR `StructureMap` resources
*   Code systems and value sets

It supports consistent interpretation of coded data, validation, and translation between local and standardised representations across the platform.

### Audit

The Audit service provides **end‑to‑end traceability**. It records:

*   Request and response metadata
*   Participant and user identifiers
*   Timing and outcome information

Audit data is generated centrally and is independent of participant systems.

## Standards Alignment

The platform is built on established interoperability standards:

*   **FHIR (R4)** for healthcare data exchange, including core administrative and clinical resources
*   **MODS (Minimum Operational Data Standard)** for adult social care concepts such as Subject of Care, Care Worker, and Care Organisation

Transformation between MODS and FHIR is an explicit architectural concern, not an incidental one.

## Security Model

The platform enforces a **Trusted Client Model** across three layers.

### Boundary Protection

*   Inbound and outbound traffic is restricted to known participant IP addresses
*   Firewall rules are dynamically managed per participant
*   Access is fully revoked when a participant is disabled

### Public Key Infrastructure (PKI)

The platform operates its own PKI to:

*   Issue client certificates for mTLS
*   Issue signing certificates for IAM assertions
*   Validate all inbound and outbound connections

Certificates are integral to both transport security and identity.

### Identity and Access Control

All platform interactions require:

*   A valid, unexpired JWT
*   Tokens signed using keys issued during onboarding
*   Verification against participant public keys held in configuration

Token validation is mandatory for every request.
