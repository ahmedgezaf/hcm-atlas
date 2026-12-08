---
id: gh-overview
num: 1
domain: hcm
series: Global HR Implementation Guide
title: Overview: How the Build Runs
subtitle: Scope, the implementation map, and the order an Oracle HCM build follows
hue: 62
minutes: 7
updated: 2026-12-08
source: Global HR Implementation Guide, Draft 15 (Word, with screenshots)
related: method
---
This guide records a Global HR implementation built from scratch on a shared Oracle Fusion Cloud HCM demo pod for a fictional company, AIX. It follows the order of the course lectures. Each step gives the purpose, the navigation, the steps, the values used, screenshots from the pod, and notes on what a consultant would watch for.

Three kinds of note appear in the text. Consultant note: how a consultant would handle it on a real project. Class vs Oracle: where the lecture and the product differ. Example: the AIX values used. Parts D to H end with findings and interview questions. Statements about how Oracle works were checked against Oracle's documentation (docs.oracle.com, 26C/26D) in December 2026.

## How an Oracle HCM Implementation Runs

Every part of this guide is one stage of a real project. The course follows the Oracle Unified Method (OUM) life cycle below; this guide covers the build that happens between solution design and testing.

| # | Stage | What happens |
| --- | --- | --- |
| 1 | Requirements gathering | Workshops with the people who actually do the work, not only managers |
| 2 | Document requirements | The requirements written up for sign-off |
| 3 | Scope approval | The customer approves the scope of work |
| 4 | Solution design | The requirements mapped onto Oracle's features and setups |
| 5 | Design approval | The customer approves the proposed solution |
| 6 | Build | The solution configured on the test instance (Parts A to H of this guide) |
| 7 | CRP (conference room pilot) | Rounds of demos (CRP1, CRP2, CRP3) led by the consultant to show the solution and collect feedback |
| 8 | UAT (user acceptance test) | Key users test with user guides and test scripts |
| 9 | UAT sign-off | Every comment raised in UAT closed with an end-to-end fix |
| 10 | Go-live preparation | The configuration moved to production from deployment documents, and real data loaded |
| 11 | PPT (post-production test) | A test on the production instance before users start |
| 12 | Go-live | Training and support |

- Instances. The customer subscribes per cloud service (offering). Core HCM is measured per hosted employee (every person tracked in the service in the month), not per user. Oracle then sends the instances: usually test and production, sometimes extra development instances. The customer's IT gives the consultant the first super-user sign-in, and the implementation user (A1) is created from it.
- Support after go-live. A free support period, often three months, is common. After it the customer signs a support contract, either for a fixed period or a bank of hours.
- Documents. The ones that matter are the signed requirements and design, the test scripts, the user guides and the deployment documents used to repeat the setup on production.

| Field | Value | Note |
| --- | --- | --- |
| Class vs Oracle | The course handout lists the same twelve stages. Payroll and Absence follow Global HR in the course; this guide covers Global HR. | Scope |

| Part | Covers | Status |
| --- | --- | --- |
| A. Pod access | Implementation user, LDAP sync, offerings, implementation project | Done |
| B. Enterprise structures | Enterprise Structures Configurator, geographies, address formats | Done (ESC steps 1 to 6) |
| C. Enterprise HCM | Dates, numbering, employment model, position synchronization, role provisioning | Done (read only) |
| D. Legal and workforce | Lecture 3: legal entities, LDGs, LRUs, business units, sets, divisions, locations, departments, org tree, actions | Done |
| E. Grades, jobs, positions | Lecture 4: grades, lookups, rates, ladders, progression, jobs, positions, profile options, position tree, flexfields, person types, assignment statuses | Done |
| F. Sandboxes | Sandboxes, HCM Experience Design Studio, Appearance, Structure, Page Composer | Done (not published) |
| G. Security | Lecture 5: role types, Security Console, security profiles, data roles, AOR, user categories, security matrix | Done (lecture content only; pod extras saved separately) |
| H. People management | Lecture 7: name formats and styles, seniority dates, hire, terminate, reverse and rehire (Redwood), mass updates, setup behind everyday changes, data loading | Done (nothing submitted) |
| I. Self-service | Lecture 8 (sections 1 to 5): person search keywords, SSHR prerequisites, manager hierarchy and LDAP processes, Me and My Team | Done (viewed only) |

## Implementation Map

The whole build on one page, in the order it was done. Each row is a phase of the guide; the solid arrows give the order inside it. The numbered dashed lines show where one setup feeds another, which is why the order matters: a grade rate can't exist before its legislative data group, and a security profile can't use a tree that hasn't been built.
