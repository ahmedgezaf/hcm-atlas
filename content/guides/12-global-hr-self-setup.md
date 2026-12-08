---
id: global-hr-self-setup
num: 12
domain: hcm
series: More guides
title: Global HR Setup: Self-Implementation Guide
subtitle: The first build, step by step: from the implementation user to Saudi geographies and address formats
hue: 214
minutes: 36
updated: 2026-11-08
source: Global HR Setup Self-Implementation Guide, version 1.0 (Word, with screenshots)
related: org, security
---
## Purpose and How to Use This Guide

This guide records every step taken to set up the Global HR foundation on a fresh Oracle Fusion pod, in the order it has to be done. Follow it from top to bottom to repeat the setup on a new pod or to check an existing one.

Each step follows the same layout:

- Purpose: why the step exists.
- Navigation: where to find the task in the application.
- Steps: what to click and enter, in order.
- Values used: what was entered on the training pod.
- Notes: traps, dependencies and what to check afterwards.

Before you start: On a shared training pod, prefix everything you create (for example AH_) so it does not collide with other trainees' setup. Do not change global setup that other people depend on without asking the trainer.

Task names: Oracle renames pages between quarterly releases. If a task name in this guide is not found, search for one keyword from it (for example "Geographies") in Setup and Maintenance.

## Setup Sequence Overview

The steps depend on each other. Do them in this order.

| # | Step | Where | Required |
| --- | --- | --- | --- |
| 1 | Create the implementation user and assign roles | Tools > Security Console | Yes |
| 2 | Run Retrieve Latest LDAP Changes | Tools > Scheduled Processes | Yes |
| 3 | Enable offerings | Setup and Maintenance > Offerings | Yes |
| 4 | Create an implementation project | Setup and Maintenance > Manage Implementation Projects | Optional |
| 5 | Build the enterprise structure (ESC) | Task: Establish Enterprise Structures | Yes |
| 6 | Set up geographies for Saudi Arabia | Task: Manage Geographies | Yes |
| 7 | Set up address formats for Saudi Arabia | Task: Manage Address Formats | Yes |

How to open a setup task by name: Navigator > My Enterprise > Setup and Maintenance > Tasks panel (the list icon on the right) > Search > type the task name > click the task.

## Step 1: Create the Implementation User

### Purpose

Before anything can be configured, there has to be a user who is allowed to do setup. Everything after this step is done while signed in as this user.

### Navigation

**Navigation:** Home page > Tools > Security Console > Users

### Steps

1. Open Security Console from Tools and go to the Users tab.
1. Click Add User Account.
1. Set Associated Person Type to None and User Category to DEFAULT.
1. Enter First Name, Last Name, Email and User Name. Enter a password.
1. Leave the account Active and not locked.
1. In the Roles section, click Add Role.
1. Search for each role by its role code, select the exact code, and click Add Role Membership. Repeat for all 23 roles in section 3.5.
1. Click Save and Close.
1. Continue to Step 2 (LDAP sync).

### Values Used on the Training Pod

| Field | Value |
| --- | --- |
| Associated Person Type | None |
| User Category | DEFAULT |
| First Name | Qamar |
| Last Name | LOGISITCS GROUPX |
| Email | (left out of this guide) |
| Phone | 01024154952 |
| User Name | Qamar.LOGISITCS GROUPX |
| Status | Active, not locked |
| Password | Not recorded in this document |

### Roles Assigned (23)

All 23 roles are assignable. Where the class sheet listed a role twice, both the ORA_ code and the older code without ORA_ were added.

| # | Role | Role Code | Type |
| --- | --- | --- | --- |
| 1 | Application Administrator | ORA_FND_APPLICATION_ADMINISTRATOR_JOB | Job |
| 2 | Application Developer | ORA_FND_APPLICATION_DEVELOPER_JOB | Job |
| 3 | Application Implementation Administrator | ORA_ASM_APPLICATION_IMPLEMENTATION_ADMIN_ABSTRACT | Abstract |
| 4 | Application Implementation Consultant | ORA_ASM_APPLICATION_IMPLEMENTATION_CONSULTANT_JOB | Job |
| 5 | Application Implementation Manager | ORA_ASM_APPLICATION_IMPLEMENTATION_MANAGER_JOB | Job |
| 6 | Employee | ORA_PER_EMPLOYEE_ABSTRACT | Abstract |
| 7 | Employee | PER_EMPLOYEE_ABSTRACT | Abstract |
| 8 | Human Capital Management Application Administrator | ORA_HRC_HUMAN_CAPITAL_MANAGEMENT_APPLICATION_ADMINISTRATOR_JOB | Job |
| 9 | Human Capital Management Integration Specialist | ORA_HRC_HUMAN_CAPITAL_MANAGEMENT_INTEGRATION_SPECIALIST_JOB | Job |
| 10 | Human Resource Analyst | ORA_PER_HUMAN_RESOURCE_ANALYST_JOB | Job |
| 11 | Human Resource Analyst | PER_HUMAN_RESOURCE_ANALYST_JOB | Job |
| 12 | Human Resource Manager | PER_HUMAN_RESOURCE_MANAGER_JOB | Job |
| 13 | Human Resource Manager | ORA_PER_HUMAN_RESOURCE_MANAGER_JOB | Job |
| 14 | Human Resource Specialist | ORA_PER_HUMAN_RESOURCE_SPECIALIST_JOB | Job |
| 15 | Human Resource Specialist | PER_HUMAN_RESOURCE_SPECIALIST_JOB | Job |
| 16 | IT Security Manager | ORA_FND_IT_SECURITY_MANAGER_JOB | Job |
| 17 | IT Security Manager | FND_IT_SECURITY_MANAGER_JOB | Job |
| 18 | Line Manager | ORA_PER_LINE_MANAGER_ABSTRACT | Abstract |
| 19 | Line Manager | PER_LINE_MANAGER_ABSTRACT | Abstract |
| 20 | Payroll Administrator | ORA_PAY_PAYROLL_ADMINISTRATOR_JOB | Job |
| 21 | Payroll Manager | PAY_PAYROLL_MANAGER_JOB | Job |
| 22 | Payroll Manager | ORA_PAY_PAYROLL_MANAGER_JOB | Job |
| 23 | Payroll Interface Coordinator | ORA_HRY_PAYROLL_COORDINATOR_JOB | Job |

### Reading a Role Code

| Part | Meaning |
| --- | --- |
| ORA_ | Oracle's predefined (seeded) role. Read-only: copy it in Security Console before changing it. Codes without ORA_ on a training pod are older or copied versions; pick the ORA_ one when both exist. |
| FND | Common platform roles shared by all products (security, administration). |
| ASM | Functional setup (Setup and Maintenance). |
| HRC | HCM common administration and integration. |
| PER | Global HR (person and employment). |
| PAY / HRY | Payroll / payroll interface. |
| _JOB | Job role: matches what the person does at work (HR Specialist, Payroll Manager). |
| _ABSTRACT | Abstract role: comes from the person's relationship to the company, not their job (Employee, Line Manager). Usually given automatically. |

### Notes

Watch for copies: Role searches also return _COPY and "Copy Do Not Use" roles, for example ORA_FND_APPLICATION_ADMINISTRATOR_JOB_COPY. Pick only the exact codes in the table.

Search by name if the code fails: A search for FND_IT_SECURITY_MANAGER_JOB came back empty. Searching for the name "IT Security Manager" found it.

More than 20 roles: Oracle does not apply the role memberships immediately. A background job applies them after Save and Close, so they can take a minute to appear.

Key role: Application Implementation Consultant is the role that lets the user open every setup task in every enabled offering. IT Security Manager is needed to create other users.

New roles: Role changes take effect only after you sign out and sign back in.

## Step 2: Run Retrieve Latest LDAP Changes

### Purpose

Users and roles are stored in an identity directory (LDAP) as well as in the application. This process copies the user and role data from the directory into the application's security tables, so the new user actually receives its roles.

### Navigation

**Navigation:** Navigator > Tools > Scheduled Processes > Schedule New Process

Same process from setup: Setup and Maintenance > functional area Initial Users > task Run User and Roles Synchronization Process.

### Steps

1. Open Scheduled Processes and click Schedule New Process.
1. Search for Retrieve Latest LDAP Changes and select it. Click OK.
1. Click Submit. Note the process ID.
1. Click Refresh until the status shows Succeeded.
1. Sign out and sign back in as the implementation user.

[Screenshot to add: Scheduled Processes showing Retrieve Latest LDAP Changes with status Succeeded]

### Notes

How often: Oracle says to run it once during implementation. After that, users and roles stay in sync automatically.

Missing menus: If a new user signs in and is missing menus, check that this process finished with Succeeded before assuming the roles are wrong.

Related processes (not run in class, but worth knowing):

| Process | What it does |
| --- | --- |
| Send Pending LDAP Requests | Sends queued user and role requests (new accounts from hires, role changes) from HCM to the directory. Until it runs, those changes stay pending. |
| Import User and Role Application Security Data | Run it if Security Console shows a banner asking you to import security data. |

## Step 3: Enable Offerings

### Purpose

An offering is a bundle of product functionality the customer has licensed. Enabling it is what makes its setup tasks appear. If a task "does not exist", the first thing to check is whether its offering is enabled.

### Navigation

**Navigation:** Setup and Maintenance > Offerings (as taught in class: Actions > Go to Offerings) > Opt In Features

### Steps

1. Open Setup and Maintenance and go to Offerings.
1. Select the Workforce Deployment offering (this holds Global HR, Payroll, Absence).
1. Click Opt In Features.
1. Enable the offering, then enable the functional areas you need.
1. Where a functional area has optional features, click the edit icon and opt in to the ones required.
1. Click Done.

[Screenshot to add: Opt In page for Workforce Deployment]

### Structure of an Offering

| Level | What it is | Example |
| --- | --- | --- |
| Offering | The licensed product | Workforce Deployment |
| Functional area | A group of related setup tasks inside the offering | Workforce Structures, Initial Users |
| Feature | Optional behaviour you switch on, often added in quarterly updates | Opt-in items under a functional area |

From class: Enable or disable offerings based on what the customer has licensed.

The three HCM offerings, for reference:

| Offering | Contains |
| --- | --- |
| Workforce Deployment | Global HR, Global Payroll, Payroll Interface, Absence Management, Time and Labor |
| Workforce Development | Goals, Performance, Talent Review, Career Development, Succession |
| Compensation Management | Compensation, Incentive Compensation, Benefits, Total Compensation Statement |

## Step 4: Create an Implementation Project (Optional)

### Purpose

An implementation project wraps an offering's setup tasks into one checklist, so tasks can be assigned to people and tracked. Useful on a real project with several consultants.

### Navigation

**Navigation:** Setup and Maintenance > Tasks > Manage Implementation Projects

### Steps

1. Open Manage Implementation Projects and click Create.
1. Enter a name (with your prefix) and click Next.
1. Select the offering to implement (Workforce Deployment) and click Save and Open Project.
1. Assign tasks to people and update their status as work is done.

Values used on the training pod:

| Field | Value |
| --- | --- |
| Name | Qamar logistics group Implementation Project-6 |
| Code | QAMAR_LOGISTICS_GROUP_IMPLE... (generated from the name) |
| Description | Qamar logistics group Implementation Project-6 |
| Status | Not Started |
| Assigned To | Qamar.LOGISITCS GROUPX |
| Start Date | 11/6/26 |
| Finish Date | Blank |

Why it is optional: Any setup task can be opened directly by searching for it in the Tasks panel. On a training pod this is faster, and the rest of this guide does it that way.

## Step 5: Build the Enterprise Structure (ESC)

### Purpose

The Enterprise Structures Configurator (ESC) is a wizard that builds the skeleton every other setup depends on: the legal companies, the business units and the sets that hold shared reference data.

### Navigation

**Navigation:** Setup and Maintenance > Tasks panel > Search > Establish Enterprise Structures

### Components

Legal entities and business units were highlighted in class as the two that matter most.

| # | Component | What it is | In HCM |
| --- | --- | --- | --- |
| 1 | Enterprise | The whole organization at the top. One per implementation. | Everything sits under it. |
| 2 | Division | A line of business. | Optional. Reporting only. |
| 3 | Legal Entity (LE) | A legally registered company that can own assets, sign contracts and employ people. | An LE that employs people is a legal employer. Every worker is hired into one. |
| 4 | Business Unit (BU) | A unit that performs business functions such as HR. | Assignments belong to a BU. The BU decides which reference data set people see. |
| 5 | Reference Data Set | A container for shared reference data. | Holds jobs, grades, departments and locations. Positions are not in sets; they link to the BU. |
| 6 | Legislative Data Group (LDG) | Partitions payroll data by country. | Country > LDG > payroll. One LDG per country you pay in. |
| 7 | Department | Organization unit where people work. | Lives in a reference data set. |

### Steps

1. Open Establish Enterprise Structures and click Create.
1. Enterprise Information: enter Enterprise Name, Short Name, Primary Industry and Headquarters Country. On this pod the three interview parts appear as sections of one page.
1. Legal Information: enter Legal Name, Legal Entity Identifier, Legal Entity Registration Number, Legal Reporting Unit Registration Number and Legal Address.
1. Enterprise Configuration Requirements: choose Continue with the interview to set up more legal entities (the other option, single legal entity in a single country, completes a simple setup). Click Next.
1. Train stop Divisions: define divisions as lines of business, or skip if the client does not report by line of business.
1. Train stop Legal Entities: create one legal entity per registered company (for example one in Egypt, one in Saudi Arabia) with its country and legal details.
1. Train stop Create Business Units: decide the level at which business units are created (for example one per legal entity or one per country).
1. Train stop Business Units: review the proposed business units and adjust the names.
1. Train stop Reference Data Sets: create the sets that will hold jobs, grades, departments and locations. The Common Set already exists; anything in it is visible to every BU.
1. Train stop Business Unit Set Assignment: link each BU to its default reference data set. Use Override Set Assignment to point one type of record (for example jobs) at a different, shared set.
1. Train stop Location Reference Set: choose the set that locations are stored in.
1. Review the results and click Download Technical Summary Report. Send it to the customer for approval.
1. After approval, Load the enterprise configuration.

Values used on the training pod:

| Field | Value |
| --- | --- |
| Enterprise Name | Qamar LOGISTICS GROUP |
| Short Name | QLC |
| Primary Industry | Transportation and Warehousing |
| Headquarters Country | Saudi Arabia |
| Legal Name | Qamar LOGISTICS GROUP_LE |
| Legal Entity Identifier | 23423524234 (dummy) |
| Legal Entity Registration Number | 23423523235 (dummy) |
| Legal Reporting Unit Registration Number | 234234142134 (dummy) |
| Legal Address | Qamar LOGISTICS GROUP |
| Configuration requirement | Continue with the interview to set up more legal entities |

### Notes

Cannot be undone: Only one enterprise configuration can be loaded in an implementation. It cannot be rolled back by the user; resetting it needs a Service Request (SR) to Oracle. Always get the technical summary approved first.

Business Unit Set Assignment: This is the first layer of data security. People in a BU only see jobs, grades, departments and locations from that BU's set, plus the Common Set.

### Job, Position and Assignment

| Object | What it is | Example |
| --- | --- | --- |
| Job | The generic role. No department, location or headcount. | Accountant |
| Position | The job placed in a specific department and location, with a budgeted headcount. Exists whether or not anyone fills it. Belongs to the BU. | Accountant, Finance Dept, Cairo, 2 FTE |
| Assignment | A person placed in the job or position. | Ahmed in the Accountant position |

Chain: Job > Position > Assignment. Companies that use position management hire into positions and control headcount there. Others assign people to jobs directly.

## Step 6: Manage Geographies (Saudi Arabia)

### Purpose

Geographies are the list of real places a country's addresses can use: which levels exist (structure), the actual values (hierarchy), and whether an address must match them (validation). Each column on the search result is a status completed in order.

### Navigation

**Navigation:** Setup and Maintenance > Tasks panel > Search > Manage Geographies > Country Name: Saudi Arabia

### Search for the Country

1. Open Manage Geographies.
1. Country Name: Starts with "saudi". Click Search.
1. The Saudi Arabia row shows five status columns: Geocoding Defined, Address Cleansing Defined, Structure Defined, Hierarchy Defined, Validation Defined. Click the icon in a column to open that part of the setup.

On the training pod all five columns were already checked for Saudi Arabia.

### Structure Defined

1. Click the icon under Structure Defined. The page is Manage Geography Structure: Saudi Arabia.
1. To add a level, pick it in Add Geography Type and click Add. If the type does not exist yet, use Create and Add Geography Type. To copy another country's levels, use Copy Country Structure From.
1. Each new type is added one level below the last one. Order matters: each level sits inside the one above it.
1. Save and close.

Structure on the training pod:

| Level | Geography Type | Geography Exists at Level | Note |
| --- | --- | --- | --- |
| 1 | State | Yes | Saudi regions |
| 2 | County | Yes |  |
| 3 | Town | Yes |  |
| 4 | District | No | Added on the pod. No places loaded at this level, so it can still be deleted (X). |

District: A level with no places in the hierarchy validates nothing. Either load district values in the hierarchy or delete the level. A level can only be deleted while no geography exists at it.

### Hierarchy Defined

1. Click the icon under Hierarchy Defined. The page is Manage Geography Hierarchy: Saudi Arabia.
1. Use the search (Geography Type, Name, Code) to find a place, or expand Saudi Arabia in the Geography Hierarchy table.
1. To add a place, select its parent and click the + (Create) icon. Enter the name and code. Save.
1. Click Done.

Hierarchy on the training pod: Saudi Arabia (Type Country, Code SA, Code Type ISO country code, User entered) with 13 states: Al Baha, Al Hudud ash Shamaliyah, Al Jawf, Al Madinah, Al Qasim, Ar Riyad, Ash Sharqiyah, Ha'il, Jizan, Makka, Najran, Tabuk, `Asir. Each state expands to its counties and towns.

### Validation Defined

1. Click the icon under Validation Defined. The page is Manage Geography Validation: Saudi Arabia.
1. Address Style: select the style to configure (start with Saudi Arabia Postal Address Format). Expand Address Style Format Mapping to see how the format's prompts map to address attributes.
1. Geography Mapping and Validation: for each geography type, choose Map to Attribute and tick Enable List of Values, Tax Validation and Geography Validation as needed.
1. Geography Validation Control: set Save Address with Master Geography Mismatches.
1. Click Save and Close.

Before (7 Nov 2026): Town was mapped to an additional address attribute, and the validation control was No validation.

After (8 Nov 2026): Town mapped to City, validation control set to Error.

### Validation Values Used

Address Style: Saudi Arabia Postal Address Format, Saudi Arabia Tax and Reporting Address Format, No Styles Format.

Address Style Format Mapping (Saudi Arabia Postal Address Format):

| Prompt | Attribute |
| --- | --- |
| Address Line 1 or P.O. Box | Address line 1 |
| Address Line 2 | Address line 2 |
| Street | Address line 3 |
| City | City |
| Country | Country |
| Postal Code | Postal code |

Geography Mapping and Validation:

| Geography Type | Map to Attribute | Enable List of Values | Tax Validation | Geography Validation |
| --- | --- | --- | --- | --- |
| State | State | Yes | No | Yes |
| County | County | Yes | No | Yes |
| Town | City (was: Additional address attribute) | Yes | No | Yes |

Geography Validation Control: Save Address with Master Geography Mismatches = Error (was: No validation).

### What the Validation Control Options Do

| Option | Effect when an address does not match the geography hierarchy |
| --- | --- |
| No validation | The address saves as free text. The list of values helps people pick, but nothing is enforced. |
| Warning | The mismatch is flagged but the address still saves. Useful while testing. |
| Error | The address cannot be saved. Gives clean data, but only works if the geography data is loaded. |

### Checks After Setting Validation to Error

1. Hierarchy loaded: Saudi Arabia shows check marks for Structure, Hierarchy and Validation. If the hierarchy is empty, every Saudi address save fails.
1. Hierarchy matches the mapping: the mapping validates State > County > Town. The hierarchy needs places at all three levels.
1. Entry fields exist: the Postal format has no State or County field. Oracle can sometimes work out the parent levels from a unique city. If a city name is missing or ambiguous, the user gets an error with no field to fix it. Test this case.

### Test

1. Start a hire (My Client Groups > Hire an Employee) or edit a person, and go to Person Information > Home Address.
1. Set Country to Saudi Arabia, pick a real city from the list of values and save. It should save.
1. Type a made-up city and save. It should give an error.
1. If the real city also errors, the geography data is the problem, not the setting.

The home address on the hire page showed Country (required), Address Line 1, Address Line 2, PO Box, City (required) and Postal Code. This is not the same field set as the Postal format in section 9 (it has PO Box and no Street), so check which address format the HR pages are using.

### Notes

Applies per country: The validation control covers every address style for Saudi Arabia, not just the Postal format.

Existing addresses: Addresses saved earlier are not rechecked. They are validated only when someone edits them.

Tax validation: Leaving Tax Validation unticked is fine for HCM. It matters for Financials and tax, not Core HR or Payroll.

Geocoding: From class: geocoding is defined for the USA, as an integration that places locations on Google Maps.

## Step 7: Manage Address Formats (Saudi Arabia)

### Purpose

An address format decides which fields appear when someone enters an address, which are required, which are forced to uppercase, and the order they display in.

### Navigation

**Navigation:** Setup and Maintenance > Tasks panel > Search > Manage Address Formats > Country: Saudi Arabia

Task not found: Searching for Manage Address Formats inside the offering's task list returned "No tasks associated to the enabled functional areas and features of this offering were found". Search for it from the Tasks panel across all tasks instead.

### Steps

1. Open Manage Address Formats and search Country Saudi Arabia.
1. Click Saudi Arabia Postal Address Format (used for HR). The page opens in view mode. Click Edit.
1. On the Format Layout tab, under 1: Format Variation Layout, each row is one field: Line, Position, Prompt, Address Element, Required, Uppercase.
1. Click + to add a field. Set its Line and Position (fields on the same line print side by side), the Prompt users see, and the Address Element it stores in.
1. Tick Required or Uppercase as needed.
1. Click Preview Layout to check how the address will print.
1. Save, then click Done.
1. Repeat steps 2 to 7 for Saudi Arabia Tax and Reporting Address Format.

### Postal Format on the Training Pod

Code POSTAL_ADDR_SA, Address Style Postal Address. Tabs: Format Layout and Locale Assignment.

| Line | Position | Prompt | Address Element | Required | Uppercase |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | Address Line 1 or P.O. Box | Address line 1 | Yes | No |
| 2 | 1 | Address Line 2 | Address line 2 | No | No |
| 3 | 1 | City | City | Yes | No |
| 3 | 2 | Postal Code | Postal code | No | No |
| 4 | 1 | Country | Country | Yes | Yes |
| 5 | 5 | Street | Address line 3 | No | No |

Link to geographies: The fields in the address format must line up with the geography mapping in Step 6. City here is what Town validates against. State and County are validated but have no field in this format.

## Completion Checklist

| # | Check | Done |
| --- | --- | --- |
| 1 | Implementation user exists, is active and has all 23 roles |  |
| 2 | Retrieve Latest LDAP Changes shows Succeeded |  |
| 3 | Signed out and back in; Setup and Maintenance opens |  |
| 4 | Workforce Deployment offering enabled |  |
| 5 | Enterprise configuration approved and loaded (one time only) |  |
| 6 | Legal entities, business units and BU set assignments correct |  |
| 7 | Saudi Arabia geographies: Structure, Hierarchy and Validation all checked |  |
| 8 | District level either loaded with places or deleted |  |
| 9 | Validation control set (Error) and tested with a real and a fake city |  |
| 10 | Both Saudi address formats reviewed with Preview Layout |  |

## Troubleshooting

| Problem | Check |
| --- | --- |
| A setup task cannot be found | Is its offering enabled (Step 3)? Does the user have Application Implementation Consultant? Search from the Tasks panel across all tasks, not inside the offering. Try one keyword of the task name. |
| New user is missing menus | Did Retrieve Latest LDAP Changes succeed? Did the user sign out and back in? Roles over 20 can take a minute to apply. |
| Role search by code returns nothing | Search by role name instead. |
| Every Saudi address fails to save | Validation control is Error but the geography hierarchy is not loaded or does not match the mapping. Use Warning while fixing. |
| A user cannot see a worker | Function security (does the role allow the action?) vs data security (does the user's profile include that person?). Check both. |
| Wrong enterprise configuration loaded | Cannot be undone by the user. Raise an SR with Oracle. |
