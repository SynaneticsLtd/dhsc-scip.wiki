## Overview

This page contains the test data files and setup instructions required for the Hackday activities. The test data is used throughout the day to support the use cases we will be exploring and building against, and provides a consistent dataset for all participants to work with.

Before starting any of the hacks, participants should:

* Review the files listed on this page
* Download or load the test data as instructed
* Ensure their environments are prepared according to the guidance provided

The hacks will reference this test data directly, so completing these steps in advance will ensure you can focus on building, experimenting, and learning during the sessions.

⚠️ **Important:**  
All example data presented in this document — including NHS Numbers, demographic details, and related information — is **entirely synthetic** and intended for **demonstration and development purposes only**. Any resemblance to actual individuals, whether living or dead, is purely coincidental.

> Unless otherwise stated, all test data is provided as Newline Delimited JSON (`ndjson`)

## Hackday: Leeds, May 2026

### Notes

- There are 7 example subject of care registrations in total. This is the output required to fulfill [[Examples – MODS Adapter – Registering a Patient]]
- Each subject of care has a single About Me record. These are needed to fulfill [[Examples – MODS Adapter – Publishing an About Me]] and [[Examples – MODS Adapter – Retrieving an About Me]]
- When creating test data, you should create a pair, e.g. for each subject of care record you create, create the corresponding About Me.  

### Files

|Data|Used in example(s)|Download|
|----|------------------|--------|
|Subjects Of Care|[[Examples – MODS Adapter – Registering a Patient]]|[subjects-of-care](./assets/data/hackday-may-2026/subjects-of-care.ndjson)|
|About Me|[[Examples – MODS Adapter – Publishing an About Me]], [[Examples – MODS Adapter – Retrieving an About Me]]|[about-me](./assets/data/hackday-may-2026/about-me.ndjson)|