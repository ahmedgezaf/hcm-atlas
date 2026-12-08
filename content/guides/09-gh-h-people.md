---
id: gh-h-people
num: 9
domain: hcm
series: Global HR Implementation Guide
title: Part H: People Management and Hiring
subtitle: Name formats, seniority dates, hire, terminate and rehire, mass updates and loading data
hue: 26
minutes: 55
updated: 2026-12-08
source: Global HR Implementation Guide, Draft 15 (Word, with screenshots)
related: lifecycle, model
---
Lecture 7 covers people management: the setup that shapes a person record (name formats and styles, person types, assignment statuses, seniority dates), then the everyday work HR does on people. This part documents the setup, walks through the Redwood hire on the pod, collects the setup the everyday transactions depend on, and ends with bulk data loading. Every page was opened, captured and cancelled on the shared pod; nothing was submitted. Person types and assignment statuses are documented in E10.

## H1. Person Name Formats

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Person Name Formats (functional area: Workforce Information)

The task opens the Name Formats page: one row per format, with its format type, country and scope. Rows with no country are Oracle's defaults; rows with a country override them for that legislation.

Display name

A single name on its own, such as the header of a person's page

List name

Names in lists and search results

Order name

Sorting lists where the full name alone doesn't sort well, for example last name then first name

Full name

The formal name, used in reports and formal output

**Class vs Oracle:** In class the format types were tied to where people meet them: the full name is what you search on when looking for an employee, the display name is the name on its own at the top of a page, and the list name is what appears in self-service lists. Oracle's documentation describes list name as names in lists and full name as the formal name for reports. Both views are worth knowing in an interview.

The Create page offers a few more types for countries that need them, such as Own last name and partner last name, Partner name and Preferred name.

### Global and local scope

- Global formats give one consistent name everywhere, whatever the person's country. The global name language is set once for the enterprise (C3).
- Local formats belong to one country (legislation) and are used for people whose legal employer is in that country.
- Which one a user sees is controlled by the HR: Local or Global Name Format profile option. Global shows every name in the same format; choosing a legislation shows that country's people in their local format.
- If a country has no format of a given type, Oracle falls back to the predefined format.

### Inside a format: components

Open a format and the Components table shows how it is built. Each row is one piece of the name, made of up to six components: name fields (Prefix, First Name, Last Name, Title, Middle Names, Military Rank, Name Information 1 to 30) and punctuation (Space, comma, brackets). The Preview Name Format line shows the result.

1. Click Add on the Name Formats page.
1. Pick the Format Type and the Country, and set the scope (Local is the default; Global needs no country).
1. In Components click Add, pick up to six components for the row, then the tick to keep it. Repeat row by row in display order.
1. Check the Preview Name Format line, then Submit. Cancel leaves nothing behind.

> **Consultant note.** Every format must include at least one component that is never blank, normally Last Name (the only component every name style requires), or some people end up with an empty name. Name Information 1 to 30 are the extra name fields a country style adds; in Saudi Arabia they hold the father's and grandfather's names (A2), so a Saudi local format would reference those segments.

| Field | Value | Note |
| --- | --- | --- |
| Example | AIX keeps Oracle's global formats so names look the same in both countries. For Saudi Arabia a local Display name could be First Name, Space, Father's Name (Name Information), Space, Family Name, which matches how Saudi colleagues expect to see a name. On the pod this was opened and cancelled, not submitted. | GOOD TO KNOW |

- Existing names don't change. After changing a format, run Apply Name Formats so existing people get the new format.

## H2. Person Name Styles

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Person Name Styles (functional area: Workforce Information)

The Person Name Styles page lists one style per country. Only one style can exist per country; a country without one uses the universal style. Local Name Required shows whether people in that country must also have a name in the local script.

Open a country to see its components. This is the Saudi Arabia style delivered with the Saudi localization, which is why the hire flow for a Saudi legal employer asks for father's and grandfather's names.

Display Sequence

The order the fields appear on person pages (10, 20, 30...)

Name Component

The database field: TITLE, FIRST_NAME, NAM_INFORMATION1 to 30, LAST_NAME, MILITARY_RANK

Display Name

The label users see, for example Father's Name for NAM_INFORMATION1

Required

Whether the field must be filled. Last Name is required in every style

Mark as Active

Untick to hide a component without deleting it

Name Component Lookup

Optional lookup type that turns the field into a list of values

Delete

Only for components you added; delivered ones can be deactivated but not deleted

- Name Information 1 to 30 are spare name fields. Any of them can be given a label and used for a name part the country needs; in the Saudi style Name Information 1 and 2 are Father's Name and Grandfather's Name.
- Local Name Required makes the local-script name mandatory when hiring into that country. The local name is the one used on government papers, so for Saudi and Egyptian legal employers it is usually the Arabic name.
- The style follows the country of the legal employer, which is the same country as its legislative data group.
- Predefined styles can be extended: add components, make optional ones required, change the order and attach a lookup.
- A predefined component can be made inactive unless it is required, but required components can't be made optional.
- A person's contacts use the same name style as the person.
- Duplicate copies an existing style as the starting point for a country that has none.

**Class vs Oracle:** The class notes say first and last names are mandatory. In Oracle only Last Name is mandatory in every style; First Name is required in many styles, including Saudi Arabia (its Required box is ticked and greyed out on the pod), but not in all of them.

> **Consultant note.** The name style comes from the legal employer's country, not the person's nationality. An Egyptian national hired by AIX's Saudi legal employer gets the Saudi style. Agree with the client which local fields are required before data migration, because a newly required field fails every HDL row that leaves it blank.

### How styles and formats work together

|  | Name style | Name format |
| --- | --- | --- |
| Decides | Which name fields exist, their order on the page and which are required | How the stored fields are joined into one name for display |
| One per | Country | Format type, country and scope |
| Seen where | Person pages and the hire flow (data entry) | Page headers, lists, search results, reports |
| Saudi example | Title, First Name, Father's Name, Grandfather's Name, Family Name, Military Rank | Full name: Prefix Last Name, First Name (global default) |

**Good to know**

- Spare fields. Use Name Information 15 to 30 for your own name parts; 1 to 14 are reserved for Oracle's localizations.
- No country style. A country without its own style uses the universal style.

## H3. Seniority Dates

A seniority date is the date Oracle counts a person's length of service from. The lecture's two are the ones every client asks for: service with the legal employer and service with the enterprise (the whole group). Others can measure time in a job, grade, grade step, position, department, location, business unit or union. Seniority drives end-of-service benefits, leave entitlements that grow with service, long-service awards and reports.

### Seniority date rules

**Navigation:** My Client Groups → Seniority Date Rules (quick action), or Setup and Maintenance → Tasks → Search: Configure Seniority Dates (functional area: Workforce Structures)

The task opens Seniority Date Rules, one row per rule. The pod already has Oracle's rules active, including the two the lecture needs.

| Rule on the pod | Attribute | Level | Cumulative | Answers |
| --- | --- | --- | --- | --- |
| Enterprise Seniority Date - Person Level | Enterprise | Person | Yes | How long has this person worked for the group, across all employers? |
| Legal Employer Seniority Date - Work Relationship Level | Legal Employer | Work Relationship | Yes | How long in the current work relationship with this legal employer (Work Relationship level only sees that relationship) |
| Legal Employer Seniority Date - Person Level | Legal Employer | Work Relationship | No | How long in the current spell only. Named Person Level, but the pod shows Work Relationship level |

### The fields on a rule

Active

Yes generates seniority dates automatically whenever employment data changes. No stops it. A rule that has been used can only be switched off, never edited or deleted

Seniority Rule Name

Picked from the ORA_PER_SENIORITY_ITEMS lookup. To name a new rule, add a lookup code there first

Attribute

What is measured: Assignment Category, Bargaining Unit, Business Unit, Collective Agreement, Country, Department, Enterprise, Grade, Grade Step, Job, Legal Employer, Location, Position or Union ID

Level

The scope of the calculation. Person: all work relationships and assignments. Work Relationship: all assignments in one work relationship. Assignment: that assignment only

Cumulative

No (default) restarts the count after a break. Yes adds earlier periods: one year in a previous work relationship plus one year now gives two years

Allow Edit

Whether HR can override the date on the person's Seniority Dates page. No locks it

Display in Guided Flows

Yes shows the date, view-only, inside guided flows such as hire and rehire

Seniority Filters

Limit the rule to Worker Type (Employee by default), Country, Legal Employer, Union, Collective Agreement or Union Member

Two more options can be shown from the table's View menu: an Adjustment Formula (fast formula type Employment Seniority Date Adjustment, for example to deduct unpaid absence) and Override Seniority Basis, which forces the calculation in days or hours.

### Adding a rule

1. If the rule needs a new name, add it as a lookup code to ORA_PER_SENIORITY_ITEMS (Manage Common Lookups) first.
1. On Seniority Date Rules click Add Seniority Rule.
1. Pick the Seniority Rule Name, Attribute and Level, then set Cumulative, Allow Edit and Display in Guided Flows.
1. Narrow it with Seniority Filters if it should only apply to some workers, for example the Saudi legal employer.
1. Save, then run the Calculate Seniority Dates process (Scheduled Processes) so existing workers get dates.

| Field | Value | Note |
| --- | --- | --- |
| Example | AIX's Saudi end-of-service calculation needs service with the Saudi legal employer, including earlier spells after a rehire. A Work Relationship level rule only sees the current work relationship, and a rehire creates a new one, so earlier spells would be missed. The rule for this is Attribute Legal Employer, Level Person, Cumulative Yes, filtered to Country Saudi Arabia; test it with a rehire before go-live. The drawer was opened and cancelled on the pod. | After the rules are set |

- Calculate Seniority Dates creates and refreshes the dates. Run it after go-live data loads and schedule it to run regularly.
- The dates show on the person's work relationship and on the Seniority Dates page (Quick Actions), where HR can adjust them if Allow Edit is Yes.
- Once a rule has produced dates for anyone, its configuration is locked. Changing it means removing the transaction data with the Seniority Dates V3 - Remove Seniority Dates Transaction Data process, changing the rule and recalculating.
- Seniority dates can also be loaded with HCM Data Loader during migration, after Calculate Seniority Dates has created the default records.

> **Consultant note.** Decide cumulative or not with the client's legal or payroll team before any data is loaded, because the rule can't be changed once dates exist. The usual answer: enterprise seniority cumulative, legal employer seniority cumulative only if local law counts earlier service with the same employer.

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The lecture asks for the seniority date to be displayed in the work relationship and on Seniority Dates. On the rule, that is Display in Guided Flows (for hire and rehire) plus Allow Edit (for HR to correct it on the Seniority Dates page). C7's setting Default Enterprise Seniority Date = Y defaults the enterprise date from the hire date. | GOOD TO KNOW |

- Future hires. Calculate Seniority Dates skips work relationships that start in the future; run it again after the start date.
- Schedule. Oracle suggests a daily run.

## H4. Hire an Employee

**Navigation:** My Client Groups → Hire an Employee

A hire creates, at once, the person (name, national ID, personal details), the work relationship with a legal employer, the employment terms where used, and the assignment that holds the job, position, department, grade and location. The Redwood flow is a single guided page; the sections chosen at the start decide which steps it shows.

### When and why

1 Hire date

The effective start date of every record the hire creates. Structures must exist on this date (the 1951 dates in D8)

2 Action

Hire. Actions and reasons are their own setup task, not a lookup

3 Reason

Why the hire happened, for reports, for example Hire to fill vacant position or Mergers and Acquisitions

4 Legal Employer

Decides the country rules and legislative data group, and the worker number method if worker numbers are used. The person number comes from the enterprise setting. Changing it clears the reason, so pick the legal employer first

### Personal details

The name fields follow the legal employer's country: a Saudi legal employer shows father's name and grandfather's name, because the name format and style come from the legislation, with the global name language set in C3. The person number is generated automatically because the enterprise uses automatic numbering (C3). The duplicate check (C3) runs on these fields before the flow moves on.

### Position and assignment

When the enterprise uses positions, the position list shows positions from the business unit chosen for the hire (D7, E6).

If the position is already full, the flow warns that it doesn't have enough vacant FTE. Whether that is a warning or a hard stop depends on the incumbent validation set on the position (E6).

Business unit, position

**D7, e6**

Job, department, location, grade

Synchronized from the position (C6, E6)

Assignment status

The default user status for HR status Active (E10)

Person type

The default user person type under Employee (E10)

Working hours, FTE

The position and the legal employer's working hours

Probation period

The position or job, if set

Custom fields

The assignment DFF (E9)

The last step is Review, then Submit. Submit starts the approval rule for hires if one is configured, and on approval Oracle creates the person, work relationship and assignment, and the user account if user creation on hire is switched on (C5). The roles the new worker gets come from the role mappings (G7).

> **Consultant note.** After the hire, Person Management shows the new worker with one work relationship and one row of history (C1). Each later change (promotion, transfer, termination) is another action that adds a dated row; correct the hire only for genuine mistakes.

**Good to know**

- Rehire is different. A rehire adds a new work relationship to the existing person instead of creating a new person (H5).
- Work email. Enter the work email during the hire; it can't be added later by editing the worker.

## H5. Terminate, Reverse a Termination and Rehire

Lecture 7 covers the end of employment and what can follow it: a termination, a reversal when the termination was a mistake, and a rehire when someone who left comes back. All three start from the same quick action on the Redwood pages. The walkthrough below was done on the pod for worker 642 and cancelled at the last step; nothing was submitted.

**Navigation:** My Client Groups → Quick Actions → Show More → Employment → Terminate Employment

Oracle has two versions. Termination (version 2) and Terminate Employment (version 3, the Redwood flow) both sit on My Client Groups for HR and on My Team for line managers. The pod uses version 3.

### Terminate a worker

Termination Notification Date

The day one side told the other, such as the date of a resignation letter

Termination Date

The worker's last day of employment. It defaults to the notification date plus the assignment's notice period and can be overridden

**What are you terminating?**

The work relationship. Terminating it ends every assignment in it; to end one assignment out of several, end that assignment instead

Termination Action

Death, Involuntary Termination, Reduction in Force, Redundancy, Resignation, Retirement, Termination and so on. These are the termination actions configured in D12

Termination Type

Voluntary or Involuntary, set by the action. Oracle shows the employee their termination details only when it is voluntary

Termination Reason

The action reasons associated with the action in D12, such as Better Opportunity for Resignation

Revoke User Access

When the user account loses its access: after termination (default) or immediately

Recommended for Rehire

Yes or No, with who authorized it. Recruiters and the rehire flow see it later

Assignment Status Post Termination

The inactive status the assignments take, here Inactive - Payroll Eligible so final pay can still run (E10)

Last Working Day

Can differ from the termination date, for example when garden leave is paid to the end of the notice period

On Submit, the work relationship and its assignments become inactive from the day after the termination date, the enterprise and legal employer service periods end, and the person becomes an ex-worker of that legal employer. Access and roles are removed after the termination date, and if Oracle Payroll is used the payroll administrator is notified to close payroll.

> **Consultant note.** Line managers can terminate their own team from My Team, but after the termination date they can no longer find the person. Corrections and reversals of past terminations are therefore an HR job. If a person has several work relationships and all are ending, terminate the primary one last.

### Correct or reverse a termination

Search for the worker in Terminate Employment (with Include Terminated Work Relationships switched on) and open them; the View Termination page shows the termination with Edit and Reverse.

1. Correct. On View Termination, click Edit on the section to change, then Submit on the Correct Termination page. Moving the termination date earlier resets the termination info to defaults and deletes future-dated assignment changes.
1. Reverse. On View Termination, click Reverse, select the action Reverse Termination, pick the reason and Submit.

| Reversing a termination |  |
| --- | --- |
| Restored | Work relationships and assignments go back to their previous statuses, and a work relationship that stopped being primary becomes primary again. Roles removed at termination are given back and a disabled user account is re-enabled |
| Not restored | The line manager link (run Refresh Manager Hierarchy) and changes made after the termination, such as a move to a new department. Roles given automatically at termination, such as Beneficiary, are removed |
| Blocked | When the same legal employer has already rehired the person, because two employee work relationships with one legal employer would overlap |
| Line managers | Can correct or reverse only future-dated terminations, and only with the privilege |

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | Reverse and rehire are not the same. Reverse is for a termination that should never have happened: the old work relationship comes back as if nothing happened and seniority continues. Rehire is for someone who really left and returns: a new work relationship starts, and whether earlier service counts depends on the cumulative seniority rules (H3). | Rehire a former worker |

There is no separate rehire task. A rehire uses Hire an Employee (H4): the person record already exists, so the flow adds a new work relationship and assignment to it instead of creating a new person.

1. My Client Groups > Hire an Employee. Choose the hire date, action Hire, a reason and the legal employer.
1. Enter the last name, first name and national identifier, then Next.
1. Oracle searches for matching people (former workers, contacts and contingent workers). Select the existing person from Matching Person Records and Continue; the flow won't create a duplicate.
1. Check the addresses and contact details carried over from the person record.
1. Complete the employment and assignment information as in H4, add salary and roles, review and Submit.

**Notes**

- The person number stays the same because the person record is reused. A worker number, if used, may be new when worker numbers are generated per legal employer (C3, D4).
- Check Recommended for Rehire on the old termination before rehiring.
- Legal employer seniority after a rehire counts earlier spells only with a cumulative, person-level rule (H3).

**Good to know**

- One assignment only. To end one assignment out of several, end that assignment; Terminate Employment ends the whole work relationship.
- Reverse vs rehire. Use Reverse only for a mistake. If the person really left and came back, rehire them.

## H6. Mass Updates

A mass update applies the same assignment change to many workers in one transaction, on one effective date: moving a whole department after a reorganization, changing everyone's location when an office moves, or giving a group a new manager. It is the lecture's item 13. The walkthrough below was done on the pod for two workers and cancelled at the Review step; nothing was saved or submitted.

**Navigation:** My Client Groups → Mass Updates

The page offers two tasks. Create Mass Assignment Change starts a new mass update; Manage Mass Updates lists existing ones with their status and how many rows succeeded, gave warnings or failed. Create Mass Assignment Change is a five-step train: Basic Details, Population, Changes, Verification and Review.

### Step 1: Basic details

Name, Description

Identify the mass update on Manage Mass Updates. Use a clear name, such as the reorganization it belongs to (the pod test used a throwaway name)

Effective Date

The date every change takes effect, for every worker in the population

Action, Action Reason

The employment action recorded on each worker's new assignment row, the same actions and reasons configured in D12

Assignments with Future Changes

Show warnings and include assignments (default), or show errors and exclude them. Included workers whose records already change after the mass update date must be fixed by hand afterwards

### Step 2: Population

Click Select and Add, search, select the workers (Ctrl-click for several) and OK. Searching by department, job or location selects a whole group at once, which is how a reorganization is normally done.

### Step 3: Changes

Fill in only the fields that change; blank fields keep each worker's current value. In the example, Location is set to Riyadh. Business unit, worker category, assignment category, working at home and manager type are on the same page.

### Step 4: Verification

Next runs a validation for every row (a Processing window shows while it runs) and opens the Verification page. Each row shows a status icon, an Include box and the proposed values, which can still be edited per worker here.

The pod shows the two warnings worth knowing. Location is ignored because it is synchronized from the position (PER-1531855): with position synchronization on (C6), change the position, not the assignment. And the current and proposed values are the same (PER-1531626): untick Include for rows that don't need processing.

### Step 5: Review and submit

Review shows the current and proposed values side by side. Submit sends the changes for processing; each worker gets a new assignment row on the effective date with the action and reason from step 1. Progress, successes, warnings and failures are then followed on Manage Mass Updates.

| Status | Meaning |
| --- | --- |
| Initiated | Set when the mass update is created |
| Awaiting user verification | The changes are waiting to be verified |
| Awaiting user verification - exported | The rows were exported to a spreadsheet |
| Awaiting user verification - imported | The spreadsheet was edited and checked back in |
| Completed | The mass update has finished |

> **Consultant note.** Moving to the Verification page saves the mass update automatically, and the current changes overwrite any earlier saved version, even if you cancel afterwards. On a shared or production environment, decide the population and values before reaching Verification. If a future change has the same date as the mass update, the earlier changes are kept and the mass update is applied last. Moving many workers to another legal employer is a different task, Mass Legal Employer Change.

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | In class the Mass Updates menu was empty until it was enabled. The Redwood Mass Assignment Change page is switched on with profile options and is on by default from 27A (G7). On this pod the classic page shown here is used. | H7. Everyday Changes and the Setup Behind Them |

Promotions, transfers, terminations, rehires and personal-detail changes are user-guide transactions, but each one leans on setup a consultant owns. Most start from the person's record: Person Management, search the worker, then the action button at the end of the worker's row > Personal and Employment.

### Date-effective history and multiple changes per day

Person and employment records are date-effective: every change is a new dated row, and the old row is kept. In class the example was a hire on 20/9, a transfer on 1/10 and a manager change on 15/10: three rows, each valid from its own date, and the record can be viewed as it was on any date.

- Every change is made through an action: Edit, then pick the action (for example Assignment Change), the reason, then Review and Submit. The action is what history and reports show as the reason for the row.
- Update adds a new dated row and keeps history. Correct overwrites the row on screen. Use Correct only for mistakes.
- MCPD, multiple changes per day: assignments accept several updates on the same effective date. Each gets its own row with an effective sequence number, shown as 1 of 2, 2 of 2 (or 3 of 3), and the highest number is the one in force. Most other date-effective objects keep one row per day with the latest values. A correction overwrites the row and never adds a sequence.
- If a later-dated row already exists, Oracle warns that a future-dated record exists before letting you change an earlier date, because the change may need to flow into the later rows.
- To change a hire date, edit the work relationship, not the assignment: the hire date belongs to the work relationship.

> **Consultant note.** Back-dated changes are where date-effective data goes wrong on real projects. Before go-live, agree who may make retroactive changes and how far back, and test a back-dated change with a future-dated row already in place.

### Person details: lookups, formats and translations

| On the person record | Comes from | Configured in |
| --- | --- | --- |
| Marital status, title and similar lists | Lookups | Manage Common Lookups / Manage Person Lookups for each country (E2) |
| Citizenship and nationality | The person's citizenship record, with status (Active) and from-when dates | Data entered per person; the lists are lookups |
| Visas and permits, contacts | Person records, lists from lookups | Lookups |
| Address | The country's address style and geography | Address formats and geographies (B10 and B11) |
| Name fields | The name style | H2 |
| National identifier | The country's national ID types and the duplicate check | Main guide, C3 (person creation duplicate check) |
| Phone, email | Lookup types for phone and email types | Lookups |

- Translations. Lookup meanings can be translated, so an Arabic-language user sees Arabic values. On the lookup page, use the translation option to enter the Arabic meaning for each value.
- Login language. Users pick their language in their own preferences; the translated meanings appear in that language. Plan the Arabic translations with the client before UAT.

> **Consultant note.** Changing a delivered lookup value is safe for the meaning (what users see) but not for the code (what is stored). Add new codes rather than renaming old ones, and end-date values that are no longer used.

### Employment information

Legal employer hire date

The start of service with that legal employer

Enterprise hire date

The start of service in the group as a whole; both feed seniority (H3)

Grade, job, position

Synchronized from the position when position synchronization is on (C6)

Manager

Inherited from the parent position in the HCM position hierarchy, when synchronization uses it (C6, E6)

Salary and compensation

Validated against the grade and its grade rate (E1, E3)

Contract

Employment terms or contract details, where the employment model uses them

### Global transfer

A global transfer moves a worker to a different legal employer, for example from AIX Egypt to a Saudi legal employer. It creates a new work relationship in the destination legal employer and ends the old one.

- A permanent global transfer ends the source work relationship and gives all its assignments an inactive HR status; the new assignment in the destination legal employer is active. Payroll details are copied only when both legal employers share a legislative data group; Egypt to Saudi Arabia means a new payroll relationship. Nonrecurring element entries, contracts and performance documents are never copied.
- Copied data: by default the new assignment takes all the source assignment and work relationship data, which you then change for the destination. In class the rule was to keep the copied data only if the destination company uses the same structures (departments, grades, jobs, positions); otherwise the assignment is set up again in the employment step. Shared structures (Common Set) mean less to re-key.
- A Global Temporary Assignment is the alternative for a temporary move: it suspends the source assignment and keeps the source work relationship.
- A new worker number may be generated, depending on the legal employer's worker number setting. AIX uses legal employer sequences (C9), so a transfer between its legal employers produces a new worker number; the person number stays the same.
- A future-dated record on the worker brings up a warning first (above).

> **Consultant note.** Global transfers are where enterprise-level choices show up. Shared grades and jobs (Common Set) make copying the assignment possible; separate structures per country mean every transfer is re-keyed. Settle this when the reference data sets are designed, not when the first transfer fails.

**Good to know**

- Local or global. The Local and Global Transfer flow decides from your changes whether it is a local or a global transfer.
- Second employer. Create Work Relationship adds a job with another legal employer while keeping the current one.

## H8. Loading Data: HDL and Spreadsheet Data Loader

On a project nobody hires the existing workforce one by one. During go-live preparation (Introduction, stage 10), workers, their assignments and much of the setup are loaded from files using Oracle's standard templates.

|  | HCM Data Loader (HDL) | HCM Spreadsheet Data Loader (SDL) |
| --- | --- | --- |
| Format | Pipe-delimited .dat files, one per business object (Worker.dat, Job.dat), zipped | Excel spreadsheet templates downloaded from the application |
| Who uses it | Consultants and technical teams; the usual tool for migration | Functional users loading or updating smaller sets |
| Scale | Large volumes, all business objects, history | Smaller volumes, one object per template |
| Where | My Client Groups > Data Exchange > Import and Load Data | My Client Groups > Data Exchange > Run Spreadsheet Data Loader |

- Load order follows the build order: structures (locations, departments, grades, jobs, positions) before workers, and workers before salaries, absences and payroll data.
- Codes matter. Files refer to objects by their codes and source keys, not their names. This is why every object built in this guide has a stable code (the NVAIX_ codes, the assignment status code in E10).
- MERGE creates a record or updates it if it exists; each component in a file has its own METADATA line listing its attributes, placed before that component's data lines; a Worker.dat file holds several (Worker, PersonName, WorkRelationship, Assignment and so on).
- Each load is checked in Import and Load Data: errors are listed per line, fixed in the file and loaded again.

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The course covers HDL in its own lab (the HDL loading page in the course hub). Payroll and Absence data are loaded later in the course. | GOOD TO KNOW |

- Load in order. Load and check one object at a time, in the order of this guide.
- Mappings first. Create role mappings before loading workers (C8).

## H9. Findings and Interview Questions

- All the Lecture 7 setup pages open as Redwood pages on dev44 from the classic Setup and Maintenance task list.
- Name formats: Oracle's global and local defaults plus country overrides (France, Switzerland). Name styles: one per country; Saudi Arabia carries Father's Name, Grandfather's Name and Military Rank.
- Seniority: Oracle's V3 rules are active, including enterprise (person level, cumulative) and legal employer (work relationship level, cumulative and noncumulative).
- In class the Mass Updates page was empty until it was switched on; see G7, which copy option to use, for why that matters for custom roles.
- Nothing was submitted or saved; every create and edit page was cancelled.

| Question | Short answer |
| --- | --- |
| Name style or name format: which decides which fields a person has? | The style, per country. The format only arranges stored fields for display |
| What are the four main format types? | Display name, list name, order name, full name |
| Global vs local name format? | Global is one format for everyone; local is per legislation. The HR: Local or Global Name Format profile option picks which a user sees |
| Which name component is required in every style? | Last Name |
| Where do Saudi father's and grandfather's names live? | Name Information segments in the Saudi name style |
| System vs user person type? | System types are Oracle's fixed categories; user types are your own labels under them |
| What two statuses sit under an assignment status? | HR status (Active, Suspended, Inactive) and pay status |
| What does Cumulative do on a seniority rule? | Adds earlier periods of service instead of restarting after a break |
| Person vs work relationship level seniority? | Person counts across all employers; work relationship counts within one legal employer |
| Can you change a seniority rule after go-live? | Not once dates exist; you can only deactivate it, or remove the data, change and recalculate |
| Which process populates seniority dates? | Calculate Seniority Dates |
| What is MCPD? | Multiple changes per day: several changes on one effective date, each its own row (1 of 2, 2 of 2) |
| Where do you change a hire date? | On the work relationship, not the assignment |
| What is copied on a global transfer? | By default all assignment and work relationship data; payroll details only within the same legislative data group |
| Why does a global transfer give a new worker number? | Worker numbers can be generated per legal employer; the person number never changes |
| Legal employer hire date vs enterprise hire date? | Start with that legal employer vs start with the group as a whole |
