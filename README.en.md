# OPS Tool — case study

🇧🇷 [Português](README.md) · 🇬🇧 **English**

![OPS Tool — operations system built with AI](docs/capa/capa-en.png)

Internal operations system for a design and development agency. It brings the team, contracts, hours and project schedules into one place, reading data from ClickUp, Slack and Google Drive and sending automatic alerts back to the team.

> **About this repository:** the system belongs to the company and runs in production from a private repository. This is the **case study**: the problem, the solution, the decisions and my role, with no code and no client or personal data. The screens shown use fictitious data.

---

## The problem

Project operations relied on spreadsheets and manual checks in ClickUp:

- **Hours:** checking whether each person logged the expected hours for the period was done by hand, one person at a time.
- **Contracts:** sold, planned and executed hours lived in different places, so an over-budget project only showed up at closing.
- **Management hours:** passing management hours on to open-contract projects required spreadsheet calculations and logging time entries in ClickUp by hand.
- **Process:** following up on each project's stages (briefing, immersion, versioning, closing) depended on someone remembering.
- **Time logging:** each person had to open ClickUp, find the task and log time entries one by one.

## The solution

A web application with corporate e-mail login, **19 screens in 7 groups** and access controlled by department.

| Area | What it solves |
| --- | --- |
| **My time entries** | Each person builds the day's list of time entries and sends it all to ClickUp in one click, with a note. The note can come pre-filled from the comments the person wrote on the task that day. |
| **HR panel** | Team records synced with ClickUp and Slack; expected vs. logged hours, discounting holidays, days off and recess; follow-ups on Slack. |
| **Projects** | Contract records (the source for every screen); Sold vs. Executed Hours with alerts by area; monthly cap tracking; the team's Weekly Allocation with daily occupancy. |
| **Processes** | Each project's process stages read from Google Drive folders; automatic follow-ups; a weekly summary of each project generated from its Slack channel. |
| **Hours management** | A 5-step wizard that calculates how management hours are redistributed by weight and logs them in ClickUp, with history, approval and undo. |
| **Finished projects** | History of every delivered project, with hours, sold hours and margin. |
| **Settings** | Integrations, ClickUp sync, access matrix (No access / View / Edit by department, with per-person exceptions) and backup. |

### Automated routines

| Routine | Frequency |
| --- | --- |
| ClickUp structure and sold hours | Every 6 hours |
| Project time entries | Once a day |
| Sold vs. Executed Hours PDF report on Slack | Monday, 9:30 a.m. |
| Weekly follow-up on process stages | 10 a.m. on the business day the last one turns 7 days old |
| Weekly project summary | Friday, 5 p.m. |
| System backup | Every day |

## Architecture

```mermaid
flowchart LR
    U[Team in the browser] --> F[Frontend<br/>React 19 + TypeScript]
    F --> A[API<br/>Java 17 + Spring Boot]
    A --> DB[(PostgreSQL<br/>local copy of ClickUp)]
    A <--> CU[ClickUp<br/>members, tasks, hours, time entries]
    A --> SL[Slack<br/>alerts, follow-ups, reports]
    A --> GM[Gmail<br/>follow-up e-mails]
    A --> GD[Google Drive<br/>project folders]
```

- **Local copy of ClickUp:** every screen reads from a copy synced into PostgreSQL, so the system keeps working even when ClickUp is down, and queries stay fast.
- **Controlled writes:** ClickUp only receives time entries from two flows (My time entries and Redistribution), always checked before sending.
- **Messages with review:** every manual Slack message is shown first and only goes out after confirmation.

## Stack

- **Frontend:** React 19, TypeScript, Tailwind CSS, TanStack, Zustand, Vite
- **Backend:** Java 17, Spring Boot, Maven
- **Database:** PostgreSQL (versioned migrations)
- **Integrations:** ClickUp API, Slack (custom app), Gmail, Google Drive
- **Tests:** JUnit on the backend, Vitest on the frontend
- **Infrastructure:** Docker, Linux server, automatic deploy on every merge
- **Development:** Claude Code (vibe coding), Git and GitHub

## How the project evolved

1. **Prototype (Sep 2026):** I started with a React + Vite prototype connected to ClickUp to handle the redistribution of management hours, with a lock that blocked any write to ClickUp until the rule was validated.
2. **Local tool (Sep–Oct 2026):** the prototype gained new screens (hours tracking, contracts, weekly summary) and went into daily use, still storing data in the browser.
3. **Migration to the production system (Oct 2026):** together with the developer responsible for the codebase, we migrated screen by screen to Java/Spring + PostgreSQL + React, with one branch and one pull request per feature. The switch happened on Oct 25, 2026.
4. **Continuous evolution (Oct–Nov 2026):** more than 100 pull requests and more than 220 documented product decisions, each one with its reason and the rule it changes.

## Built with AI (vibe coding)

I built this system with **vibe coding**, using **Claude Code** as my programming partner. I led the product and the AI wrote the code. In practice:

- **I define the what and the why:** I gather the pain points with the operations team, write the business rules, decide how each screen behaves and record every product decision.
- **The AI implements:** it writes the frontend and backend code, the migrations and the tests, and opens one pull request per feature.
- **I validate before production:** I test every delivery in the system, compare it with what operations needs and only then approve the merge.
- **Security from the start:** tokens kept out of the repository, ClickUp writes locked until the rule was validated, and no message sent without review.

The result: from prototype to a production system used by the whole team in about two months.

## My role

- Understanding the problem with the operations team and turning each pain point into a clear business rule.
- Designing and building the features, from the prototype to the migration to the production system.
- Writing the specifications and recording the product decisions.
- Integrating ClickUp, Slack, Gmail and Google Drive.
- Validating each delivery with the people who use it and monitoring the system in production.

## Key decisions

- **One source of truth:** the contract records drive every screen; changing a contract's status or type there changes what shows up everywhere else.
- **Protect the real data:** time entries that received redistributed hours cannot be edited; the system keeps the original duration so reports count only real hours.
- **Automate without surprises:** routines that send messages run once a day, show what they will send and always have a button to run them on demand.
- **Least access:** each page has a level per department; the menu only shows what the profile can see.

## Screens

Screenshots of the production system. Names of people, clients and projects were replaced with fictitious names or blurred. The interface is in Portuguese.

### My time entries (Meus clocks)
Each person builds the day's time entries and sends them all to ClickUp in one click; the calendar shows each day's hours, holidays and days off.

![My time entries](docs/imagens/meus-clocks.jpg)

### Sold vs. Executed Hours (Horas Vendidas x Executadas)
Compares sold, planned and executed hours for each project, with an alert by area when a project goes over budget.

![Sold vs. Executed Hours](docs/imagens/horas-vendidas.jpg)

### Weekly Allocation (Alocação Semanal)
The team's official schedule, with each day's occupancy (under-allocated, full, overloaded).

![Weekly Allocation](docs/imagens/alocacao-semanal.jpg)

### Redistribute Time Entries (Redistribuir Clocks)
A 5-step wizard that calculates the average weight of each list and logs the redistribution in ClickUp.

![Redistribute Time Entries](docs/imagens/redistribuir-clocks.jpg)

---

**Darling Cristiane** · [GitHub](https://github.com/Darlingcris)
