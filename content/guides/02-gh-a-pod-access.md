---
id: gh-a-pod-access
num: 2
domain: hcm
series: Global HR Implementation Guide
title: Part A: Pod Access
subtitle: The implementation user, its roles, LDAP synchronization, offerings and the implementation project
hue: 300
minutes: 16
updated: 2026-12-08
source: Global HR Implementation Guide, Draft 15 (Word, with screenshots)
related: security, method
---
Nothing can be configured until there is a user who is allowed to do setup, whose roles are synchronized, and whose offerings are enabled. On a real project this is day one; on a new pod it is the first hour.

## A1. Create the Implementation User

**Purpose.** The implementation user is the account the consultant uses for all setup work. It is not linked to an employee record, and it holds the setup roles that open the configuration tasks and the security tools.

**Navigation:** Home page → Tools → Security Console → Users → Add User Account

1. From the home page, open the Tools group and click Security Console.
1. Go to the Users tab. Search for the user name you plan to use; "No data to display" means it is free.
1. Click Add User Account.
1. Fill in the fields as in the values table below.
1. Under Roles, click Add Role. Search by name or code (at least three characters), select each role and click Add Role Membership. Click Done when all roles are added.
1. Click Save and Close.

| Field | Value | Note |
| --- | --- | --- |
| Associated Person Type | None | A setup account, not an employee. Worker or Contingent Worker would require a person record |
| Account Information | Active checked, Locked unchecked | Default |
| User Category | DEFAULT | Controls user name format, password policy and notifications (Part G) |
| First Name / Last Name | AIX / IMPL | Last name is required |
| Email | Left out of this guide | Notifications go here |
| User Name | AIX_IMPL (example) | Prefixed so it is clear on a shared pod |
| Password / Confirm Password | Not recorded | Never written into a guide or screenshot |

> **Consultant note.** Two account settings come up in real projects. Locked blocks sign-in without deleting anything, for example while an employee is under investigation. A new account normally triggers a welcome email to the address on the account, so check the user category notifications (Part G) before creating test users with real addresses.

### Role types

- **Abstract role.** Based on who the person is, not their job. Usually auto-provisioned. *Example:* Employee, Line Manager, Contingent Worker
- **Job role.** What the person does at work. Assigned to users. *Example:* Human Resource Specialist, Payroll Administrator
- **Duty role.** A building block inside job and abstract roles. Not assigned to users directly. *Example:* Manage Worker Information
- **Aggregate privilege.** A privilege plus the data access it needs, packaged for reuse. *Example:* Manage Work Relationship
- **Data role.** A job role plus security profiles that limit whose data it sees. Oracle ships none. *Example:* AIX HR Specialist Egypt (Part G)

### ORA_ roles and your own roles

Every role Oracle delivers has a code that starts with ORA_, for example ORA_PER_HUMAN_RESOURCE_SPECIALIST_JOB. These are the predefined roles of Oracle's security reference implementation. They are read-only: you can assign them, but you can't change their privileges, and Oracle updates them every quarter. When a client needs a role that does a little more or a little less, you copy the ORA_ role and change the copy. The copy gets your own code without the ORA_ prefix, which marks it as customer-owned.

- ORA_ role: delivered, read-only, updated by Oracle, safe to assign as it is.
- Custom role: a copy you own, named with the client prefix (for example AIX_HR_SPECIALIST_JOB). Oracle's updates don't change it, so you check it after each quarterly update.
- The middle part of the code tells you the product: ASM setup, FND common, PER Global HR, HRC HCM common, PAY payroll, ANC absence, CMP compensation.

> **Consultant note.** Never edit an ORA_ role, and never give a custom role a code that starts with ORA_. When a user can't see a menu, first check which role grants it in the Security Console before copying anything.

### Roles for the implementation user

The class adds 23 roles from the course roles spreadsheet. The core ones are below. Check each code in the Role Code column of the Add Role window before adding it.

| Role | Code | What it opens |
| --- | --- | --- |
| Application Implementation Consultant | ORA_ASM_APPLICATION_IMPLEMENTATION_CONSULTANT_JOB | Every setup task in every enabled offering. The key setup role |
| IT Security Manager | ORA_FND_IT_SECURITY_MANAGER_JOB | Security Console: users, roles, copies |
| Human Capital Management Application Administrator | ORA_HRC_HUMAN_CAPITAL_MANAGEMENT_APPLICATION_ADMINISTRATOR_JOB | HCM admin tasks, profile options, HCM processes |
| Human Resource Specialist | ORA_PER_HUMAN_RESOURCE_SPECIALIST_JOB | Hire and manage workers, workforce structures |
| Human Resource Analyst | ORA_PER_HUMAN_RESOURCE_ANALYST_JOB | HR analytics and reports |
| Human Resource Manager | ORA_PER_HUMAN_RESOURCE_MANAGER_JOB | Manager-level HR access |
| Payroll Administrator / Payroll Manager | ORA_PAY_PAYROLL_ADMINISTRATOR_JOB / ORA_PAY_PAYROLL_MANAGER_JOB | Payroll setup and processing |
| Absence Administrator | ORA_ANC_ABSENCE_ADMINISTRATOR_JOB | Absence plans, types and processes |
| Compensation Administrator | ORA_CMP_COMPENSATION_ADMINISTRATOR_JOB | Salary basis and compensation plans |
| Human Capital Management Integration Specialist | ORA_HRC_HUMAN_CAPITAL_MANAGEMENT_INTEGRATION_SPECIALIST_JOB | HCM Data Loader, extracts |
| Employee / Line Manager (abstract) | ORA_PER_EMPLOYEE_ABSTRACT / ORA_PER_LINE_MANAGER_ABSTRACT | Self-service and manager pages, for testing |

> **Consultant note.** Application Implementation Consultant has unrestricted access to a large amount of data. After go-live, revoke it from implementation users and maintain the system with a less powerful role, such as a data role based on Human Capital Management Application Administrator.

**Good to know**

- Job role vs data. A job role opens the pages; which people the user can see comes from security profiles, covered in Part G.
- After go-live. Application Implementation Consultant is too powerful for daily use. Remove it from implementation users once setup is finished.

## A2. Run Retrieve Latest LDAP Changes

**Purpose.** Users and roles live in two places: the identity directory (LDAP) and the application's own security tables. This process copies what is in LDAP into the application, so the new user's roles actually work. Oracle's guidance is to run it once, at the start of an implementation.

**Navigation:** Navigator → Tools → Scheduled Processes → Schedule New Process

1. Open Scheduled Processes and click Schedule New Process.
1. Keep Type = Job, search for the name Retrieve Latest LDAP Changes, and click OK.
1. Choose when it runs. As soon as possible runs it now; Using a schedule (under Advanced) runs it at a set time or repeatedly.
1. Click Submit and note the process ID.
1. Refresh the list until the status shows Succeeded. If it shows Error, select it and click View Log.
1. Sign out, then sign back in as the new user and check that Setup and Maintenance opens.

Retrieve Latest LDAP Changes

LDAP to application

WHEN Once, at implementation start

Send Pending LDAP Requests

Application to LDAP

WHEN Regularly, to push new users and role changes

Run User and Roles Synchronization Process (task)

Opens Retrieve Latest LDAP Changes from the task list

WHEN Same as the first row

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The Lecture 1 handout leaves the process name blank ("Running Scheduled Process"). The process used in class is Retrieve Latest LDAP Changes; its setup-task equivalent is Run User and Roles Synchronization Process, shown above. | A3. Enable Offerings |

**Purpose.** An offering is a product bundle the customer has licensed. Enabling it is what makes its setup tasks appear. Core HR, Payroll and Absence all sit in the Workforce Deployment offering. Inside an offering are functional areas (groups of setup tasks) and features (optional behaviour you opt in to).

**Navigation:** Setup and Maintenance → Actions → Go to Offerings → select the offering → Opt In Features (also Navigator → My Enterprise → Offerings)

1. Open Setup and Maintenance. The page shows the current offering (here Workforce Deployment) with its functional areas on the left.
1. Click Actions > Go to Offerings.
1. Select Workforce Deployment. The panel on the right shows its status.
1. If the status is not Enabled, click Opt In Features and enable the offering and the functional areas you need.
1. Click Done.

| Item | Value on the pod |
| --- | --- |
| Offering | Workforce Deployment |
| Status | Enabled (already, on the shared pod) |
| Functional areas seen | Initial Users, Enterprise Profile, Legal Structures, Organization Structures, Financial Reporting Structures, Workforce Structures, Users and Security, HCM Data Loader, Workforce Information, Elements and Formulas, Payroll, Benefits, HCM Data Extract, Absence Management, Workforce Scheduling |

> **Consultant note.** A star next to a functional area means it is required for the offering. If you can't find a setup task, the first two things to check are whether the offering or feature is enabled, and whether your user has Application Implementation Consultant.

> **Consultant note.** How this guide writes navigation. A path like Setup and Maintenance > Tasks > Search: Manage Divisions means: open the Tasks panel on the right of Setup and Maintenance, click Search, and type the task name. That search covers every enabled offering. The Search Tasks box on the main page only searches the offering currently selected, so a task from another offering returns nothing there. The functional area in brackets is where the same task sits if you browse the offering instead. Where a Redwood route exists (My Client Groups > Workforce Structures), it is given first.

> **Consultant note.** Enable only what the customer has licensed. Licensing is per product, and opting in to an unlicensed offering or feature can be charged. Every change is tracked with the user and time, like every other record (C1).

**Good to know**

- Core comes with it. Enabling an offering also turns on its core functional areas; optional ones are enabled one by one.
- History. View All History on the Opt In page shows who changed which offering or feature, and when.

## A4. Create an Implementation Project (Optional)

**Purpose.** An implementation project wraps an offering's tasks into one checklist, so tasks can be assigned to consultants with dates and tracked to completion. It is optional. Every task can also be opened directly by searching for it in the Tasks panel of Setup and Maintenance, which is how the rest of this guide works.

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Implementation Projects

1. Click the plus icon to create a project.
1. Enter a name, for example AIX Implementation Project, and a start date.
1. Add the Workforce Deployment offering to the project.
1. Save. The project opens with the offering's task lists, which you can assign to users and mark complete.

> **Consultant note.** On a real project the implementation project doubles as a progress tracker for the project manager. In a training pod it is mostly useful to see the full list of tasks in their intended order.
