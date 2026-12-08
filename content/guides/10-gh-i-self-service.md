---
id: gh-i-self-service
num: 10
domain: hcm
series: Global HR Implementation Guide
title: Part I: Employee and Manager Self-Service
subtitle: Person search keywords, the self-service setup checklist, and what Me and My Team need
hue: 347
minutes: 22
updated: 2026-12-08
source: Global HR Implementation Guide, Draft 15 (Word, with screenshots)
related: personas
---
Lecture 8 is about self-service HR (SSHR): employees maintain their own data from the Me area, and line managers act on their teams from My Team. Self-service has very little setup of its own. It works when the earlier setup is right: every worker has a user account, an email and a manager, the Employee and Line Manager abstract roles are given automatically and carry the right security profiles, and a few background processes keep search and the manager hierarchy current. This part documents those prerequisites and processes, then lists what each self-service area offers and the setup each action depends on. Every page was opened and cancelled on the shared pod; no process was submitted and no role was changed.

## I1. Person Search Keywords

**Navigation:** Setup and Maintenance → Tasks → Search: Run Person Keyword Crawler (functional area: Workforce Information)

When someone searches for a person, Oracle doesn't search the person tables (PER_ALL_PEOPLE_F and the tables around it) directly. It searches a copy of the searchable values held in PER_KEYWORDS, which is indexed for speed. Keywords include the person's name, department, job, position, primary email and phone, work location, and talent profile items such as skills and languages.

Run Person Keyword Crawler

Submits the Update Person Search Keywords process once, now

Schedule Person Keyword Crawler

Submits the same process on a repeating schedule

Batch ID

Refresh only the people in one HCM Data Loader batch

Name

Refresh one person

After Batch Load

Yes refreshes only records changed by data loads since the last run

All blank

Full refresh of the whole table; run it out of hours

### When to run it

- Most changes reach PER_KEYWORDS on their own: a new hire or a changed phone number raises an event and the keywords update straight away.
- Future-dated changes are not picked up automatically, so the process is normally scheduled, for example nightly with After Batch Load set to Yes.
- After data loads (HDL or HSDL), unless HDL post-processing already ran it (H8).
- Once for each installed language, because keywords are stored per language. For AIX that means English and Arabic.
- Follow it with Optimize Person Search Keywords Index, never at the same time.

**Class vs Oracle:** The lecture describes PER_KEYWORDS as Oracle's predefined keyword table for faster search, with PER_ALL_PEOPLE_F as the original table. That matches Oracle's documentation; the process name to look for in Scheduled Processes is Update Person Search Keywords, not the task name.

> **Consultant note.** If a newly hired or newly loaded person can't be found in a search but the record opens from a direct link, keywords are the first thing to check. Pods that use Oracle Search for the Redwood global search keep a separate index, refreshed by their own processes, so the two searches can disagree for a short time.

**Good to know**

- Two searches. The classic person search reads PER_KEYWORDS; Redwood global search may use Oracle Search with its own index.
- After loads. HDL post-processing normally runs the keyword refresh for you (H8).

## I2. Self-Service Setup Checklist

The lecture's setup notes for SSHR, matched to where each one is configured in this guide.

Every employee has a work email

Hire flow, Contact Info; HDL Email record

**Guide h4**

Every employee has a line manager

Hire flow, Manager step; Change Manager

**Guide h4, h7**

User accounts are created automatically and linked to the person

Manage Enterprise HCM Information, User Account Creation

**Guide c5**

Abstract roles are given automatically (or by hand)

Manage Role Provisioning Rules (role mappings), Autoprovision Roles for All Users

GUIDE G step 6

Abstract roles carry security profiles

Assign Security Profiles to Role: Employee gets View Own Record, Line Manager gets View Manager Hierarchy

GUIDE G step 5b

The email matters because the user name and password notification go to it, and approvals and notifications are sent there. The manager matters because the Line Manager role's data is the manager hierarchy: a manager with no one reporting to them sees an empty My Team.

### The Employee role mapping

Oracle delivers a role mapping that gives the Employee abstract role to everyone with an active employee assignment. It is the reason a new hire can sign in and see Me without anyone assigning a role.

### Security profiles on the abstract roles

The predefined Employee role already carries its profiles. Opening it in the data role task shows View Own Record in the Person slot. Next raises the PER-1532123 warning described in G step 5b; on a predefined role it is safe to continue as long as nothing is submitted.

Employee

View Own Record

PUBLIC PERSON View All Workers

EFFECT Edits their own record, searches the directory

Contingent Worker

View Own Record

PUBLIC PERSON View All Workers

EFFECT Same as Employee

Line Manager

View Manager Hierarchy

PUBLIC PERSON View All Workers

EFFECT Acts on everyone below them in the manager hierarchy

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The lecture builds its own roles, Groupx Employee and Groupx Line Manager, as copies of Oracle's abstract roles, then assigns View Own Record and View Manager Hierarchy. Oracle's documentation also allows assigning the profiles straight to the predefined roles. Copies are needed when the role's privileges must change; when they are used, the role mappings must give the copies instead of Oracle's roles (G step 5b). |  |
| Example | AIX keeps Oracle's Employee and Line Manager roles with their delivered profiles, so Oracle's role updates arrive without extra work. If the client later removes an action from self-service, for example Resign from Employment, that is the point to copy the role and switch the mapping. | A self-service page with no person behind it |

The pod's AIX user is an implementation user with no person record. Its Me area still lists the actions, because the roles grant them, but Personal Info opens empty: there is no record for View Own Record to return.

> **Consultant note.** Test self-service with a real test worker who has an email, a manager and a user account, never with the implementation user. Check three people: an employee with no reports, a manager, and that manager's own manager.

**Good to know**

- No email, no login notice. The user name and password email goes to the work email set at hire.
- Roles come from mappings. Nobody assigns Employee by hand; the delivered mapping does it (G step 6).

## I3. Processes Behind Self-Service

Two processes from the lecture keep self-service accurate. Both are scheduled processes; on the pod both pages were opened and cancelled.

### Refresh Manager Hierarchy

**Navigation:** Tools → Scheduled Processes → Schedule New Process → Refresh Manager Hierarchy

Line manager security, headcount figures, approvals that route up the chain and OTBI manager reports don't read the manager relationships live. They read a stored, flattened copy of everyone's chain of managers (PER_MANAGER_HRCHY_DN). Changes made in the application update that copy at once. Data loaded from outside, or a copy that has drifted, needs this process.

- Run it after loading workers or assignment supervisors with HDL. HDL normally triggers it as post-processing (H8).
- Leaving Updated Within the Last N Days blank gives a full refresh; a number gives an incremental refresh.
- Since 24D Oracle limits how often it can be scheduled: at least one hour apart for incremental runs and 18 hours for full runs.
- Run it after reversing a termination, because the reversal doesn't restore the manager link (H5).

### Retrieve Latest LDAP Changes

**Navigation:** Setup and Maintenance → Tasks → Search: Run User and Roles Synchronization Process (functional area: Initial Users)

Users, roles and role grants live in the identity store (LDAP). This process copies them into Oracle's security tables. It runs once at the start of an implementation, after which the two stay in step on their own. Later it is run only after a release update or when the roles a user has differ between the Security Console and Manage User Account.

### Which process for which problem

A loaded or future-dated person can't be found in search

Update Person Search Keywords

A manager doesn't see a new report in My Team, or approvals go to the old manager

Refresh Manager Hierarchy

A new or changed role mapping hasn't reached existing users

Autoprovision Roles for All Users (G step 6)

Loaded users or future-dated role changes haven't reached LDAP

Send Pending LDAP Requests

Roles differ between the Security Console and Manage User Account

Retrieve Latest LDAP Changes

> **Consultant note.** These are enterprise-wide processes. On a shared pod they are opened for screenshots only; on a project they are scheduled by the security or technical lead, not run by hand during testing.

**Good to know**

- Shared pod. These processes affect every trainee; open them for screenshots only.

## I4. Employee Self-Service: Me

**Navigation:** Home → Me

The Me tab holds what a worker does for themselves. The tiles and quick actions shown depend on the roles the user has, not on any self-service setup.

My Organization Chart, Directory, Public Information

Directory / My Public Info

SETUP IT DEPENDS ON Public person profile; manager links; person keywords (I1)

Personal Information, Contacts, Emergency Contacts

Personal Information app

SETUP IT DEPENDS ON Name styles (H2), address formats, contact relationship types

Identification info

Personal Information > Identification Info

SETUP IT DEPENDS ON National identifier types, passports and visas per country

Employment Information, Employment History

Personal Information > Employment Info

SETUP IT DEPENDS ON Assignment data from hire (H4); Additional Assignment Info flexfields

Talent Profile (previous employment, education, certificates, skills)

Career and Performance

SETUP IT DEPENDS ON Talent profile content sections

Document Records (for example the hiring documents)

Document Records

SETUP IT DEPENDS ON Document types and document type security profile

Feedback for myself or my manager

Touchpoints / Celebrate

SETUP IT DEPENDS ON Touchpoints and feedback setup

Add Absence, Time and Absences (balances, calendar)

Time and Absences

SETUP IT DEPENDS ON Absence plans and types (Absence module)

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The lecture lists the classic self-service names. In Redwood the same actions sit under the Personal Information, Career and Performance and Time and Absences apps, and the quick actions list shows only the most used ones until Show More is clicked. | GOOD TO KNOW |

- Roles decide the tiles. If a tile is missing, check the user's roles before any page setup.

## I5. Manager Self-Service: My Team

**Navigation:** Home → My Team

My Team holds what a line manager does for the people below them. Each action runs the same transaction HR runs from My Client Groups, limited to the manager's hierarchy by View Manager Hierarchy, and goes through the same approval rules.

My Team

Team Overview, Direct Reports

SETUP IT DEPENDS ON Manager hierarchy (I3)

View absence balances, Add absence for the team

Absence Planning, Time and Absences

SETUP IT DEPENDS ON Absence plans (Absence module)

Change Legal Employer (global transfer)

Local and Global Transfer

SETUP IT DEPENDS ON Legal employers, LDG payroll rule (H7)

Change Location

Change Location

SETUP IT DEPENDS ON Locations and their set (D)

Change Manager

Change Manager

SETUP IT DEPENDS ON Manager types; Refresh Manager Hierarchy

Transfer (internal)

Transfer

SETUP IT DEPENDS ON Departments, action reasons (H7)

Change Working Hours

Change Working Hours

SETUP IT DEPENDS ON Working hours and FTE defaults (C2)

Promote

Promote, Promote and Change Position

SETUP IT DEPENDS ON Jobs, grades, positions (E)

Document Records

Document Records

SETUP IT DEPENDS ON Document types

Contracts

Employment Contracts

SETUP IT DEPENDS ON Contract types (two-tier model)

Change Salary

Change Salary

SETUP IT DEPENDS ON Salary basis (Compensation)

Terminate

Terminate Employment

SETUP IT DEPENDS ON Termination reasons (H5)

Seniority Date (length of service)

Seniority Dates

SETUP IT DEPENDS ON Seniority date rules (H3)

Feedback, Request Feedback

Touchpoints

SETUP IT DEPENDS ON Touchpoints setup

Manage User Account (assign roles)

Manage User Account

SETUP IT DEPENDS ON Roles that are requestable in a role mapping

> **Consultant note.** Manage User Account lets a manager give a role only if a role mapping marks it Requestable for them. That is how a client lets managers hand out a narrow role, for example a timecard approver, without going through IT.

| Field | Value | Note |
| --- | --- | --- |
| Example | For AIX the client agreed managers start Promote, Transfer, Change Manager, Change Working Hours and Terminate; HR approves each one. Change Salary and global transfers stay with HR. That is configured in approval rules (Lecture 9) and by removing actions from a copied Line Manager role if the client wants them hidden, not just routed. | GOOD TO KNOW |

- Same transaction, smaller scope. A manager's Promote is HR's Promote, limited to their hierarchy and routed for approval.

## I6. Findings and Interview Questions

**What does self-service need before it works?**

A user account linked to the person, a work email, a line manager, the Employee or Line Manager role through a role mapping, and security profiles on those roles

**Why can't a new hire be found in search?**

Keywords not refreshed (future-dated change or data load); run Update Person Search Keywords

**A manager can't see a new report. Why?**

Manager hierarchy not refreshed after a load, or the manager link is missing; run Refresh Manager Hierarchy

**Employee vs Line Manager security?**

View Own Record vs View Manager Hierarchy, both assigned on the abstract role, not through a data role

**When is Retrieve Latest LDAP Changes run?**

Once at implementation, then only after a release update or when roles differ between the Security Console and Manage User Account

**Copy the abstract role or use Oracle's?**

Use Oracle's unless its privileges must change; a copy needs its own role mapping
