## Overview

This page outlines the July 2026 SCIP Hack Day, which focuses on assessing the **technical feasibility of integrating Shared Care Records with the central SCIP platform using synthetic DSCR software**.

The session brings together Shared Care Record providers and the SCIP technical team to collaboratively validate end-to-end data flows using synthetic data. Structured as a **hands-on engineering workshop rather than a demonstration**, the hack day is designed to produce practical evidence of integration capability, as well as to capture key learnings, challenges, and recommended next steps.

## Where and When

* **Date:** 20th July 2026  
* **Duration:** 1 day  
* **Format:** Technical workshop / hack day  
* **Location:**  
  20th July: **The Library, NHS England, 7 and 8 Wellington Place, Leeds LS1 4AP**

## Attendees

### Participants

- Shared Care Record provider engineers, architects, and development teams  
- MODS Adapter engineering team  
- SCIP technical team  

### Roles

- Workshop facilitator – leads sessions and ensures alignment with objectives, timelines, and outcomes  
- Engineers – carry out hands-on integration, data submission, troubleshooting, and validation  
- Assessors / observers – document outcomes, issues, and indicators of technical readiness  

Technical participation is essential. This is a working engineering session focused on hands-on collaboration and integration. It is not intended as a show and tell or sales forum.

## Purpose, Objectives and Expected Outcomes

### Purpose

The SCIP Hack Day is designed to validate the **technical feasibility of integrating Shared Care Record platforms with the central SCIP ecosystem** using synthetic data and services.

The event focuses on proving that key information flows, including documents, events, and structured data, can be exchanged reliably and surfaced effectively across organisational boundaries. It is a hands-on engineering exercise intended to generate practical evidence of integration capability, alongside clear findings on readiness, gaps, and next steps.

This work is grounded in a set of real-world health and social care challenges, outlined below, which the integration scenarios are intended to address.

### Use Cases

The hack day scenarios are based on priority information sharing challenges across health and social care.

#### 1. Transfers of Care
Information exchange between care providers and hospitals is currently fragmented and often paper-based, resulting in inefficiencies and patient safety risks. Critical information such as care needs, medications, and preferences is frequently lost, delayed, or unavailable at the point of admission or discharge. This leads to duplicated effort, reliance on manual follow-up, and inconsistent discharge information, particularly after longer stays where care needs may have changed.

From a Shared Care Record perspective, care providers also have limited visibility of a person’s hospital stay, and discharge information is typically brief, inconsistent, and lacking detail, particularly regarding medications and changes in care needs.

#### 2. Access to Social Care Information at Admission
At the point of hospital admission, key social care information such as housing status, baseline mobility, and existing care arrangements is often not readily accessible. This lack of visibility delays discharge planning and forces reliance on manual information gathering. Providing structured, timely access to this information would enable earlier planning and reduce downstream delays.

#### 3. Multi-Agency Information Sharing (Outpatient Appointments)
Communication of outpatient appointments to care providers is typically handled via postal correspondence. This introduces delays, increases administrative burden through manual data entry, and limits the time available to coordinate transport, staffing, and support for individuals.

### Objectives

The following objectives define the integration scenarios to be tested during the hack day, with each mapped to the use cases above:

1. **Hospital Passport Document Sharing** *(Supports Use Cases 1 and 2 – Quick Win)*  
   Enable hospital passport style documents to be made available to Shared Care Record platforms via FHIR (R4 and STU3) DocumentReference resources. This supports improved visibility of baseline needs and care context at admission and during transfers of care.  
   **Note:** The SCIP environment used for this event is not an NRL producer but has comparable document discovery capabilities.

2. **Discharge Summary Consumption** *(Supports Use Case 1 – Quick Win)*  
   Validate the provision of discharge summary documents from Shared Care Record platforms for consumption by a synthetic DSCR service. This aims to improve the consistency, completeness, and availability of discharge information.  
   **Note:** The SCIP environment used for this event is not an NRL consumer.

3. **Event Subscription (Optional)** *(Supports Use Cases 1 and 3)*  
   Demonstrate subscription to key events, such as inpatient admissions and appointment scheduling, by the DSCR simulator using FHIR Subscriptions. This supports timely awareness of care transitions and reduces reliance on manual communication.

4. **Structured Data Integration (Optional)** *(Supports Use Cases 1 and 2)*  
   Explore consumption of structured data from SCIP using FHIR R4 MODS profiles, enabling richer and more consistent data sharing to support care planning and coordination.

5. **End-to-End Referral Flow (Stretch Goal)** *(Supports Use Cases 1 and 2)*  
   Demonstrate a complete care home to hospital referral workflow, initiated from the DSCR simulator using SCIP’s FHIR $process-message operation, supporting more seamless and digitally enabled transfers of care.

All data used during the workshop will be synthetically generated. Synthetic DSCR FHIR data stores will be connected to a prototype SCIP environment deployed specifically for the event, supporting both data provision and data consumption scenarios.  

Where applicable, data consumed by Shared Care Record platforms should be surfaced within their user interfaces, such as portals or care record views, to demonstrate successful integration.

### Expected Outcomes

By the end of the hack day, participants should have:

- Practical evidence of successful document retrieval and consumption via FHIR DocumentReference, particularly for hospital passport and discharge summary use cases  
- Working examples of event-driven integration, with FHIR Subscriptions used to surface inpatient admission and appointment scheduling events, where supported
- Initial validation of structured data exchange using https://ig.phase2.scip.synanetics.cloud/, where supported  
- Evidence of data visibility within Shared Care Record user interfaces, confirming that consumed data can be surfaced effectively to end users  
- A clear understanding of integration gaps, blockers, and technical constraints across participating systems  
- Identified interoperability challenges, including differences in FHIR implementation, document handling, and event consumption  
- Identified improvements to documentation, tooling, and platform capabilities to inform future platform architecture  

## Planned Activities

During the hack day, participants will complete the following activities.

### Demonstrating Data Provision

Each participating Shared Care Record provider will:

- Use the SCIP platform to register patients
- Use the SCIP platform and their own Shared Care Record solution to  
  - Make documents available for retrieval by a connected consumer  

This validates the ability to provide documents using the SCIP platform for downstream consumption.

👉 See: [Data Provider - Register a Patient](Examples-–-Data-Provider-–-Registering-a-Patient) 

### Demonstrating Data Consumption

Participants will also:

- Retrieve Hospital Passport or and Discharge Summary documents from the SCIP platform  
- Surface retrieved documents within their respective user interfaces, for example Shared Care Record portals or DSCR applications    

This demonstrates effective document consumption and visibility across participating systems.

### Demonstrating Event Subscription (Optional)

> Only where FHIR Subscription capability exists in the Shared Care Record platform

Participants will:

- Configure FHIR Subscriptions to receive event notifications from SCIP  
- Receive and process events such as:  
  - Inpatient admissions  
  - Discharges  
  - Appointment scheduling updates  

This validates the ability to consume event-driven notifications and support timely awareness of care transitions.

👉 See: [Placing a Subscription (Referrer)](Examples-–-MODS-Adapter-–-Urgent-Care-Home-to-Hospital-Referral#step-3-placing-a-subscription-referrer)  
👉 See: [Publishing a Subscription Notification (Referral Recipient)](Examples-–-MODS-Adapter-–-Urgent-Care-Home-to-Hospital-Referral#step-4-sending-a-subscription-notification-referral-recipient)

### Demonstrating Structured Data Integration (Optional)

Participants will:

- Retrieve structured data from SCIP using https://ig.phase2.scip.synanetics.cloud/  
- Process and map structured data elements within their local systems  
- Surface relevant structured information within user interfaces, where appropriate  

This validates the ability to consume and use structured data to support more consistent information sharing across systems.

### Demonstrating End-to-End Referral (Optional – Stretch Goal)

> Only where FHIR Messaging capability exists within the Shared Care Record platform

Participants will:

- Initiate a care home to hospital referral from the DSCR simulator using SCIP’s FHIR $process-message operation  
- Submit referral information to the SCIP platform for processing  
- Validate receipt and handling of the referral within the target system  

This validates the ability to support end-to-end, message-based workflows for digitally enabled transfers of care.

👉 See: [[Examples – MODS Adapter – Urgent Care Home to Hospital Referral]]

## Resources Provided to Participants

Before the event, participants will be provided with:

* Authentication details to connect to SCIP as a Data Consumer and, optionally, as a Data Provider  
  - At a minimum, participants will require Data Consumer access to the platform (👉: [[Onboarding – Access and Credentials]])  
* API and data flow documentation  
* Synthetic test data sets, which can be loaded into participant test environments  

## Requirements and Capabilities Confirmation

### Data Requirements

Participants must, at a minimum:

* Support **FHIR DocumentReference** for both data provision and data consumption  
* Be able to serve the files or attachments that the FHIR DocumentReference resources reference  
* Be able to make HTTPS requests using Mutual TLS (👉: [[Onboarding – Access and Credentials]])  

### Test Environment Requirements

Participants must have, or be able to provision:

* A test instance of their system  
* The ability to make HTTPS requests to:  
  * Cloud-hosted API endpoints  
  * Endpoints accessible over the public internet  

### Test Data Preparation

Participants must be able to:

* Load synthetic test data provided by SCIP in advance, where required. This will include:  
  - Test patient records that can be successfully traced against the test instance of the NHS PDS FHIR API  
* Create synthetic Discharge Summaries or Transfer of Care documents in their Shared Care Record systems  
* Ensure data is prepared before the event begins, where required  
* Confirm that successful connections have been made to the platform  

## Pre-Workshop Preparation

Before the hack day, attendees are expected to:

* Be onboarded onto the Social Care Interoperability Platform (👉: [[Onboarding – Access and Credentials]])  
* Review https://ig.phase2.scip.synanetics.cloud/  
* Load synthetic data packs into a test environment where required  
* Validate the ability to locally generate Discharge Summaries or Transfer of Care documents  
* Test connectivity between their systems and the platform  
* Confirm availability of technical staff  
* Identify and raise internal blockers early  

> Optional activities will require development work in advance of the event. Participants considering these options should contact the SCIP technical team as soon as possible.  

> It is advisable that participants work with the SCIP technical team to carry out API-level document provision and consumption testing prior to the event.  

### For SCIP and MODS Teams

The platform teams will:

* Provide API documentation and sandbox access  
* Supply synthetic data packs  
* Prepare test endpoints, authentication, and logging  
* Confirm monitoring and validation tooling is operational  

## Workshop Agenda

### 10.00 – 15.30

> The majority of the session will focus primarily on implementation. Participants are encouraged to complete as much [preparation work](#pre-workshop-preparation) as possible in advance of the day.

* Complete and verify hack day tasks  
* Troubleshooting, issue resolution, and assessment  

### 15.30 – 16.00

* Presentations and demonstrations  

## Success Criteria

The hack day will be considered successful if participants can demonstrate the following:

### Core Success Criteria

* Successful **consumption of a Hospital Passport document** via the SCIP platform, with display in a Shared Care Record user interface  
* Successful **provision of a Discharge Summary or Transfer of Care document (PDF)** via SCIP, with retrieval and display in the synthetic DSCR user interface  

These represent the primary quick win objectives and evidence of effective document exchange.

### Stretch Success Criteria

* Demonstration of **event-driven integration** via FHIR Subscriptions, with notification data such as admissions or appointments received and surfaced within the synthetic DSCR user interface  
* Successful **consumption and display of structured data** using https://ig.phase2.scip.synanetics.cloud/ within a Shared Care Record user interface  
* Demonstration of an **end-to-end referral workflow**, where a referral is initiated from the synthetic DSCR user interface, transmitted via SCIP, and received by a target system, with evidence of message receipt at the integration or API layer  

## Follow-Up Activities

Post-hack day activities will include:

* A virtual follow-up meeting to review outcomes, capture feedback, and discuss next steps related to the technology and platform  
