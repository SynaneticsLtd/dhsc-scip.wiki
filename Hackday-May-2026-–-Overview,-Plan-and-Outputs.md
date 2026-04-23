## Overview

This page documents the May 2026 SCIP / MODS hackday, focused on testing the **technical feasibility of DSCR provider integration with the MODS Adapter and central SCIP platform**.

The event brings together DSCR providers, MODS Adapter engineers, and the SCIP technical team to validate end‑to‑end data flows using synthetic data. The hackday is structured as a **hands‑on engineering workshop**, not a demonstration, and aims to generate practical evidence of MODS onboarding readiness, alongside clear learnings and next steps.

## Where and When

*   **Date:** 26th and 27th May 2026
*   **Duration:** 1–2 days
*   **Format:** Technical workshop / hackday
*   **Location(s):**  
    26th May: **NHS England, 7 and 8 Wellington Place, Leeds LS1 4AP**  
    27th May: **Synanetics, Equity House, The Bourse, Boar Lane, Leeds LS1 5EQ**

## Attendees

### Participants

*   DSCR (Digital Social Care Record) provider engineering and development staff
*   MODS Adapter engineering team
*   SCIP technical team

### Roles

*   **Workshop facilitator** – leads sessions, manages flow and objectives
*   **Engineers** – perform hands‑on integration, data submission, and debugging
*   **Assessors / observers** – capture outcomes, issues, and readiness indicators

Technical attendance is essential; this is a working engineering session rather than a show‑and‑tell.

## Purpose and Expected Outcomes

### Purpose

The primary purpose of the hackday is to **test and validate MODS Adapter feasibility** with selected DSCR providers by exercising real integration flows using synthetic data.

Specifically, the workshop aims to validate:

*   The **core registration process** (MODS Subject of Care creation and update)
*   The sharing of **MODS About Me** components via the platform’s FHIR APIs
*   The **end‑to‑end data flow** from  
    **DSCR → MODS Adapter → FHIR Store Cache → SCIP Platform**

All data used during the workshop will be synthetically generated, but must originate from and be sent by the DSCR providers’ systems.

### Expected Outcomes

By the end of the hackday, participants should have:

*   Practical evidence of successful data submission and retrieval
*   A clear understanding of gaps, blockers, or technical debt
*   An assessment of readiness against MODS onboarding criteria
*   Identified improvements to documentation, tooling, or the MODS Adapter itself

## Planned Activities

During the hackday, participants plan to complete the following activities.

### Demonstrating Data Provision

Each participating DSCR provider will:

*   Use a MODS Adapter and the central platform to
    *   Register a **MODS Subject of Care**
    *   Publish a **MODS About Me**

This validates the ability to push MODS‑compliant data into the adapter and through to the SCIP platform.

### Demonstrating Data Consumption

Participants will also:

*   Retrieve a **MODS About Me** from the central platform
*   Display the retrieved data within their test system

This demonstrates bidirectional use of the platform and supports validation of real consumption scenarios.

### Resources Provided to Participants

Participants will be provided with:

*   A MODS Adapter HTTPS endpoint and authentication details
*   API and data flow documentation
*   Synthetic test data sets, to be loaded into participant test environments

## Requirements and Capabilities Confirmation

### Data Requirements

Participants must, at a minimum:

*   Support **all mandatory and non‑mandatory fields** for:
    *   MODS Subject of Care
    *   MODS About Me

### Data Conversion Capability

Participants should have a high level of confidence that their systems can:

*   Generate MODS Subject of Care and MODS About Me JSON structures
*   Conform to the **prototype MODS API standard**

### Test Environment Requirements

Participants must have, or be able to provision:

*   A test instance of their system
*   The ability to make HTTPS requests to
    *   Cloud‑hosted API endpoints
    *   Endpoints accessible over the public internet

### Test Data Preparation

Participants must be able to:

*   Load synthetic test data (provided by SCIP) in advance
*   Create all required data elements for both MODS Subject of Care and About Me
*   Ensure data is prepared before the event begins
*   Confirm that successful connections have been made to the platform

## Pre‑Workshop Preparation

### For DSCR Providers

Before the hackday, DSCR providers are expected to:

*   Be onboarded onto the Social Care Interoperability Platform (see: [[Onboarding – Access and Credentials]])
*   Review MODS API and FHIR specifications
*   Load synthetic data packs into a test environment
*   Validate the ability to locally generate:
    *   Subject of Care (Patient)
    *   About Me resources
*   Test connectivity between their systems and the platform
*   Confirm availability of technical staff
*   Identify and raise internal blockers early

### For SCIP and MODS Teams

The platform teams will:

*   Provide API documentation and sandbox access
*   Supply synthetic data packs
*   Prepare test endpoints, authentication, and logging
*   Confirm monitoring and validation tooling is operational

## Workshop Agenda

### Day 1

*   Sending Subject of Care registration data through the MODS Adapter
*   Retrieving an About Me from another attendee
*   Validation within the SCIP platform
*   Troubleshooting, issues, and assessment
*   Demonstrations

### Day 2 – Reflection, Learnings, Feedback

*   What went well?
*   What were the challenges?

## Outputs and Deliverables

### From DSCR Providers

*   Evidence of successful API submissions
*   Identified issues and technical debt
*   Readiness assessment against MODS onboarding criteria

### From MODS / SCIP Teams

*   Provider integration assessment reports
*   Recommended actions per provider
*   Identified enhancements to the MODS Adapter or documentation

## Success Criteria

A DSCR provider will be considered successfully engaged if they can:

*   Generate and push a **MODS Subject of Care** via the MODS Adapter
*   Generate and push **MODS About Me** resources
*   Consume **MODS About Me** data from at least one other participant
*   **Stretch goal:** Pub/Sub using either secondary care hospital admission or secondary care appointment booking event data. 

## Follow‑Up Activities

Post‑hackday activities may include:

*   Provider‑specific remediation plans
*   Additional deep‑dive technical sessions
*   Agreement on next integration and onboarding milestones