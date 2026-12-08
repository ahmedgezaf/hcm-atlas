---
id: class-vs-oracle
num: 17
domain: hcm
series: Reference sheets
title: Class Notes vs Oracle's Documentation
subtitle: Where the course material and Oracle's own documentation differ, and what to say in an interview
hue: 62
minutes: 8
updated: 2026-11-17
source: Oracle HCM Terms and Interview Prep workbook (Excel)
related: method, org, security
---
Course notes simplify, and sometimes they describe an older release. These are the points where the class version and Oracle's documentation were found to differ, checked on 16 November 2026. Each row says what to say when it comes up, and how far apart the two really are.

| Topic | Class says | Oracle's documentation says | What to say | Verdict |
| --- | --- | --- | --- | --- |
| Undoing the ESC load | Only one enterprise configuration can be loaded; resetting it needs an SR to Oracle. | Manage Enterprise Configuration has a Roll Back Configuration button that removes the structures the load created. It fails once they've been used or changed (for example HRW-1050056 when an assignment or position references a BU). After loading you maintain structures with individual tasks. | Rollback exists but only works before anything is built on the structures, so in practice the load is one-shot. Get the summary signed off first. | Different. Guide v2.1 now shows both. |
| Lookup configuration levels | User: add, update, delete. Extensible: add, update. System: no action. | User: add, edit, delete codes. Extensible: add codes; Oracle's own codes can't be deleted and their dates can't be changed. System: no new codes. The displayed meaning can be changed at all three levels. The level itself can't be changed after creation. | Use Oracle's version; mention meanings are editable even at System level. | Mostly the same; class misses the meaning detail. |
| Running Autoprovision Roles for All Users | Run or schedule it to run daily. | Run it after creating or editing role mappings and after loading person records in bulk. Practitioner guidance: don't run it more than once a day. | Run it after mapping changes and bulk loads; a nightly schedule is a project decision. | Close; Oracle is event-driven. |
| Person numbers by person type | Example ranges: staff 90000, outsource 50005/50006, temporary 30000. | Automatic person numbers come from one enterprise sequence; Oracle says the person number isn't meant to show the type of relationship. Ranges per type aren't delivered. | Separate ranges need Manual numbering or custom logic. Ask the instructor how the class example was meant. | Different. Open question. |
| Standard working hours defaulting | Enterprise > Legal Entity > Department > Job > Position > Employee (lowest level with a value wins). | Position from Job > Location > Department > Enterprise. Assignment from Position > Job > Location > Department > Legal Employer > Enterprise. | Quote Oracle's order; class leaves out Location. | Different (Location missing in class). |
| Show all fields on Hire an Employee (sandbox lesson) | Use Transaction Design Studio rules on Hire an Employee. | TDS configures responsive pages. Redwood pages use VB Studio Business Rules, the Redwood equivalent. Since 24D/25B some HCM Experience Design Studio validation rules also run on Redwood Hire an Employee. | On a pod with Redwood Hire an Employee, configure it in VB Studio. | Class is right for responsive pages only. Newer training pods are Redwood. |
| Position trees vs HCM position hierarchy | Position tree is one of the three HCM trees; HCM position hierarchy taught for manager sync. | If line managers come from the HCM position hierarchy, Oracle recommends using the hierarchy rather than maintaining position trees. | Pick one approach per customer; with position sync use the hierarchy. | Nuance, not a contradiction. |
| Where the CRP sits | Course 12-step lifecycle: CRP (CRP1 to 3, 'war room', agile) comes after implementation starts (step 7). | OUM PDF: CRP1 in Inception on a demo pod to align users with standard Oracle; CRP2 and CRP3 in Elaboration. | Know both; in an interview describe OUM's version. | Different. |
| Which method is current | OUM. | Oracle's current cloud method is True Cloud Method (successor to OUM). Oracle Cloud Success Navigator provides guidance and milestones; Oracle AI Success Navigator announced Oct 2026. | Say you learned OUM and know TCM replaced it for cloud. | Class is dated. |
| CBAP | 'CBAP: Certified Business Analysis Skills'. | CBAP = Certified Business Analysis Professional, IIBA's senior business analysis certification. | Use the correct expansion. | Class is wrong. |
| Data roles | Prerequisites list roles as Job, Abstract and Data roles. | HCM data role = job role + security profiles; Oracle ships none. Security profiles can also be assigned directly to abstract roles (common for Employee); Oracle advises against assigning them directly to job roles. | Explain data role = job role + security profiles. | Same idea; Oracle adds the direct-assignment option. |
| Position types | Single incumbent (HC 1, FTE), Shared, Pooled, None. | Oracle's loading guide spells out only Single Incumbent (headcount 1, FTE up to 1) and Shared (headcount 1 or more, with FTE). Pooled and None aren't explained there, and the forums show the distinction confuses people. | Explain Single and Shared confidently; test Pooled and None on the pod. | Gap in Oracle's docs. |
| Set-enabled objects | Job, grade, department, location linked to the reference data set; position linked to the business unit. | Same: departments, grades, jobs and locations are set-enabled; positions belong to the BU; grade rates belong to an LDG. |  | Agrees. |
