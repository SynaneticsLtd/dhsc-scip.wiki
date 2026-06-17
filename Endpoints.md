## Overview

This page lists the Social Care Interoperability Platform Base Endpoint URLs that are referred to within this Wiki's examples, guides and hackday documentation. 

> All endpoints are non-production and for test/development purposes only

⚠️**Important:**  
The environments contain **synthetic** data only.  
**DO NOT** use these endpoints with live/production data.

## Endpoints

|Type|Base Endpoint URL|Notes
|----|-----------------|-----|
|Token|https://iam.phase2.scip.synanetics.cloud/token|Use in place of `PLATFORM_TOKEN_ENDPOINT_URL`|
|Platform FHIR|https://fhir.phase2.scip.synanetics.cloud/fhir/r4|Use in place of `PLATFORM_ENDPOINT_URL` or `PLATFORM_FHIR_ENDPOINT_URL`|
|Platform Document Content|https://fhir.phase2.scip.synanetics.cloud/fhir/document|Use in place of `PLATFORM_DOCUMENT_ENDPOINT_URL`|
|MODS Adapters|https://mods.dscrs.phase2.scip.synanetics.cloud/ODS_CODE/mods/v1|Where `ODS_CODE` is your `ODS_CODE`. Use in place of `MODS_ADAPTER_ENDPOINT_URL`|
|MODS Adapters - FHIR|https://fhir.dscrs.phase2.scip.synanetics.cloud/ODS_CODE/fhir/r4|Where `ODS_CODE` is your `ODS_CODE`. Use in place of `MODS_ADAPTER_ENDPOINT_URL` in examples that use a $transform operation|
|Data Providers - FHIR|https://YOUR_FHIR_R4_ENDPOINT_URL/fhir/r4|Where `YOUR_FHIR_R4_ENDPOINT_URL` is the fully qualified domain name and port of your onboarded FHIR store (this may be issued during platform onboarding). Use in place of `DATA_PROVIDERS_FHIR_ENDPOINT_URL`|