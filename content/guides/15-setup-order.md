---
id: setup-order
num: 15
domain: hcm
series: Reference sheets
title: Setup Order: 27 Steps
subtitle: The order a Global HR build follows, where each step lives, and what it needs first
hue: 214
minutes: 4
updated: 2026-11-17
source: Oracle HCM Terms and Interview Prep workbook (Excel)
related: org, workforce, method
---
The sequence a Global HR foundation is built in. Each step names where it is done and what has to exist before it; the last column says what changing it touches on a pod shared with other trainees.

| Step | What | Where | Needs first | On a shared pod |
| --- | --- | --- | --- | --- |
| 1 | Create the implementation user and assign roles | Tools > Security Console | - | Your own user (per trainee) |
| 2 | Run Retrieve Latest LDAP Changes | Tools > Scheduled Processes | Step 1 | Safe to run |
| 3 | Enable offerings (Workforce Deployment) | Setup and Maintenance > Offerings | Step 2 | Enterprise-wide |
| 4 | Implementation project (optional) | Manage Implementation Projects | Step 3 | Your own |
| 5 | Build the enterprise structure with the ESC | Establish Enterprise Structures | Step 3; customer sign-off on the Technical Summary Report | Enterprise-wide; treat as one-shot |
| 6 | Geographies per country | Manage Geographies | - | Enterprise-wide |
| 7 | Address formats per country | Manage Address Formats | Step 6 | Enterprise-wide |
| 8 | Enterprise HCM information (employment model, numbers) | Manage Enterprise HCM Information | Step 5 | Enterprise-wide; employment model fixed once work relationships exist |
| 9 | Position synchronization and position hierarchy | Manage Enterprise HCM Information | Step 8; before assignments are loaded | Enterprise-wide |
| 10 | Legal entities and legal entity HCM information | Manage Legal Entities / Manage Legal Entity HCM Information | Step 5; LDG | Per legal employer |
| 11 | Divisions, business units, reference data sets, set assignments | Manage Business Units / Reference Data Sets / Business Unit Set Assignment | Steps 5, 10 | Per BU |
| 12 | Redwood profile options and Oracle Search | Manage Administrator Profile Values; Scheduled Processes | - | Site-wide |
| 13 | Sandbox: page configuration | Settings and Actions > Edit Pages | - | Publishing is site-wide and can't be undone |
| 14 | Locations | Workforce Structures > Locations | Steps 6, 7, 11 | Your own |
| 15 | Departments | Workforce Structures > Departments | Step 11 (set); location optional | Your own |
| 16 | Lookup GRADE_PAY_RATE_TYPE | Manage Common Lookups | - | Shared lookup: every company sees new codes |
| 17 | Grades | Workforce Structures > Grades | Step 11 (set) | Your own |
| 18 | Grade rates | Workforce Structures > Grade Rates | Steps 16, 17; LDG | Your own; LDG can't change later |
| 19 | Grade ladders | Workforce Structures > Grade Ladders | Steps 17, 18 (Salary rate) | Your own |
| 20 | Job families | Workforce Structures > Job Families | - | Your own |
| 21 | Jobs | Workforce Structures > Jobs | Steps 11, 17, 20 | Your own |
| 22 | Valid grade profile options | Manage Administrator Profile Values | - | Site-wide |
| 23 | Positions | Workforce Structures > Positions | Steps 9, 11, 14, 15, 21 | Your own; may go through approval |
| 24 | Organization, department and position trees | Manage ... Trees | Steps 15, 23 | Your own tree |
| 25 | Actions and action reasons | Configure Actions / Action Reasons | - | Your own |
| 26 | Descriptive flexfields | Manage Value Sets; Manage Descriptive Flexfields | Value sets first | Deploying affects everyone |
| 27 | Role provisioning rules | Role Mappings / Manage HCM Role Provisioning Rules | Steps 10, 15 (conditions must exist) | Your own rule; the autoprovision process is enterprise-wide |
