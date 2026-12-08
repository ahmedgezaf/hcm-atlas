---
id: security-redwood
num: 11
domain: hcm
series: More guides
title: Security Build on Redwood Pages
subtitle: A custom job role, three security profiles and a data role, built on the Redwood pages and compared with classic
hue: 300
minutes: 16
updated: 2026-11-25
source: Security Build: Redwood Pages (Word, with screenshots)
related: security
---
## About This Document

Part G of the implementation guide builds the lecture's security design on the standard (classic) setup pages: one custom HR Specialist job role, three security profiles for the Finance department and a data role. This document records the same build done earlier the same day on the Redwood pages, for the HR department. Both chains share the same custom job role, so together they are the lecture's User X and User Y diagram built for real.

Read it next to G7 in the guide. Each section here says what differs from the classic page. The model behind it, function security against data security, role types, and how the organization tree drives profiles, is explained in G1 to G6 and isn't repeated.

| Order | Object | Name on the pod | Status |
| --- | --- | --- | --- |
| 1 | Custom job role | AIX Human Resource Specialist (NVAIX_HR_SPECIALIST_JOB) | Complete, process 332393 |
| 2 | Organization security profile | AIX HR Department and Below | Saved |
| 3 | Position security profile | AIX HR Department Positions | Saved |
| 4 | Person security profile | AIX HR Department People | Saved |
| 5 | Data role | AIX HR Specialist HR Department | Complete |

## Where the Redwood Security Pages Are

PATH My Client Groups > Workforce Structures

The Redwood security pages don't sit in Setup and Maintenance. They are on the Workforce Structures page under My Client Groups, in a Security Profiles group: Person, Organization, Position, Legislative Data Group, Country, Transaction, Document Type, Job Requisition and Candidate security profiles. Next to them are Data Roles and Security Profiles and Maintain Areas of Responsibility. If the page shows the older tiles, the Redwood pages may not be switched on; they are controlled by profile options (Part E, E7).

> **Consultant note.** Bookmark the direct address: /hcmUI/faces/FuseOverview?fndGlobalItemNodeId=itemNode_workforce_management_workforce_structures. It saves four clicks every time on the pod.

## The Custom Job Role

The role is built in the Security Console, which is the same in both builds. It is covered here in full because this build is where it was made.

### Look before you copy

PATH Tools > Security Console > Roles > search Human Resource Specialist

The search returns eight roles. The one with code ORA_PER_HUMAN_RESOURCE_SPECIALIST_JOB is Oracle's job role; the others are Oracle's duty roles with similar names, and copies other trainees made. The action menu on a role has four entries: Edit Role, Copy Role, Compare Roles and Simulate Navigator. The table on the right lists every role it inherits.

Edit Role on a predefined role is useful for reading, never for saving. Its Data Security Policies step shows the level-3 rules (G4). Most HR rules point at a profile: Choose Department for departments in the user's organization security profile, Choose Legal Employer for legal employers in it. Some say All values, such as Choose HR Job: every job in the enterprise.

Simulate Navigator shows what menu the role opens. Use it before and after trimming the copy (G8).

### Copy and trim

1. Action menu on ORA_PER_HUMAN_RESOURCE_SPECIALIST_JOB > Copy Role > Copy top role > Copy Role.
1. Basic Information. The pod fills the name and code with the suffix GSE, a leftover default. Replace them: AIX Human Resource Specialist, NVAIX_HR_SPECIALIST_JOB. Category stays HCM - Job Roles.
1. Role Hierarchy. Filter on Workforce Structures, select each Workforce Structures Management role and Delete. Delete asks twice: the first click selects the row, the second opens the confirmation.
1. Summary. Role Hierarchy: Added (0), Removed (3). Submit and Close.
1. Administration > Role Status. Refresh until the copy shows Complete.

One row is left: Use REST Service - Workforce Structure List of Values. It only lets pages read lists of departments and jobs for their pickers, so it gives no power to change structures, and the hiring pages rely on it.

## Organization Security Profile

PATH Workforce Structures > Organization Security Profiles > Add

The Redwood list opens with a filter bar: Enabled, View All, and one chip per securing method. Unlike the classic search it lists every profile without a search first, so on the pod you see dozens of other trainees' profiles.

The organization page is the one Redwood profile page without the four-step flow: a single page with Cancel and Submit. The fields are the classic ones with Redwood names. Generic organization hierarchy is called Organization hierarchy; Specify organization is Specific organization; Use the department on the user's assignments is Department of the user's assignment.

This profile also secures by organization list, which the classic FIN one doesn't. Two organizations were added with Include: AIX Corporate and Shared Services (the division) and its Saudi Arabia business unit. With two methods ticked, the user gets the union: the HR department and below from the tree, plus the two listed organizations. That lets the HR team pick the division and business unit when they hire, which the tree alone wouldn't give them.

## Position Security Profile

PATH Workforce Structures > Position Security Profiles > Add

Position and person profiles use the Redwood four-step flow, with the steps listed in the panel on the right: Securing method, Profile definition, Profile predicate, Preview access. The first step asks one question and hides everything that doesn't apply.

Choosing Other opens Profile definition with the same sections as the classic page: basic details, position hierarchy, workforce structures, positions. AIX HR Department Positions secures by department with the HR organization profile, and includes future positions.

Profile predicate is a step of its own here, with a Copy button for the SQL. Compare it with the classic FIN predicate (G7.4). The tree part is the same, with the HR department as the ancestor. After it comes OR HOUF.ORGANIZATION_ID IN (...): the two organizations from the organization profile's list. The predicate shows plainly that two securing methods add up rather than narrow down.

## Person Security Profile

PATH Workforce Structures > Person Security Profiles > Add

The person list shows the same notice as the classic search: the assignment-level security profile option is enabled. Its meaning is explained in G7.5.

Securing method for people offers more choices than for positions: area of responsibility, manager hierarchy, person types, all workers with exclusions, other (custom criteria, global name range) and workforce structures. AIX HR Department People uses workforce structures.

One field exists here that the classic page doesn't show: Include related contacts, greyed out on this profile. Everything else maps one to one.

## The Data Role

PATH Workforce Structures > Data Roles and Security Profiles > Add

The Redwood data role is one page, not a train. Basic details first: Role (the data role name), Inherited Job Role, the codes and Delegation Allowed. The role code is generated from the name.

Choosing the inherited job role raises the Redwood version of the classic PER-1532123 warning: the role's data access will include earlier access that may have been copied or created for the job role through the Security Console. The buttons are Cancel and Assign Anyway. The meaning and the check to make before go-live are the same as on the classic page (G7.6).

Security criteria then lists eleven dropdowns, each required, each with a Details button that opens the chosen profile read-only. There is no Create New: every profile must exist before you start, which forces the right order (profiles, preview, then the role).

| Slot | Profile chosen | Note |
| --- | --- | --- |
| Country | Country-GCC | An existing list of GCC countries; the classic FIN role used View All Countries |
| Legislative Data Group | View All Legislative Data Groups |  |
| Organization | AIX HR Department and Below | Hierarchy plus list |
| Position | AIX HR Department Positions |  |
| Person | AIX HR Department People |  |
| Public Person | View All Workers | The classic FIN role used View All People |
| Document Type, Payroll, Payroll Flow, Talent Pool, Element | View All of each | Not in scope for an HR Specialist |

> **Consultant note.** View All Workers (this role) and View All People (the classic FIN role) are both predefined public person profiles. Open each with Details before choosing, then use the same one on every data role so search results don't differ between HR users.

## Verify

PATH Tools > Security Console > Roles > search AIX HR Specialist HR Department

The graph shows the data role on top and the job role beneath it. Expanding the job role would show the duty roles it still inherits from Oracle. Compare Roles was opened with the Oracle role and the AIX copy, but the result wasn't captured, so that comparison is still open. Assigning the data role to a user is also open, for the same reason as in G7.7.

## Redwood and Classic Compared

|  | Redwood (this document) | Classic (guide, G7) |
| --- | --- | --- |
| Entry point | My Client Groups > Workforce Structures | Setup and Maintenance > Users and Security, Show: All Tasks |
| Lists | Open with all rows and filter chips | Search first, then results |
| Organization profile | One page, Submit | One page, Save and Close |
| Position, person profiles | Four steps; predicate is its own step with Copy | Definition and Preview; predicate on a Preview tab |
| Data role | One page, eleven dropdowns with Details | Four-step train, sub-train a to l, Review |
| Create a profile inside the data role | No | Yes, Create New in each dropdown |
| Copied-role warning | Assign security profiles? Assign Anyway | PER-1532123, Yes or No |
| Underlying objects | Same tables and SQL | Same tables and SQL |

### Findings

- Both page sets write the same objects: the Redwood HR profiles appear in the classic searches, and the Redwood data role appears in the classic Data Roles and Security Profiles search with status Complete.
- Redwood profile lists show every trainee's profiles at once; filter or search by AIX before picking.
- An organization profile with both hierarchy and list gives the union of the two, visible in the position predicate as OR ORGANIZATION_ID IN (...).
- Redwood comboboxes refresh after every choice; on the pod, click the field, type a few letters and pick from the list rather than typing the whole name.
- Submit greys out while the page saves; confirm the result in the list instead of pressing it again.

> **Consultant note.** For a customer, choose one set of pages for the whole security build and write the configuration workbook in its terms. Mixing them is harmless technically, but a workbook that says Specify organization when the screen says Specific organization costs review time.
