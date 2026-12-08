---
id: gh-e-grades-jobs-positions
num: 6
domain: hcm
series: Global HR Implementation Guide
title: Part E: Grades, Jobs and Positions
subtitle: Grade rates and ladders, jobs, positions, flexfields, person types and assignment statuses
hue: 186
minutes: 54
updated: 2026-12-08
source: Global HR Implementation Guide, Draft 15 (Word, with screenshots)
related: workforce, extend
---
Lecture 4 builds the pay and job structure that assignments point to: grades, grade ladders, grade rates, job families, jobs and positions, then the profile options, position tree and flexfields around them. Everything was built in AIX Saudi Arabia SET, with rates in SAR on the SA Legislative Data Group. Egypt grades and jobs (Egypt set, EGP) follow the same steps.

| Order | Object | Belongs to | Why this order |
| --- | --- | --- | --- |
| 1 | Grades | Reference data set | Ladders, rates, jobs and positions all pick grades |
| 2 | Rate type lookup | Global lookup | A grade rate needs its rate type to exist |
| 3 | Grade rates | Legislative data group | Hold the money for each grade |
| 4 | Grade ladders | Reference data set | Order grades for progression; carry step rates |
| 5 | Job families and jobs | Family: global; job: set | Jobs take valid grades or a ladder |
| 6 | Positions | Business unit | Need job, department and BU |
| 7 | Position tree, flexfields | Global | Built on top of positions |

**Navigation:** My Client Groups → Workforce Structures (the app lists every structure task), or Setup and Maintenance → Workforce Structures functional area of the Workforce Deployment offering

## E1. Manage Grades

**Purpose.** A grade is a pay level. Without steps, a grade is one band (G1, G2, G3). With steps, each grade has fixed points inside it (G1 A, B, C) that a worker moves through, usually once a year. The ceiling step is the highest step reached by automatic progression; beyond it HR moves the worker by hand. It is usually the last step but can be set lower, and every grade with steps needs one.

1. Open Grades and click Add Grade.
1. Keep the effective start date at 1/1/1951.
1. Pick the Grade Set. It defaults to Common Set; change it to AIX Saudi Arabia SET.
1. Enter the Name and Code.
1. For a grade with steps, click Add under Grade steps for each step (number and name). Oracle marks the last step as the ceiling; Set as Ceiling Step changes it.
1. Click Submit.

| Grades | Codes | Steps |
| --- | --- | --- |
| AIX Grade 1 to 5 | NVAIX_G1 to NVAIX_G5 | None |
| AIX Step Grade 1 to 3 | NVAIX_GS1 to NVAIX_GS3 | 1 A, 2 B, 3 C (C is the ceiling) |

- Steps or no steps, not both. A customer normally uses one model across the enterprise. Grades with steps are common in the public sector, where pay moves by fixed annual steps; private companies mostly use grades without steps and pay ranges.
- Career level is the same idea. Many clients call grades career levels (CL1, CL2). The name is a label; the object is still a grade.
- Don't name grades after jobs. A grade called Manager confuses people the day a manager is paid on a different grade. Use neutral names (G1, Band 3, CL7) and let the job carry the title.
- Grades sit in a reference data set. Use Common Set when the levels mean the same thing in every country, and a country set when they don't.

**Good to know**

- Valid grades. Valid grades on a job or position limit the grades an assignment can take (E5, E6).
- Ladder types. A grade ladder holds grades with steps or grades without steps, not both.

## E2. Common Lookups and Rate Types

Lookups in general. A lookup is the list of values behind a standard Oracle field: titles, marital status, rate types, job functions and so on. A useful rule from class: every standard field that drops down a list either has a lookup behind it or has its own setup task (action reasons, person types and assignment statuses have their own tasks). Custom fields added through flexfields use value sets instead (E9).

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Common Lookups (search by lookup type, or pick the module and browse)

Each lookup has a configuration level that decides how far it can be changed. Check it before promising a client a new value. A new code is only visible from its start date, so give it a start date on or before the dates of the records that will use it.

### Rate types (GRADE_PAY_RATE_TYPE)

**Purpose.** Every grade rate has a rate type: Salary, Bonus, Overtime, an allowance. The types are lookup codes in GRADE_PAY_RATE_TYPE. Only the Salary type can be used for salary ranges and ladder progression; the others hold values such as allowances.

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Common Lookups → Lookup Type GRADE_PAY_RATE_TYPE

1 User

Add, update and delete codes

2 Extensible

Add codes and update your own; Oracle's codes can't be deleted

3 System

No new codes (Oracle still lets you change meanings)

1. Search for GRADE_PAY_RATE_TYPE and select it.
1. Under Lookup Codes click + and enter Lookup Code NVAIX_MOBILE_ALLOWANCE, Start Date 1/1/51 and Meaning AIX Mobile Allowance.
1. Click Save and Close.

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The lecture lists Lookup and List of Values as two ideas: a lookup is a list Oracle ships, a list of values can also be built from scratch (a value set). The rate type list is a lookup. | GOOD TO KNOW |

- Sign out. Users must sign out and in again before new lookup values show.
- Codes. Use codes without spaces, with underscores; the code is what is stored and loaded.
- Don't delete. End-date or disable a value instead of deleting it.

## E3. Manage Grade Rates

**Purpose.** A grade rate puts money on grades. A range rate (minimum, midpoint, maximum) defines the salary band; a value rate gives one amount per grade, for allowances. Rate type, currency, frequency, annualization factor and legislative data group are set on the grade rate, and the LDG can't be changed later.

1. Open Grade Rates and click Add Grade Rate.
1. Pick the Legislative Data Group (SA Legislative Data Group), enter the Name and pick the Rate Type.
1. Set Frequency to Monthly and Annualization Factor to 12. The factor doesn't change on its own when you change the frequency.
1. Under Grade rate values click Add, pick a grade and enter Minimum and Maximum (Oracle calculates the midpoint) or a Value. Confirm each row.
1. Click Submit.

| Rate | Type | Values (SAR per month) |
| --- | --- | --- |
| AIX Salary Range | Salary, range | G1 6,000-9,000; G2 9,001-14,000; G3 14,001-20,000; G4 20,001-28,000; G5 28,001-40,000 |
| AIX Mobile Allowance | AIX Mobile Allowance, value | G1 100, G2 200, G3 300, G4 400, G5 500 |

> **Consultant note.** Before entering salary ranges, ask the customer which salary layer contracts and annual increases are based on: basic, gross or net. The grade rate ranges are entered on that layer, and the salary basis (My Client Groups > Compensation > Salary Basis) links the payroll element to the grade rate so Oracle can check the salary is inside the range and show the compa-ratio. A contract written on net pay is handled by gross-up in payroll, not by the grade rate. Allowances such as mobile or transport stay as separate value rates.

**Good to know**

- Warn or error. Whether a salary outside the grade rate is blocked is set on the salary basis: Warn or Error.
- Compa-ratio. Compa-ratio shows only when the worker's grade is in the grade rate linked to their salary basis.

## E4. Manage Grade Ladders

**Purpose.** A grade ladder puts grades in order so Oracle knows what comes next (G1 > G2 > G3, or G1.A > G1.B > G1.C > G2.A). A ladder holds grades of one kind only: all with steps or all without. Progression ladders also drive the Grade Step Progression process.

1 Grade Ladder for Grades with Steps

Steps with fixed step rates, no automatic progression

2 Progression Grade Ladder for Grades with Steps

Same, plus automatic step progression

3 Progression Grade Ladder for Grades Without Steps

The only Redwood option for a ladder of grades without steps

### Ladder with steps

1. Add > Grade Ladder for Grades with Steps. Enter the Name and Grade Set.
1. Under Rates click Add: name AIX Step Salary, SA LDG, Salary, Monthly, 12, Saudi Riyal. Confirm the row.
1. Under Grades click Add for each grade (placement: At the end).
1. Click 3 Steps on each grade and enter the value per step. Apply and Next moves to the next grade.
1. Submit.

### Ladder without steps

The progression ladder needs progression rules on top of name, grade set and LDG. AIX uses: Progression Increment Next grade in grade ladder, Progression Date Code Start of next month, Confirmation Type Manual, Assignment Action Automated Grade Step Progression. A rate must be added before the Grades Add button becomes active.

### Progression rules and the Run Grade Step Progression process

A progression ladder does two jobs at once: it orders the grades (the career path) and, through its progression rate, carries the pay range for each grade. Oracle's basic process is three steps: create the progression grade ladder, create progression rules (My Client Groups > Compensation > Progression Rules, built on eligibility profiles and placed at ladder, grade or step level), then schedule the Run Grade Step Progression process to run according to policy.

1 Progression Increment

For grades without steps: move to the next grade in the ladder, or evaluate all grades. For grades with steps: how many steps, and whether to stop at the ceiling step

2 Progression Date Code

The start date of the updated assignment: Process run date, On eligibility, Start of next month, Start of next pay period, Start of current pay period, or Use formula. Start of next month is the usual choice

3 Progression Confirmation Type

Automatic applies the changes when the process runs; Manual stages them for HR to accept or reject on Review Proposed Progressions and Salary Updates

4 Assignment Action

The action stamped on the employment history, normally Automated Grade Step Progression

1. Basic details: ladder type, name, grade set, legislative data group and the four fields above. Submit the header.
1. Rates: Add the salary rate (frequency, annualization factor, currency) and set it as the progression rate. The Grades Add button only becomes active after this.
1. Grades: add the grades lowest to highest, with the minimum and maximum for each.
1. Run: My Client Groups > Compensation > Run Grade Step Progression (or Scheduled Processes). Enter the effective date, the ladder, and any filters such as business unit or person, then Submit.

Who progresses. The process looks at every assignment on the ladder. A worker is eligible when they are below the top grade, the next grade is valid for their job or position, and they pass any eligibility profiles on the ladder or grade (time in grade, performance rating and so on). With no eligibility profile attached, everyone with room to move is eligible.

> **Consultant note.** Grade step progression always updates the grade or step, and updates salary only when the ladder's Include Salary Updates is Yes (default No). It never changes the job or position. A job with only one valid grade means the worker can't progress while staying in that job: HR has to Promote them into the next job, which brings the next valid grade with it.

## E5. Job Families and Jobs

**Purpose.** A job is a generic role (HR Specialist), not a seat. Its valid grades, or a grade ladder, limit which grades an assignment on that job can take. A job family groups jobs for reporting and talent; it isn't set-enabled.

1. Job Families > Add Job Family: Name AIX Engineering (the code fills in from the name). Repeat for AIX Corporate Functions.
1. Jobs > Add Job: Job Set AIX Saudi Arabia SET, Name, Job Family. The code is generated on save.
1. Under Grades pick a Grade Ladder, or add Valid grades one by one.
1. Submit.

| Job | Code | Family | Valid grades |
| --- | --- | --- | --- |
| AIX Software Engineer | 6018 | AIX Engineering | AIX Grade Ladder |
| AIX HR Specialist | 6019 | AIX Corporate Functions | AIX Step Grade Ladder |

1 Job Function

A lookup that groups jobs by function for reporting

2 Progression Job

The usual next job on the career path (Analyst to Senior Analyst). Used for career development, succession and as the suggestion on manual promotions, not by grade step progression. It can only point to a job that already exists, in the same set or Common Set, so create jobs from the top down or link them in a second pass

3 Valid Grades

The grades an assignment on this job may take. A job's valid grades default onto its positions, and when an assignment has a position the position's valid grades win. In a position-based design keep them on the positions

4 Grade Ladder

Only when the job's set is used by one legislative data group. A ladder belongs to one LDG and carries that country's currency, so a job shared across countries leaves the ladder blank and the ladder is picked on the assignment instead

Translations. Job names can be translated so Arabic users see Arabic titles. From the job, open the translation option, enter the Arabic name (or start from Oracle's suggested translation) and save. Each language keeps its own name for the same job.

**Good to know**

- Codes. A job code must be unique within its set.
- Retiring a job. Jobs aren't deleted; make them inactive so history keeps them.

## E6. Manage Positions

**Purpose.** A position is one seat of a job in a business unit and department. It needs Job, Department and Business Unit, and its Hiring Status must be Approved before anyone can be hired into it. Parent Position builds the HCM position hierarchy (first enabled in Enterprise HCM Information), which position synchronization uses to default the manager.

1. Positions > Add Position.
1. Pick the Business Unit first; Department and Job appear after it.
1. Pick Department (the Location defaults from it) and Job.
1. Leave Hiring Status Approved, choose the Type, and set Head Count and FTE.
1. Under Grades add the valid grade; the Entry Grade defaults from it.
1. For a child position, pick the Parent Position. Submit.

1 Single incumbent

One person; headcount 1

2 Shared

Several people share the seat; headcount and FTE above 1

3 Pooled

A pool of identical seats, not tracked one by one

4 None

No headcount control

1 Approved

Open for hiring. Required before anyone can be assigned to it

2 Proposed

Recorded for planning (for example a coming hiring wave) but not yet open

3 Frozen

Existing holders stay, but no one new can be hired into it for now

- Head count and FTE. Head count is the number of people; FTE is the full-time equivalent. A shared position with head count 10 and FTE 8 allows part-timers. A pooled position sets FTE equal to head count automatically.
- Position incumbent validation. When switched on in Enterprise HCM Information, Oracle stops a position being selected when it has no vacant FTE or head count (head count 10 with 6 people leaves 4 seats). If overlap is allowed on the position it only warns. It is on by default for new customers.
- Position synchronization copies changes made on the position down to its holders through the Synchronize Person Assignments from Position process (run it after sync setup changes and HDL loads); a change made on the assignment does not go back up to the position.
- Positions can go through approval when they are created; on this pod they do.

| Position | Code | Type | Head count / FTE | Parent |
| --- | --- | --- | --- | --- |
| AIX HR Operations Lead | 3012 | Single incumbent | 1 / 1 | None (top) |
| AIX HR Specialist | Auto | Shared | 3 / 3 | HR Operations Lead |

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | Working hours default from the bottom up. The lecture lists Employee > Position > Job > Department > Legal Entity > Enterprise. Oracle has two chains: a position takes workday information from Job, Location, Department, then Enterprise; the assignment takes it from the position, or without positions from Department, Legal Employer, then Enterprise. The position here took 40 hours a week from the job. | GOOD TO KNOW |

- Deleting. A position can be deleted only if it has never had anyone in it; otherwise make it inactive.
- Sync. Position changes reach workers through Synchronize Person Assignments from Position, as seen in the hire (H4).

## E7. Grade Profile Options

Two profile options control grades on the assignment. They are site-level settings, so on the shared pod they are documented, not changed.

**1 per_default_grade_from_job_position**

Site level, default N. With N only the position's entry grade defaults, in Hire and Add Assignment. With Y a single valid grade on the position or job also defaults

**2 per_enforce_valid_grades**

Y: only the job or position valid grades can be picked on the assignment

Together they mean the grade arrives already filled in and can only be changed to another valid grade. That is why the valid grades and entry grades on jobs and positions have to be right.

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Administrator Profile Values

### Redwood page profile options

The same task, Manage Administrator Profile Values, also switches the Redwood versions of HCM pages on or off. The master switch is ORA_HCM_VBCS_PWA_ENABLED. Each page then has its own profile option, set at Site level with value Y. Some are delivered on, some off. Oracle's guidance is to turn the off ones on in a test environment first and check the impact before production. Examples from this lecture's objects (defaults as of the 26C and 26D readiness notes; to opt out of a default, set the profile value to No; Oracle keeps the current list in MOS Doc ID 2922407.1):

| Page | Delivered | Profile option |
| --- | --- | --- |
| Positions | Check MOS 2922407.1 | ORA_PER_POSITIONS_REDWOOD_ENABLED |
| Jobs | On from 26D | ORA_PER_JOBS_REDWOOD_ENABLED |
| Job Families | On | ORA_PER_JOB_FAMILIES_REDWOOD_ENABLED |
| Grades, Grade Rates | On from 26C | ORA_PER_GRADE_RATES_REDWOOD_ENABLED |
| Locations, Departments | On from 26D | ORA_PER_LOCATIONS_REDWOOD_ENABLED, ORA_PER_DEPARTMENTS_REDWOOD_ENABLED |
| Hire an Employee | On from 26D | ORA_PER_HIRE_AN_EMPLOYEE_REDWOOD_ENABLED |

> **Consultant note.** These are site-wide settings. On the shared pod, read them only; don't change them.

**Good to know**

- Position wins. When an assignment has a position, the position's valid grades are used, not the job's.

## E8. Manage Position Trees

A position tree is built exactly like the organization tree in D11: Create Tree on PER_POS_TREE_STRUCTURE, Create Tree Version, add the top position and its children, Audit, then Row and Column Flattening.

Oracle has two ways to show which position sits above which, and they are used for different things:

|  | HCM position hierarchy | Position tree |
| --- | --- | --- |
| Built from | Parent Position on each position | Manage Position Trees: tree, version, nodes |
| Versions, audit, flattening | No | Yes |
| Used for | Manager defaulting through position synchronization (the holder of the parent position becomes the line manager), and position-hierarchy approvals | Position security profiles when the enterprise's Position Hierarchy Configuration uses trees (Oracle recommends the HCM position hierarchy, which can also drive position security) and roll-up reporting |
| AIX | Built: HR Specialist under HR Operations Lead | Not built yet |

> **Consultant note.** Build the tree only when the security or reporting design needs position-based access or roll-ups. In an interview: the hierarchy comes from Parent Position and drives managers and approvals; the tree is versioned and drives security profiles and reporting.

**Good to know**

- Hierarchy preferred. Oracle recommends the HCM position hierarchy over position trees for new projects.

## E9. Descriptive Flexfields

**Purpose.** A descriptive flexfield (DFF) adds custom fields to a page without changing the product. Each field is a segment, and each segment is stored in a spare column of the base table (ATTRIBUTE1, ATTRIBUTE2 and so on). Global segments show on every record. Context segments show only when a context value is chosen, so one DFF can carry different fields for different groups. The class example: staff get one set of fields and outsourced workers get another, switched by a context drop-down.

The example below is the assignment DFF on the pod, Assignment Attributes (PER_ASG_DF). It already has global segments added by other trainees, plus a context segment called Employee Category with an Egypt context.

### 1. Opening a DFF from the page

On pages that support it you don't need to know the flexfield code. Open the page, then choose Settings and Actions > Highlight Flexfields. Oracle lists every flexfield on the page with an information icon and a tools icon. Each segment gets a pencil that opens that one segment for editing, and the + icons add a global segment or a context value directly from the page. Here it is on the assignment region of a worker in Person Management. Turn it off with Settings and Actions > Unhighlight Flexfields.

### 2. Manage Descriptive Flexfields

The same DFF is reached from Setup and Maintenance. Search by flexfield code or name. The results row shows the module (Employment) and, most importantly, the Deployment Status. A green check means the current definition is deployed and live on the pages. Any change you save is not visible to users until the flexfield is deployed again. If deployment fails, the Deployment Error Message icon holds the reason.

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Descriptive Flexfields → Flexfield Code PER_ASG_DF (or Manage Workforce Structures Descriptive Flexfields for positions, jobs and grades)

### 3. Edit Descriptive Flexfield

The edit page has three parts. The header shows the name, code, application (Global Human Resources) and module. Global Segments lists every global field in display order (Sequence), with the Table Column it is stored in and the Value Set that validates it. The table column is the important link: a column used by a global segment can't be reused by a context segment, so check what is free before planning new fields. Context Segment defines the drop-down that switches contexts; its prompt here is Employee Category. Manage Contexts opens the list of contexts (for example Egypt) and their own segments.

Inside a context you see the context-sensitive segments. In the Egypt context, Insurance Company and ID No. appear only when Employee Category is set to Egypt. ID No. uses a number column (ASS_ATTRIBUTE_NUMBER), because a numeric value set needs a number column, not a character one.

### 4. Create Segment

The + on Global Segments, or on a context, opens Create Segment. Work through it top to bottom:

1 Name, Code, API Name

The code and API name can't be changed after deployment. Use the AIX prefix in the name and NVAIX_ in the code.

2 Column Assignment

Data type (character, number, date) and the free Table Column of that type.

3 Validation

The value set that controls what can be entered. Create Value Set opens the value set page if it doesn't exist yet. Required makes the field mandatory.

4 Initial Default

An optional default value, either a constant or derived from a parameter.

5 Display Properties

Prompt the user sees, display type (list, text box, check box), size, read-only.

6 Business Intelligence

BI Enabled. See the note below.

### Value sets

A standard field gets its list from a lookup (E2) or its own task; a custom segment gets its list from a value set. Create it from the segment (Create Value Set) or beforehand in Manage Value Sets.

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Value Sets → Create (inside the HCM offering the same task is listed as Manage Value Sets for Global Human Resources; or Create Value Set on the segment)

Independent

A fixed list of values you type in: blood types A, B, AB, O. The usual choice

Dependent

Values that depend on an independent set chosen first: governorate, then its districts. Create and save the independent set first

Table

Values read from an Oracle table with a query, such as a list of legal employers

Format Only

No list; only the format is checked (length, numbers only, date)

Subset

A subset of the values of an existing independent value set

- Value Data Type (Character, Number, Date, Date Time) must match the table column type of the segment.
- Maximum Length must not exceed the column. Character attribute columns hold 150 characters, so a value set longer than that won't fit.
- For an independent set, save it, then Manage Values to add each value; the arrows set the display order.
- Delivered value sets such as a generic 150-character text set can be reused for free-text segments instead of creating a new one.

A DFF can have only one context segment (stored in ATTRIBUTE_CATEGORY), so plan all contexts under one prompt. In the class example the prompt was Employment Category: a Staff context with Insured and Years Using Bus, a Temp/Outsource context with Company Name.

Extensible flexfields (EFFs) are a third kind: they add whole groups of fields, single-row or multi-row, to objects such as jobs and positions (PER_JOBS_EIT_EFF, PER_POSITIONS_EIT_EFF). Use an EFF when a DFF would run out of segments or the data repeats, such as several certifications per position.

### Key flexfields

A key flexfield (KFF) is different: it builds a structured code out of segments, such as the costing code that tells payroll which company, cost centre and account to charge. In HCM the main ones are the costing (cost allocation), job, grade, position and people group flexfields. They are set up with Payroll and Finance, not to add free fields to a page.

### 5. Deploy

1. Create the value set for each list first (Manage Value Sets, or Create Value Set from the segment).
1. Add the global segments, then the context segment and its contexts with their segments.
1. Tick BI Enabled where reporting is needed.
1. Save and Close, then Deploy Flexfield from the search results. Wait for the green Deployment Status.
1. Sign out and back in to see the fields on the page.
1. If BI enabled, run Import Oracle Fusion Data Extensions for Transactional Business Intelligence.

> **Consultant note.** The lecture example for positions (PER_POSITIONS_DFF) works the same way: a global Position_Sub_Level segment, and a context segment driven by Position Classification with Managerial_Position and Staff_Position contexts. Always confirm that the table columns you plan to use are free before promising fields in a CRP.

## E10. Person Types and Assignment Statuses

Two more standard lists every worker record uses. Neither has a lookup behind it; each has its own setup task under Workforce Information. Both lists are shared across the enterprise (an assignment status can be limited to a country), and both feed security: a person profile can secure by person type (G7), and assignment status decides whether a record counts as live.

### Person types

**Navigation:** Setup and Maintenance → Tasks → Search: Manage Person Types (functional area: Workforce Information)

Before a person profile can secure by a user person type, the type has to exist. User person types are created on the Person Types page, which on the pod opens as a Redwood page. Oracle's system person types, such as Employee, Contingent Worker, Nonworker and Pending Worker, are fixed: they can't be changed, deleted or created. Each system person type holds user person types, the customer's own names, which can be changed, removed or added: a company that calls its employees associates renames the Employee user person type to Associate, or adds types such as equity partner and nonequity partner under Employee.

The page opens on one system person type. Pick another in System Person Types at the top, and the table below lists its user person types, labelled Assignment Person Type.

Assignment Person Type

The user person type's name, shown on the worker's assignment and in reports, pickers and security profiles

Mark as Active

Only active types can be picked. Untick to retire a type without deleting it

Default

The type Oracle gives a new record of this system person type when nobody chooses one. One default per system person type

Action

The pencil edits the row in place; the bin deletes it. Oracle's own row (Employee under Employee) can't be deleted, so its bin is greyed out

To add one: click Add, type the name, leave Mark as Active ticked, tick Default only if it should replace the current default, then click the tick to keep the row (or the X to discard it) and Submit the page. Editing works the same way: the pencil opens the row, the tick keeps the change.

| Field | Value | Note |
| --- | --- | --- |
| Example | AIX could add 'AIX Graduate Trainee' under Employee for its graduate programme, then secure the programme coordinator's person profile by that user person type with Access = All (G7, the Person Types menu). The trainee is still an Employee for Oracle, so payroll, absence and the Employee role work as usual. | Assignment statuses |

**Navigation:** My Client Groups → Workforce Structures → Assignment Statuses, or Setup and Maintenance → Tasks → Search: Manage Assignment Status (functional area: Workforce Information)

Every assignment carries an assignment status, and each assignment status is a pair underneath: an HR status that says whether the assignment is live, and a pay status that says whether payroll picks it up. Oracle sets both automatically when the assignment status changes, so nobody edits HR status or pay status on a worker directly. Hire someone and the assignment gets the default status for HR status Active. The statuses a user sees, such as Active - Payroll Eligible, are the user names for those pairs, and the customer can add their own on this page.

The task opens the Assignment Statuses page, a list of every status on the instance with its HR status, pay status and default flag.

Status

The name users see on the assignment and in reports. Click it to open the record

HR Status

Active, Inactive or Suspended: whether the assignment counts as live

Pay Status

Whether payroll processes the assignment (see the list below)

Default

Yes on the status Oracle gives an assignment when its HR status changes and nobody picks a user status

Start Date / End Date

When the status can be used. End-date a status to retire it

Add Assignment Status opens the New Assignment Status drawer on the right.

Status (required)

The user name, for example 'AIX Unpaid Leave'

Code (required)

A short unique code, for example AIX_UNPAID_LEAVE. HDL loads and integrations refer to the status by this code

Pay Status (required)

Do Not Process, Process, Process Nonrecurring Element Entry or Process When Earning

HR Status (required)

Active, Suspended or Inactive (Oracle's three HR statuses; the pod list also shows Inactive - Processed by Payroll)

Country

Leave blank for a global status. Filling it limits the status to that country's assignments

Default

No, unless this status should replace the current default for its HR status

Start Date (required)

The first day the status can be used. Use a date on or before the earliest record that needs it

End Date

Leave blank. Fill it later to retire the status

Original Status

Optional link to an existing status. Oracle's REST documentation only describes it as the original assignment status; leave it blank unless the design calls for it

Pay Status decides what payroll does with the assignment. Process includes it in every run. Do Not Process leaves it out. Process When Earning includes it only when it has earnings to pay, which suits workers paid now and then. Process Nonrecurring Element Entry processes one-off entries only, such as a bonus paid to someone who is otherwise off payroll.

HR Status decides how the rest of HR treats the assignment. Active is a working assignment. Suspended is a live assignment that is paused, such as leave. Inactive is an assignment that has ended. The list also offers Inactive - Processed by Payroll; none of the statuses on the pod use it.

Default. If an HR status has more than one user status, exactly one of them must be the default. That default is what Oracle stamps on an assignment when an action moves it to that HR status and nobody picks a status. A default can also be set per action on the Actions setup, so a Leave of Absence action can land on a specific status.

**Example:** AIX wants unpaid leave to show clearly on the record. Status 'AIX Unpaid Leave', code AIX_UNPAID_LEAVE, HR Status Suspended, Pay Status Do Not Process, Country blank, Default No, Start Date the earliest date leave can be backdated to. The worker stays a live employee for HR, stops being paid, and the status name tells everyone why.

Link to security. Assignment status affects who a person profile can see: a profile that secures by person type covers people whose assignments are Active or Suspended, so a worker moved to an Inactive status, including a terminated worker, drops out of that profile.

**Good to know**

- Fixed once used. Worker type and legal employer can't be changed after a work relationship exists.
- Defaults by action. A status defaults on an action only when its countries match the action's countries.

## E11. Findings and Interview Questions

- Grade rates, ladders and positions go through approval on this pod; jobs and job families do not.
- A non-progression grade ladder can only hold grades with steps (several rates allowed); a progression ladder holds grades with or without steps, with one rate and one LDG.
- The annualization factor stays at 1.00 when you change the frequency; set it to 12 by hand.
- The job family code is generated from the name.

**Grade with steps vs without?**

Without: one band per grade. With: fixed points inside the grade, ending at a ceiling step

**Range vs value grade rate?**

Range: min, mid, max salary band. Value: one amount per grade, such as an allowance

**Where does a grade rate's currency come from?**

Its legislative data group, which can't be changed later

**Job vs position?**

A job is the generic role; a position is one seat of it in a BU and department, with headcount

**What must a position have before you hire into it?**

Job, department, BU and hiring status Approved

**What do PER_ENFORCE_VALID_GRADES and PER_DEFAULT_GRADE_FROM_JOB_POSITION do?**

Restrict assignment grades to valid grades, and default the grade from the position or job

**Global vs context DFF segment?**

Global shows on every record; context shows only for the chosen context value

**Why would a DFF field not show in an OTBI analysis?**

The segment is not BI Enabled, or the Import Oracle Fusion Data Extensions for Transactional Business Intelligence process was not run after deployment
