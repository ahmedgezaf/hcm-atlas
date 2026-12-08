---
id: gh-f-sandboxes
num: 7
domain: hcm
series: Global HR Implementation Guide
title: Part F: Sandboxes and Page Customization
subtitle: Sandboxes, the HCM Experience Design Studio, and publishing safely on a shared pod
hue: 262
minutes: 20
updated: 2026-12-08
source: Global HR Implementation Guide, Draft 15 (Word, with screenshots)
related: extend
---
Out of the box, Oracle hides many fields on its pages, including some that become mandatory later in the project, such as the position code on the position page or several fields on Hire an Employee. Before the first CRP session the consultant opens every page the customer will see and makes all fields visible, so the customer can decide what to keep. The customer's decisions are then applied in a second round of customization. All of this is done inside a sandbox.

## F1. What a Sandbox Is

A sandbox is a private copy of the application's configuration layer. Changes you make inside it are seen only by users who enter that sandbox. When the work is approved, the sandbox is published and the changes go live for everyone.

| Term | Meaning |
| --- | --- |
| Publishable | Set to Yes for a sandbox whose changes are meant to go live. A non-publishable sandbox is for testing only. |
| Tools | The customization tools activated in the sandbox. A tool that isn't activated opens in read-only mode (the warning you see on the flexfield pages). |
| Edit mode | You are inside the sandbox and your changes are saved to it. |
| Refresh needed | Another sandbox was published after yours was created. Refresh brings your sandbox up to date before you can add tools or publish. |

**Good to know**

- Sign out to see it. Other users see published changes after they sign out and back in.
- Before updates. Publish or delete sandboxes before a quarterly update; an unpublished sandbox can't be published afterwards.

## F2. Creating and Entering a Sandbox

**Navigation:** Click your user name → Settings and Actions → Edit Pages → Activate a sandbox (opens the Sandboxes page)

The Sandboxes page lists every available sandbox with its context, whether it is publishable, the tools active in it and an Enter Sandbox arrow. Published and Deleted Sandboxes have their own tabs. On the pod, NVAIX.SANDBOX has Appearance, Structure, HCM Experience Design Studio and Data Security active, but not Flexfields. That is why the flexfield pages open read-only inside it: a tool must be active in the sandbox before its pages can be edited.

1. On the Sandboxes page click Create Sandbox.
1. Enter the name (AIX uses NVAIX.SANDBOX) and set Publishable to Yes.
1. Tick the tools you need under Active. For an HCM implementation activate at least the four below, plus Flexfields if DFFs will be changed in the sandbox.
1. Click Create and Enter. The banner at the top of every page now shows the sandbox name, the tools and Sandbox Mode: Edit.

| Tool | Used for | Example |
| --- | --- | --- |
| HCM Experience Design Studio | Responsive pages: show or hide regions and fields, make fields required, restrict list values, by rule. Redwood pages are configured with Business Rules in Visual Builder Studio instead | Hire an Employee |
| Appearance | Look and feel: theme, logo, cover image, colors, home page sections | Company logo and colors |
| Structure | Navigator and springboard: hide, show and reorder work areas and icons, with conditions | Hide Payroll from line managers |
| Page Composer | Classic (ADF) pages and train-stop wizards | New Person |

Oracle is moving every classic page to Redwood. Today some pages exist only in classic mode, some only as responsive or Redwood pages, and some in both. So a project usually needs both HCM Experience Design Studio and Page Composer. The Flexfield tool is also activated in the sandbox when DFF changes are made there.

**Good to know**

- Publishable No is final. A sandbox created as not publishable can be used for testing only.
- Sign out and in each time you create, enter, publish or leave a sandbox.

## F3. Working Inside the Sandbox

Once you enter a sandbox, a yellow bar sits above the global header on every page. It shows the sandbox name (its menu lets you leave, publish or open the detail page), the Tools menu with only the tools activated in this sandbox, a Refresh Needed warning when another sandbox has been published since yours was created, and Sandbox Mode: Edit on the right. Add More in the Tools menu activates another tool without leaving the sandbox. Greyed-out tools (Data Security here) are active but can't be opened until the sandbox is refreshed.

**Good to know**

- Close Page Composer before testing in the sandbox, or you are still in edit mode.
- One person per sandbox. Several people working in the same sandbox at once cause conflicts.

## F4. HCM Experience Design Studio

This is the main tool for HCM page work. It is also reachable without the sandbox bar from My Client Groups > Quick Actions > HCM Experience Design Studio (or Navigator > Configuration), but changes still need an active sandbox with this tool. The left panel lists what the studio can configure:

| Area | What you can do with it |
| --- | --- |
| Transaction Design Studio | Rules on responsive actions (Hire an Employee, Promote, Change Assignment, Add Absence and others): show or hide regions and fields, make them required, by role, legal employer, country, BU or action. The main tool for the CRP baseline. |
| Autocomplete Rules | Business rules on objects such as Address, Assignment or Person: default a value, validate input and raise an error or warning, without code. Example on the pod: a validation rule on Address Line 3. |
| Person Spotlight | Choose which cards and sections appear on the Person Spotlight page. |
| Landing Page Background Images | Upload background images for the Redwood landing pages. |
| Digital Assistant Configuration | Set up the HCM digital assistant skills. |
| Search Configuration | Control which attributes the person search uses and displays. |
| Event Conditions | Conditions that trigger events, for example for journeys and notifications. |
| AI Configurator | Turn on and configure the AI features in HCM pages. |

### Transaction Design Studio: the rule list

Pick the Action. The page lists the customer rules for that action and, below them, the Delivered Rules from Oracle (localization rules you can view but not edit). Each rule shows whether it is active, up and down arrows that set its order, and a menu to duplicate or delete it. When several active rules match the same user, the order decides which one wins, so keep the general rule at the bottom and specific ones (for example by country) above it. View Configuration Report prints every setting of every rule.

**Navigation:** In the sandbox: Tools → HCM Experience Design Studio → Transaction Design Studio → Action: Hire an Employee → Add

### Basic Details: who the rule applies to

Name and description identify the rule. The criteria are Role Name, Legal Employer, Country, Business Unit and Action (here Hire); depending on the page, Worker Type and Legislative Data Group are also offered. Every criterion you leave empty means all values, so a rule with nothing filled in applies to everyone. Role Name is the one used most: 'apply this rule to' a role means only users holding that role see this version of the page. The Active box switches the rule on or off without deleting it.

### Show or Hide Regions

Every region of the page is listed in the order it appears. Each one has a Required setting and a Visible setting. Greyed-out regions, such as When and Why, Personal Details and Employment Details, are mandatory and can't be hidden. Show questionnaire page controls the opening question page. The pencil on a region lets you rename it or add guidance text. The AIX rule had Legislative Info, Additional Assignment Info, Weekly Working Hours, Document Records and Additional Content set to Not visible; for the CRP baseline they were all set to Visible and the rule was saved in the sandbox.

### Page Attributes and Available Attributes

Page Attributes works one region at a time: choose the Region, then set each field to Visible or Not visible and Required or Not required. Fields Oracle requires are greyed out. Available Attributes does the same for extra data sources, such as Citizenship Info, including fields that are hidden by default and DFF segments. In both, go through every region and data source and make every field visible before the CRP. Hidden mandatory fields are the commonest cause of hire errors that look like setup problems.

Save and Close, then open Hire an Employee inside the sandbox to check the result. Sign in as a user with the rule's role when the rule is role-based.

> **Consultant note.** Some Redwood pages use the newer Journey mode, a guided page with videos or instructions for the user (for example Add Absence). Pages built in Visual Builder Studio are customized there rather than in Design Studio. After the CRP, create a second rule for each role that hides the regions the customer doesn't use, and leave the all-visible rule at the bottom of the list for administrators.

**Good to know**

- No new fields. Design Studio hides, shows or requires existing fields; it can't add new ones. New fields come from flexfields (E9).
- Redwood pages. Redwood pages use Visual Builder Studio rules instead.

## F5. Appearance

Appearance opens the Redwood Appearance Themes page. Each card is a theme; the one marked Applied is in use in this sandbox. Create Theme starts a new one, where you set the logo and cover image (from a file, a URL or Oracle's predefined images), the colors, and which home page sections show: News Feed, Things to Finish, News and Announcements. Older classic themes are managed through the Go to classic themes link. Applying a theme inside a sandbox affects only that sandbox until it is published.

**Good to know**

- Sandbox name. For Redwood themes, use a sandbox name without spaces or special characters.

## F6. Structure

Structure opens Navigation Configuration, the list of every group and page in the Navigator and on the springboard. The Navigator and Springboard columns show where each item appears, and the Order arrows move it up or down. Expand a group to work on its pages. Create adds a new group, page or link.

Opening a group shows two tabs. Page holds the name, icon and Show on Navigator setting: Yes, No, or an EL Expression written in the Expression Editor, for example to show the item only to users with a given role. Quick Actions lists the quick actions in that work area, each with the same visibility settings.

> **Consultant note.** Hiding a work area in Structure only removes the link. It is not security. A user without the function privilege can't open the page anyway, and a user with it can still reach it another way. Structure tidies the menu; roles decide access (Part G).

**Good to know**

- Custom entries only. Links can be changed only on custom menu entries; Oracle's entries can be renamed or hidden.

## F7. Page Composer

Page Composer is used for classic pages, for example the New Person wizard with its train stops. Inside the sandbox open the page, then Settings and Actions > Edit Pages. You can show, hide and reorder components and set fields to required or read-only, at Site level (the Job Role layer is only supported on CRM pages; for role-specific display on HCM pages use Transaction Design Studio rules). It covers the same kind of changes as Design Studio, but for the older page technology. Page Composer is not active in NVAIX.SANDBOX, so add it with Tools > Add More before using it.

**Good to know**

- Site level for HCM. On HCM pages Page Composer works at Site level only.
- Undo. Reset Page returns a page to its delivered state.

## F8. Publishing and Good Practice

- Test everything inside the sandbox first, signing in as a user with the target role where rules depend on it.
- Keep one sandbox per piece of work (CRP baseline, DFFs, appearance). That makes publishing and reverting easier to manage.
- Refresh before publishing if the sandbox shows Refresh Needed.
- Publish only with the environment owner's agreement. On the shared dev36 pod AIX sandboxes stay unpublished.
- Move published configurations to the next environment with a migration set (Configuration Set Migration), not by re-keying them; record them in the configuration workbook too. Publish or delete open sandboxes before each patch or upgrade.

**Why customize pages before the CRP?**

Oracle hides many fields, some mandatory later; showing them all lets the customer decide what to keep

**Can you undo a published sandbox?**

No. Create a new sandbox and reverse the change there

**Design Studio vs Page Composer?**

Transaction Design Studio for responsive pages, Page Composer for classic pages, Visual Builder Studio business rules for Redwood pages

**What does an empty rule criteria mean in Design Studio?**

The rule applies to everyone

**Is hiding a menu item in Structure a security control?**

No. Access comes from roles and privileges
