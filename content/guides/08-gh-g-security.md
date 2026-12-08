---
id: gh-g-security
num: 8
domain: hcm
series: Global HR Implementation Guide
title: Part G: Security
subtitle: Role types, security profiles, the six-step data role build, areas of responsibility and user categories
hue: 300
minutes: 72
updated: 2026-12-08
source: Global HR Implementation Guide, Draft 15 (Word, with screenshots)
related: security
---
Security is where every earlier part of this guide pays off or breaks. The roles decide what a user can do; the structures built in Parts B to E decide which people, departments and positions they can do it to. This part follows Lecture 5 and the class notes: the two kinds of security, role types, the lecture diagram, what is inside a role, trees and profiles, the six steps to build a security solution, the Security Console tools, area of responsibility, user categories and the security matrix.

## G1. Two Questions: Function Security and Data Security

Every user who signs in needs two separate answers. What can I do? is function security: which work areas, pages and actions are open, such as hiring, promoting or viewing salary. Whose data can I do it to? is data security: which people, departments, positions, payrolls or countries those pages will show. Neither works alone. A user with functions but no data opens the hire page and finds every list empty; a user with data but no functions has nothing to open.

> **Consultant note.** A role with no security profile behind it doesn't fail; it shows zero records. That is the first thing to check when a user says the search is empty. With an area of responsibility profile (G9), a user with no active responsibility also gets zero workers.

| Field | Value | Note |
| --- | --- | --- |
| Example | (Our example of the lecture idea.) Sara is an HR Specialist for AIX Saudi Arabia. Her job role lets her hire, transfer and terminate (function). Her security profiles limit her to Saudi departments (data). She can hire into HR Operations in Riyadh, but an Egyptian worker doesn't appear in her search at all. | GOOD TO KNOW |

- Abstract roles too. Employee and Line Manager open pages but see no data until security profiles are assigned (G7, step 5b).

## G2. Role Types

**Navigation:** Tools → Security Console → Roles

| Role type | What it is | Given to a user? | Example |
| --- | --- | --- | --- |
| Abstract role | What a person is, whatever their job. Usually provisioned automatically by role provisioning rules (Part C). | Yes | Employee, Line Manager, Contingent Worker |
| Job role | What a person does at work. Holds the functions for that job, but no data filter. | Yes | Human Resource Specialist, Human Resource Analyst |
| Data role | A job role (usually your custom copy) plus security profiles, at most one of each type. Answers both questions at once. Add privileges to the job role, never to the data role | Yes | AIX HR Specialist KSA |
| Duty role | A group of privileges for one area of work, inside a job role. | No | Workforce Structures duty |
| Aggregate privilege | One function bundled with the data rule it needs. Works as a function security policy. | No | Manage Jobs, Manage Locations |

## G3. The Lecture Diagram: One Job Role, Two Data Roles

The central idea of the lecture is reuse. User X works in HR and User Y in Finance, but both do the same kind of work, so both data roles point at the same custom job role. What differs is the security profile: Data Role 1 carries a profile for the HR department, Data Role 2 one for Finance. One job role and two profiles give two data roles for two groups. Add a third team and you add one profile and one data role, not a new job role.

The abstract role sits on the user directly, outside the data role. A security profile can be attached to an abstract role as well; that is how Line Manager gets its 'my reports' filter without any data role.

**Good to know**

- Nothing delivered. Oracle ships no HCM data roles; every data role is built for the customer.
- Clean job role. The job role inside a data role must not have security profiles assigned to it directly.

## G4. Inside a Role

### Three levels

Every role has three levels. Level 1 is the role you assign. Level 2 is its function security policies, the privileges, such as Choose Department or Hire Worker. Level 3 is its data security policies: for each privilege, a rule saying which rows it can touch. Some rules say all values (every job in the enterprise). Others point at a security profile, such as 'for departments in their organization security profile'. That phrase is the hand-over from function security to data security: the role defines the rule, and the data role supplies the profile that fills it in.

### The role pages in the Security Console

Each role in the search results has an action menu: Edit Role, Copy Role, Compare Roles and Simulate Navigator. Selecting a role also shows its hierarchy on the right: every role it inherits, with codes.

Opening a role shows its tabs, one after the other:

1 Basic Information

Name, code, category (HCM - Job Roles), description

2 Function Security Policies

Level 2: the privileges and resources; Load Inherited Policies shows those coming from inner roles

3 Data Security Policies

Level 3: each policy with its data resource, privilege and condition

4 Role Hierarchy

Inherited roles. Adding a role adds all its privileges; removing it removes them. Most trimming happens here

5 Segregation of Duties

Flags combinations of access that shouldn't sit with one person, such as creating a supplier and paying them

6 Users

Everyone who holds the role. Check this before changing a role; they are all affected

7 Summary

Review, then Submit and Close

**Good to know**

- Locked blocks. Aggregate privileges can't be created, edited or copied; add or remove them whole.

## G5. Trees and Data Security

Security profiles use trees. The organization tree arranges departments into a hierarchy, so a profile can say this department and everything beneath it. If the client uses positions, a position tree does the same for positions. Building the trees is step 3 of the security build (G7).

**Navigation:** My Client Groups → Workforce Structures → Manage Organization Trees

An organization security profile by hierarchy takes a tree and a top organization; the user gets that organization and everything below it. This is the most common method, because a new department added under the right branch of the tree is picked up automatically.

**Good to know**

- Manager hierarchy. Line manager security reads a table filled by Refresh Manager Hierarchy; run it after loads and after reversing a termination (H5).

## G6. The Security Profile Types

| Profile | Secures | AIX example |
| --- | --- | --- |
| 1. Organization | Departments, legal employers, BUs: by hierarchy, classification or list | HR Department and below (tree); all KSA legal employers (list) |
| 2. Position | Positions, by hierarchy or list | HR Operations Lead and below |
| 3. Country | Countries a user can pick | Saudi Arabia only |
| 4. LDG | Legislative data groups | SA Legislative Data Group |
| 5. Person | People the user can manage (My Client Groups) | By department, using profile 1 |
| 6. Public person | Who shows in searches and pickers | View all workers |
| 7. Document of records | Document types such as passports and visas | Visa documents for the government relations team only |
| 8. Payroll | Payrolls a user can process | AIX KSA Monthly |
| 9. Payroll flow | Payroll flows a user can see and submit | KSA payroll flows |

The lecture and the class notes single out organization and position as the profiles used most, and the notes add the difference that interviewers ask about: the person profile filters the people under My Client Groups, while the public person profile controls the search bar.

Three more profile types appear when other products are used: Element (which payroll elements a user can see), Job Requisition (Recruiting) and Talent Pool (Talent Management). Oracle also delivers ready-made profiles, often used as they are:

View All Workers

Employees, contingent workers, nonworkers and pending workers with active or suspended assignments, plus the user's own record. No terminated or future-dated people. Oracle's standard for public person

View All People

Every person record, including contacts and nonworkers

View Own Record

Only the user's own record; the basis of employee self-service

View Manager Hierarchy

Workers below the user in the manager hierarchy; used for the Line Manager abstract role

### Naming security profiles

A consistent four-part name makes profiles easy to find and reuse: `[prefix]_[type]_[scope]_[optional` qualifier]. The prefix separates custom profiles from Oracle's View All ones; the type is a short code; the scope says exactly what data it opens.

| Profile type | Code | AIX example |
| --- | --- | --- |
| Organization | ORG | NVAIX_ORG_SA_LEGAL_EMPLOYERS, NVAIX_ORG_FIN_DEPTS |
| Position | POS | NVAIX_POS_HR_HIER |
| Country | CTRY | NVAIX_CTRY_SA |
| LDG | LDG | NVAIX_LDG_SA |
| Person | PER | NVAIX_PER_FIN_DEPT, NVAIX_PER_AOR_WORKERS |
| Public person | PUB_PER | NVAIX_PUB_PER_ENTERPRISE |
| Document type | DOC | NVAIX_DOC_GOV_RELATIONS |
| Payroll / payroll flow | PAY / FLOW | NVAIX_PAY_SA_MONTHLY, NVAIX_FLOW_SA_TEAM |
| Element / requisition / talent pool | ELEM / REQ / POOL | NVAIX_ELEM_EXCL_EXEC_BONUS |

> **Consultant note.** Name by scope, not by job role. A profile called NVAIX_PER_HR_SPECIALIST becomes misleading the day it is also given to a payroll analyst; NVAIX_PER_FIN_DEPT says exactly what it opens. The profiles built on the pod in G7 use the readable AIX names from class; on a project, agree the convention in the design document.

**Good to know**

- Terminated reports. Line managers lose access to a terminated worker the day after the termination date.

## G7. The Six Steps to Build a Security Solution

The class notes give a clear sequence for turning a client's requirements into working security. The steps below follow that order, with where each one is done in Oracle.

| Field | Value | Note |
| --- | --- | --- |
| Example | The class example: create 1 custom job role, 8 organization trees, 8 security profiles and 8 data roles, and assign them to users. The client has eight groups, for example eight branches, each with its own HR team that should see only its own branch. The job role is built once; each group gets one profile and one data role. | Step 1. Copy the standard job role |

**Navigation:** Tools → Security Console → Roles → search the role → action menu → Copy Role

Find the Oracle role closest to the client's job, such as Human Resource Specialist, and copy it. Oracle's predefined roles (codes starting ORA_) are locked: you can't add or remove their privileges or inherited roles, only add custom data security policies and users. To change what a role does, copy it and edit the copy. Copy Role offers two options. Copy top role copies only the outer role and keeps pointing at Oracle's inherited roles. Copy top role and inherited roles also copies the inherited duty roles so you can trim them; aggregate privileges are never copied.

### Which copy option to use

|  | Copy top role | Copy top role and inherited roles |
| --- | --- | --- |
| What is copied | The top role only, with its own function and data security policies | The top role and its inherited duty roles (an existing copy with the same name is reused). Aggregate privileges are never copied; the copy links to Oracle's |
| Inherited roles | Still Oracle's own roles, read-only | Duty roles become your copies, editable; aggregate privileges stay Oracle's |
| Oracle's quarterly updates | Changes inside the inherited roles flow into the copy | Changes inside aggregate privileges still flow in; changes to the copied duty roles don't |
| Changes to the top role itself | Don't reach the copy | Don't reach the copy |
| Can you trim | Only whole inherited roles | Privileges inside the copied duty roles too |
| Maintenance | Low. After each release, read What's New and Compare Roles against Oracle's top role | Higher. Also compare each copied duty role with Oracle's |

Oracle recommends Copy top role unless an inherited role must change, and that is the usual project choice. Some teams copy the inherited roles on purpose so fewer changes arrive unannounced; auditors like that, but the team must then check every release. Under either option, privileges Oracle adds directly to a predefined job role must be added to the custom copy by hand; Oracle's What's New notes say so when it happens.

**Example:** In class the Redwood Mass Updates page was empty until a profile option was set. Oracle enables the Redwood Mass Assignment Change page with two site-level profile options, ORA_HCM_VBCS_PWA_ENABLED = Y and ORA_PER_EMPL_MASS_ASG_UPDATE_REDWOOD_ENABLED = Yes (Manage Administrator Profile Values); from 27A it is on by default. A profile option only switches the page on; who can use it still depends on privileges. If Oracle delivers those privileges inside an inherited duty role or aggregate privilege, a Copy top role role picks them up. If Oracle adds them directly to the predefined job role, every custom copy needs them added by hand, whichever copy option was used. Test with Compare Roles, or compare a user on Oracle's role with a user on the custom role.

Oracle processes the copy in the background. Check its status in the Administration tab of the Security Console and refresh until it shows as complete.

### Step 2. Customize the custom job role

Remove the functions and pages the client doesn't need. For example, the client wants HR specialists to hire and transfer employees, but not to change workforce structures such as jobs and locations. In Role Hierarchy, removing a role removes all of its privileges, so most trimming happens there.

### Step 3. Create the trees

**Navigation:** My Client Groups → Workforce Structures → Manage Organization Trees

Create the organization tree and, if the client uses positions, the position tree. A tree arranges departments into a hierarchy so security can say 'this department and everything beneath it'. After building or changing a tree, make it active, then audit and flatten it, which prepares it for security to read (G5 and D11).

### Step 4. Create the security profiles

**Navigation:** My Client Groups → Workforce Structures → Data Roles and Security Profiles, or Setup and Maintenance → Tasks → Search: Assign Security Profiles to Role (functional area: Users and Security)

Create the profiles the data role needs: organization, position, person, country, payroll and LDG (G6). An HR specialist data role usually has at least an organization profile, a person profile and a position profile, and they are built in that order, because the position and person profiles reuse the organization profile.

On the pod each profile type has its own task. In Setup and Maintenance open Workforce Deployment > Users and Security, set Show to All Tasks, and the list shows Manage Organization Security Profile, Manage Position Security Profile, Manage Person Security Profile, and one task for each other type. Each task opens a search page: search by name to find existing profiles, or click Create.

### 4a. Organization security profile

**Navigation:** Users and Security → Manage Organization Security Profile → Create

The organization profile decides which organizations the user can see and pick: departments, legal employers and business units. The page has four parts: Basic Details at the top, then three ways to secure, Organization Hierarchy, Organization Classification and Organizations (a list). You can use one method or combine them, but combined criteria all apply: an organization must meet every one. Hierarchy plus classification gives only the organizations in the hierarchy that also have that classification. Several classification rows work as any of these, and organizations listed as Exclude are removed.

Name

The profile's name, shown wherever it is picked

Enabled

On by default. Untick it to switch the profile off

View All

No filter at all: every organization. Only for administrators and demos

Include future organizations

Also covers organizations whose start date is in the future, such as a department created now for a reorganization next month. Tick it, or new departments stay invisible until their start date

Organization Hierarchy is the method used most, the lecture's 'this department and everything below it'.

Secure by Organization Hierarchy

Switches the section on

Tree Structure

Department hierarchy reads a department tree; Generic organization hierarchy reads an organization tree. AIX built an organization tree (D11), so generic

Organization Tree

Which tree: AIX_ORG_TREE_V1. It must be active and flattened

Top Organization Selection

Specify organization: you name the top node. Use the department on the user's assignments: each user's own department is the top, so one profile serves every HR team

Organization

The top node, picked from the list

Include Top Organization

Ticked: the top node itself is included. Unticked: only the organizations under it

Organization Classification gives every organization of a kind, with no tree: add a row and choose a classification such as Department, Legal Employer or Business Unit. Organizations is a list: add each organization by name and choose Include or Exclude for it.

**Example:** Three ways to write the same idea for AIX. (1) The FIN team: hierarchy, top organization AIX FIN Department, include top. (2) A Saudi team that works only with the Saudi legal employers: list, include each Saudi legal employer by name. (3) A head-office HR admin who must pick any business unit: classification, Business Unit. And for eight branch HR teams, one profile with 'Use the department on the user's assignments' replaces eight profiles.

### 4b. Position security profile

**Navigation:** Users and Security → Manage Position Security Profile → Create

The position profile decides which positions the user sees on position pages and in position pickers, for example when hiring into a position. The page is a two-step train: Definition, then Preview. Definition has Basic Details (Name, Description, Enabled, View All, Include future positions) and then the ways to secure.

Position Hierarchy

A top position and every position under it, from the position hierarchy (Parent Position on each position) or a position tree. Include Top Position decides whether the top one counts

AIX EXAMPLE HR Operations Lead and below: the Lead and the HR Specialist position under it

Workforce Structures: Secure by Department

Positions that belong to the departments of an organization profile. You pick the organization profile, not departments

AIX EXAMPLE The FIN organization profile: every FIN position

Workforce Structures: Secure by Business Unit

Positions in the business units of an organization profile

AIX EXAMPLE All positions in the Saudi Arabia business unit

Positions: Secure by Position List

Named positions, each Include or Exclude

AIX EXAMPLE Exclude the CFO position from an HR team's view

Reusing the organization profile is the point: if the FIN profile changes to take in a new Treasury department, the position profile follows without being touched.

Preview runs the profile as a chosen user: pick a user name, click Preview, then search, and the list shows the positions that user would get. Use it before saving to check the profile does what you meant.

### 4c. Person security profile

**Navigation:** Users and Security → Manage Person Security Profile → Create

The person profile decides which people the user can manage in My Client Groups. It is the profile users notice most, and it has the most options. The page is again Definition then Preview.

Access to own record

The user always sees their own record, whatever the other criteria say. Tick it on HR profiles so HR staff can see themselves

Include future people

Pending hires and others with a future start date

Include shared people information

Records another user has shared with this user through Share Information

Access to candidates with offer

Candidates who have an offer but aren't hired yet; for recruiting teams

View all

Everyone. Never on a real HR team's profile

Below the options are the ways to choose people. Tick only what the design needs; if you tick several, a person must pass all of them.

Manager Hierarchy

The people under the user in the manager hierarchy. Maximum Levels limits the depth (1 = direct reports only); Manager Type chooses line manager, all manager types or selected ones

AIX EXAMPLE The Line Manager role: line manager, all levels, so a manager sees the whole team below them

Person Types

Only people of chosen person types, system or user (walked through below)

AIX EXAMPLE A profile for the contractor desk: Contingent Worker only

Workforce Structures: department

People whose assignment is in the departments of an organization profile. The most common choice for HR teams

AIX EXAMPLE The FIN organization profile: everyone working in FIN and below

Workforce Structures: business unit, legal employer

People in the business units or legal employers of an organization profile

AIX EXAMPLE Legal employer AIX Saudi Arabia for the Saudi HR team

Workforce Structures: position

People in the positions of a position profile

AIX EXAMPLE Everyone in positions under HR Operations Lead

Workforce Structures: LDG, payroll

People in certain legislative data groups or on certain payrolls; used for payroll teams

AIX EXAMPLE Only people on the AIX KSA Monthly payroll

Global Name Range

People whose names fall in a range, From and To

AIX EXAMPLE A large shared-services team split A to M and N to Z

The person types and assignment statuses a person profile can secure by are configured in Part E (E10).

### The Person Types menu

Person Types is the section to use when access depends on what kind of person the record is: employees only, contingent workers only, or one of the client's own categories such as interns. It sits to the right of Manager Hierarchy on the person profile page.

1. Tick Secure by person type. The table under it becomes editable.
1. Click New (the + icon). An empty row appears with four columns: Type, System Person Type, User Person Type and Access.
1. Choose the Type: System person type or User person type.
1. Pick the person type in the column that opens, then set Access.
1. Add one row per person type you need. Delete a row with the X icon.

Type decides which column is used. System person type means Oracle's own fixed types, the ones every customer has. User person type means the names the customer created under those system types (E10): Oracle's Employee can have user types such as Staff, Intern or Outsource underneath it.

With System person type, the System Person Type column opens Oracle's full list: Employee, Contingent Worker, Pending Worker, Nonworker, Candidate, Contact, Dependent, Ex-employee, Retiree and more. The User Person Type column stays grey.

With User person type, the System Person Type column turns grey and the User Person Type column opens. That list holds every user person type defined on the instance. On the shared pod it shows other trainees' types too, such as ACN_Staff, ACN_Outsource and ACN_Temp, which match the class example of staff, outsource and temporary ranges. AIX has none of its own yet, so the example below uses the Intern type already on the pod.

Access has two values, and this is the field that decides how the row works with the rest of the profile.

Restricted

The other criteria in the profile still apply. With Employee and Contingent Worker set to Restricted plus manager hierarchy, the user sees employees and contingent workers in their own reporting line only, and nobody else

All

The other criteria are ignored for that person type. Employee set to All gives every employee in the enterprise, whatever the department or manager settings say

**Example:** AIX's graduate programme coordinator in HR Recruitment looks after every intern in the company, whatever their department, but nobody else. Person profile 'AIX All Interns': Secure by person type, one row, Type = User person type, User Person Type = Intern, Access = All. A second example: a FIN HR specialist who should see only employees and contingent workers in FIN. Secure by department with the FIN organization profile, plus two rows, Employee and Contingent Worker, both Restricted, so the department rule still applies.

**Example:** Two HR specialists, Sara in Riyadh and Omar in Finance HR. Sara's person profile: secure by legal employer, AIX Saudi Arabia, own record ticked. Omar's: secure by department, AIX FIN Department and Below, own record ticked. Both use the same custom HR Specialist job role; only the profiles differ, which is the lecture diagram (G3).

### Step 5. Create the data role

**Navigation:** My Client Groups → Workforce Structures → Data Roles and Security Profiles, or Setup and Maintenance → Tasks → Search: Assign Security Profiles to Role (functional area: Users and Security)

In the same task, create the data role: choose the custom job role and attach the security profiles. Data role = custom copy of a job role + security profiles. On the pod the task is listed in Users and Security as Assign Security Profiles to Role; it opens the page Data Roles and Security Profiles.

The search page lists data roles and the roles they inherit. Status Complete means the data role is ready to assign. Security Profiles Assigned shows whether profiles are attached. Create opens a four-step train: Data Role, Security Criteria, Security Profiles, Review.

### 5a. Data Role

Data Role

The new role's name. Use job + scope: AIX HR Specialist FIN Department

Job Role

The custom job role it inherits. Pick it through Search so it registers

Role Description

Fills itself in as the name plus 'Data'; change it if you like

Delegation Allowed

Lets a holder hand the role to someone else for a period, for example while on leave

Next shows a warning that the copied role carries the original role's data security policies. Read it, check those policies on the copy before go-live, and continue.

### 5b. Security Criteria

This is the core page: one required slot for every profile type the job role's policies need. For each slot, type the profile name and press Tab, or open the list and pick. Under each slot, read-only check boxes show how the chosen profile secures, so you can confirm you picked the right one. Each list also offers Search... and Create New, which creates a missing profile without leaving the train, the lecture's 'create the profiles inside the data role'.

| Slot | Profile picked for the FIN HR specialist | Why |
| --- | --- | --- |
| Organization | AIX FIN Department and Below | Departments, legal employers and business units the user can pick |
| Position | AIX FIN Department Positions | Positions in pickers and position pages |
| Person | AIX FIN Department People | Who the user manages in My Client Groups |
| Public Person | View All People | Anyone can be found in search and pickers. Oracle's standard is View All Workers; View All People also shows contacts and future-dated people |
| Country | View All Countries | No country restriction in this design |
| LDG | View All Legislative Data Groups | Not a payroll role |
| Document Type | View All Document Types | Restrict if only one team may see visas and passports |
| Payroll, Payroll Flow | View All Payrolls, View All Flows | Not a payroll role |
| Talent Pool, Element | View All Talent Pools, View All Elements | Not in scope for HR specialists |

| Field | Value | Note |
| --- | --- | --- |
| Example | The Saudi HR specialist data role would use the same job role and fill the same slots differently: organization = a list of the Saudi legal employers, person = secure by legal employer, country = Saudi Arabia only. Everything else can stay View All. | 5c. Security Profiles and Review |

Security Profiles opens one page per profile type, a to l, each showing the chosen profile's full settings read-only. Walk through them to check every profile before you create the role. Review shows everything on one page, and Submit creates the data role.

These two data roles are the lecture diagram (G3) built for real: User X and User Y, one custom job role, two sets of profiles, two data roles. Wait for the status to show Complete before assigning the role.

### Step 5b. Securing abstract roles (Employee, Line Manager, Contingent Worker)

Abstract roles don't get a data role. A data role is a job role plus security profiles; an abstract role describes what a person is, not their job, so the security profiles go straight onto the abstract role itself. That is the 'assign security profile on abstract role' box in the lecture diagram.

The class method is the same as for job roles: copy Oracle's role first. (Oracle's own setup step assigns security profiles straight to the predefined Employee, Contingent Worker and Line Manager roles, which is allowed because profiles are data security; copying is only required when the abstract role's privileges must change. Both work.) Then, instead of creating a new data role, open the copy in the data role task and click Edit, not Create. The build below was done on the dev44 pod with Line Manager.

### Copy the abstract role

**Navigation:** Navigator → Tools → Security Console → Roles

Search for the role. The list groups results by type; pick the one under Abstract Roles whose code starts with ORA_. On a shared pod there are often other copies with similar names, so check the code.

Choose Copy top role. As with the job role in step 1, the copy keeps pointing at Oracle's inherited roles, so updates inside those roles flow in. Privileges Oracle adds directly to the predefined role don't reach the copy; check each release's What's New and use Compare Roles.

On Basic Information give the copy the project prefix. The Role Category stays HCM - Abstract Roles; you can't change it here, and that is what keeps the copy an abstract role. Nothing else needs changing, so jump to Summary and click Submit and Close.

The copy runs as a background process. Check Administration > Role Status until it shows Complete.

### Edit the copy in the data role task

**Navigation:** Setup and Maintenance → Tasks → Search: Assign Security Profiles to Role (functional area: Users and Security). The lecture calls it Manage Data Roles and Security Profiles.

Search for the copied role. It appears with status Predefined, no inherited job role, and an empty Security Profiles Assigned column. Select it and click Edit. Create would start a new data role on top of a job role; Edit adds profiles to the role you selected.

The train has the same four steps as the data role, but the first step is read-only: the role is fixed and there is no inherited job role.

Next raises the same PER-1532123 warning as the copied job role in step 5: the copy carries the data security policies of Oracle's role. Click Yes to continue.

Security Criteria. Every slot is required. For a Line Manager the only slot that matters is Person; the rest use Oracle's delivered View All profiles. Picking View Manager Hierarchy ticks Secure by manager hierarchy by itself.

Organization, Position, Country, LDG

View All Organizations / Positions / Countries / Legislative Data Groups

> **Note.** Delivered View All profiles

Person

View Manager Hierarchy

> **Note.** Secured by manager hierarchy, manager type Line Manager, includes the manager's own record

Public Person

View All People

> **Note.** So the directory search works (Oracle's standard is View All Workers)

Document Type, Payroll, Payroll Flow, Talent Pool, Element

View All Document Types / Payrolls / Flows / Talent Pools / Elements

> **Note.** Delivered View All profiles

Click Review, check the summary, then Submit. Back on the search page the role now shows a tick under Security Profiles Assigned.

Line Manager

View Manager Hierarchy

WHY The manager sees and acts only on the people who report to them

Employee

Own record only, plus public person View All People

WHY The worker sees their own data in Me and can search the directory

Contingent Worker

Same pattern as Employee

WHY Contingent workers get the same self-service view of their own record

Giving the copied role to people. A copied abstract role isn't given to anyone yet. The delivered role mappings give Oracle's roles, so change the mapping to give the AIX copy instead, or create a new mapping for it (see role mappings under step 6), then run Autoprovision Roles for All Users.

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The class method is copy the abstract role, then Edit it in the data role task. Oracle's documentation describes the same idea as assigning security profiles directly to an abstract role; the screens are the same task either way. | Step 6. Assign the data role to the user |

**Navigation:** Tools → Security Console → Users

1. Find the user and edit them.
1. Add the data role and save.
1. Sign in as that user and test: the pages they need open, and the people they shouldn't see are hidden.

### Giving roles automatically: role mappings

Step 6 assigns the data role by hand, one user at a time. On a real project most roles are given automatically by role mappings, also called role provisioning rules. A role mapping has three parts: a name, conditions and roles. Anyone whose assignment meets the conditions gets the roles. When they stop meeting them, for example after a move from IT to Finance or a termination, the roles are removed. The class example is the Employee role: every worker gets it, which is what opens the Me pages.

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Role Provisioning Rules (functional area: Users and Security)

The task opens Role Mappings. The search needs at least one field (the double asterisks): mapping name, role name, department, job and so on. The results table shows each mapping with its role and its conditions as columns. The + icon creates a new mapping.

Open a mapping to see its two halves. The conditions at the top say who qualifies; the roles at the bottom say what they get.

Name, From Date, To Date

The mapping's name and the dates it applies. Prefix project mappings, for example AIX HR Specialist FIN

Conditions

Assignment details a person must match: legal employer, business unit, department, job, position, location, grade, assignment type, system person type, HR assignment status and more. All the conditions filled in must match

Role

The role to give. It can be a job role, an abstract role or a data role

Autoprovision

Yes gives the role automatically to everyone who matches, and removes it when they stop matching

Requestable

Yes lets a manager or administrator request the role for someone who matches, from that person's roles page

Self-requestable

Yes lets the person who matches ask for the role for themselves

The delivered Employee mapping shows the pattern: Assignment Type Employee, System Person Type Employee and HR Assignment Status Active, with the Employee role set to Autoprovision and Requestable. Because the HR assignment status is a condition, a worker whose assignment becomes inactive at termination stops matching and loses the role, and with no roles left the user account is suspended by default (the User Account Maintenance option in C5). A mapping that gives roles at termination keeps the account active.

Creating a mapping. The + icon opens Create Role Mapping: name and dates at the top, the conditions in the middle, and the roles at the bottom under Associated Roles.

1. Enter the Mapping Name and check the From Date (it defaults to today).
1. Fill the conditions that define who qualifies. Leave the rest blank: a blank condition means any value.
1. Under Associated Roles click +, type the role name and pick it from the list. A data role appears with its code, for example AIX_HR_SPECIALIST_FIN_DEPARTMENT_DATA.
1. Set the three boxes. Autoprovision is ticked by default on a new row; untick it if the role should only be requested, never given automatically.
1. Save and Close, then run Autoprovision Roles for All Users so existing users who match get the role.

**Example:** On the pod the mapping was typed in as 'AIX HR Specialist FIN', HR Assignment Status Active, role AIX HR Specialist FIN Department with Autoprovision ticked, then cancelled. A real version would add Department and Job conditions so that only the HR specialists who look after Finance match. Every HR specialist hired or moved into that job would then get the data role, and lose it on transfer or termination, without anyone using the Security Console.

Run Autoprovision Roles for All Users. A mapping works on hires and assignment changes as they happen, but a new or changed mapping only reaches existing users when this process runs. Run it after creating or changing role mappings, and after bulk loads if the mappings didn't exist before the load. Oracle advises not running it more than once a day.

**Navigation:** Navigator → Tools → Scheduled Processes → Schedule New Process → Autoprovision Roles for All Users

On the shared pod this process evaluates every user in the enterprise, so it was opened to show the page and cancelled without submitting.

**Good to know**

- Copy name. A copy gets the suffix Custom by default; rename it with the AIX prefix.
- Copying changes nothing else. Users holding Oracle's role don't get the copy; assign it or map it (C8).

## G8. Simulate Navigator and Compare Roles

Simulate Navigator shows the menu a role would get. It opens with Show = All, which lists every work area in the product; switch it to Access granted to see only what this role reaches. Items with no icon are open, items with the warning sign have conditional access (they depend on further privileges), and locked items are closed. Clicking an item offers View Roles That Grant Access and View Privileges Required for Menu, which tell you exactly what to add to a custom role to open that page.

**Example:** The lecture example: build a role that only reaches Workforce Structures. Simulate the standard Human Resource Specialist, click Workforce Structures, view the roles and privileges that grant it, add exactly those to a new AIX role, assign it to a test user and sign in to prove it.

Compare Roles puts two roles side by side and lists the inherited roles and privileges that differ. Use it to show the customer exactly what the AIX copy removed compared with the Oracle original.

**Good to know**

- Add to Second Role. Compare Roles can copy a missing privilege from Oracle's role into the custom copy, useful after each quarterly update.

## G9. Area of Responsibility and User Categories

### Area of responsibility

An area of responsibility (AOR) records, on a person's own record, what that person looks after: "HR representative for location Loc1", "payroll representative for the Egypt legal employer", "benefits representative for the Finance department". It has two parts: a responsibility type (what kind of role they play) and a scope (which part of the workforce it covers).

Security can then read those records instead of a fixed list. One person security profile set to secure by area of responsibility sits on the role. When the HR person signs in, Oracle reads their responsibilities and shows only the workers inside the scope. If their scope changes, you update their responsibility, not the profile or the role.

Fixed profiles (G7)

One security profile and one data role per scope, for example HR Department and Below

WHEN THE SCOPE CHANGES Build or change a profile, and possibly a new data role

Area of responsibility

One profile secured by AOR; each HR person's scope lives on their own record

WHEN THE SCOPE CHANGES Update that person's responsibility; security follows automatically

The build below was done on the dev44 pod: the profile was saved as an AIX object, and the responsibility form was opened on a demo person and cancelled, so no person record was changed.

### Step 1. The person security profile secured by AOR

**Navigation:** My Client Groups → Workforce Structures → Person Security Profiles, or Setup and Maintenance → Tasks → Search: Manage Person Security Profile (functional area: Users and Security) → Create

Name the profile, tick Secure by area of responsibility, then pick the responsibility type and the scope it should match. The worker types underneath (employee, contingent worker, pending worker, nonworker) say which kinds of people in that scope are visible.

Responsibility Type lists the kinds of responsibility the instance knows. Human Resources Representative is the one in the lecture; others include payroll, benefits, learning and recruitment representatives.

Scope of Responsibility says which part of the person's responsibility record the profile matches: business unit, legal employer, country, department, location, job, position, grade, or a department or organization hierarchy. The lecture example uses location.

Save and Close. The profile list shows a tick under Secure by Area of Responsibility. Attach it to the data role as the Person profile in step 5 of G7, the same way as any other person profile.

### Step 2. Record the responsibility on the HR person

**Navigation:** My Client Groups → Quick Actions → Show More → Employment → Areas of Responsibility

The Redwood page opens on a person search. Find the HR person who will hold the responsibility and open them.

The person's page lists their current responsibilities with the type, whether they are used in approvals, the valid dates, whether they appear as a work contact, and the status. Click Add.

Oracle asks whether to create the responsibility by hand or add it from a template. Templates (the Area of Responsibility Templates quick action) hold a ready-made type and scope, which helps when many HR people get the same pattern.

Name (required)

A readable label, for example HR Representative Riyadh HQ

Type (required)

The responsibility type; it must match the type on the security profile, for example Human Resources Representative

From Date / To Date / Status

When the responsibility applies. End-date it rather than delete it when the person hands over

Include in work contacts

On by default: the person appears as a contact for the workers in scope

Responsibility Scope

Fill the field that matches the profile's scope. For a Location scope, pick the location, for example AIX HQ Riyadh

**Example:** AIX has one HR representative per site. Instead of a profile and a data role for each site, it builds one profile, AIX HR Representative AOR (Human Resources Representative, scope Location), and one data role that uses it. Each HR representative gets a responsibility for their own location. When the Jeddah HR representative also takes over Riyadh, HR adds a second responsibility for Riyadh on their record; no security setup changes.

Beyond security. The same responsibility records are used elsewhere: as an approver type in HR approvals (route a transaction to the HR representative of the worker's location), and as the HR contact workers see on their own pages through Include in work contacts.

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The class example is HR representative 951 for location Loc1. On the pod the page names are Areas of Responsibility (the person side) and Manage Person Security Profile with Secure by area of responsibility (the security side). | User categories |

**Navigation:** Tools → Security Console → User Categories → DEFAULT

A user category controls how user names are generated (FirstName.LastName on the pod, or email, or person number), the password policy, and the notifications Oracle sends to users.

**Good to know**

- Not access by itself. An area of responsibility gives access only through a security profile that uses it.

## G10. The Security Matrix and Interview Questions

The lecture's title is building a security matrix from customer requirements. The matrix is a spreadsheet agreed in the security workshop: one row per group of users, with the role, the functions added or removed, the data scope and the profiles behind it. The customer signs it off, the consultant builds exactly what it says, and each row is tested by signing in as a user from that group. A first draft for AIX (the rows are our example; the columns are the lecture's):

| Group | Role | Functions | Data scope (profiles) | Data role |
| --- | --- | --- | --- | --- |
| HR specialists KSA | Custom HR Specialist | Hire, transfer, terminate; no workforce structures | Org: KSA departments (tree); person by department; country SA | AIX HR Specialist KSA |
| HR specialists Egypt | Same custom job role | Same | Org: Egypt departments; person by department; country EG | AIX HR Specialist EG |
| HR analysts | Custom HR Analyst | View and report only | Org: HR Department and below | AIX HR Analyst HR |
| Line managers | Line Manager (abstract) | Team view, approvals, promotions | Person by manager hierarchy | None (on the abstract role) |
| All workers | Employee (abstract) | Me: own record, payslip, directory | Own record; public person: all | None |

### Common mistakes

- Trying to change an ORA_ role: predefined roles are locked, so copy it and change the copy.
- A department not placed in the tree, or a tree not flattened: its workers disappear from HR.
- Roles add up: a user with two data roles sees everything both allow.
- Testing only that pages open, not that the wrong people are hidden.
- Assigning a copied role before the copy finished processing.
- Notifications left on during testing.

### Interview questions

**Function security vs data security?**

Function: what you can do (roles, privileges). Data: whose data (security profiles)

**What is a data role?**

A job role (usually a custom copy) plus security profiles, at most one per type

**Which role types can be given to a user?**

Abstract, job and data roles; not duty roles or privileges

**Why copy a predefined role?**

ORA_ roles are locked: only custom data security policies and users can be added. To change privileges or the hierarchy, copy it

**How does the org tree affect security?**

An organization profile by hierarchy gives the top node and everything below it in the flattened tree

**Person vs public person security profile?**

Person: who you can manage in My Client Groups. Public person: who you can find in search

**How does a line manager see their team?**

The Line Manager abstract role carries a person profile by manager hierarchy

**What is area of responsibility?**

The scope recorded on the HR person, read by a profile set to secure by AOR

**What is Simulate Navigator for?**

To see the menu a role reaches and which roles or privileges grant a locked page

**What are the steps to build a security solution?**

Copy the job role, trim it, build the trees, create the security profiles, create the data role, assign it to the user

**What does a user category control?**

User name format, password policy and notifications
