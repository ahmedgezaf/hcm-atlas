---
id: gh-b-enterprise-structures
num: 3
domain: hcm
series: Global HR Implementation Guide
title: Part B: Enterprise Structures
subtitle: The enterprise built with the configurator, then geographies and address formats
hue: 214
minutes: 36
updated: 2026-12-08
source: Global HR Implementation Guide, Draft 15 (Word, with screenshots)
related: org
---
The Enterprise Structures Configurator (ESC) is a guided wizard that builds the skeleton of the whole implementation in one pass: the enterprise, divisions, legal entities, business units and reference data sets, and the links between them. You answer interview questions, it proposes a structure, you adjust it over seven train stops, review it, and load it to create the real objects.

| Train stop | Page | AIX status (23 Nov 2026) |
| --- | --- | --- |
| - | Enterprise | Complete |
| 1 | Divisions | Complete |
| 2 | Legal Entities | Complete |
| 3 | Create Business Units | Complete |
| 4 | Business Units | Complete |
| 5 | Reference Data Sets | Complete |
| 6 | Business Unit Set Assignment | Saved |
| 7 | Location Reference Set | Not done |
| After 7 | Configure Jobs and Positions, Review Results, Load | Not done; not to be loaded on this pod |

## B1. Open the ESC

**Navigation:** Setup and Maintenance → Tasks → Search: Establish Enterprise Structures

Search for the task name Establish Enterprise Structures. A search for "Enterprise Structures Configurator" finds nothing, because that is the tool's name in Oracle's documentation, not the task name. The task only appears when the Enterprise Structures Guided Flow feature is enabled for the offering; on this pod it already was.

Each row is one enterprise configuration, a draft design. You can keep several drafts to compare designs. The plus icon creates one, Review Results previews what loading would create, and Status shows Loaded or Not Loaded. On 23 November the pod held several trainee configurations (one of them already loaded), AIX and Oracle's Vision Corporation MnA.

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The class says a loaded ESC can only be reset by raising a service request. Oracle does provide Roll Back Configuration, but it is refused once real data depends on the structures, for example error HRW-1050056 when a position or assignment uses a business unit the load created. In practice, treat the load as one-shot. | GOOD TO KNOW |

- Review first. Review Results shows exactly what the load will create. It is the page to sign off with the customer before loading.
- Drafts are free. Until you load, you can keep editing or creating new drafts; only the load itself is one-shot.

## B2. Enterprise

| Field | Value | Note |
| --- | --- | --- |
| Enterprise Name | AIX | The top of the structure; one enterprise per instance |
| Short Name | AIX |  |
| Primary Industry | Professional, Scientific and Technical Services | Drives the industry questions in the interview |
| Headquarters Country | Saudi Arabia | Read-only here; comes from the configuration |
| Location Name | RIYADH | Read-only here |

**Good to know**

- One per customer. Every structure in this guide sits inside the one enterprise. After the ESC, its HCM settings live in Manage Enterprise HCM Information (Part C).

## B3. Divisions

A division is part of the management structure: how the business is run and reported, by line of business. It is not a legal company. AIX has six divisions, each operating in one country.

| Division | Description | Country | Location |
| --- | --- | --- | --- |
| AIX Automotive and Robotics | Self-driving, edge AI and robotics platforms | Egypt | AIX HQ |
| AIX Gaming | GeForce graphics, gaming and creator products | Egypt | AIX HQ |
| AIX Professional Visualization | Workstation GPUs, Omniverse and simulation software | Egypt | AIX HQ |
| AIX Corporate and Shared Services | Finance, HR, IT, legal and other central functions | Saudi Arabia | AIX HQ Riyadh |
| AIX Data Center | AI and accelerated computing platforms for data centers | Saudi Arabia | AIX HQ Riyadh |
| AIX Networking | InfiniBand, Ethernet and DPU networking for AI clusters | Saudi Arabia | AIX HQ Riyadh |

**Good to know**

- Optional. Divisions are for management reporting only. A division can span several countries and legal entities.
- Where next. After the load, divisions are maintained with Manage Divisions (D8).

## B4. Legal Entities

A legal entity is the legal and statutory side of the enterprise. It owns assets, signs contracts, employs people and files taxes. Each operating legal entity pairs one division with one country, so AIX Gaming Egypt LE is the Gaming division's company in Egypt. There are eight: six operating companies, a country holding company for Egypt, and the ultimate holding company in Riyadh. Values are from Review Results on 23 November 2026.

| Legal entity | Country | Role | Identifier | Registration no. | Address |
| --- | --- | --- | --- | --- | --- |
| AIX_HOLDING_COMPANY | Saudi Arabia | Ultimate holding | 123123 | 123123 | RIYADH |
| AIX Egypt LE | Egypt | Country holding, Egypt | 456456 | 45645643 | AIX HQ |
| AIX Automotive and Robotics Egypt LE | Egypt | Operating | 4564568 | 456456 | AIX HQ |
| AIX Gaming Egypt LE | Egypt | Operating | 232323 | 2323444 | AIX HQ |
| AIX Professional Visualization Egypt LE | Egypt | Operating | 2323233 | 2323 | AIX HQ |
| AIX Corporate and Shared Services Saudi Arabia LE | Saudi Arabia | Operating | 32323 | 4432323 | AIX HQ Riyadh |
| AIX Data Center Saudi Arabia LE | Saudi Arabia | Operating | 456456342 | 4564565 | RIYADH |
| AIX Networking Saudi Arabia LE | Saudi Arabia | Operating | 45645634 | 4564563 | RIYADH |

The identifiers and registration numbers are training values. On a real project they come from the client's commercial registry records, and the HR team should confirm them before load because they print on statutory reports.

> **Consultant note.** Because this configuration won't be loaded, the eight legal entities were created as real objects on 23 November 2026 with the individual tasks (Manage Legal Addresses, Manage Legal Entity). The result is in D3.

### Locations used

| Location | Country | Address |
| --- | --- | --- |
| AIX HQ | Egypt | Smart Village, Cairo-Alexandria Desert Road, Giza |
| AIX HQ Riyadh | Saudi Arabia | Address to record |
| RIYADH | Saudi Arabia | Address to record |

> **Consultant note.** Division and legal entity answer different questions. Division: who runs this part of the business. Legal entity: who is legally responsible for it. Keeping them separate lets management reporting and statutory reporting follow different lines, which is normal in groups with holding companies.

**Good to know**

- Flags come automatically. Legal entities created by the ESC are marked as both legal employer and PSU, and an LDG is created for the country.

## B5. Create Business Units

A business unit is the operational unit. Oracle uses it for management reporting, transaction processing, transactional data security and reference data sharing. In HCM it matters every day: every worker assignment carries a business unit, and that business unit's reference data set decides which departments, locations, jobs and grades the HR user can pick.

**Example:** An HR specialist hires an engineer into AIX Gaming Egypt BU. The job and grade lists on the hire page show only the values in the set that business unit uses, plus anything in Common Set.

| Setting | Value |
| --- | --- |
| Method | Automatically generate business units |
| Business Unit Level | Legal Entity |

Other levels on this page include Country, Division, Business Function and combinations of them. The list only proposes business units; you don't have to keep all of them. Because each AIX division sits in one country, Division level would have given the same six operating business units. Legal Entity level was kept because it allows a choice entity by entity, and Oracle recommends the Legal Entity level when Oracle Fusion Financials is used, because of how financial transactions are processed. The level also decides the reference data sets: the ESC creates one set per business unit it generates.

| Legal entity | Selected | Reason |
| --- | --- | --- |
| AIX Automotive and Robotics Egypt LE | Yes | Operating company with its own staff and management |
| AIX Egypt LE | Yes | Country holding company for Egypt |
| AIX Gaming Egypt LE | Yes | Operating company |
| AIX Professional Visualization Egypt LE | Yes | Operating company |
| AIX Corporate and Shared Services Saudi Arabia LE | Yes | Runs the group's central functions |
| AIX Data Center Saudi Arabia LE | Yes | Operating company |
| AIX Networking Saudi Arabia LE | Yes | Operating company |
| AIX_HOLDING_COMPANY | Yes | Ultimate holding company; group executives |

**Good to know**

- Business unit drives lists. Positions, departments, jobs and grades offered in a hire come from the business unit chosen on the assignment.
- Manual units. Business units created later by hand get no reference data set automatically; assign one in D7.

## B6. Business Units

| Code | Business unit | Country | Location |
| --- | --- | --- | --- |
| BU0001 | AIX_HOLDING_COMPANY BU | Saudi Arabia | RIYADH |
| BU0003 | AIX Professional Visualization Egypt BU | Egypt | AIX HQ |
| BU0004 | AIX Data Center Saudi Arabia BU | Saudi Arabia | RIYADH |
| BU0005 | AIX Networking Saudi Arabia BU | Saudi Arabia | RIYADH |
| BU0006 | AIX Corporate and Shared Services Saudi Arabia BU | Saudi Arabia | AIX HQ Riyadh |
| BU0007 | AIX Automotive and Robotics Egypt BU | Egypt | AIX HQ |
| BU0008 | AIX Gaming Egypt BU | Egypt | AIX HQ |

### Corrections made and saved

1. Naming. The ESC builds each name by adding "BU" to the legal entity name, so every name ended in "LE BU". "LE" was removed so a business unit never reads like a legal entity. Convention: AIX + division + country + BU. Example: AIX Gaming Egypt LE BU became AIX Gaming Egypt BU.
1. Location. AIX HQ had been set on the three Egypt business units and also on the Saudi Corporate and Shared Services business unit. Opening the location's details showed AIX HQ is in Giza, Egypt, so the Saudi business unit was changed to AIX HQ Riyadh.

The Location list on this page only shows locations in the row's country: an Egypt row offered only AIX HQ, a Saudi Arabia row offered RIYADH and AIX HQ Riyadh. Codes run BU0001 to BU0008. The business unit for AIX Egypt LE (BU0002) doesn't appear on this page, although the legal entity was selected in B5.

> **Consultant note.** Business unit names appear on every assignment and in every list, so fix naming before load. On a real project, readable codes such as EG_GAMING or SA_DATACENTER are easier to recognise in data loads, reports and integrations than BU0004.

## B7. Reference Data Sets

A reference data set is a labelled group of setup data such as jobs, grades, departments and locations. It controls which business units can use which values, so data can be shared where it should be and kept apart where it shouldn't, without duplicate setup.

- Common Set (code 0) is delivered by Oracle. Its data is available on every transaction, in addition to the business unit's own set. Use it for data that is truly global.
- Enterprise Set (code ENTERPRISE) is predefined but works like any other set: a business unit only sees it if it is assigned to it.
- ESC-created sets are made one per business unit when business units are generated. They can't be deleted. Sets you add yourself can be.

**Example:** A job called Software Engineer that means the same in Cairo and Riyadh goes in Common Set, so every business unit sees it. A grade used only in Egypt goes in the Egypt set, so only business units using that set can select it.

| Code | Name | Created by | Deletable |
| --- | --- | --- | --- |
| 0 | Common Set | Oracle | No |
| ENTERPRISE | Enterprise Set | Oracle | No |
| SET0001 | AIX_HOLDING_COMPANY SET | ESC | No |
| SET0003 | AIX Professional Visualization Egypt SET | ESC | No |
| SET0004 | AIX Data Center Saudi Arabia SET | ESC | No |
| SET0005 | AIX Networking Saudi Arabia SET | ESC | No |
| SET0006 | AIX Corporate and Shared Services Saudi Arabia SET | ESC | No |
| SET0007 | AIX Automotive and Robotics Egypt SET | ESC | No |
| SET0008 | AIX Gaming Egypt SET | ESC | No |
| NVAIX_EGYPT | AIX Egypt SET (shared reference data for all Egypt business units) | Added | Yes |
| NVAIX_SAUDI | AIX Saudi Arabia SET (shared reference data for all Saudi Arabia business units) | Added | Yes |

### Design options considered

One set per business unit

Each business unit uses its own ESC set

TRADE-OFF Every department, grade and location set up up to seven times and kept in sync by hand

One shared set

All business units use Enterprise Set

TRADE-OFF Simplest. Works only if HR runs the same structure in both countries

One set per country (chosen)

Egypt business units share one set, Saudi another; global data in Common Set

TRADE-OFF Locations and grades usually differ by country, while departments and most jobs within a country can be shared

Changes saved: "LE" was removed from the six business-line set names to match the business units, and the two country sets were added with readable codes (NVAIX_EGYPT, NVAIX_SAUDI) instead of the SET0009 pattern.

**Good to know**

- One set per record. A department, job, location or grade belongs to exactly one set. Common Set data is visible to every business unit.
- Edit with care. Changing a set's data affects every business unit that uses that set.

## B8. Business Unit Set Assignment

Default Reference Data Set (required) is the set a business unit uses for every type of set-enabled data. Override Set Assignment (the pencil) points one data type at a different set for one business unit, while everything else still comes from the default.

**Example:** Suppose Data Center needs specialised engineering jobs no one else uses but shares everything else with Saudi Arabia. Keep the Saudi set as its default and override only Jobs to the Data Center set. No overrides are used in AIX.

| Business unit | Default set saved | Default under the country design |
| --- | --- | --- |
| Automotive and Robotics Egypt BU | Automotive and Robotics Egypt SET | AIX Egypt SET |
| Gaming Egypt BU | Automotive and Robotics Egypt SET | AIX Egypt SET |
| Professional Visualization Egypt BU | Automotive and Robotics Egypt SET | AIX Egypt SET |
| Corporate and Shared Services Saudi Arabia BU | Corporate and Shared Services Saudi Arabia SET | AIX Saudi Arabia SET |
| Data Center Saudi Arabia BU | Corporate and Shared Services Saudi Arabia SET | AIX Saudi Arabia SET |
| Networking Saudi Arabia BU | Corporate and Shared Services Saudi Arabia SET | AIX Saudi Arabia SET |
| AIX_HOLDING_COMPANY BU | AIX_HOLDING_COMPANY SET | AIX Saudi Arabia SET, if it employs staff |

> **Consultant note.** This page is the first layer of HCM data partitioning. Get it right before workforce structures are built: once departments and jobs are created in a set, moving them means recreating them.

**Good to know**

- What the user sees. A list shows the values from the business unit's set plus Common Set.
- Override per type. One business unit can point grades to one set and jobs to another, through set assignment overrides.

## B9. Location Reference Set and Finishing the ESC

Train stop 7, Location Reference Set, places each location in a set. Under the country design, AIX HQ goes in AIX Egypt SET and AIX HQ Riyadh in AIX Saudi Arabia SET. After step 7 come:

- Configure Jobs and Positions: whether jobs and positions are used and how they are structured. Review Results showed no job structures on 23 November.
- Review Results: a preview of everything a load would create, with the management reporting structure.
- Load Enterprise Configuration: creates the real objects. Not to be done on this pod.

### Rules worth remembering about the ESC

- Only one enterprise configuration can be loaded. Roll Back Configuration on Manage Enterprise Configuration can undo a load, but it fails as soon as transactions depend on the structures (error HRW-1050056), so in practice the load is one-shot. A load that hits an error rolls itself back automatically. That is why the Technical Summary Report from Review Results is shown to the customer and signed off first.
- Every enterprise needs at least one legal entity. People are hired into a legal employer and a business unit.
- Later changes (a new business unit, a new legal entity, closing one) are made with the individual tasks in Part D, not by rerunning the ESC. To close a business unit or legal entity, move its people out first.
- On load, the ESC creates a legislative data group for each country the enterprise operates in and each country you created a location for. It carries the three Cs of payroll: country, currency and costing. Two legal entities in one country can still need two LDGs if they pay in different currencies or cost differently.
- Common Set is shared by every business unit; use it for data that means the same everywhere. Enterprise Set is for reference data that applies across the enterprise; in HCM its data only shows for the business units assigned to it.

**Good to know**

- LDG per country. Each LDG belongs to one country and carries its own currency. It is linked to the PSU in D4.
- Also created. The load also builds an organization tree, maintained later in D11.

## B10. Manage Geographies

**Purpose.** Geographies are the master list of places (country, states, counties, towns) that addresses are checked against. Every location, legal entity address and employee home address in Saudi Arabia is validated against this setup, so a wrong structure here means addresses that fail to save, or bad data in reports and statutory filings.

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Geographies (functional area: Enterprise Profile)

1. Open Setup and Maintenance and search for the task Manage Geographies. It lives in the Enterprise Profile functional area, next to the Load Geographies tasks for the US, Canada and Mexico.
1. In the Search region, enter Country Name Saudi Arabia and click Search.
1. The result row shows five columns: Geocoding Defined, Address Cleansing Defined, Structure Defined, Hierarchy Defined and Validation Defined. Each is a link to that part of the setup. On this pod all five already show a check mark.

### Structure Defined: the levels

The structure is the list of geography types in order from the top down. It decides what levels an address can have. Click the Structure Defined icon to open it. To add a level, pick a type from Add Geography Type and click Add, or use Create and Add Geography Type for a type that doesn't exist yet. Copy Country Structure From copies another country's structure as a starting point.

| Level | Geography type | Geography exists at level |
| --- | --- | --- |
| 1 | State | Yes |
| 2 | County | Yes |
| 3 | Town | Yes |
| 4 | City | No (can still be deleted) |
| 5 | Postal Code | No (can still be deleted) |
| 6 | Street Name | No (can still be deleted) |

### Hierarchy Defined: the actual places

The hierarchy holds the real values under each level: Saudi Arabia (country code SA, ISO country code) with its 13 states, and counties under each state. These are the values users pick from when they type an address.

States on the pod: Al Baha, Al Hudud ash Shamaliyah, Al Jawf, Al Madinah, Al Qasim, Ar Riyad, Ash Sharqiyah, Ha'il, Jizan, Makka, Najran, Tabuk and 'Asir. Expanding Ar Riyad shows its counties, such as Ad-Diriyah, Al-Kharj, Al-Majmaah and Ar-Riyad.

> **Consultant note.** Geographies are usually loaded in bulk, not typed in. Oracle-licensed geography data (Loqate) can be imported for about 82 countries from Manage Geographies > Actions > Import Geography Data. Saudi Arabia and Egypt aren't covered, so their geographies are loaded from your own file, normally with Import Management (Tools > Import Management). Address cleansing is a separate subscription.

### Validation Defined: how addresses are checked

Address Style

Which address formats this validation applies to

VALUE ON THE POD Saudi Arabia Postal Address Format, and No Styles Format

Address Style Format Mapping

The prompts in that format and the address attributes behind them

VALUE ON THE POD Address Line 1 or P.O. Box, Address Line 2, City, Country, Postal Code

Geography Mapping and Validation

Maps each geography level to an address field. Enable List of Values gives users a pick list; Geography Validation checks the value against the hierarchy; Tax Validation is for tax addresses

VALUE ON THE POD State to State, County to County, Town to Additional address attribute 3; list of values and geography validation on for all three; tax validation off

Geography Validation Control

What happens when an address doesn't match the master geographies

VALUE ON THE POD Save Address with Master Geography Mismatches: No validation

> **Consultant note.** No validation is the forgiving choice: addresses save even if they don't match. Error is the strict one: the address is rejected. Most projects start forgiving during data migration and tighten later, once the geography data is complete.

### Geocoding

Geocoding turns an address into map coordinates (latitude and longitude), used for things like location maps and distance-based searches.

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The class note says geocoding is defined for the USA, as an integration that places locations on Google Maps. Oracle's own geocoding uses Oracle's mapping service and is only offered for some countries; check the country list for your release before promising it to a client. | GOOD TO KNOW |

- Lists only when complete. Turn on List of Values for a level only once all its geographies are loaded, or users can't pick missing places.
- Shared data. Geographies are shared with Finance and other modules, so agree changes with those teams.

## B11. Manage Address Formats

**Purpose.** An address format decides which fields appear when someone enters an address, in what order, which are required and which are shown in capitals. Saudi Arabia has two delivered formats: the postal format, used for HR addresses, and the tax and reporting format.

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Address Formats

1. Open Manage Address Formats.
1. Set Country to Saudi Arabia and click Search.
1. Click a format name to open it. Click Edit to change it, then use the plus icon to add a line, and tick Required or Uppercase for each element. Line and Position control the order: elements with the same line number sit on the same line, ordered by position.
1. Click Preview Layout to see how the address will look.

### Saudi Arabia Postal Address Format (HR)

| Line | Position | Prompt | Address element | Required | Uppercase |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | Address Line 1 or P.O. Box | Address line 1 | Yes | No |
| 2 | 1 | Address Line 2 | Address line 2 | No | No |
| 3 | 1 | City | City | Yes | No |
| 3 | 2 | Postal Code | Postal code | Yes | Yes |
| 4 | 1 | Country | Country | Yes | Yes |

### Saudi Arabia Tax and Reporting Address Format

| Line | Position | Prompt | Address element | Required | Uppercase |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | Address Line 1 | Address line 1 | No | No |
| 2 | 1 | Address Line 2 | Address line 2 | No | No |
| 3 | 1 | PO Box | Address line 3 | No | No |
| 4 | 1 | City | City | Yes | No |
| 5 | 1 | Postal Code | Postal code | Yes | Yes |
| 6 | 1 | Country | Country | No | No |

> **Consultant note.** The two formats serve different purposes. The postal format is what HR users see on person and location addresses. The tax and reporting format is used where an address prints on statutory and tax reports, so it keeps PO Box on its own line. Change a delivered format only when the client has a real need, such as making Address Line 2 required for the national address.

**Good to know**

- Format vs geography. The address format decides which fields appear; the geography (B10) decides which values are valid.

## B12. Decisions Log

| # | Decision | Choice | Rationale |
| --- | --- | --- | --- |
| 1 | Business unit generation level | Legal Entity | Choice per entity; follows Oracle's one-to-one guidance |
| 2 | Which legal entities get a business unit | All eight | Every legal entity gets its own business unit, one-to-one |
| 3 | Business unit naming | AIX + division + country + BU | Keeps BU names distinct from LE names |
| 4 | Corporate and Shared Services BU location | AIX HQ Riyadh | AIX HQ is in Giza, Egypt |
| 5 | Reference data design | One set per country; global data in Common Set | Avoids maintaining the same data seven times |
| 6 | Country sets | NVAIX_EGYPT and NVAIX_SAUDI added | Clear names and readable codes |
| 7 | Set overrides | None | Not needed; each override adds maintenance |
| 8 | Loading | Not loaded on this pod | Only one configuration can be loaded and another trainee's configuration already is |
