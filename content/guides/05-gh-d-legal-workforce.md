---
id: gh-d-legal-workforce
num: 5
domain: hcm
series: Global HR Implementation Guide
title: Part D: Legal and Workforce Structures
subtitle: Legislative data groups, legal entities, reporting units, locations, departments, trees and action reasons
hue: 200
minutes: 92
updated: 2026-12-08
source: Global HR Implementation Guide, Draft 15 (Word, with screenshots)
related: org, workforce
---
Lecture 3 leaves the ESC wizard behind and works task by task in Setup and Maintenance. It starts with the legal side of the enterprise: legal entities, what they do in HCM (legal employer, payroll statutory unit), the legislative data group they report into, and the legal reporting units under them. It then moves to business units, reference data sets, divisions, locations, departments, trees and actions.

Unlike Parts B and C, AIX now has real objects here: its eight legal entities were created on the pod on 23 November 2026 with the individual tasks described in D3, because the ESC configuration can't be loaded on this pod.

## D1. Individual Tasks and Scope

**Purpose.** The lecture's first heading is "Setup & Maintenance (How to use Individual tasks)". An individual task is one setup page opened on its own, outside the ESC. Many legal structure tasks work on one object at a time, so before the page opens Oracle asks which legal entity (or legal reporting unit) you want. That choice is the scope.

**Navigation:** Setup and Maintenance → Workforce Deployment offering → Legal Structures functional area (or search each task by name from Tasks → Search)

1. Open Setup and Maintenance, keep the Workforce Deployment offering, and click the Legal Structures functional area.
1. Each task row has a Scope column. Click the scope link (it reads "Select..." the first time).
1. In Select Scope, choose Search Legal Entities to open the list of every entity, or the task name (for example Manage Legal Entity) to open one entity directly.
1. For the second option pick the entity from the Legal Entity list. The first time, choose Select and Add to search the full list, select the entity and click Save and Close.
1. Click Apply and Go to Task.

Once chosen, the scope sticks. Every legal entity task in the list then opens for that entity, and the legal reporting unit tasks ask for a second scope: first the legal entity, then which reporting unit inside it.

> **Consultant note.** A task found through the Tasks panel on the right edge (Tasks > Search) opens without the implementation scope. For Manage Legal Entity HCM Information that gives a search page across all entities (D4), which is the quicker way in when you work on several companies.

**Good to know**

- Order matters. Tasks in a functional area are listed in prerequisite order; follow it top to bottom.

## D2. Legislative Data Groups and the Two Legal Entity Models

The lecture puts the same three ideas under both legal entity tasks: Legal Employer, Payroll Statutory Unit, and LDG, "Country used to separate payroll information".

Legal entity

A company registered with the government. It can own assets, sign contracts and employ people

RULE Created in Manage Legal Entity (or by the ESC). Shared with Financials

Legal employer

A legal entity that employs people. Every work relationship is with exactly one legal employer

RULE A legal employer belongs to one PSU only; many legal employers can share one PSU

Payroll statutory unit (PSU)

A legal entity that pays workers and reports payroll tax and social insurance

RULE Can be the same entity as the legal employer. A PSU belongs to one LDG only

Legislative data group (LDG)

Not an organization. A container that keeps payroll data apart: elements, balances, payroll definitions, formulas. Holds a country, a currency and a cost allocation structure

RULE At least one for each country where the enterprise operates; one LDG can hold many PSUs

A worker's payroll data finds its LDG through a chain: assignment > legal employer > PSU > LDG. Break any link and payroll doesn't know which country's elements and balances apply.

### Model 1: every legal entity is a legal employer and a PSU

Each company employs its own people, pays them and reports for them on its own, so in Saudi terms each one has its own GOSI and wage protection submissions. Pick it when each company is registered separately with the authorities. In Saudi Arabia each commercial registration normally has its own registrations, so this is the common pattern there; confirm it with the client's payroll team. Every entity on dev36 uses this model.

### Model 2: one holding legal entity is the PSU

The holding entity is the PSU (and usually a legal employer too). The other entities are legal employers only, with the holding company as their parent PSU. They still employ their own people, so worker numbers, contracts and the employment model stay per company, but statutory calculation and reporting roll up to the holding PSU. Pick it when the authorities deal with the group as one payer, or the client wants consolidated payroll reporting. Oracle's own example has one legal entity as a PSU with two separate legal entities that are legal employers.

> **Consultant note.** Balances and statutory reports are built around the PSU. Once payroll has run, restructuring PSUs is a migration project, not a setting change. Decide the model in the design workshop, before anything is built.

### LDGs on the pod

**Navigation:** My Client Groups → Workforce Structures → Legislative Data Groups, or Setup and Maintenance → Tasks → Search: Manage Legislative Data Groups (functional area: Legal Structures). Opens a Redwood page.

The search bar matches LDG names, not countries: "Saudi" finds nothing, because the Saudi LDGs are named "SA ...". Use the Country chip to filter by country.

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The lecture says LDG = country. That is the normal design, but it isn't a hard rule: Oracle requires at least one LDG per country, and this pod has two for Saudi Arabia (a standard one and a public sector one, each with its own cost allocation structure). A second LDG for a country is justified when a group of companies needs its own elements or costing. | D3. Manage Legal Entities |

**Purpose.** This task holds the legal entity itself: name, country, identifier, dates, legal address and registration, and the two HCM flags (Payroll statutory unit, Legal employer). The lecture's scope line is "Create New Legal Entity". HCM information (D4) is a layer on top, so the entity must exist here first.

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Legal Entity (functional area: Legal Structures) → Select Scope: Search Legal Entities

Search (collapsed)

Expand to search by name; Advanced adds more fields. Saved Search All Legal Entities lists everything

Toolbar

Create (plus), Edit (pencil), Export to Excel, Query By Example (a filter box above each column), Freeze, Wrap

Columns

Name, Country, Legal Entity Identifier, Address, Active, Payroll Statutory Unit, Legal Employer, Parent Payroll Statutory Unit. Columns Hidden 1: View > Columns shows it

Done

Back to the task list

### Creating a legal entity

1. Create the legal address first in Manage Legal Addresses (the first task in Legal Structures). The entity page can only pick an address that already exists.
1. In Manage Legal Entities click Create (plus).
1. Pick the Country. It decides which registration fields the page asks for.
1. Enter the Name (the registered name) and the Legal Entity Identifier, an internal unique code.
1. Enter the Start Date deliberately. Left blank, the entity is effective from the creation date, and migrated hires dated earlier won't fit inside it.
1. Tick Payroll statutory unit and/or Legal employer. For Model 2, leave Payroll statutory unit unticked and pick the parent in the Payroll Statutory Unit field.
1. In the registration section, pick the identifying jurisdiction and the legal address, and enter the registration numbers the country asks for (D3 table below).
1. Click Save and Close. Oracle creates the registration with the identifying jurisdiction and the main legal reporting unit automatically.

1 Country

Country of registration

> **Note.** Read-only after creation

2 Name / Legal Entity Identifier

Registered name / internal unique code

> **Note.** Agree an identifier convention, for example NVA_SA_01. It appears in reports, integrations and HDL files

3 Start Date / End Date

When the entity exists

> **Note.** End-date an entity to stop using it; nothing is deleted

4 Payroll statutory unit

"Legal entity registered to report payroll tax and social insurance" (field help)

> **Note.** Tick for an entity that pays and reports

5 Legal employer

"Legal entity that employs people" (field help)

> **Note.** Needs a PSU: itself, or a parent in the field below

6 Payroll Statutory Unit

"Payroll statutory unit that owns the legal employer" (field help)

> **Note.** Greyed when the entity is its own PSU. This is the Parent PSU column

7 Legal Entity Addresses

Dated addresses with one primary

> **Note.** Add a new dated row for a move; don't overwrite

Registration (create page)

Identifying jurisdiction, legal address, country number, LRU registration number

> **Note.** Saudi Arabia asks for a GOSI Number, Egypt for an EG Company Registration Number

### AIX legal entities as created (23 November 2026)

The eight entities from B4 were created in another session on 23 November with the values from the B4 table. They were checked on the pod on 24 November.

| Legal entity | Country | Identifier | PSU | Legal employer | Legal address |
| --- | --- | --- | --- | --- | --- |
| AIX_HOLDING_COMPANY | Saudi Arabia | 123123 | Yes | Yes | AIX HQ Riyadh (placeholder) |
| AIX Egypt LE | Egypt | 456456 | Yes | Yes | Smart Village, Giza |
| AIX Automotive and Robotics Egypt LE | Egypt | 4564568 | No | No | Smart Village, Giza |
| AIX Gaming Egypt LE | Egypt | 232323 | No | No | Smart Village, Giza |
| AIX Professional Visualization Egypt LE | Egypt | 2323233 | No | No | Smart Village, Giza |
| AIX Corporate and Shared Services Saudi Arabia LE | Saudi Arabia | 32323 | No | No | AIX HQ Riyadh (placeholder) |
| AIX Data Center Saudi Arabia LE | Saudi Arabia | 456456342 | No | No | AIX HQ Riyadh (placeholder) |
| AIX Networking Saudi Arabia LE | Saudi Arabia | 45645634 | No | No | AIX HQ Riyadh (placeholder) |

Egypt legal address

Created in Manage Legal Addresses; City picked from the geography list, State filled in as Giza

VALUE USED Smart Village, Cairo-Alexandria Desert Road, Giza (from B4)

Saudi legal address

The guide has no Riyadh street address yet; Saudi format requires Address Line 1, City and Postal Code

VALUE USED AIX HQ Riyadh (placeholder), Riyadh, postal code 11564

GOSI Number (Saudi) / EG Company Registration Number (Egypt): The entity's identifier, as a training value

Required by the country registration section; not in the guide

| Field | Value | Note |
| --- | --- | --- |
| Registration numbers | From the B4 table | For example LRU registration 123123 (holding) and 45645643 (Egypt LE) |

Flags

Ticking Legal employer requires a PSU, and no other PSU existed, so the parents became their own PSUs

VALUE USED Both flags on the two parents; none on the six operating companies

> **Consultant note.** Read the list like an auditor. On dev36 every entity is Model 1 and no entity has a parent PSU. Oracle's demo entities use a clean identifier convention (LE_AU_1, LE_BE_1, LE_BR_1), while trainee entities use numbers such as 852485 or 12345. Two Egypt entities (one trainee entity and a second trainee entity) share one address. None of this breaks anything today, but each is the kind of thing a configuration review flags.

### Legal addresses (Manage Legal Addresses)

The legal entity page picks its address from a list; it can't create one. New legal addresses are created in their own task, then selected on the legal entity. The ESC creates the first ones automatically when it creates the legal entities.

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Legal Addresses (functional area: Legal Structures)

1. Search by country to check the address doesn't exist yet.
1. Click +. The Location Create window asks for country, address lines, city, state, postal code, county and time zone; the fields follow the country's address format (B11) and geography (B10).
1. Click OK, then Save on the page. The address is not kept until the page is saved.
1. Open the legal entity (D3) and pick the new address.

> **Consultant note.** A company can have more than one address. The legal address is the registered one used on statutory documents; the places where people work are locations (D9).

**Good to know**

- Nothing delivered. Oracle ships no legal entities; each one is created by the ESC or here.
- Employer flag. Only legal entities flagged as legal employer appear in the hire flow.

## D4. Manage Legal Entity HCM Information

**Purpose.** Enterprise HCM Information (Part C) sets the defaults for the whole company. This task overrides them for one legal entity, and holds the HCM settings each role needs. The lecture's scope line is "Update configuration and override enterprise level". The page has a Legal Employer tab only if the entity is a legal employer, and a Payroll Statutory Unit tab only if it is a PSU.

**Navigation:** Legal Structures → Manage Legal Entity HCM Information (with scope), or Tasks panel → Search → Manage Legal Entity HCM Information (search page)

### The search page

- Legal Entity Name or Legal Entity Identifier is required ("at least one is required"). The name matches from the start: "SA" finds SA PS Legal Entity and Saudi Arabia Legal Entity, but not another trainee Saudi Arabia LE.
- Legal Employer, Payroll Statutory Unit and Parent Payroll Statutory Unit are the two models as filters. Legal Employer Yes with PSU No lists Model 2 companies; Parent PSU lists every company under one holding PSU. With both set to Yes, only Model 1 entities appear.
- Create HCM Information in Spreadsheet downloads a workbook (ADF Desktop Integration add-in for Excel on Windows) to load HCM information for many entities at once. An upload writes straight to the entities, so don't try it on a shared pod.

> **Consultant note.** Use this page as an audit screen. Legal Employer Yes and PSU No lists every company that depends on a parent; check each one has a parent PSU. PSU Yes lists every PSU; open each and check its Associated Legislative Data Group (below).

### Legal Employer tab: Legal Employer Details

Effective Start Date 1/1/01 and Status Active show the page is date-effective, like Enterprise HCM Information. The left links are the sections of the tab: Legal Employer Details, the country section (here Saudi Arabia Legal Employer Information) and Position Synchronization. A blank field means "use the enterprise value"; fill one only when this company must behave differently.

1 Work Start / End Time, Standard Working Hours and Frequency, Annual Working Duration and Units

Enterprise workday information. The legal employer is the last stop before the enterprise in the hours defaulting chain (C2)

SCENARIO Enterprise standard 40 hours a week, but the Saudi company works a longer week: without the override every Saudi full-timer gets an FTE above 1

2 Salary Level

Same setting as at enterprise level

SCENARIO Only matters for employment models with employment terms

3 Worker Number Generation

Enterprise worker numbering. The legal employer setting takes precedence

SCENARIO One company keeps its own sequence. Numbers are then not unique across the group, and a global transfer or a rehire into another legal employer gives a new worker number. A legal employer can switch to manual numbering at any time, but to automatic only while it has no worker relationships

4 Allow Employment Terms Override at Assignment / People Group Flexfield Structure

Their enterprise twins

SCENARIO Rarely changed per company

5 Minimum Working Age

Age check on hire

SCENARIO Set to 18: hiring someone younger gives a warning, not a block (PER-1531241)

6 Minimum / Maximum Retirement Age, Maximum Age of a Minor

Age reference points checked by the system

SCENARIO Set where the country's rules differ

7 Employment Model

Enterprise employment model (C4)

SCENARIO One company uses multiple assignments while the group stays single. It can change later with limits: Single or Multiple Assignments can move to any model at any time; moving away from a contract model is allowed only while the legal employer has no work relationships

Same rules as C1: Update when a rule changes from a date (a new standard week from 1 January), Correct for a typo, Delete Record removes a dated row and its history.

### Country section and Position Synchronization

The country section appears because the entity is in Saudi Arabia; an Egypt entity shows its own section instead. This is how localizations plug in: same task, extra fields per country. The two Saudi fields appear to tell the Saudi localization which phone types to treat as mobile and home in Saudi outputs; Oracle's documentation for them wasn't found, so treat that reading as unconfirmed.

Enable Position Synchronization is required and shows Use Enterprise: the company follows the enterprise setting from C6. The attribute list is the same as at enterprise level, plus Position Name. Three cases: the company follows the enterprise (leave it); the enterprise syncs but this company hires by job only (switch it off here); or sync is off globally but this company runs strict position control (switch it on here and choose the attributes).

### Payroll Statutory Unit tab

Payroll Statutory Unit Details

The PSU's link to its LDG, the most important field in this lecture; when its fiscal year starts

FIELDS Associated Legislative Data Group; Fiscal Year Start

Pay Advance Details

Oracle's pay advance feature (employees request part of their earned pay early). Outside the lecture

FIELDS Individual compensation plan, blackout period offset, available net pay percentage, request limits, override flow pattern

Saudi Arabia Payroll Statutory Unit Information

The identifiers on the files sent to GOSI and the wage protection system

FIELDS GOSI Office Code (required); Ministry of Labor Employer ID (required) and WPS Employer Bank ID

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | Class notes (11/11): "Manage Legal Entity HCM Information: search and add > Save and Close" is the scope step; "everything runs back" to this task, because the later setup (assignments, payroll, reporting) traces back to the legal employer and PSU settings made here. In Model 1 each Saudi company carries its own GOSI and wage protection IDs; in Model 2 only the holding PSU does. | GOOD TO KNOW |

- One PSU per employer. A legal employer belongs to one PSU only, and each PSU belongs to one LDG.
- Redwood version. The Redwood page under My Client Groups > Workforce Structures asks for an effective date and reason instead of Update or Correct.

## D5. Manage Legal Reporting Unit

**Purpose.** A legal reporting unit (LRU) is the lowest level of the legal structure: a part of a legal entity with its own reporting obligation. Oracle creates one, the main legal reporting unit, when the legal entity is saved. Extra units are created here, for example a branch with its own registration.

**Navigation:** Legal Structures → Manage Legal Reporting Unit → Select Scope: legal entity, then legal reporting unit

1 Territory

Country, from the legal entity

> **Note.** Read-only

2 Legal Reporting Unit Name

Defaults to the legal entity's name

> **Note.** Rename once branches exist, for example "another trainee KSA - Riyadh HQ". Renaming the LRU doesn't rename the entity

3 Start Date / End Date

When the unit exists

> **Note.** End-date a closed branch after moving its workers; keep it for past reports

4 Main Legal Reporting Unit / Main Effective Start Date

Yes for the identifying unit; the date it became the main one

> **Note.** One main unit per entity at a time. The date field's exact use wasn't confirmed in Oracle's documentation

5 Legal Reporting Unit Addresses

Dated addresses (Primary, Current Status, Address, Purpose, Contact Preferences, Site Number, Time Zone)

> **Note.** The columns come from Oracle's shared party model, used by Financials too. "Address date range: Current" filters to today's address

| Field | Value | Note |
| --- | --- | --- |
| Example | The Saudi office moves from KAFD next March. Don't overwrite the address: add a new address starting in March and make it primary from then. Reports for earlier periods still print the old address. | GOOD TO KNOW |

- At least one. Every legal entity has one legal reporting unit created with it; add more only for separate registrations, such as another tax office.

## D6. Manage Legal Reporting Unit HCM Information

**Purpose.** The lecture's scope line is "Tax Reporting Unit - Reporting Establishment": this task classifies an existing LRU as a tax reporting unit (TRU), a reporting establishment, both or neither, and holds the HCM details for each role. It doesn't create anything: LRUs can't be marked as a TRU or reporting establishment when they are created.

Tax reporting unit (TRU)

Grouping workers for tax and social insurance reporting

NOTES A child of a PSU. Under a Model 2 holding PSU, a TRU can be tied to the legal employers it reports for

Reporting establishment

HR statutory reporting that isn't tax, such as government labour or headcount returns

NOTES Can also be a TRU

After the scope, the task opens a Redwood search page that ignores the scope and starts empty until you search.

Name / Registration Number

What the search bar matches

Identifying

Y = the main LRU created with the legal entity; N = an extra unit added later

Legal Entity

Units of one company only: the quickest filter

Legal Entity Is a Legal Employer / Is a Payroll Statutory Unit

Filters on the parent company's role. TRU candidates sit under PSUs

Legal Reporting Unit Registration Code

The type of registration, set by the jurisdiction (for example RN, or HRX_IE_PAYE_REF for Ireland's PAYE reference)

Registration Number

The number itself

Tax Reporting Unit / Reporting Establishment

Yes or No: the classification

Manage Legal Reporting Unit Classification

Greyed until a row is selected; opens the panel where TRU and reporting establishment are ticked

The six operating companies' LRUs don't appear, because their legal entities have no HCM role yet. Once they become legal employers they will.

> **Consultant note.** The Registration Code column is a quick audit. another trainee plc (Ireland) has HRX_IE_PAYE_REF, correct for Ireland. another trainee Song Brand UK LE has CUIT, which is Argentina's tax ID code, on a UK company: its identifying jurisdiction was probably picked wrongly in Manage Legal Entity, and every UK statutory report would carry the wrong registration type.

**Good to know**

- TRU link. A tax reporting unit reaches legal employers only through the PSU above it.

## D7. Reference Data Sets and Business Units

**Purpose.** B7 and B8 designed the business units and the one-set-per-country model inside the ESC, but that configuration can't be loaded on this pod. So, as with the legal entities, the same design was built with the individual tasks on 23 November 2026: two reference data sets first, then eight business units that each point to their country's set.

### Manage Reference Data Sets

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Reference Data Sets

1. Search for the set code first (NVAIX) to make sure nobody on the pod already has it.
1. Click Add Row (plus). Enter the set code, set name and a description that says what the set is for.
1. Click Save and Close. The set is empty until departments, locations, jobs and grades are created in it.

| Field | Value | Note |
| --- | --- | --- |
| Set Code | NVAIX_SAUDI, NVAIX_EGYPT | The key other pages look the set up by. Keep it short and stable; it can't be changed later |

Set Name

What users see in Set lists on location, department, job and grade pages

VALUE AIX Saudi Arabia SET, AIX Egypt SET

Description

Say who shares the set, so the next consultant doesn't put the wrong data in it

VALUE Shared reference data for all AIX Saudi Arabia (or Egypt) business units

### Manage Business Units

**Navigation:** My Client Groups → Workforce Structures → Manage Business Units, or Setup and Maintenance → Tasks → Search: Manage Business Unit (functional area: Organization Structures)

1. Search the list for the name first, then click Create (plus).
1. Enter the Name, leave Active ticked.
1. Location is optional. Leave it blank if the location doesn't exist yet; you can add it later.
1. Default Set: search by the set code (NVAIX_SAUDI). Typing the set name gives "Invalid value".
1. Click Save and Close.

| Business unit | Default set |
| --- | --- |
| AIX_HOLDING_COMPANY BU | NVAIX_SAUDI |
| AIX Corporate and Shared Services Saudi Arabia BU | NVAIX_SAUDI |
| AIX Data Center Saudi Arabia BU | NVAIX_SAUDI |
| AIX Networking Saudi Arabia BU | NVAIX_SAUDI |
| AIX Egypt BU | NVAIX_EGYPT |
| AIX Automotive and Robotics Egypt BU | NVAIX_EGYPT |
| AIX Gaming Egypt BU | NVAIX_EGYPT |
| AIX Professional Visualization Egypt BU | NVAIX_EGYPT |

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The lecture lists the three tasks as one flow: Manage Business Units, Manage Reference Data Sets, Manage Business Unit Set Assignment ("link BU with RDS"). Creating the sets first saves a step, because the Default Set on the business unit already makes the link for every reference group. Set Assignment is then only for exceptions. | GOOD TO KNOW |

- Set is permanent. The set on a department, location, job or grade can't be changed after it is created.

## D8. Workforce Structures and Manage Divisions

From here the lecture moves from the legal skeleton to the workforce structures that people are actually assigned to. They have to be built in order, because each one picks the one before it from a list:

The lecture's line "[Job, Department, Grade, Location] > RDS > BU; [Position] > BU > RDS" says the same thing from the other side: a job, department, grade or location belongs to a reference data set, and a business unit reaches it through its set. A position belongs to a business unit directly. When a department doesn't appear in a list during a hire, the first question is which set it's in and which set the worker's business unit uses.

Put together, the organization levels of the enterprise, from the top down, are:

| Level | What it is | Built in |
| --- | --- | --- |
| Enterprise | The whole group | B5, ESC |
| Division | A line of business, for management and reporting | D8 |
| Legal entity / legal employer | The registered company that employs people | D3, D4 |
| Business unit | The unit that runs HR transactions and owns positions | D7 |
| Department | Where people work day to day; can be split into sub-departments, units and sections through the department tree | D10, D11 |
| Location | The physical site | D9 |
| Legislative data group | Payroll partition per country: country, currency, costing | B9, linked to the PSU in D4 |

### Manage Divisions

**Purpose.** A division is a line of business in the management structure (B3). It has no legal or payroll role; it is there for reporting, approvals and the organization tree. Divisions are not set-enabled, so they have no Set field and can pick a location in any country.

**Navigation:** My Client Groups → Workforce Structures → Divisions, or Setup and Maintenance → Tasks → Search: Manage Divisions (functional area: Workforce Structures). Both open the Redwood Divisions page.

1. Search the list for AIX first, so you don't create a duplicate.
1. Click Add Division (or Add above an existing list).
1. Leave Effective Start Date at 1/1/1951 unless the design gives another date.
1. Enter the Name, keep Status Active, and pick the Location.
1. Leave Organization Manager Information blank until the division head is hired, then add them as Manager.
1. Click Submit. The page returns to the list with "Division created".

1 Effective Start Date: 1/1/1951

The page's default. A division is dated, and it can only point to a location that exists on that date

2 Name: AIX + line of business

Same names as the ESC design in B3. There is no code field; the name is what users see

3 Location: AIX HQ Riyadh or AIX HQ

The main site of the division. The list shows locations from every set and country

4 Organization Manager Information: Blank

Reporting Name and Manager: the division head, used by approvals and the organization chart once that person is hired

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | A classmate's guide notes that a division dated 1951 can't link to a location dated 2026: the location must start on or before the division. AIX avoids this by dating locations, divisions and departments all 1/1/1951. Get the first start date right when the record is created: a location's first effective start date can't be changed later, and Update only adds a row from a later date. An organization's earliest start date can be moved only with HCM Data Loader (ReplaceFirstEffectiveStartDate = Y). Organizations can't be end-dated; make them inactive instead. | GOOD TO KNOW |

- Inactive, not deleted. Organizations can't be deleted or end-dated; make them inactive instead.

## D9. Manage Locations

**Purpose.** A location is a physical place where people work. Departments, positions, business units and worker assignments pick it from a list, and its working hours feed the hours defaulting chain (C2).

Legal address or location? The legal address (Manage Legal Addresses, D3) says where a company is registered; it belongs to the legal entity and prints on statutory reports. A location says where the work happens. One building can be both, but Oracle keeps two records, so the address is typed twice. AIX now has both for each country.

**Navigation:** My Client Groups → Workforce Structures → Locations, or Setup and Maintenance → Tasks → Search: Manage Locations

1. Search for AIX to check the location doesn't exist yet, then click Add Location.
1. Keep the effective start date at 1/1/1951. Pick the Location Set first: it decides which business units can use the location.
1. Enter the Name and a Code.
1. Check Standard Working Hours and the site flags.
1. Under Addresses, choose the Country first; the address fields change to that country's format (B11).
1. Fill the address and the Time Zone Code, then Submit.

1 Effective Start Date: 1/1/1951

Same as the divisions and departments that will point to it

2 Location Set: AIX Saudi Arabia SET

Defaults to Common Set, which every business unit on the pod can see. Choose the country set so only AIX Saudi business units get it

3 Name: AIX HQ Riyadh

What users pick in lists

4 Code: NVAIX_HQ_RIYADH

Required and unique. Used in searches, HDL files and integrations

5 Standard Working Hours / Frequency: 40 Weekly

Default hours in the chain Position > Job > Location > Department > Legal Employer > Enterprise. Saudi and Egyptian labour law allow up to 48 a week; 40 follows the enterprise standard

6 Employee Location, Office Site, Ship-to, Bill-to, Receiving, Deliver-to: Yes

Employee Location makes it pickable on assignments. The others are for procurement and supply chain

1 Country: Saudi Arabia

Choose first; it switches the address format

2 Address Line 1: King Abdullah Financial District (KAFD)

Street or district

3 City, Postal Code: Riyadh, 13519

Both required in the Saudi format and typed as free text, because Saudi geography validation is off on this pod (B11)

4 Time Zone Code: Asia/Riyadh (UTC+3)

Used for time and scheduling at this site

The Egypt location uses AIX Egypt SET, code NVAIX_HQ_EGYPT, and the Smart Village address. Here City is a list from the Egypt geography, and picking Giza filled State with Giza by itself. That is geography validation working: the address can only use places that exist in Manage Geographies. Time zone Africa/Cairo (UTC+2).

> **Consultant note.** The business units were created before the locations existed, so their Location field is still blank. Add AIX HQ to the four Egypt business units and AIX HQ Riyadh to the four Saudi ones.

## D10. Manage Departments

**Purpose.** A department is where a worker sits in the organization: their assignment carries it, managers and approvals follow it, and costs can be charged to its cost center. The lecture's example gives three top departments (IT, HR, Finance) with two sub-departments each. They were built with the AIX prefix.

**Navigation:** My Client Groups → Workforce Structures → Manage Departments → Add Department, or Setup and Maintenance → Tasks → Search: Manage Departments

The search page is Redwood, but Add Department opens the classic three-step create train: Department Description, Department Details, Review.

### Step 1: Department Description

1. Change Effective Start Date to 1/1/51 and tab out. Do this first: changing the date refreshes the page and clears the set.
1. Department Set: open the list, click Search..., search by Reference Data Set Code NVAIX_SAUDI, select the row and click OK.
1. Enter the Name.
1. Location: open the list, Search..., search by Code NVAIX_HQ_RIYADH, select and OK. The address appears under it.
1. Click Next.

1 Effective Start Date: 1/1/51

This page defaults to today's date, unlike divisions and locations (1/1/1951). Left at today, no worker could be placed in the department with an earlier hire date, for example during data migration

2 Department Set: AIX Saudi Arabia SET

Defaults to Common Set. The set decides which business units can see the department

3 Name: AIX IT Department

Department names must be unique across the enterprise, even in different sets. If several departments need the same label, enable the optional Department Title, which doesn't have to be unique

4 Location: AIX HQ Riyadh

Where the department sits. The address is read from the location

### Step 2: Department Details

1 Organization Manager Information

The department head, used by approvals, the org chart and manager-based security. Left blank until people are hired

FIELDS Reporting Name, Manager

2 GL Cost Center Information

Links the department to a General Ledger cost center so payroll costs can go to it. Needs the Financials chart of accounts

FIELDS Company Value Set, Company, Cost Center Value Set, Cost Center, Cost Center Manager

3 Workday Information

Department-level override in the hours defaulting chain (C2): it wins over the legal employer and enterprise

FIELDS Work start and end time, standard working hours and frequency, annual working duration

4 Legal Employers That Share This Department

Optional list of legal employers that use the department

FIELDS Legal Employer

Below these the page shows country sections from other localizations (Canada, UK HESA, US healthcare, Spain). They don't apply to AIX; leave them empty.

### Submit

Click Submit. Oracle warns "The request will be submitted. Do you want to continue? (HRC-1035163)"; click Yes, then OK on the confirmation. The page returns to the Redwood search.

| Class example | AIX department |
| --- | --- |
| Groupz_IT_Dep | AIX IT Department |
| Groupz_IT_Enterprise Application | AIX IT Enterprise Applications |
| Groupz_IT_Infrastucture and Operations | AIX IT Infrastructure and Operations |
| Groupz_HR_Dep | AIX HR Department |
| Groupz_HR_Operations | AIX HR Operations |
| Groupz_HR_Recruitment | AIX HR Recruitment |
| Groupz_FIN_Dep | AIX FIN Department |
| Groupz_FIN_Fixed_Assets | AIX FIN Fixed Assets |
| Groupz_FIN_Accounts_Payables | AIX FIN Accounts Payable |

### Departments for the operating divisions

The nine class departments are all central functions, so on their own they would leave the five operating divisions with nowhere to place their people. Every worker's assignment needs a department, and the Egypt business units can't see departments in the Saudi set. To make the structure complete, two departments were added to each operating division on 24 November 2026, with the same steps as above. The only differences are the set and location: Egypt departments use AIX Egypt SET (NVAIX_EGYPT) at AIX HQ (NVAIX_HQ_EGYPT); Saudi departments use the Saudi set at AIX HQ Riyadh.

| Division | Departments | Set | Location |
| --- | --- | --- | --- |
| AIX Automotive and Robotics | Automotive and Robotics Engineering, Automotive and Robotics Sales | NVAIX_EGYPT | AIX HQ |
| AIX Gaming | Gaming Engineering, Gaming Sales | NVAIX_EGYPT | AIX HQ |
| AIX Professional Visualization | Professional Visualization Engineering, Professional Visualization Sales | NVAIX_EGYPT | AIX HQ |
| AIX Data Center | Data Center Engineering, Data Center Operations | NVAIX_SAUDI | AIX HQ Riyadh |
| AIX Networking | Networking Engineering, Networking Operations | NVAIX_SAUDI | AIX HQ Riyadh |

Naming follows the same convention: AIX + division + function. Engineering and Sales for the Egypt product divisions, Engineering and Operations for the Saudi infrastructure divisions.

> **Consultant note.** Why IT, HR and Finance sit only under Corporate and Shared Services: in a shared services model one team in Riyadh runs these functions for the whole group, Egypt companies included. The operating divisions only get the departments where their own work happens. In an interview, describe it that way: central functions in one shared services division, operating departments in each line of business.

> **Consultant note.** Nothing on the department page makes HR Operations a child of HR Department. The parent and child lines come from the organization (or department) tree, built next in Lecture 3. That is why the sub-departments were created as ordinary departments.

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The class names use underscores and a few typos (Infrastucture, Accounts Payables). The AIX names follow the guide's convention (prefix, space, readable name) and fix the spelling, since department names show on payslips and reports. | GOOD TO KNOW |

- Unique names. Department names must be unique across the enterprise. Use the optional Department Title for a shared label such as Human Resources.
- Classifications. One organization can be both a department and a division; the classification decides where it appears.

## D11. Manage Organization Trees

**Purpose.** Every structure built so far is a flat list. A division doesn't know which departments belong to it, and HR Operations doesn't know it sits under the HR Department. The organization tree is where those parent and child lines are drawn. Oracle uses it for the organization chart, for reports that roll headcount and cost up the hierarchy, and for security, where a manager or HR specialist can be given access to an organization and everything below it in the tree.

A tree has three layers. The tree structure is the template Oracle delivers: for organization trees it is PER_ORG_TREE_STRUCTURE, which says the nodes come from the Organization Tree Data Source (any HCM organization: legal entities, business units, divisions, departments). The tree is your instance of it, with a code and a set. The tree version holds the actual nodes and carries the effective dates and the status. Only one version of a tree can be active at any time, so a restructure is done in a new version that replaces the active one.

**Navigation:** My Client Groups → Workforce Structures → Manage Organization Trees, or Setup and Maintenance → Tasks → Search: Manage Organization Trees (functional area: Workforce Structures). Classic ADF page.

### The order of work

1. Create Tree. Actions > Create Tree. Give a name and code, choose the tree structure PER_ORG_TREE_STRUCTURE and the set (Common Set for an enterprise-wide tree). The data source is filled in from the structure.
1. Create Tree Version. Select the tree, Actions > Create Tree Version. Give a version name and effective start date, and leave the status Draft while you build.
1. Specify nodes. Add the root node, then add children under each node (see below).
1. Set the version Active. Actions > Set Status > Active. Activating runs the audit (fourteen validators: duplicate nodes, missing nodes, effective dates, root node and so on) and the row and column flattening automatically. The same can be done from Actions > Audit, ticking "Set tree version status to active after audit is successfully complete".
1. Audit and flatten by hand when needed. After editing a version that is already active, run Actions > Audit (Online Audit), then Actions > Flatten > Row Flattening and Column Flattening. Reports and security read the flattened tables, not the tree itself, so a tree that isn't flattened is invisible to them.

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The lecture's steps are Create Tree, Create Version, Set Status Active, Flatten, and that matches Oracle: activating a version audits and flattens it automatically. The manual audit is needed in one case, seen on this pod: after an active version was edited online, Oracle refused to flatten it until the audit had been run again (screenshot below). | The AIX tree on the pod |

The tree built on the training pod: AIX_ORG_TREE_V1, code AIX_ORG_TREE_V1, Common Set. It has two versions: V1 (Draft, 11/1/1950) and V11 (Active from 1 November 1950). V11 is the one in use.

| Level | Node | Children |
| --- | --- | --- |
| Root | AIX_HOLDING_COMPANY (legal entity) | The six divisions, AIX Egypt LE, the holding company business unit |
| Division | AIX Corporate and Shared Services | Its business unit; FIN, HR and IT Department, each with its two sub-departments |
| Division | Each operating division | Its business unit and its two departments (added on 24 November) |
| Legal entity | AIX Egypt LE | AIX Egypt BU |

### Editing an active version

V11 was already active, so selecting it and clicking Edit raises the Update Tree Version warning: editing would normally send the version back to Draft, and the tree would stop working until it is activated again. The checkbox in the warning avoids that.

### Adding nodes

1. On Specify Nodes, click the parent row (for example AIX Automotive and Robotics).
1. Click the green + (Create) in the toolbar. In Add Tree Node, keep Tree Node Type = Specific value and the Organization Tree Data Source, then click Search under Tree Node Details.
1. In Search Node, type the start of the name and click Search. The results show the Classification Name, which tells you whether a row is a division, business unit or department.
1. Ctrl-click every row you want under that parent and click Add Tree Node, then OK.
1. Use View > Expand All to check the result, then click Submit at the top right.

The ten operating departments from D10 were added this way on 24 November 2026, two under each operating division. Submit returned "Tree version AIX_ORG_TREE_V11 for tree AIX_ORG_TREE_V1 updated successfully."

### Why only Corporate and Shared Services has IT, HR and Finance

This is the question a reviewer will ask when they see the tree. AIX runs a shared services model: one IT, HR and Finance team in Riyadh serves the whole group, the Egypt companies included. Those central functions therefore live once, under AIX Corporate and Shared Services. The operating divisions only carry the departments where their own work happens: Engineering and Sales for the Egypt product divisions, Engineering and Operations for the Saudi infrastructure divisions.

> **Consultant note.** Say it this way in an interview: central functions in one shared services division, operating departments under each line of business. If a division later gets its own HR or Finance team, add the department and place it under that division in a new tree version. The structure doesn't change, only the nodes.

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The diagram in D10 shows the target design, with each operating legal entity between its division and its business unit. The pod tree skips that level because those legal entities can't be selected yet: only legal entities flagged as legal employer or PSU are HCM organizations. Once they are flagged, add them in a new tree version. | Audit and flatten |

The first flattening attempt after the node change failed with "Tree version status is currently active. Please run audit for the tree version changes before running flattening." An online edit leaves the version active, but Oracle still wants the changed nodes validated before it rebuilds the flattened tables.

With the audit clean (14 of 14), Row Flattening and then Column Flattening both completed with "Flattening completed successfully." The pages then return to the tree list with the Done button. On this pod Done sometimes needs a second click.

**Class vs Oracle:** Row flattening stores every ancestor and descendant pair (used by security and roll-ups). Column flattening stores each node with its level 1, 2, 3 ancestors in columns (used by OTBI analyses). Both run automatically when a version is set Active; run them by hand after editing an active version.

|  | Row flattening | Column flattening |
| --- | --- | --- |
| Stores | One row per ancestor and descendant pair, with the distance between them | One row per node, with its level 1, 2, 3 ancestors in fixed columns |
| Used by | Security profiles and approvals: everything under this node | OTBI and BI reports grouped by tree level |
| Uneven branches | Handled naturally | Short branches are padded by repeating the lowest node |
| Example A > B > C | 6 rows: A-A, A-B, A-C, B-B, B-C, C-C | 3 rows: A/A/A, A/B/B, A/B/C |
| If skipped | New departments don't appear in secured searches | Reports show old or missing levels |

**Good to know**

- Used by security. Organization security profiles (G7) can use this tree to give access to a department and everything below it.
- One active version. Restructures are made in a new version that replaces the active one.

## D12. Actions and Action Reasons

**Purpose.** Every employment transaction in Oracle is recorded with an action, and optionally a reason. They are what turn a history of changed rows into something a report can count: how many promotions this year, how many terminations were voluntary, how many transfers came from a reorganization. The lecture puts it as "for reporting and analytical purposes".

1 Action type

Predefined by Oracle and can't be added to. It decides what the transaction does: Hire an Employee, Promote, Change Location, Terminate Work Relationship, Global Transfer. Each employment flow is tied to one or more action types

2 Action

Your configurable name for a transaction, attached to one action type. Oracle delivers some (Promotion, Job Change, Location Change, Involuntary Termination) and you can add your own, such as Hire Part-Time under the hire type. Can be limited to countries and roles

3 Action reason

Why it happened: Performance, Reorganization, Internal Recruitment. Optional. One reason can be associated with many actions, and a reason limited to a country must match a country on the action

**Example:** A manager promotes an engineer. The user picks the action Promotion (action type Promote, so Oracle runs the promotion flow) and the reason Performance. A year later a turnover and mobility report can split promotions by reason, and terminations into voluntary and involuntary.

**Navigation:** My Client Groups → Workforce Structures → Configure Actions (actions) and Action Reasons (reasons) (or Setup and Maintenance → Tasks → Search: Manage Actions / Manage Action Reasons; both open the Redwood pages)

### Configure Actions

The list shows Action Name, Action Code, Action Type Description and the dates. The end date 12/31/12 is 31 December 4712, Oracle's open end date. Several rows are other trainees' work: Add Position (code ADD POSITION, type Create Position) and Employee Promotion (type Promote, ending 1/15/27).

Opening the delivered Promotion action shows every field you set when you create your own:

1 Action Code

Fixed once saved. Used in HDL loads and reports, so keep it in capitals with underscores (the pod has codes with spaces, which is legal but awkward in files)

2 Action Name

What users see in the Action list on a transaction

3 Type

The predefined action type. This is what makes the action run the promotion flow

4 Country and Role

Limit the action to legislations or to the roles that may use it. Empty means everyone

5 Used in Contract, Start and End Date

Whether the action can be used on a contract change, and the period it is offered

6 Assignment Status, Reorganization Related

A default assignment status for the action, and a flag for reorganization reporting

7 Associated action reasons

The reasons offered when this action is picked. Promotion has Internal Recruitment, Reorganization and Performance

- A custom termination action must have its termination type set (voluntary or involuntary).
- Don't end-date Oracle's seeded actions, and keep at least one active action for each action type that applies to all countries.
- Action reasons run from 1-Jan-1951 to 31-Dec-4712; their dates can't be changed. A reason can't be created from inside the action; create it in Action Reasons first, then associate it.

### Action Reasons

Action Reasons lists the reasons with their codes. Add Action Reason takes a code, name and description; the link to actions is made from the action (Associate) or from the reason.

### Proposed AIX actions and reasons

Not created yet. This is the plan to confirm with the client (or class) before anyone adds rows to the shared list. Each line reuses a delivered action where one exists.

| Business event | Action (type) | Reason to add | Code |
| --- | --- | --- | --- |
| Move between the Saudi and Egypt companies | Global Transfer (Global Transfer) | Intercompany transfer | NVAIX_INTERCO_TRANSFER |
| Staff moved into shared services | Job Change (Change Employment) | Shared services consolidation | NVAIX_SSC_CONSOLIDATION |
| Promotion after the annual review | Promotion (Promote) | Delivered Performance reason | No new reason |
| Saudization replacement | Involuntary Termination (Terminate Work Relationship) | Nitaqat replacement, limited to Saudi Arabia | NVAIX_NITAQAT |

> **Consultant note.** The reason "FILLING A POSITION" with code AIX+PROMOTE is already on the pod. If it is yours from class, reuse it and associate it with Promotion. If it isn't, leave it alone and agree with whoever made it before AIX uses it.

**Good to know**

- Country filter. A country-specific action appears only for workers whose legal employer is in that country.
- Where they show. These actions and reasons appear in Hire (H4), Terminate (H5) and Mass Updates (H6).

## D13. Findings on the Shared Pod

| # | Finding | Why it matters |
| --- | --- | --- |
| 1 | Associated LDG empty on AIX_HOLDING_COMPANY, AIX Egypt LE and another trainee Saudi Arabia LE | No payroll can run for these PSUs |
| 2 | AIX operating companies have neither flag | Nobody can be hired into them; their LRUs are invisible to HCM |
| 3 | Every entity on the pod is Model 1; no parent PSU anywhere | Model 2 can't be seen on this pod except by building it |
| 4 | another trainee Song Brand UK LE registration code CUIT (Argentina) | Wrong identifying jurisdiction on a UK entity |
| 5 | Trainee identifiers are random numbers; demo entities use LE_XX_n | Identifiers appear in reports and HDL; agree a convention |
| 6 | one trainee entity and a second trainee entity share one legal address | Copied data; real companies rarely share a registered address |
| 7 | Two Saudi LDGs (standard and public sector) | Shows that one LDG per country is a convention, not a rule |
| 8 | Redwood LRU page sync stamped AIX on US1 Legal Entity | Opening, not editing, wrote to the record |
| 9 | Create Department defaults the start date to today; divisions and locations default to 1/1/1951 | Departments left at today can't take workers hired earlier, such as migrated history |
| 10 | Typing in the classic Department Set list froze the browser tab | Use the Search dialog and search by code |
| 11 | The Redwood pages changed branding (Vision theme) during the session | Another user changed a shared setting; screenshots differ in colour only |
| 12 | Unflagged legal entities are not offered in the organization tree node search | The six operating companies can't be placed in the tree until they are legal employers |
| 13 | Flattening an active version after an online edit fails until the version is audited again | Audit is a required step, not an optional check |
| 14 | The AIX tree has a second AIX Egypt LE node directly under the root, with no children | An organization can't appear twice in one tree version and the audit passed, so this is a different organization with the same name, most likely the main LRU. Check its Classification Name in Search Node and remove it in a new version if unwanted |
| 15 | Actions and action reasons on the pod include other trainees' entries, one already named AIX (FILLING A POSITION) | The list is global; agree ownership before adding or changing rows |

**Good to know**

- Other trainees. The pod is shared, so values can change between sessions. Note the date of each finding.

## D14. Decisions Log (Part D)

| # | Decision | Choice | Rationale |
| --- | --- | --- | --- |
| 1 | How the legal entities are created | Individual tasks, not an ESC load | Only one ESC configuration can be loaded and another trainee's configuration already is |
| 2 | Flags on the two parents | Legal employer and PSU on AIX_HOLDING_COMPANY and AIX Egypt LE | Legal employer requires a PSU; the parents carry the statutory role for each country |
| 3 | Flags on the six operating companies | None for now | Left for the model decision in D15 |
| 4 | Legal addresses | Smart Village, Giza (Egypt); AIX HQ Riyadh placeholder (Saudi) | Egypt address from B4; no Riyadh street address yet |
| 5 | Country registration numbers | Identifier reused as GOSI Number / EG Company Registration Number | Required fields with no value in the design; training values only |
| 6 | Reference data sets | NVAIX_SAUDI and NVAIX_EGYPT, set as Default Set on each business unit | One set per country (B8); Set Assignment only for exceptions |
| 7 | Effective dates | 1/1/1951 for locations, divisions and departments | Everything that points to something else must start on or after it |
| 8 | Locations | AIX HQ Riyadh (KAFD, NVAIX_SAUDI) and AIX HQ (Smart Village, NVAIX_EGYPT) | One HQ per country, as in the ESC design |
| 9 | Departments | Nine class departments (Saudi set, Riyadh HQ) plus two per operating division in its country set | Central functions sit in Corporate and Shared Services; every division has somewhere to place its people; hierarchy comes from the tree |
| 10 | Changing the organization tree | Edit V11 in online mode (kept active) rather than a new version | Trainee pod with no reports depending on the old shape; a real project would create a new version |
| 11 | Operating departments in the tree | Under their division, beside the division's business unit | The operating legal entities can't be selected yet |
| 12 | Actions and action reasons | Documented read-only; AIX reasons proposed, not created | The list is global on a shared pod |

**Good to know**

- Why a log. Each decision is moved to production later; the log is what the deployment documents are written from.

## D15. Interview Questions

**Legal employer vs PSU?**

The legal employer employs the worker and owns the work relationship. The PSU pays and reports payroll tax and social insurance. Many legal employers can belong to one PSU; a legal employer belongs to only one

**What is an LDG and how many do you need?**

A partition for payroll data (elements, balances, payroll definitions, formulas) with a country and currency. At least one per country where the enterprise operates; each PSU belongs to one LDG; one LDG can hold many PSUs

**Where is a PSU linked to its LDG?**

Manage Legal Entity HCM Information, Payroll Statutory Unit tab, Associated Legislative Data Group. Some localizations create the LDG automatically, so always confirm the PSU tab shows the right one

**Does Oracle support a holding company model?**

Yes: one entity as PSU with others as legal employers that name it as their parent PSU (Model 2)

**Can one company keep its own worker number sequence?**

Yes, on its HCM information. The legal employer setting wins over the enterprise one; numbers are then not unique across the group

**Can a legal employer's employment model change after go-live?**

Usually yes. Single and Multiple Assignments can switch at any time; moving away from a contract model needs no work relationships yet

**What happens below the minimum working age?**

A warning on hire, not a block

**TRU vs reporting establishment?**

TRU: tax and social insurance reporting, child of a PSU. Reporting establishment: HR statutory reporting. One LRU can be both

**Where do you create a TRU?**

Create the LRU (or use the main one), then classify it in Legal Reporting Unit HCM Information. It can't be marked when created

**Where do Saudi GOSI and wage protection IDs go?**

PSU tab, Saudi Arabia Payroll Statutory Unit Information: GOSI Office Code and Ministry of Labor Employer ID (both required)

**Why can't you hire into a legal entity you just created?**

It isn't flagged as a legal employer (or has no PSU), or the hire date is before its start date

**Legal address vs location?**

The legal address is where a legal entity is registered and prints on statutory reports. A location is where work happens and is picked on assignments, departments and positions

**Why can't a user find a department during a hire?**

The department is in a set the business unit doesn't use, it starts after the hire date, or it is inactive

**How do you make HR Operations a sub-department of HR?**

Not on the department page: build an organization or department tree and place it under HR there

**What are the steps to build an organization tree?**

Create the tree on PER_ORG_TREE_STRUCTURE, create a version, add nodes, then set it Active. Activating runs the audit and the flattening automatically; run them by hand only after editing an active version

**Why flatten a tree?**

Reports, security and OTBI read the flattened tables. Row flattening holds every ancestor pair; column flattening holds each node's ancestors by level

**Can you change an active tree version without deactivating it?**

Yes, tick Update tree nodes while keeping the tree version active. Changes save immediately and must be audited again before flattening

**Why can't you add a legal entity to the organization tree?**

It isn't an HCM organization yet: it needs the legal employer or PSU flag

**Action type vs action vs action reason?**

The type is predefined and decides what the transaction does; the action is the configurable name under a type; the reason says why. Reasons are optional and mainly for reporting

**Can you create a new action type?**

No. You create actions and attach them to the predefined types

**Which workforce structures are set-enabled?**

Locations, departments, jobs and grades (and others such as grade ladders). Positions belong to a business unit

### Sources

- Oracle, Legislative Data Groups: docs.oracle.com/en/cloud/saas/human-resources/faigh/legislative-data-groups.html
- Oracle, How Legal Employers Work with Payroll Statutory Units and Tax Reporting Units: docs.oracle.com/en/cloud/saas/human-resources/fapid/how-legal-employers-work-with-psu-and-tru-for-india.html
- Oracle, Examples of HCM Organization Models: docs.oracle.com/en/cloud/saas/procurement/23d/oapro/examples-of-hcm-organization-models.html
- Oracle, Manage Legal Entity (create page fields): docs.oracle.com/en/cloud/saas/field-service/fagsf/t-manage-legal-entity.html
- Oracle, Create a Payroll Statutory Unit and Associate with a LDG: docs.oracle.com/en/cloud/saas/human-resources/24a/oapnt/create-a-payroll-statutory-unit-and-associate-with-a-ldg.html
- Oracle, Define Legal Entities (manual PSU to LDG association): docs.oracle.com/en/cloud/saas/human-resources/faich/define-legal-entities-for-china.html
- Oracle, Considerations for Using Worker Numbers: docs.oracle.com/en/cloud/saas/human-resources/faigh/considerations-for-using-worker-numbers.html
- Oracle, When to Select the Employment Model: docs.oracle.com/en/cloud/saas/human-resources/24c/faigh/when-to-select-the-employment-model.html
- Oracle, Classify a Legal Reporting Unit: docs.oracle.com/en/cloud/saas/human-resources/falru/classify-a-legal-reporting-unit.html
- Oracle, Action, Action Type, Action Reason and Action Framework: docs.oracle.com/en/cloud/saas/human-resources/faigh/action.html (and action-type.html, action-reason.html, action-framework.html)
- Oracle Support, Automatic Auditing and Row Flattening for Organization Tree (Doc ID 2432305.1)
- Oracle, Generic ATG Tree Administration (audit before flattening; row and column flattened tables): docs.oracle.com/cd/E36909_01/fusionapps.1111/e21363/ch05s05s06.htm
- Lecture 3 agenda (Global HR, 3.Global_HR_lecture_3.pdf); a classmate's implementation guide for the effective-date and legal-address notes
- Oracle, How Payroll Statutory Units, Legal Employers, and Tax Reporting Units Work Together for the US: docs.oracle.com/en/cloud/saas/human-resources/fapus/how-payroll-statutory-units-legal-employers-and-tax-reporting.html
- Oracle Support, Minimum Age warning message codes PER-1531241 / PER-1532635 (Doc ID 2922462.1)
