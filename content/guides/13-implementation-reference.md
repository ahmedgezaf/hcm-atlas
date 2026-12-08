---
id: implementation-reference
num: 13
domain: hcm
series: More guides
title: Oracle HCM Implementation Reference
subtitle: A working reference across a build: structures, people, security, absence, Egyptian payroll, testing and cutover
hue: 152
minutes: 118
updated: 2026-11-10
source: Oracle HCM Implementation Reference, version 1.3 (Word)
related: method, payroll, egypt-payroll
---
## Read this first

### What this document is

This is a working reference for implementing Oracle Fusion Cloud HCM across the three modules in your track: Global HR (Core HR), Absence Management and Global Payroll. It follows one fictional client from kickoff to go-live, so every setup step has a reason behind it and a value to enter.

The client is Nile Tech Egypt, a 400-person software company in Cairo. Egypt is the lead country on purpose: Oracle does not ship a payroll localization for Egypt, so the tax and social insurance rules have to be built by the consultant. That is harder than a Gulf project and it is exactly the skill that sets you apart. A Saudi Arabia chapter at the end shows what changes when Oracle delivers the legislation for you.

### How much to trust each part

I would rather tell you where the ground is firm than pretend all of it is.

| Marking | What it means |
| --- | --- |
| Screens and field lists | Captured on 9 November 2026 from your demo environment, release 26D. Task names and field names next to a figure are what the system showed. |
| Statutory numbers | Egypt tax bands, exemption, social insurance rates and 2026 wage limits were checked against PwC Worldwide Tax Summaries (reviewed 17 August 2026). Higher-earner tax tiers were checked against Deloitte. Labour Law points were checked against EY's alert on Law 14 of 2025 and a Mondaq guide dated 4 February 2026. Sources are listed in section 14. |
| Payroll examples | Every calculation was recomputed in code before it went into the document. |
| Marked "confirm on your project" | Product behaviour written from established practice that I could not re-check against Oracle's documentation in this edition. Treat it as a strong lead and confirm in the instance. |

> **Watch out.** This is version 1.3. It is not yet fully checked against Oracle's documentation. Section 14 lists exactly what was and was not checked, and what the next edition should add.

### The conventions used

- Bold is something you click or a field you fill in.
- Monospace is a value you type, a code, or a file name.
- Numbered lists are steps to do in order. Bullets are things to know.
- Gold "Field note" boxes are the things experienced consultants know and training rarely covers.
- Red "Watch out" boxes are decisions that are hard or impossible to undo.
- Green boxes are short labs to run in your demo environment.

### What already exists in your instance

Three things were saved or found while preparing this document, so you can see them yourself.

| Item | Where | Status |
| --- | --- | --- |
| Job AHM_HR Specialist (code AHM_HRSPEC) | Jobs page, Common Set | Created and confirmed saved |
| Department AHM_Human Resources | Departments page, Common Set | Submitted, but the page gave no confirmation. Search for it before relying on it |
| EG Legislative Data Group (Egypt, Egyptian Pound) | Legislative Data Groups page | Already existed in the demo data. It has no cost allocation structure attached |

## How an implementation actually runs

### The method your course teaches

Your instructor uses the Oracle Unified Method (OUM) with five phases and a twelve-step project life cycle. The two fit together like this.

| OUM phase | Instructor's steps | What you produce as the functional consultant |
| --- | --- | --- |
| Inception | 1 to 3: gather requirements, document them, get scope approved | Workshop notes, requirements list, signed scope. CRP1 is run here as a demonstration of standard product |
| Elaboration | 4 to 5: design the solution, get it approved | Fit-gap list, key decisions log, configuration workbook draft. CRP2 shows the standard solution on test data, CRP3 adds the extensions |
| Construction | 6 to 7: build on the test instance, run the pilots | Configured test environment, fast formulas, data load files, test scripts |
| Transition | 8 to 10: UAT, sign-off, prepare production | UAT evidence, deployment documents, migrated data, cutover plan |
| Production | 11 to 12: post-production test, go-live with training and support | Go-live checklist, hypercare log, handover to support |

> **Note.** Your course material places CRP1 in Inception and CRP2 and CRP3 in Elaboration. Some instructors describe CRPs as part of the build. When a client or a manager says "CRP", ask which one they mean and what they expect to see.

### The documents that matter

You will hear many document names. Six of them carry the project.

- Requirements list. One row per requirement, with an owner, a priority and a source. If it is not on the list it is not in scope.
- Fit-gap. Each requirement marked as fit (standard), configuration, workaround, extension or out of scope. Gaps are where budget arguments happen, so write them precisely.
- Key decisions log. Decisions that are expensive to reverse: enterprise structure, number generation, whether positions are used, payroll frequency. Each needs a named client approver and a date.
- Configuration workbook. A spreadsheet with a tab per object (locations, jobs, grades, elements and so on) holding the exact values to enter. This is what you build from and what you migrate from.
- Test scripts. Step, expected result, actual result, evidence. Reused for CRP, system test and UAT.
- Cutover plan. A timed, ordered list of everything that happens between freezing the old system and paying the first payroll in the new one.

> **Field note.** Start the configuration workbook in the first week, not when design is "finished". Clients decide faster when they see an empty column with their name on it. A workbook with real client values is also the best evidence of hands-on experience you can show in an interview.

### Workshop questions that settle the structure

Ask these before any setup. The answers decide chapters 4 and 5.

| Question | What the answer drives |
| --- | --- |
| How many registered legal entities employ people, and in which countries? | Legal employers, legislative data groups |
| Who signs the tax and social insurance returns for each entity? | Payroll statutory units, tax reporting units |
| Do you budget and approve headcount by seat, or just hire into departments? | Positions or jobs only |
| Do employee numbers come from an existing scheme you must keep? | Person number generation method |
| How many pay cycles are there, and on what dates? | Payroll definitions, calendars |
| Which allowances are fixed, which vary, which are taxable, which are insurable? | Element design, balance feeds |
| What is your leave year, and what happens to unused days? | Absence plan term, carryover rules |
| Who approves a hire, a transfer, a termination, a leave request? | Approval rules, security roles |

### Environments and releases

- A standard subscription gives a production environment and one test environment. Extra environments cost money and are often worth it for a payroll project.
- Oracle updates the application every quarter. Releases are named by year and quarter, so 26D is the fourth update of 2026. Your demo environment reports 26D (11.13.26.10.0).
- Test environments receive each quarterly update before production. Use that window to re-run your payroll regression scripts. Confirm on your project which month of the quarter your client's environments update, because customers choose a schedule.
- A production-to-test refresh copies production over the test environment. Anything that exists only in test is lost, so export your configuration first.

> **Watch out.** Never build directly in production "because it is quicker". Build in test, migrate with an export package or a documented manual step, and keep the workbook as the single record of what was changed.

## Finding your way around

### The home page

Your demo user has administrator access. The My Client Groups tab is where HR specialists work. Quick actions are on the left and apps are on the right.

The apps you will live in are Workforce Structures (jobs, grades, positions, departments, locations), Absences, Payroll, Journeys Setup, Mass Updates and Data Exchange (HCM Data Loader).

### Setup and Maintenance

Everything that is configuration rather than transaction can be reached from Setup and Maintenance. Open the user menu at the top right and choose Setup and Maintenance. The same menu holds Manage Configurations (sandboxes), Edit Pages and About This Application, which shows the release.

Three things on this page are worth understanding properly.

- Offering. The top-level product bundle. Core HR, Absence and Payroll setup sits under Workforce Deployment. The demo opened on Compensation Management, which shares many of the same functional areas. Change the offering with the drop-down next to the title.
- Functional area. A group of related tasks, such as Legal Structures or Workforce Structures. The word "Shared" means other offerings use the same area.
- Show: Required Tasks or All Tasks. The default list hides most tasks. If you cannot find a task, switch to All Tasks before assuming it is missing.

> **Field note.** The functional areas are listed in dependency order from top to bottom: Initial Users, Enterprise Profile, Legal Structures, Organization Structures, Financial Reporting Structures, Workforce Structures, Users and Security. If you are ever unsure what to set up next, that order is your answer.

> **Field note.** In 26D most structure tasks open a Redwood page with a stable address. Jobs opens at /fscmUI/redwood/jobs/view-manage/search, positions at /fscmUI/redwood/positions/view-manage/search, and departments, grades and locations follow the same pattern. Bookmark them. It saves dozens of clicks a day during a build.

### Effective dating, the idea everything rests on

Most HR objects in Oracle are date-effective. The system does not overwrite a record. It keeps a chain of rows, each valid from an effective start date to an effective end date.

- Update ends the current row the day before your date and starts a new row. History is preserved.
- Correct changes the existing row in place. No new row, no history of the old value.
- A future-dated change is a row whose start date has not arrived yet. When you insert a change before it, the system asks how to treat the later row.

Use Update when something really changed in the business on that date. Use Correct only when the data was wrong from the start.

> **Watch out.** Notice the default Effective Start Date on the create pages in this instance: 1/1/1951. That is deliberate. A job, grade, department or location must exist before the earliest date any worker will be assigned to it. If you create a department dated today and then load an employee hired in 2019, the load fails. Keep structure start dates early.

## Enterprise structures

### The model in one picture

Think of four layers.

| Layer | Object | Question it answers |
| --- | --- | --- |
| Whole customer | Enterprise | Who is the customer? One per environment |
| Country rules | Legislative data group (LDG) | Which country's payroll data and rules apply? |
| Legal | Legal entity, with the legal employer and payroll statutory unit roles | Who employs the person and who answers to the authorities? |
| Reporting | Tax reporting unit (a legal reporting unit used for HCM) | Under which registration are tax and insurance reported? |
| Operations | Business unit, department, location | Where does the person work and who manages them? |

For Nile Tech Egypt the design is small on purpose.

| Object | Value |
| --- | --- |
| Enterprise | Nile Tech |
| Legislative data group | EG Legislative Data Group, Egypt, Egyptian Pound |
| Legal entity | Nile Tech Egypt LLC, flagged as legal employer and payroll statutory unit |
| Tax reporting unit | Nile Tech Egypt TRU, holding the tax file number and the social insurance establishment number |
| Business unit | Nile Tech Egypt BU, default set Common Set |

### Enterprise HCM Information

Task: Manage Enterprise HCM Information in the Enterprise Profile functional area. In 26D it opens a Redwood page titled Enterprise HCM Information with an Update button and a history panel showing each dated change.

This page holds the settings that apply to every worker in the environment. The ones that matter most:

- Person number generation. Manual, Automatic prior to submission, or Automatic upon final save. Decide early.
- Employment model. Four options: Single Assignment (the default), Single Assignment with Contract, Multiple Assignments, and Multiple Contracts with Single Assignment. It can be set here for the enterprise and overridden per legal employer in Manage Legal Entity HCM Information.
- Position synchronization. Whether an assignment inherits job, department, location and grade from its position.
- Work day information. Standard hours used as the default when nothing lower in the structure overrides it.

> **Field note.** Choose the employment model by asking two questions. Can one person hold two jobs with the same employer at once? If yes, you need a multiple assignments model. Does the client record contract details such as type and end date in the system? If yes, pick a model with contracts. Egyptian employers usually need contracts, because the Labour Law requires written contracts and tracks fixed terms.

> **Note.** Oracle's documentation names three methods: Manual, Automatic prior to submission (the default) and Automatic upon final save. The automatic methods use one enterprise sequence that starts at 1 unless you set an initial person number. The method can be changed later, in either direction, but Oracle warns you to be careful once data exists.

> **Field note.** To keep legacy employee numbers, load them, then set the initial person number to the highest legacy number plus one so new hires continue the sequence. Agree this in the key decisions log before the first load. Changing the method is possible. Cleaning up numbers that were issued under the wrong one is not.

### Legislative data groups

Task: Manage Legislative Data Groups. In 26D this is a Redwood search page. Type % in the search box and press Enter to list everything.

An LDG partitions payroll-related data by country: elements, balances, formulas, payroll definitions and absence plans all belong to one LDG. The fields are few: Name, Country, Currency and Cost Allocation Structure.

1. Open Manage Legislative Data Groups and choose Add.
1. Enter the name. Use a pattern such as EG Legislative Data Group so it sorts by country.
1. Choose the country. The currency defaults from it.
1. Choose the cost allocation structure if payroll costing is in scope. This can be added later.
1. Save.

> **Field note.** One LDG per country is the normal design. Create a second LDG in the same country only when two groups of legal entities must never share elements or payroll definitions. Extra LDGs double your maintenance for the life of the system.

> **Note.** The demo's EG Legislative Data Group has no cost allocation structure. Payroll would still calculate for it, but costing results could not be produced until a structure is attached.

### Configuring a country Oracle does not deliver

Task: Configure Legislations for Human Resources, found under the Basic Payroll functional area. The page is titled Configure Legislation for Human Resources and lists installed legislations with two flags.

- Predefined ticked: Oracle delivers the legislation. Australia, Bahrain, Canada and China show this in the figure.
- Implemented ticked without Predefined: the country was set up by a customer or partner. Algeria, Argentina, Austria and Belgium are examples in the figure.

For a country that is not predefined, this task is where you set the basics the payroll engine needs before a single element can be created: the tax year start, the element classifications, the valid payment types, the component groups and the balance dimensions.

> **Try it in the instance.** Open this task and filter the Legislation column for Egypt. When I filtered for it the list returned no rows, even though an Egypt LDG exists. Check it yourself. If Egypt is not there, that is a real finding: an LDG alone is not enough, and elements cannot be created for a country until its legislation is configured here. Do not add it without asking your instructor, because it changes the environment for every trainee.

> **Watch out.** Treat the choices on this page as permanent. Classifications and the tax year start are used by everything built afterwards. Confirm on your project which values can be edited after the legislation is installed.

### Legal entities, legal employers and reporting units

These tasks sit in the Legal Structures functional area. The order matters because each object needs the one before it.

1. Manage Legal Addresses. Create the registered address. It must exist before the legal entity.
1. Manage Legal Jurisdictions and Manage Legal Authorities. Usually needed only where registrations are recorded against an authority.
1. Manage Legal Entity. Create the entity, tick Legal employer and Payroll statutory unit, and enter the registration details.
1. Manage Legal Entity HCM Information. Set the HCM values for the employer: work day information, employment model override, worker number settings.
1. Manage Legal Reporting Unit. A main reporting unit is created with the entity. Add others if the entity reports under more than one registration.
1. Manage Legal Reporting Unit HCM Information. Mark the unit as a Tax reporting unit and attach it to the payroll statutory unit.

> **Field note.** The legal entity is the scope for most legal-structure tasks. If a task opens blank or asks you to "select scope", choose the legal entity first. New consultants lose an afternoon to this.

> **Field note.** A legal employer is who the contract is with. A payroll statutory unit is who answers for payroll tax and insurance. In a small company they are the same entity with both boxes ticked. In a group, one payroll statutory unit can cover several legal employers, which is how a shared payroll with one set of filings is modelled.

### Business units and reference data sets

A business unit in HCM is mostly a container for defaults and a security boundary. Its most important setting is the default set.

A reference data set, or set, lets different parts of the enterprise see different lists of the same object. Departments, jobs, grades and locations are all set-enabled, which is why each create page in this instance starts with a field such as Job Set, Department Set or Grade Set, defaulted to Common Set.

- Put an object in the Common Set when everyone should see it.
- Create a country or business unit set when lists must differ, for example Egyptian job titles that should not appear when hiring in Saudi Arabia.

> **Watch out.** Decide the set strategy before loading jobs and grades. Moving hundreds of objects from the Common Set into country sets after workers are assigned is slow, risky work.

## Workforce structures

### The order to build in

Each object below is used by the next one, so build top to bottom.

| Order | Object | Needs first | Used by |
| --- | --- | --- | --- |
| 1 | Locations | Geography data for the country | Departments, positions, assignments |
| 2 | Departments | Locations, sets | Positions, assignments, costing, security |
| 3 | Job families, then jobs | Sets | Positions, assignments, grades |
| 4 | Grades, grade rates, grade ladders | Sets | Jobs, positions, salary validation |
| 5 | Positions (if used) | Business unit, department, job | Assignments, headcount control |
| 6 | Actions and action reasons | Nothing | Every transaction |

### Locations

Task: Manage Locations in the Workforce Structures functional area. A location is a physical address plus a few attributes. It drives the address shown on documents, public holiday calendars through geography, and often which absence and payroll rules apply.

1. Open Manage Locations and choose Add.
1. Keep the effective start date early, for example 1/1/1951.
1. Choose the location set. Use Common Set unless the list must differ by country.
1. Enter the name and a short code. Suggested code pattern: country, city, site, for example EG_CAI_HQ.
1. Enter the main address. Choosing the country first changes the address fields to that country's format.
1. Submit.

> **Field note.** Location codes get typed into data load files thousands of times. Keep them short, upper case, with no spaces. The same goes for every code in this chapter.

### Departments

Task: Manage Departments. A department is an organization with the Department classification. In 26D the page is New Department.

The sections on this page, as the instance shows them:

| Section | Fields | Why it matters |
| --- | --- | --- |
| Basic details | Effective Start Date, Action Reason, Department Set, Name (required), Title, Status, Location, Internal Address Line | Identity of the department |
| Organization Manager Information | Reporting Name, Manager | The department manager, usable in approvals and reports |
| GL Cost Center Information | Record Identifier, Company Value Set, Company, Cost Center Value Set, Cost Center, Cost Center Manager | Links the HR department to the finance cost centre |
| Workday Information | Work Start Time, Work End Time, Standard Working Hours and frequency, Standard Annual Working Duration | Default hours for people in the department |
| Legal Employers That Share This Department | Legal Employer | Limits which employers can use the department |

> **Field note.** A department is not a cost centre. HR reorganises departments often. Finance changes cost centres rarely. Keep them as two things linked on this page, and you avoid rebuilding the chart of accounts every time HR renames a team.

> **Field note.** The department manager field here is separate from each employee's line manager on the assignment. Filling it in does not make anyone report to that person. Approvals normally follow the line manager.

### Jobs

Task: Manage Job. A job is a generic role such as HR Specialist. It says what work is done, not where or by how many people.

Only Name and Code are required. The other fields in Basic details are Job Family, Job Subfamily, Full Time or Part Time, Job Function, Regular or Temporary, Level, Management Level, Scheduling Group, Progression Job, Requisition Template, Medical Checkup Required, Benchmark and Benchmark Job, and Standard Working Hours. Below that, Grades lets you attach a grade ladder or a list of valid grades, and Legal Employers That Use This Job restricts the job to certain employers.

1. Open Manage Job and choose Add Job.
1. Leave the effective start date early.
1. Choose the job set.
1. Enter the name and code.
1. Pick the job family if the client uses families for reporting or career paths.
1. Under Valid grades, add the grades people in this job may hold.
1. Submit. The search page returns with the message "Job created".

> **Try it in the instance.** Search the Jobs page for AHM and open AHM_HR Specialist. Add a job family and one valid grade using Update with today's date, then look at the history to see the two rows. That is date-effectivity in one minute.

> **Field note.** Valid grades on a job are a control, not a suggestion. If valid grades are defined and someone is hired into the job with a grade outside the list, the transaction warns or stops depending on configuration. Clients often ask for this control and then complain about it during the first reorganisation. Ask how strictly they want it enforced.

### Grades, grade rates and grade ladders

Task: Manage Grades. A grade is a level in the pay structure.

- Grade steps are used when pay progresses through fixed points inside a grade, common in public sector and banking. Each step can be marked as the ceiling.
- Grade rates hold the pay range for each grade: minimum, midpoint, maximum. They are created separately and belong to a legislative data group, because they carry a currency.
- Grade ladders group grades into a progression path and are needed for automated grade step progression.

> **Field note.** The grade is on the assignment. The salary is a separate record. The link between them is the grade rate, which the salary page uses to warn when pay falls outside the range. A client who says "the grade decides the salary" usually means "we want a warning when salary is outside the grade range", and that is standard.

### Positions

Task: Manage Positions. A position is one specific seat: a job, in a department, at a location, with a headcount. Use positions when the client controls and budgets headcount by seat.

Fields the instance shows in Basic details: Effective Start Date, Action Reason, Status, Parent Position, Business Unit, Name, Code, Department, Job, Location, Full Time or Part Time, Regular or Temporary, Standard Working Hours and frequency, Working Hours and frequency, Hiring Status, Type, Head Count, FTE and Requisition Template. A Budget details section follows with Budget Amount, Currency, Cost Center and Funded from Existing Positions, then valid grades.

| Field | What to enter | Consequence |
| --- | --- | --- |
| Hiring Status | Approved, Frozen or Proposed | Only approved positions can be hired into |
| Type | Single incumbent, Shared or Pooled | Single allows one person. Shared enforces the headcount. Pooled does not |
| Head Count and FTE | Budgeted numbers | Hires beyond the number are blocked for shared positions |
| Parent Position | The position this one reports to | Builds the position hierarchy used for approvals and reporting |

> **Watch out.** Jobs or positions is a key decision. Positions give control and cost effort: every reorganisation means maintaining positions before moving people. A 400-person software company that hires flexibly is usually better served by jobs and departments alone. A bank, a ministry or an oil company usually needs positions. Do not let a client choose positions because it "sounds more complete".

> **Field note.** If positions are used, decide on position synchronization at the same time. With it on, changing the position's department or grade flows to everyone sitting in it. Without it, the assignment and the position drift apart within months.

### Actions and action reasons

Tasks: Manage Actions and Manage Action Reasons. An action is what happened (Hire, Promotion, Transfer, Termination). A reason is why (New position, Reorganisation, Resignation to study).

- Actions belong to delivered action types. You can add your own actions under a type, but you cannot invent a new type.
- Reasons are free for you to design. Keep the list short enough that HR picks the right one.

> **Field note.** Design reasons from the reports the client wants. If the board asks for "voluntary leavers in their first year by reason", the termination reasons must make that report possible. Work backwards from the report to the list.

## People and employment

### The person model

Three objects hold a worker, and getting them straight removes most confusion.

| Object | Holds | Example |
| --- | --- | --- |
| Person | Who they are: name, date of birth, national identifier, addresses, contacts | Mona Hassan, born 1994 |
| Work relationship | The link between the person and one legal employer, with a type and start date | Employee of Nile Tech Egypt LLC from 1 March 2026 |
| Assignment | The job itself: department, job, grade, location, manager, working hours, payroll | HR Specialist in Human Resources, grade G5 |

- One person can have several work relationships, for example an employee of the Egyptian entity who later also has one with the Saudi entity.
- One work relationship can have several assignments. One is primary.
- A termination ends the work relationship. The person record stays.

> **Field note.** When someone asks "why can I not see this employee?", check the three levels in order. Does the person exist? Is there an active work relationship with the legal employer you are looking in? Is there an active assignment inside your security profile? Nine times out of ten the answer is security on the assignment's department or business unit.

### Hiring an employee

Quick action: Hire an Employee on the My Client Groups tab. In 26D this is a Redwood guided flow at /fscmUI/redwood/employment-addperson/create/employee.

The first step is a questionnaire. Each switch adds a section to the flow: Communication info, Addresses, Legislative info, Citizenship info, Passport info, Driver's licenses, Visas and permits, Family and emergency contacts, Additional assignment info, Managers and more. With nothing switched on, the flow has four steps: Info to include, When and why, Personal details and Assignment.

1. Choose Hire an Employee.
1. Switch on the sections you need. For an Egyptian hire you will normally want Communication info, Addresses, Legislative info and Managers. Choose Continue.
1. In When and why, enter the hire date, the Legal Employer, the way of hiring (the action), the reason, and the Business Unit. Choose Continue.
1. In Personal details, enter name, date of birth and national identifier. The name format changes with the legal employer's country.
1. In Assignment, choose the job (or the position, which fills the rest), department, location, grade and working hours.
1. Complete any optional sections you switched on, then Submit.

> **Field note.** The legal employer is the first real choice in the flow for a reason. It sets the country, and the country sets the name format, the national identifier types and the legislative fields. If the wrong fields appear later in the flow, the legal employer was wrong at step 2.

> **Field note.** The hire date becomes the effective start date of the work relationship and the first assignment row. It is also the date from which absence plans enrol the person and payroll starts paying. Correcting a hire date after payroll has run is painful, so HR should confirm the date before submitting, not after.

> **Watch out.** Which sections appear, which fields are required and which are hidden can all be changed with HCM Experience Design Studio. On a real project the flow you see will not match this figure exactly. Always capture the client's own configured flow for training material.

### The transactions you will be asked to configure and test

| Business event | Transaction | What changes underneath |
| --- | --- | --- |
| Pay rise only | Change Salary | New salary record. Assignment unchanged |
| New job or grade, same employer | Promotion or Change Assignment | New assignment row from the effective date |
| Move to another department or location | Transfer or Change Location | New assignment row |
| Move to another legal employer | Local and Global Transfer | Old work relationship ends, a new one starts with the new employer |
| New manager | Change Manager | Manager record on the assignment changes |
| Leaving | Termination or Resignation | Work relationship gets an end date. Assignments become inactive the next day |
| Leaver comes back | Rehire through Hire an Employee | New work relationship for the same person. The system should match the existing person |
| Termination entered by mistake | Reverse Termination | End date removed, assignments reactivated |

> **Field note.** A move between legal employers is never a simple transfer. It ends one work relationship and starts another, which means a new payroll relationship, new absence enrolments and often a final pay in the old entity. When a client says "we transfer people between our companies all the time", write it in the key decisions log and test it end to end in CRP2.

> **Try it in the instance.** Run one full life cycle on a test person with your initials in the name: hire on 1 March, promote on 1 June, transfer department on 1 September, terminate on 30 November, then reverse the termination. After each step open the employment history and count the assignment rows. You flagged work relationships and dates as a weak spot. This lab fixes it faster than reading does.

### Approvals and page configuration

Three tools shape how transactions behave. Know which is which.

| Tool | What it changes | Typical request |
| --- | --- | --- |
| Transaction Console | Who approves each transaction, and whether approval is bypassed | "Hires need the HR director above grade 8" |
| HCM Experience Design Studio | Which fields and sections show, which are required, by role, country or action | "Hide grade from line managers", "Make national ID required in Egypt" |
| Autocomplete Rules | Defaulting and validation logic on business objects | "Default probation end date to hire date plus three months" |

> **Field note.** Before writing any rule, ask whether the client will accept the delivered approval chain. The default for most HR transactions routes to the line manager and then up one level. Every extra approval rule is something to test in every quarterly update.

## Security in practice

### The four ideas

| Idea | Meaning | Example |
| --- | --- | --- |
| Abstract role | What every person of a kind can do | Employee, Line Manager |
| Job role | What a job function can do | Human Resource Specialist, Payroll Manager |
| Duty role and privileges | The individual permissions inside a role | View person, manage absence records |
| Data security | Which records the role can do it to, set through security profiles | People in the Egypt business unit only |

A job role without data security shows empty pages. Function security opens the page. Data security fills it.

### Setting it up

1. Create implementation users in the Security Console and give them the roles needed to configure the system.
1. Define security profiles: person, organization, position, legislative data group and payroll. Start with the delivered "View All" profiles for the project team.
1. Attach profiles to roles. Either create a data role that combines a job role with a set of profiles, or assign profiles directly to the job role.
1. Create role mappings so roles are given and removed automatically, for example every active employee gets Employee, and anyone with direct reports gets Line Manager.
1. Run the provisioning processes below when needed.

| Process | What it does | How often |
| --- | --- | --- |
| Send Pending LDAP Requests | Sends user account and role requests, including future-dated ones that are now due | Daily, and after bulk loads |
| Autoprovision Roles for All Users | Compares every user against the role mappings and adds or removes roles | On demand only, after creating or changing role mappings |
| Send Personal Data for Multiple Users to LDAP | Pushes names, emails and managers after bulk changes | On demand, for changed users only |
| Retrieve Latest LDAP Changes | Brings users and roles back in sync | Rarely, after a release update or on Oracle Support's advice |

> **Watch out.** Oracle's guidance is that these processes must never overlap. Run one, wait for it to finish, then run the next. After a worker load, the usual reason new users have no roles is that Send Pending LDAP Requests has not run yet.

> **Field note.** Never change a delivered role. Copy it in the Security Console, give the copy a client prefix, and edit the copy. Delivered roles are refreshed by Oracle every quarter, and your changes would be lost or would block the update.

> **Field note.** The most common security defect in UAT is "the HR user can see everyone's salary". It happens because the project team tested with View All profiles and nobody built the real ones until the last week. Build two real personas early, for example an Egypt HR specialist and a line manager, and run every test script with those users instead of your own.

> **Watch out.** Your course lists three role types to know before anything else: job, abstract and data. Be ready to explain the difference in one sentence each in an interview. It is one of the most common screening questions for junior HCM consultants.

## Absence Management

### Where the setup lives

Open the Absences app from My Client Groups. The work area is called Absence Administration.

The task groups, exactly as the instance lists them:

| Group | Tasks |
| --- | --- |
| Person Management | Absences and Entitlements, Work Schedule Assignment |
| Absence Processes | Schedule and Monitor Absence Processes, Configure Absence Batch Parameters |
| Absence Definitions | Absence Reasons, Absence Certifications, Absence Plans, Absence Types, Leave Agreements, Absence Categories |
| Formulas and Rates | Rate Definitions |
| Eligibility | Derived Factors, Eligibility Profiles |
| Time Periods | Repeating Time Periods |

### How the pieces fit

- An absence type is what the employee selects: Annual Leave, Sick Leave, Maternity Leave.
- An absence plan holds the rules behind it: how much time accrues or how much is paid.
- A type is linked to one or more plans. Recording an absence of a type draws on its plans.
- Eligibility profiles decide who gets which plan.
- Reasons, certifications and categories are supporting objects.

Build order: work schedules and public holiday calendars, then derived factors and eligibility profiles, then rate definitions, then reasons and certifications, then plans, then types, then categories.

> **Field note.** Build plans before types. A type is linked to its plans when you create it, so the plans must exist first. People coming from other systems almost always try it the other way round.

### Absence plans

Task: Absence Plans, a Redwood page in 26D at /fscmUI/redwood/absences/absence-plans/search-absence-plans.

| Plan type | Use it for | Egyptian example |
| --- | --- | --- |
| Accrual | Time earned over a period and drawn down | Annual leave |
| Qualification | A paid entitlement that depends on an event and length of service, with payment bands | Sick leave at stepped pay percentages, maternity leave |
| No entitlement | Tracking absences with no balance | Unpaid leave |
| Donation | Pooled leave given by colleagues | Rare in Egypt |

The decisions inside an accrual plan, in the order you will be asked them:

| Decision | Options | Nile Tech Egypt |
| --- | --- | --- |
| Legislation and legislative data group | The country the plan belongs to | Egypt, EG Legislative Data Group |
| Plan term | Calendar year or anniversary year | Calendar year |
| Unit of measure | Days or hours | Days |
| Accrual method | Front-loaded at the start of the term, or incremental each period | Front-loaded, to match common Egyptian practice |
| Accrual definition | An accrual matrix with bands, or a fast formula | Matrix with bands by length of service |
| Enrolment and waiting period | When a new hire joins the plan and when they can take leave | Enrol on hire |
| Carryover | How much unused balance moves to the next term | Per company policy and the law's limits |
| Negative balance | Whether leave can be taken in advance | Allowed up to a small limit, or not at all |
| Payroll integration | Whether absences and balances pass to payroll | Yes |

### Egyptian leave under Labour Law 14 of 2025

The law took effect on 1 September 2025. These are the entitlements checked against EY's alert on the law.

| Leave | Entitlement | How to model it |
| --- | --- | --- |
| Annual leave, first year | 15 working days | Accrual plan, band 1 of the matrix |
| Annual leave, after the first year | 21 days | Band 2 |
| Annual leave, after 10 full years with the employer, or for employees over 50 | 30 days | Band 3, using length of service and age derived factors |
| Annual leave, remote areas or hazardous work | 7 extra days | A second accrual plan with its own eligibility profile |
| Casual leave | Up to 7 days a year | Generic absence type. Ask the client whether it draws from the annual balance, then link plans to match |
| Annual leave, employees with disabilities | 45 days from the start of employment | A separate plan with its own eligibility profile |
| Maternity leave | Four paid months, no minimum service, up to three times during employment | Type using the Childbirth or placement pattern, linked to a qualification plan. Limit the count with a validation formula |
| Paternity leave | Leave on the day of the birth, up to three times, not counted against annual leave | Generic absence type with no plan, plus a count check |
| Childcare leave | Unpaid, up to two years each time, up to three times, for women with at least one year of service in establishments of 50 or more employees | Generic absence type, no entitlement plan, eligibility profile on gender and service |

Two more rules from the same sources shape the plan: an employee with under a year of service earns leave pro rata but can take it only after six months, and the employer must grant at least 15 days a year, six of them consecutive.

Sick leave is paid under the Social Insurance Law 148 of 2019. One secondary source, dated 26 July 2026, gives these figures.

| Sick leave | Figure | How to model it |
| --- | --- | --- |
| Maximum | Up to 180 certified days a year, counted across absences | Type using the Illness or injury pattern, linked to a qualification plan |
| First 90 days | 75% of the insured wage | Qualification band 1 |
| Next 90 days | 85% of the insured wage | Qualification band 2 |
| Listed chronic illnesses | 100% until recovery or incapacity is established | A second plan with its own eligibility |

> **Watch out.** The sick leave figures rest on one secondary source and I could not find pilgrimage leave in any source I checked. Confirm both against the Arabic text of the law or with the client's legal adviser before configuring. Also ask who actually pays sick pay at this client: the social insurance system, the employer, or the employer with a later claim. That answer decides whether sick pay is a payroll earning at all.

**The annual leave accrual matrix**

The bands for the Nile Tech Egypt annual leave plan:

| Band | Condition | Accrual per year |
| --- | --- | --- |
| 1 | Length of service under 1 year | 15 days |
| 2 | Length of service from 1 year to under 10 years | 21 days |
| 3 | Length of service 10 years or more | 30 days |

> **Field note.** Ask what happens in the year someone crosses a band. If an employee reaches one year of service on 1 July with a front-loaded calendar-year plan, do they get 15 days, 21 days, or a blend for that year? The law does not design your accrual plan for you. Get the client's answer in writing, then test a mid-year band change in CRP2.

### Absence types

Task: Absence Types, at /fscmUI/redwood/absences/absence-types/search-absence-types.

The Pattern is chosen once at creation and decides which options the type has.

| Pattern | Built for | What it adds |
| --- | --- | --- |
| Generic absence | Holiday, unpaid leave, training, anything simple | Dates and durations |
| Illness or injury | Sickness | Late notification handling and sickness-related conditions |
| Childbirth or placement | Maternity, paternity, adoption | Expected and actual dates of the birth or placement, with rules based on them |

1. Open Absence Types and choose Add.
1. Choose the Legislation. This limits the type to that country.
1. Set the Effective Start Date early.
1. Choose the Pattern. The Create button activates.
1. Name the type as employees should see it, for example Annual Leave.
1. Decide who can record it: employees, managers, administrators, or a mix.
1. Set the unit of measure and whether part-day absences are allowed.
1. Link the plan or plans the type draws on, and set their priority.
1. Save and set the status to Active.

> **Watch out.** The pattern cannot be changed after the type is created. If a type was built as Generic and the client later wants expected and actual birth dates, you create a new type. Choose the pattern by asking "which dates does HR need to capture?"

> **Field note.** Use the legislation and legislative data group filters shown in the figure before you create anything. A demo or a long-running client environment has hundreds of types, and creating a duplicate "Annual Leave" in the wrong legislation is an easy way to confuse every tester.

### Processing and payroll integration

The scheduled processes are run from Schedule and Monitor Absence Processes. Oracle's documentation lists six.

| Process | What it does | When to run |
| --- | --- | --- |
| Update Accrual Plan Enrollments | Enrols people in plans after hires and transfers | Daily |
| Calculate Accruals and Balances | Calculates accrual balances for enrolled people | At regular intervals, after the enrolment process |
| Evaluate Absences | Recalculates entitlements for absences | Runs automatically on submission. Run by hand after a work schedule change or for open-ended absences |
| Evaluate Certification Updates | Checks certifications that are past their due date | Daily, only if certifications with due dates are used |
| Withdraw Accruals and Balances | Rolls back accruals or deletes enrolments in bulk | Only to correct an error |
| Generate Daily Breakdown of Absence Details | Builds the per-day breakdown used by absence reporting | When that report is needed |

- A new hire has no balance until the enrolment process and then the accrual process have run, unless you enrol them by hand in Absences and Entitlements.
- For payroll integration, the plan is linked to an absence element. Approved absences then create entries that payroll processes, so sick pay percentages or unpaid leave deductions flow through without rekeying.

> **Field note.** When a tester says "my balance is wrong", check four things in order: is the person enrolled in the plan, did the accrual process run after the hire, is the effective date you are viewing the one you think it is, and does the person meet the eligibility profile. Balance defects are almost never a calculation bug.

> **Try it in the instance.** In the demo, filter Absence Types by legislation Saudi Arabia and open Annual Leave. Follow it to its plan and read the accrual matrix. Then write down how you would change it for the Egyptian bands above. That exercise is most of an absence workshop.

## Global Payroll: the foundation

### The payroll chain

You named the payroll chain as a weak spot, so here it is as one line, then piece by piece.

Legislation then legislative data group then payroll statutory unit and tax reporting unit then payroll definition then elements and eligibility then element entries on the person then calculation then balances then payment then costing.

| Link | What it is | If it is missing |
| --- | --- | --- |
| Legislation | The country's base rules: classifications, tax year, payment types | No elements can be created |
| Legislative data group | The container for the country's payroll objects | Nothing can be saved against the country |
| Payroll statutory unit and tax reporting unit | Who reports and under which registration | No payroll relationship is created at hire |
| Payroll definition | The calendar: period type, dates, offsets | People cannot be assigned to a payroll |
| Element | One earning or deduction and how it is calculated | Nothing to pay or deduct |
| Element eligibility | Who may receive the element | The element cannot be entered for anyone |
| Element entry | The element on a specific person with values | The person gets nothing for that element |
| Balance | A running total fed by element results | No year-to-date figures, no reports, no tax basis |
| Payment method | How net pay leaves the company | Prepayments fail |
| Costing | Which ledger accounts take the cost | No journal to finance |

> **Field note.** When payroll "does nothing" for a person, walk this chain from the top. The usual culprits are no payroll assigned on the person's payroll details, or an element with no eligibility record. Both produce an empty result and no error message.

### Where payroll work happens

Open the Payroll app from My Client Groups.

The task groups, as the instance lists them:

| Group | Tasks |
| --- | --- |
| Person Information | Adjust Individual Balances, View Process Information Groups, Earnings and Deductions, Calculation Entries, Costing for Persons, Payroll Relationships, Personal Payment Methods, Third-Party Person Payment Methods, Payslips, Payroll Information in External Payroll, Event Action Notifications |
| Flow Submission and Results | QuickPay, QuickPay Cycle, Person Results, Balance by Date, Batch Loader, Submit a Flow, Review Journal Entries, Process Summary, View Flows, Payroll Dashboard, Spreadsheet Loader for External Payroll |
| Administration | Organization Payment Methods, Fast Formulas, Payment Method Preferences, Event Notifications, Object Groups, Payroll Flow Patterns, Payroll Interface Inbound Records, Third Parties, Third-Party Organization Payment Methods |

> **Note.** Element, balance and payroll definition setup tasks are not in this work area in the demo. Reach them from Setup and Maintenance. Type the task name in Search Tasks, press Enter, and pick the row for the Basic Payroll functional area.

### Payroll definitions

A payroll definition is the calendar people are paid on. Create a consolidation group first, then the definition. Task: Payroll Definitions.

| Field | Meaning | Nile Tech Egypt |
| --- | --- | --- |
| Legislative data group | Country container | EG Legislative Data Group |
| Period type | Frequency | Monthly Calendar |
| First period end date | End of the first period the system should generate | The last day of the first month of the first tax year you need |
| Number of years | How many years of periods to generate | 5 to 10 |
| Cutoff date offset | When changes stop being accepted for the period | A few days before period end |
| Payroll run date offset | When payroll is planned to run | After cutoff |
| Date paid offset | The payment date, which drives tax period and balances | Per company policy |
| Payslip availability offset | When employees can see the payslip | On or after date paid |

> **Watch out.** The first period end date and the period type cannot be corrected once the definition is in use. If the client's history must be loaded from January and you start the calendar in July, you cannot go backwards. Start the calendar at the beginning of the earliest year for which you will hold balances.

> **Field note.** Two dates run payroll: date earned and date paid. Date earned decides which element entries and rates are picked up. Date paid decides which tax period and year the money falls into. When December's salary is paid on 2 January, it is earned in one tax year and taxed in the next. Ask the client which rule their tax filing follows, and test a year-end payroll before go-live.

### Elements

Task: Elements, in the Basic Payroll functional area with Show set to All Tasks.

> **Try it in the instance.** Open Create Element and choose EG Legislative Data Group. When I did this the Primary Classification list looked empty, which fits the finding in chapter 4 that Egypt's legislation is not configured in this environment. Then choose SA Legislative Data Group and compare the list. Cancel without saving. This is the clearest way to see what configuring a legislation actually gives you.

An element is created from a template that asks a series of questions. Your answers generate the element, its input values, formulas, balances and feeds. Wrong answers generally mean deleting and recreating, so plan them in the workbook first.

| Question | Options | Guidance |
| --- | --- | --- |
| Primary classification | Standard Earnings, Supplemental Earnings, Voluntary Deductions, Social Insurance Deductions, Tax Deductions, Employer Charges, Information and others, depending on the legislation | Decides processing order and which balances it feeds |
| Category | Standard or absence-related | Use the absence category for elements linked to absence plans |
| Recurring or nonrecurring | Recurring stays until ended. Nonrecurring is for one period | Basic salary is recurring. A bonus is nonrecurring |
| Employment level | Payroll relationship or assignment | Assignment level for pay that belongs to a specific job |
| Multiple entries allowed | Yes or no | Yes for overtime lines, no for basic salary |
| Process once per period | Yes or no | Yes for most recurring earnings |
| Calculation rule | Flat amount, factor, hours multiplied by rate, days multiplied by rate | Flat amount for fixed allowances |
| Proration | Yes or no, with a method | Yes for salary and fixed allowances, so joiners and leavers are paid part-months |
| Retroactive pay | Yes or no | Yes for anything that can be backdated |

After the template finishes, do three things or nothing will calculate.

1. Open the element and create element eligibility. An open eligibility record with no criteria makes it available to everyone in the LDG.
1. Check the input values. The one marked as the primary output is the pay value.
1. Check the balance feeds. Confirm the element feeds the balances you expect, such as gross pay, taxable pay and insurable pay.

Task: Balance Definitions.

> **Field note.** Design balances before elements. For Egypt you need at least Gross Pay, Insurable Wage, Taxable Income, Social Insurance Employee, Social Insurance Employer, Income Tax and Net Pay. Then for every element ask "which of these does it feed?" A matrix of elements against balances, with ticks, is the single most useful page in a payroll design document.

> **Field note.** Processing priority decides the order of calculation inside a run. Earnings must process before the social insurance deduction, and the social insurance deduction before tax, because tax is calculated on income after the employee's insurance share. If tax comes out wrong by exactly the insurance amount, check priorities.

### Fast Formula in one page

Fast Formula is the language payroll uses to calculate. Task: Fast Formulas, in the Payroll work area or through Setup and Maintenance. In 26D it is a Redwood page.

> **Field note.** The Predefined filter is a learning tool. Pick a delivered legislation such as Saudi Arabia, filter for predefined formulas of the type you are about to write, and read Oracle's own code before writing yours.

- A formula has a type, which decides where it can be used and which data it can see. Payroll calculations use the Oracle Payroll type.
- Inputs come from the element's input values.
- Database items read data from the system, such as a balance or a salary.
- Return values go back to the element through formula result rules.

A teaching sketch of the Egyptian employee social insurance calculation:

```
/* NTE_SOCIAL_INSURANCE_EE        Type: Oracle Payroll           */
/* Employee share = 11% of the insurable wage, within 2026 limits */
DEFAULT FOR insurable_wage IS 0
INPUTS ARE insurable_wage
l_min  = 2700
l_max  = 16700
l_rate = 0.11
l_base = insurable_wage
IF l_base < l_min THEN (l_base = l_min)
IF l_base > l_max THEN (l_base = l_max)
pay_value = ROUND(l_base * l_rate, 2)
RETURN pay_value
```

> **Watch out.** The sketch hard-codes the limits and the rate so you can read it. Do not ship that. The limits rise every January, so they belong in a user-defined table or a value definition with effective dates, and the formula should look them up. A formula that needs editing every year is a support ticket waiting to happen.

## Building Egyptian payroll

### What Oracle gives you and what it does not

Oracle delivers payroll legislation for a list of countries and not for Egypt. For Egypt you get the engine, the element templates, Fast Formula, balances and reports, and you build the statutory rules yourself. The same applies to statutory reports and bank files: they are built with HCM Extracts or BI Publisher.

### The rules, with 2026 figures

| Rule | Figure | Source |
| --- | --- | --- |
| Social insurance, employee share | 11% of the insurable wage | PwC, reviewed 17 Aug 2026 |
| Social insurance, employer share | 18.75% of the insurable wage | PwC |
| Insurable wage limits for 2026 | Minimum EGP 2,700 and maximum EGP 16,700 per month | PwC |
| Insurable wage limits for 2025 | Minimum EGP 2,300 and maximum EGP 14,500 | PwC |
| Annual change in limits | Rise 15% each 1 January for seven years from 1 January 2021 | PwC |
| Martyrs' fund | 0.05% of gross monthly salary, deducted from the employee | PwC |
| Personal exemption | EGP 20,000 per year | PwC |
| Training fund | 0.25% of the minimum insurable wage per employee, between EGP 10 and EGP 30 | EY, Labour Law 14 of 2025 |
| Annual increase | At least 3% a year, calculated on the insured salary | EY |
| Overtime premium | At least 35% for daytime hours and 70% for night hours | Mondaq, 4 Feb 2026 |
| Resignation notice | Three months, written, for an indefinite contract | EY and Mondaq |

Annual salary tax bands:

| Annual taxable income (EGP) | Rate |
| --- | --- |
| Up to 40,000 | 0% |
| 40,000 to 55,000 | 10% |
| 55,000 to 70,000 | 15% |
| 70,000 to 200,000 | 20% |
| 200,000 to 400,000 | 22.5% |
| 400,000 to 1,200,000 | 25% |
| Over 1,200,000 | 27.5% |

Higher earners lose the lower bands in steps. Deloitte's summary of the 2024 amendment gives the tiers.

| Annual income (EGP) | Bands that apply |
| --- | --- |
| Up to 600,000 | All bands from 0% upward |
| 600,001 to 700,000 | No 0% band. 10% from the first pound to 55,000, then as normal |
| 700,001 to 800,000 | 15% from the first pound to 70,000, then as normal |
| 800,001 to 900,000 | 20% from the first pound to 200,000, then as normal |
| 900,001 to 1,200,000 | 22.5% from the first pound to 400,000, then 25% |
| Above 1,200,000 | 25% from the first pound to 1,200,000, then 27.5% |

> **Watch out.** These steps create cliffs. One extra pound of annual income at 600,000 costs the employee the whole zero band, which is 4,000 pounds of tax. Your formula must pick the tier first and then apply that tier's bands. Build the tiers as dated rows in a table, not as constants, and test one case just below and one just above every threshold.

### Two worked examples

Method: annualise the monthly figures, deduct the employee's social insurance and the personal exemption, apply the bands, divide by twelve. Both examples treat the whole salary as insurable and taxable, and round annual taxable income down to the nearest EGP 10, which is the common payroll convention. Confirm the rounding rule with the client's tax adviser.

**Example A: gross EGP 12,000 a month**

| Step | Calculation | Result (EGP) |
| --- | --- | --- |
| Insurable wage | 12,000 is between 2,700 and 16,700 | 12,000.00 |
| Employee social insurance | 12,000 x 11% | 1,320.00 |
| Employer social insurance | 12,000 x 18.75% | 2,250.00 |
| Annual gross | 12,000 x 12 | 144,000.00 |
| Less annual employee insurance | 1,320 x 12 | 15,840.00 |
| Less personal exemption |  | 20,000.00 |
| Annual taxable income | 144,000 less 15,840 less 20,000 | 108,160.00 |
| Tax on 40,000 to 55,000 | 15,000 x 10% | 1,500.00 |
| Tax on 55,000 to 70,000 | 15,000 x 15% | 2,250.00 |
| Tax on 70,000 to 108,160 | 38,160 x 20% | 7,632.00 |
| Annual tax |  | 11,382.00 |
| Monthly tax | 11,382 / 12 | 948.50 |
| Martyrs' fund | 12,000 x 0.05% | 6.00 |
| Net pay | 12,000 less 1,320 less 948.50 less 6 | 9,725.50 |

**Example B: gross EGP 30,000 a month**

| Step | Calculation | Result (EGP) |
| --- | --- | --- |
| Insurable wage | Capped at the 2026 maximum | 16,700.00 |
| Employee social insurance | 16,700 x 11% | 1,837.00 |
| Employer social insurance | 16,700 x 18.75% | 3,131.25 |
| Annual gross | 30,000 x 12 | 360,000.00 |
| Less annual employee insurance | 1,837 x 12 | 22,044.00 |
| Less personal exemption |  | 20,000.00 |
| Annual taxable income | 317,956 rounded down to the nearest 10 | 317,950.00 |
| Tax on 40,000 to 70,000 | 1,500 plus 2,250 | 3,750.00 |
| Tax on 70,000 to 200,000 | 130,000 x 20% | 26,000.00 |
| Tax on 200,000 to 317,950 | 117,950 x 22.5% | 26,538.75 |
| Annual tax |  | 56,288.75 |
| Monthly tax | 56,288.75 / 12 | 4,690.73 |
| Martyrs' fund | 30,000 x 0.05% | 15.00 |
| Net pay | 30,000 less 1,837 less 4,690.73 less 15 | 23,457.27 |

**Example C: gross EGP 60,000 a month, in the second tier**

| Step | Calculation | Result (EGP) |
| --- | --- | --- |
| Employee social insurance | 16,700 x 11% | 1,837.00 |
| Annual taxable income | 720,000 less 22,044 less 20,000, rounded down to the nearest 10 | 677,950.00 |
| Tier | Between 600,001 and 700,000, so no 0% band |  |
| Tax on the first 55,000 | 55,000 x 10% | 5,500.00 |
| Tax on 55,000 to 70,000 | 15,000 x 15% | 2,250.00 |
| Tax on 70,000 to 200,000 | 130,000 x 20% | 26,000.00 |
| Tax on 200,000 to 400,000 | 200,000 x 22.5% | 45,000.00 |
| Tax on 400,000 to 677,950 | 277,950 x 25% | 69,487.50 |
| Annual tax |  | 148,237.50 |
| Monthly tax | 148,237.50 / 12 | 12,353.13 |
| Martyrs' fund | 60,000 x 0.05% | 30.00 |
| Net pay | 60,000 less 1,837 less 12,353.13 less 30 | 45,779.87 |

> **Note.** Example C tests the tier against annual taxable income after the exemption and insurance. That is the usual payroll reading. Confirm with the client's tax adviser which income figure decides the tier before you build it.

> **Field note.** Keep these three cases, plus one mid-month joiner, as your permanent regression set. Run them by hand, in a spreadsheet and in Oracle. When all three agree you have a payroll. When they disagree, the difference tells you which rule the formula has wrong.

### The element set

| Element | Classification | Type | Feeds |
| --- | --- | --- | --- |
| Basic Salary | Standard Earnings | Recurring, prorated | Gross, Insurable Wage, Taxable Income |
| Fixed allowances (transport, housing) | Standard Earnings | Recurring, prorated | Gross, Taxable Income, and Insurable Wage where the allowance is insurable |
| Overtime | Supplemental Earnings | Nonrecurring | Gross, Taxable Income |
| Bonus | Supplemental Earnings | Nonrecurring | Gross, Taxable Income |
| Social Insurance Employee | Social insurance deduction | Recurring, automatic entry | Social Insurance Employee, reduces Taxable Income |
| Social Insurance Employer | Employer charge | Recurring, automatic entry | Social Insurance Employer |
| Income Tax | Tax deduction | Recurring, automatic entry | Income Tax |
| Martyrs' Fund | Other deduction | Recurring, automatic entry | Net deductions |
| Unpaid Leave Deduction | Absence-related | From the absence plan | Reduces Gross |

> **Field note.** The hardest design question in Egyptian payroll is not the tax formula. It is which pay components count toward the insurable wage, and how the insurable wage is fixed for the year. Get the client's social insurance officer into the workshop, and have them bring a real monthly return. Build the Insurable Wage balance to reproduce that return for three real employees before writing any formula.

> **Field note.** Decide early how tax handles irregular payments such as a bonus. Annualising a month that contains a bonus overstates the year's tax, so payroll teams use a year-to-date method or tax the bonus separately. Ask the client which method their current payroll uses, and reproduce it. A new system that is "more correct" but gives different net pay in month one loses the employees' trust.

### Running the payroll

Task: Submit a Flow in the Payroll work area. In 26D it opens the Redwood Flow Submission page.

A flow is a checklist of tasks run in sequence. The monthly cycle in order:

1. Calculate Payroll. Processes element entries and produces run results and balances.
1. Review results in Person Results and run the validation reports, such as the gross-to-net and balance exception reports.
1. Fix data, then retry the affected people or roll back and rerun.
1. Calculate Prepayments. Splits net pay across each person's payment methods.
1. Archive Periodic Payroll Results. Freezes the figures used for payslips and reports.
1. Generate payslips and the bank payment file.
1. Calculate Costing of Payroll, then transfer to the general ledger.

> **Field note.** QuickPay runs the same calculation for one person. Use it constantly while building. Change the formula, QuickPay one test employee, read the results, roll back, repeat. It is the fastest feedback loop you have.

> **Field note.** Processes lock in sequence. Once prepayments exist for a person, the payroll calculation beneath them cannot be rolled back until the prepayment is rolled back first. Undo in the reverse of the order you ran. This catches everyone once during the first parallel run.

> **Note.** The header in the figure reads "Legislative Data Group Not Required" because none was selected. Payroll flows only appear after you pick the LDG from that drop-down.

## Saudi Arabia: what changes when Oracle delivers the country

### Side by side

| Topic | Egypt | Saudi Arabia |
| --- | --- | --- |
| Oracle payroll legislation | Not delivered. Build with custom elements and formulas | Delivered by Oracle. The demo holds SA Legislative Data Group and a public sector variant |
| Income tax on salary | Progressive, 0% to 27.5% | None on employment income |
| Social insurance | 11% employee and 18.75% employer on a capped wage | GOSI on basic salary plus housing allowance, capped at SAR 45,000 a month |
| Who is covered | All employees, with rules for foreigners | Saudi nationals pay pension and unemployment contributions. For non-Saudis the employer pays 2% occupational hazards only |
| End of service | Governed by contract and labour law rules on termination | End-of-service award: half a month's wage per year for the first five years, one month per year after that, part years pro rata |
| Annual leave | 15, 21 and 30 days by service | 21 days, rising to 30 after five years |
| Wage payment control | Bank transfer rules | Wage Protection System through the Mudad platform |
| Your work as consultant | Design and build the rules | Configure and validate delivered rules, then handle the client's exceptions |

> **Watch out.** Saudi contribution rates are changing in steps. Saudis who first registered with GOSI on or after 3 July 2024 fall under the new Social Insurance Law, and their pension contribution rises by half a percentage point a year for employee and employer, with a step on 1 July 2026. Employees registered earlier stay on the previous rates. Always take the current percentages from GOSI directly before configuring or testing.

### The end-of-service award in numbers

| Rule | Figure |
| --- | --- |
| First five years | Half a month's wage for each year |
| Each year after five | One month's wage for each year |
| Wage used | The last actual wage, including regular allowances |
| Resignation, under 2 years | Nothing |
| Resignation, 2 to 5 years | One third of the award |
| Resignation, over 5 and under 10 years | Two thirds of the award |
| Resignation, 10 years or more | The full award |

Worked example: eight years of service on a last wage of SAR 10,000. Five years at half a month is 2.5 months. Three years at one month is 3 months. The award is 5.5 months, or SAR 55,000. If the employee resigned, two thirds applies: SAR 36,666.67.

> **Field note.** Clients accrue this liability monthly for finance. Ask early whether they want the accrual calculated in payroll and costed each month, because that is a separate build from paying the award at termination.

### What "delivered" really means on a project

- The social insurance calculation, its balances and the employee data it needs arrive with the legislation. You enter each person's details on their calculation card and check the result against a manual calculation.
- Delivered does not mean finished. Housing and transport allowance rules, end-of-service accruals, air ticket benefits, Hijri calendar dates and the bank file format all need client decisions.
- Legislative updates arrive in the quarterly releases. Part of your job after go-live is reading the release notes for Saudi Arabia and regression-testing payroll before production updates.

> **Field note.** A consultant who has built Egyptian tax and insurance by hand finds Saudi payroll easy to reason about, because they understand what the delivered components are doing underneath. Say that in interviews. It is the honest reason the Egypt-first route makes you stronger for Riyadh.

> **Try it in the instance.** In the demo, compare the two countries directly. Filter Absence Types and Absence Plans by legislation Saudi Arabia, then look for Saudi-specific tasks in Setup and Maintenance, such as Manage Employment Office Lookups for Saudi Arabia under Workforce Structures. Nothing like them exists for Egypt. That gap is the localization.

## Data migration, testing and cutover

### HCM Data Loader

Open Data Exchange from My Client Groups. HCM Data Loader (HDL) loads business objects from text files.

- Each object has its own file named after the object, such as Worker.dat, Job.dat or ElementEntry.dat.
- Files are pipe-delimited. A METADATA line names the columns and MERGE lines carry the data. MERGE creates the record if it is new and updates it if it exists.
- Files are zipped together and loaded through Import and Load Data. Import validates the file into staging tables. Load writes to the application.

A minimal job file:

```
METADATA|Job|SourceSystemOwner|SourceSystemId|EffectiveStartDate|SetCode|JobCode|Name|ActiveStatus
MERGE|Job|NTE|JOB_HRSPEC|1951/01/01|COMMON|NTE_HRSPEC|HR Specialist|A
```

Load order for a new implementation follows the dependency chain in chapter 5: locations, departments, grades, jobs, positions, then workers, then salaries, then element entries, then absence balances.

> **Note.** HCM Data Loader cannot delete a job. To retire one, load it again with ActiveStatus set to I. Oracle's own example does exactly this with only four attributes: the two source key attributes, EffectiveStartDate and ActiveStatus.

> **Field note.** Always supply source keys: SourceSystemOwner and SourceSystemId. They let you update or correct the same record later using the identifier from the legacy system. Loads without source keys are the main reason second migration cycles turn into manual clean-up.

> **Field note.** Generate the template for each object from the business object page in Data Exchange for your release, rather than reusing a file from an old project or a blog. Attributes are added every quarter and a stale template fails in confusing ways.

> **Watch out.** Loading history multiplies effort. Each dated change on an assignment is another row that must be valid on its date against structures that existed on that date. Most projects load current data plus the minimum history the client legally needs. Make "how much history" a key decision with a named approver.

### The test stages

| Stage | Who | Proves |
| --- | --- | --- |
| Unit test | You | Each configured object behaves as designed |
| CRP | You with key users | The design fits the business. Run in rounds as your course describes |
| System integration test | Project team | End-to-end processes and interfaces work together |
| User acceptance test | Client users | The business can do its job with real scenarios |
| Payroll parallel run | Payroll team and you | The new payroll reproduces the old one |

### The parallel run

The parallel run decides whether payroll goes live. Run the same period in the old and new systems and compare person by person, element by element.

1. Load the same employees, salaries and one-off payments the legacy payroll used for the period.
1. Run payroll in Oracle for that period.
1. Compare gross, each statutory deduction and net for every person against the legacy results.
1. Classify every difference: data error, configuration error, legacy system error, or an agreed rule change.
1. Fix, rerun and compare again. Run at least two full parallels, three if the first is rough.

> **Field note.** Agree the tolerance before the first parallel, in writing. Many projects accept differences of a pound or less from rounding and require every larger difference to be explained. If no tolerance is agreed, the sign-off meeting becomes an argument about pennies.

> **Field note.** Expect to find errors in the legacy payroll. It happens on nearly every project. Raise them calmly with evidence and let the client decide whether to copy the old behaviour or correct it. Never quietly "fix" a statutory calculation that changes someone's net pay.

### Cutover

- Mid-year go-live means balance initialisation. Year-to-date taxable income, tax paid and insurance paid must be loaded so the first Oracle payroll continues the year correctly. Plan it, load it and reconcile it to the legacy year-to-date report.
- Freeze the old system for changes on a stated date, and keep a log of every change made during the freeze so it can be re-entered.
- Rehearse. Run the whole cutover in the test environment at least once, timed, with the real people doing their real steps.
- Hypercare. Keep the project team available through the first two payroll cycles. The second cycle is where retroactive changes first appear.

> **Field note.** Go live on a January payroll when you can. Balances start at zero, there is no year-to-date load, and the insurable wage limits change that month anyway. A January go-live removes the single riskiest cutover task.

## Field notes

Things that take most consultants a few projects to learn.

### About the system

- An empty page is almost always security. A missing field is almost always Experience Design Studio. A wrong number is almost always dates.
- Before saying "the system cannot do that", check the Show All Tasks list, the feature opt-ins for the offering, and the release notes. Many features exist but are switched off.
- Every code you create will be typed into load files and formulas for years. Short, upper case, no spaces, country prefix.
- Create structures with an early start date. Create transactions with the real date.
- Take a screenshot of every setup page as you finish it and paste it into the workbook. In month six, nobody remembers why a box was ticked.
- Read the quarterly release notes for your modules every time. Clients are impressed by the consultant who tells them what is coming before Oracle's email does.

### About clients

- Clients describe their current process, not their requirement. Ask "what is this step protecting you from?" until you reach the real need.
- The word "always" in a workshop hides the exceptions. Ask for the last three times it did not happen.
- Get every statutory rule from the person who signs the return, with a real filed document as evidence.
- Never promise a delivery date for an extension before you have built a small version of it.
- When you do not know, say "I will confirm that by tomorrow" and then do it. Reliability beats brilliance in a junior consultant.

### About your own practice

- Keep a personal log of every configuration you have done hands-on, with dates. It becomes your interview material and your CV evidence.
- Rebuild the Nile Tech Egypt example in the demo yourself, in order, without this document open. Then check your work against it.
- Explain the person model, the payroll chain and the difference between update and correct out loud until you can do each in under a minute. Those three explanations carry most junior interviews.

## What was verified, what was not, and sources

### Verified in your demo environment on 9 November 2026

- Release 26D (11.13.26.10.0).
- Setup and Maintenance functional areas and the task names quoted in chapters 3 to 5.
- Redwood pages and field lists for Legislative Data Groups, Enterprise HCM Information, Jobs, Departments, Grades and Positions.
- The Hire an Employee guided flow, its optional sections and its four base steps.
- The Absence Administration and Payroll work area task lists, and the Absence Types, Absence Plans and Flow Submission pages.
- The Configure Legislation for Human Resources page and its Predefined and Implemented flags.
- The Basic Payroll task list, the Elements search page and the Create Element dialog.
- The Payroll Definitions, Balance Definitions and Fast Formulas pages, captured on 10 November 2026.

### Verified against published sources

- Egypt salary tax bands and the EGP 20,000 exemption: PwC Worldwide Tax Summaries, Egypt, Taxes on personal income, reviewed 17 August 2026. https://taxsummaries.pwc.com/egypt/individual/taxes-on-personal-income
- Egypt social insurance rates, 2025 and 2026 wage limits, the 15% annual rise and the Martyrs' fund rate: PwC Worldwide Tax Summaries, Egypt, Other taxes, reviewed 17 August 2026. https://taxsummaries.pwc.com/Egypt/Individual/Other-taxes
- Labour Law 14 of 2025 leave entitlements, training fund and annual increase: EY tax alert, 22 July 2025. https://www.ey.com/en_gl/technical/tax-alerts/egypt-enacts-new-labor-law-with-changes-affecting-employers-beginning-1-september-2025
- Saudi GOSI wage base, cap, non-Saudi rate and the 1 July 2026 step for new entrants: PaySpace summary. https://payspace.com/blog/saudi-arabia-gosi-contribution-rates-increase-1-july-2026-new-employee-employer-rates
- Egypt tax tiers for higher earners: Deloitte Middle East, amendment to tax brackets and annual personal exemption. https://www.deloitte.com/middle-east/en/services/tax/perspectives/amendment-to-tax-brackets-and-annual-personal-exemption.html
- Casual leave, the over-50 rule, extra leave for hazardous work, overtime premiums and notice: Mondaq, Egypt Labour Law 14 of 2025, 4 February 2026. https://www.mondaq.com/employee-rights-labour-relations/1740456/
- Employment model options: Oracle, Implementing Global Human Resources. https://docs.oracle.com/en/cloud/saas/human-resources/faigh/employment-model.html
- User and role provisioning processes: Oracle, Securing HCM. https://docs.oracle.com/en/cloud/saas/human-resources/ochus/best-practices-for-user-and-role-provisioning-in-hcm.html
- Job loading rules: Oracle, HCM Data Loading Business Objects. https://docs.oracle.com/en/cloud/saas/human-resources/fahbo/guidelines-for-loading-jobs.html
- Egypt sick leave (single secondary source): https://www.leavebalance.com/blog/sick-leave-entitlement-egypt/
- Saudi end-of-service award: https://www.teamed.global/gulf-employment-law/saudi-end-of-service-award
- Person number generation methods: Oracle, Implementing Global Human Resources. https://docs.oracle.com/en/cloud/saas/human-resources/faigh/person-number-generation-methods.html
- Absence process names: Oracle, Implementing Absence Management. https://docs.oracle.com/en/cloud/saas/human-resources/faiam/overview-of-absence-processes.html
- Project method and phase content: your course files on OUM and the project implementation life cycle.

### Not verified in this edition

These parts are written from established practice and should be confirmed in the instance or against Oracle's documentation.

- The detailed behaviour of position synchronization, and whether the employment model can be changed once workers exist.
- The full element template questionnaire and classification names for a custom Egyptian legislation.
- Absence plan option names beyond those visible in the list pages.
- Security Console steps for copying roles and building security profiles.
- The SetCode, JobCode and Name attributes in the sample job file. The source key, date and status attributes match Oracle's example. Generate the real template from Data Exchange.
- Fast Formula sketch. It follows the language's standard structure but was not compiled in the instance.
- Exact Saudi GOSI percentages by scheme.
- Egyptian pilgrimage leave, sick leave against a primary source, and which income figure decides the tax tier.

### Planned for the next edition

- Screens for the element questionnaire, the payroll definition and balance create pages, the Fast Formula editor, QuickPay results, Security Console and Data Exchange.
- A saved end-to-end example: one test employee hired, enrolled in an absence plan and paid through QuickPay.
- Each "confirm on your project" item checked against Oracle's 26D documentation and either confirmed or corrected.
- Egyptian sick leave and pilgrimage leave from primary sources.
