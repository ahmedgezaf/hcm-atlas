---
id: naming-and-codes
num: 16
domain: hcm
series: Reference sheets
title: Reading Oracle's Codes and Prefixes
subtitle: Role codes, product prefixes, profile options and table names, decoded
hue: 262
minutes: 5
updated: 2026-11-17
source: Oracle HCM Terms and Interview Prep workbook (Excel)
related: security, extend
---
Oracle's codes are built from a small set of parts. Knowing them turns a long code into a sentence: who delivered it, which product owns it, and what kind of object it is.

| Pattern | What it means | Example | Tip |
| --- | --- | --- | --- |
| ORA_ ... | Oracle-delivered (predefined) object, usually read-only. | ORA_PER_HUMAN_RESOURCE_SPECIALIST_JOB; ORA_HCM_VBCS_PWA_ENABLED | Copy an ORA_ role to change it. Pick ORA_ over older or _COPY versions. |
| ... _JOB / _ABSTRACT / _DUTY | Role type suffix: job role, abstract role, duty role. | ORA_PER_LINE_MANAGER_ABSTRACT | Application Implementation Administrator is _ABSTRACT even though it sounds like a job. |
| PER | Global HR (person, employment, workforce structures). | PER_ENFORCE_VALID_GRADES; PER_ALL_PEOPLE_F |  |
| PAY | Payroll. | PAY_ELEMENT_TYPES_F; ORA_PAY_PAYROLL_MANAGER_JOB |  |
| ANC | Absence Management. | ANC_ABSENCE_PLANS_F |  |
| FF | Fast Formula. | FF_FORMULAS_F |  |
| HRC | HCM common (shared HCM services, integrations). | ORA_HRC_HUMAN_CAPITAL_MANAGEMENT_INTEGRATION_SPECIALIST_JOB |  |
| FND | Applications Core: shared platform (security, lookups, flexfields, trees). | ORA_FND_IT_SECURITY_MANAGER_JOB |  |
| ASM | Functional Setup Manager (Setup and Maintenance). | ORA_ASM_APPLICATION_IMPLEMENTATION_CONSULTANT_JOB |  |
| BEN / CMP / IRC | Benefits / Compensation / Recruiting. |  | Recognise them in table and role names. |
| `ORA_PER_<PAGE>_REDWOOD_ENABLED` | Profile option that switches one page to Redwood. | ORA_PER_POSITIONS_REDWOOD_ENABLED | Also needs ORA_HCM_VBCS_PWA_ENABLED = Y. |
| UPPER_SNAKE_CASE lookup types | Lookup type codes. | GRADE_PAY_RATE_TYPE; PER_NON_WORKER_TYPES | Search lookups by code, not by meaning. |
| Table suffix _F | Date-effective table (rows have effective start and end dates). | PER_ALL_PEOPLE_F, PER_JOBS_F, PER_GRADES_F, HR_ALL_POSITIONS_F | Always filter by date when querying. |
| Table suffix _M | Date-effective and allows more than one change per day. | PER_ALL_ASSIGNMENTS_M |  |
| Table suffix _TL / _VL / _B | _TL translated text, _VL view joining base and translation, _B base table. |  |  |
| PER_PERIODS_OF_SERVICE | Work relationships table. |  | Name comes from the older 'period of service' term. |
| HR_ALL_ORGANIZATION_UNITS_F | Organizations: departments, legal entities, business units and others, told apart by classification. |  |  |
| 31-Dec-4712 | 'End of time': the effective end date of open-ended rows. |  |  |
| HDL file names | One .dat file per business object, named after it. | Worker.dat, Job.dat, Position.dat, Grade.dat, Location.dat, Organization.dat (departments), DepartmentTree.dat | File and object names are case-sensitive. |
| HDL dates | Dates in HDL files use YYYY/MM/DD. | 2026/11/16 |  |
| SourceSystemOwner + SourceSystemId | HDL source key. | VISION / APP_SALES | Use the legacy system's IDs so you can reconcile. |
| Manage ... (task) vs plain name (quick action) | Setup tasks and Redwood quick actions often have different names for the same object. | Task 'Manage Grades' vs quick action 'Grades' | Search one keyword. |
| Automatic codes | Job and position codes generated automatically are numeric only. | Job 6011, position 3009 on a training pod. |  |
| HRW- / JBO- error codes | Message codes. HRW- messages come from HCM setup such as the ESC rollback; JBO- messages come from the business-object layer, usually validation. | HRW-1050056 (rollback blocked) | Search the code on Customer Connect and My Oracle Support. |
| A personal prefix (here AIX) | Each trainee's naming on a shared pod. | AIX_IT_DEP; AIX.GRADE2 | Mixing _ and . after the prefix is easy to do. Pick one style for new objects. |
| XX_ / customer prefix | Common convention for marking customer-built objects so they never clash with Oracle's. |  |  |
| R13 / 26A-26D | R13 is the Fusion Cloud release family (training pods show 'R13.x'); 26A to 26D are this year's quarterly updates. |  |  |
