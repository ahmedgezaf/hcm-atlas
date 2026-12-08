---
id: gh-c-enterprise-hcm
num: 4
domain: hcm
series: Global HR Implementation Guide
title: Part C: Enterprise HCM Information
subtitle: Date effectivity, person numbers, the employment model, position synchronization and role provisioning
hue: 246
minutes: 20
updated: 2026-12-08
source: Global HR Implementation Guide, Draft 15 (Word, with screenshots)
related: model, dating
---
Manage Enterprise HCM Information holds the settings that apply to everyone in the enterprise: how people and workers are numbered, which employment model is used, how positions feed assignments, how users get accounts and roles, and the defaults for workforce structures. Most of these are decided once, before the first person is loaded. Some can change later only with restrictions (for example, the employment model can move away from a contract model only while no work relationships exist). In interviews this page comes up more than almost any other.

**Navigation:** My Client Groups → Workforce Structures → Enterprise HCM Information, or Setup and Maintenance → Tasks → Search: Manage Enterprise HCM Information (functional area: Workforce Structures)

## C1. Date Effectivity: Update vs Correct

Oracle HCM is date effective. Most records keep a history of rows, each with a start and end date, and nothing is deleted. The page above has a History list for exactly this reason. Two actions change a dated record:

Update

Ends the current row the day before the new date and adds a new row. History is kept

CLASS EXAMPLE Hired 1/1/2020 on G10, promoted 1/3/2020 to G11: G10 runs 1/1/2020 to 28/2/2020, G11 from 1/3/2020

Correct

Overwrites the row as if the old value never existed. History is lost

CLASS EXAMPLE Correcting 1/1/2020 to G11 makes the employee look like G11 from the hire date

> **Consultant note.** Use Correct only for data entry mistakes. A real business change (promotion, transfer, pay rise) is always an Update, otherwise payroll, retro calculations and reports lose the trail. End of time in Oracle is 31-Dec-4712.

### Seeing dates and history on a person

Every row Oracle saves also carries four who columns: Created By, Creation Date, Last Updated By and Last Update Date. Together with the dated rows they give a full audit trail: what a person looked like on any date, and who changed it.

**Navigation:** My Client Groups → Person Management

1 Name / Person Number / National ID

Exact search on one field. Fast; use it when you know the person

2 Keywords

Searches across many fields at once. Flexible but slower

3 Effective As-of Date

Shows the person as they were on that date: their manager a year ago, the grade they held last March. Defaults to today

4 Include terminated work relationships

Adds people who have left

On the Employment page, Edit offers Update (a new dated row; history kept) or Correct (overwrites the row on screen), the choice in the table above. View History lists every row with its dates; select one and View Change Details to see exactly what changed. A blank effective end date means the row is current; in the database it is 31-Dec-4712.

> **Consultant note.** End-dating is not deleting. Ending a record (a department that closes, a location no longer used) keeps it in history and reports. Deleting removes it from the database, so it is only for a record created by mistake and never used.

**Good to know**

- Several changes in one day. Assignments keep one row per update on the same day (1 of 2, 2 of 2). See H7.
- Not everything is dated. Work relationships have start and end dates but no change history, so changes on them aren't Update or Correct.

## C2. Workday Information

| Field | Value | Note |
| --- | --- | --- |
| Work Start Time / Work End Time | 08:30 / 17:30 | Default working day |
| Standard Working Hours / Frequency | 40 / Weekly | Default hours, used for FTE and as the last fallback for assignment working hours |
| Standard Annual Working Duration and Units | Blank | Optional annual figure |

Working hours default from the most specific level that has them. Position: Job > Location > Department > Enterprise. Assignment: Position > Job > Location > Department > Legal Employer > Enterprise.

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The class order leaves out Location. Oracle's defaulting order includes it. | GOOD TO KNOW |

- FTE. FTE is assignment hours divided by standard hours: 20 hours against a 40-hour standard gives 0.5.
- Empty chain. If no level has standard working hours, FTE can't be calculated, so always fill them at enterprise level.

## C3. Enterprise Information

Worker Number Generation

Worker numbers: one global sequence for the enterprise, or one sequence per legal employer, or manual

VALUE ON THE POD Automatic Generation Using Legal Employer Sequence

| Field | Value | Note |
| --- | --- | --- |
| Employment Model | 2 Tier - Multiple Assignment | How work relationships and assignments are structured (C4). The legal employer can override it |
| Allow Employment Terms Override at Assignment | Yes | Only for models with contracts or employment terms |
| People Group Flexfield Structure | People Group Flexfield | The key flexfield used to group people, mainly for payroll and eligibility |
| Salary Level | Assignment | Where salary is held |
| Global Person Name Language | US | The name format used everywhere for one view of a person across countries. The local name format follows the person's legal employer country |
| Person Number Generation Method | Automatic Upon Final Save | Manual, Automatic prior to submission (default) or Automatic upon final save |
| Initial Person Number | 6200 | The starting value of the automatic sequence |

Person Creation Duplicate Check

The criteria the hire flow uses to warn that a person may already exist

VALUE ON THE POD Last Name, Full First Name, Date of Birth, Gender or National ID

### Person number vs worker number

|  | Person number | Worker number |
| --- | --- | --- |
| Belongs to | The person record, for life | A work relationship |
| Who gets one | Everyone with a person record, including contacts such as family members | Workers only |
| On rehire or global transfer | Stays the same | Can be new, from the new legal employer's sequence |
| Sequence | One enterprise sequence | Global or per legal employer |

**Class vs Oracle:** The class shows person number ranges by person type (90000 staff, 50005 to 50006 outsource, 30000 temporary). Oracle's automatic person numbering uses one enterprise sequence, so ranges per person type need manual numbering, where the number is entered or loaded.

> **Consultant note.** Pick the numbering method before the first load. Most clients keep their legacy employee number; either use Manual numbering so HDL supplies the person number, or keep Automatic and set Initial Person Number to the highest legacy number plus one so the sequence continues after migration.

**Good to know**

- Gaps in numbers. Automatic prior to submission can leave gaps when a hire is cancelled; Automatic upon final save does not.
- Duplicate check. The person duplicate check runs on the hire flow (H4) and on HDL loads.

## C4. Employment Model

The employment model decides the layers between a person and their job. In the class example, employee 123 works for two legal employers, so they have two work relationships, and each work relationship can hold more than one assignment.

2 Tier - Single Assignment

Person > work relationship > one assignment

WHEN IT FITS Most companies: one job per employer

2 Tier - Multiple Assignment

Person > work relationship > several assignments

WHEN IT FITS People holding more than one job with the same employer (the pod's choice)

3 Tier - Single Contract, Single Assignment

Person > work relationship > contract > assignment

WHEN IT FITS Legislations that track employment contracts separately

3 Tier - Multiple Contracts, Single Assignment

Several contracts under one relationship

WHEN IT FITS As above, with contract history

- A work relationship links a person to one legal employer with one worker type (employee, contingent worker, nonworker, pending worker). Worker type and legal employer can't be changed afterwards.
- An assignment holds the job details: business unit, position, job, department, location, grade, manager.
- One work relationship is primary, and its primary assignment is the person's overall primary assignment. It drives working hours, status, pay and single-value reporting.

## C5. Currency and User and Role Provisioning

Transaction Processing / Reporting Conversion Rate Type: Blank

Exchange rate types for multi-currency amounts

| Field | Value | Note |
| --- | --- | --- |
| User Account Creation | Both person and party users | Whether hiring a person creates a user account automatically |
| User Account Role Provisioning | Both person and party users | Whether roles are provisioned and removed automatically from role mappings |
| User Account Maintenance | Both person and party users | Whether accounts are suspended automatically when a worker is terminated and reactivated on rehire |

User Account Creation for Terminated Workers / Keep External User Roles On Termination: Blank

What happens to accounts and roles of leavers

The user name format, password policy and notifications come from the user category (Tools > Security Console > User Categories), covered in Part G.

**Good to know**

- Accounts and roles. These options decide whether a hire automatically gets a user account and the roles from role mappings (C8).
- Termination. By default the account is suspended when the worker is terminated and reactivated on rehire (H5).

## C6. Position Synchronization

With position synchronization on, an assignment takes its values from the position instead of having them typed in. When the position changes, the scheduled process Synchronize Person Assignments from Position carries the change to the assignments that use it. Schedule it regularly (daily if the manager comes from the position hierarchy) and run it after changing the sync setup or loading assignments with HDL. It cuts manual data entry and keeps assignments consistent with the position the person holds.

| Attribute | Synchronized | Attribute | Synchronized |
| --- | --- | --- | --- |
| Enable Position Synchronization | Y | Manager | Use HCM position hierarchy |
| Department | Y | Job | Y |
| Location | Y | Grade Ladder | Y |
| Grade | Y | Probation Period | Y |
| Full Time or Part Time | Y | Regular or Temporary | Y |
| FTE and Working Hours | Y | Start Time and End Time | Y |
| Assignment Category | N | Union, Bargaining Unit, Collective Agreement | N |
| Synchronize Mapped Flexfields | Y | Action Reason | Y |
| Allow Override at Assignment | Y | Apply Incumbent Validation | Y |

### Class example

| Position setup page |  | Employee 123's assignment |
| --- | --- | --- |
| Position | IT Senior System Analyst | Position: IT ERP Senior System Analyst |
| Job | Senior System Analyst | Job: Senior System Analyst |
| Department | IT | Department: IT |
| Location | Maadi | Location: New Cairo (overridden at assignment) |

### HCM position hierarchy

With Manager set to Use HCM position hierarchy, the manager comes from the position tree: whoever holds the parent position is the line manager. In the class example, IT System Analyst reports to IT Senior System Analyst (employee 456), which reports to IT Technical Expert (789), then IT Senior Manager, then IT Director.

- Why it matters (interview): when a manager is terminated or transferred, the reports don't lose their manager. Once the synchronization process runs, the new holder of the parent position becomes their manager, with no manual reassignment. If the parent position is vacant, the manager comes from the next filled position up; if it has several incumbents, the one longest in the position is used.
- Use HCM Position Hierarchy and Use Position Trees are both Y on this pod.

## C7. Workforce Structures Configuration and Other Settings

Position Code Generation Method / Initial Position Code: Automatic Upon Final Save / 3000

Positions get numeric codes starting at 3000

| Field | Value | Note |
| --- | --- | --- |
| Job Code Generation Method / Initial Job Code | Automatic Upon Final Save / 6000 | Jobs get numeric codes starting at 6000 |
| Default Effective Start Date | 1/1/51 | Why new workforce structures default to 1 January 1951 |

Employment Configuration Options

Employment page behaviour

VALUE ON THE POD Future-dated records validation None; Default Enterprise Seniority Date Y

HCM Connections Configuration: Department Tree: Global Organizational Hierarchy

Tree used for the Connections pages

Position Budgeting Configuration

Position budget control

VALUE ON THE POD Allocate by Department and Location; overshoot shown as Warning

> **Consultant note.** The field is blank by default: then Redwood pages default new structures to today's date and classic pages to 1-Jan-1951. This pod sets it to 1/1/51, which is why Redwood pages here show 1951. A back-dated start date is deliberate: structures must exist before the earliest hire date you will load.

## C8. Role Provisioning (Role Mappings)

The User and Role Provisioning settings in C5 decide whether roles are given and removed automatically. The rules that do it, role mappings, are part of security and are covered in Part G, step 6, under "Giving roles automatically: role mappings".

**Good to know**

- When it applies. A user gets the role when at least one of their assignments matches every condition in the mapping.
- After changes. Run Autoprovision Roles for All Users once after creating or changing mappings.
- Before loading. Create the Employee mapping before loading workers, or loaded accounts end up with no roles.

## C9. Decisions Captured on the Pod

| Decision | Value on the shared enterprise |
| --- | --- |
| Employment model | 2 Tier - Multiple Assignment |
| Person numbering | Automatic upon final save, starting 6200 |
| Worker numbering | Legal employer sequence |
| Duplicate check | Last name, full first name, date of birth, gender or national ID |
| Position synchronization | On, manager from HCM position hierarchy, override allowed |
| Job and position codes | Automatic, from 6000 and 3000 |
| User accounts and roles | Created and provisioned automatically for person and party users |
