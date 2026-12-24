# SIC Freelance Project Hub

![Python](https://img.shields.io/badge/Python_3.8+-3776AB?style=flat-square&logo=python&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-CLI-4D4D4D?style=flat-square)
![Dependencies](https://img.shields.io/badge/Dependencies-none-2EA043?style=flat-square)

A command-line freelance marketplace. Clients post projects, freelancers pick up work that matches their skills, and the system handles milestones, invoices, commission, and payments.

Built as the Chapter 3 capstone for **Samsung Innovation Campus (SIC)**: *Effective Python Programming: Functions, Closures, and Classes*.

## How it works

```mermaid
flowchart LR
    A[Client posts a project] --> B[Freelancer picks a match]
    B --> C[Milestones submitted]
    C --> D{Client review}
    D -- Rejected --> C
    D -- Approved --> E[Invoice with commission]
    E --> F[Payments recorded]
```

## Features

| Clients | Freelancers | Admins |
|---|---|---|
| Create, update, and delete projects | Browse projects by skill | Manage users, projects, and milestones |
| Approve or reject milestones | Submit milestones for review | Set the commission rate |
| View invoices and payments | Track earnings | View the dashboard, reports, and audit log |

**Across the system**
- Project health tracking: On Track, At Risk, Late, or Completed
- Partial payments, checked against the remaining balance
- Access control on every project, milestone, invoice, and payment
- Text report export for each role
- Automatic saving to JSON

## Getting started

```bash
git clone https://github.com/CybrAdm/SIC-Freelance-Project-Hub.git
cd SIC-Freelance-Project-Hub
python main.py
```

The `data/` folder includes one admin, two clients, two freelancers, and sample projects, so you can explore every status straight away.

## Python concepts in use

| Concept | Where |
|---|---|
| Inheritance and polymorphism | `Client` and `Freelancer` extend `User` and override its methods |
| Closures | The commission calculator keeps its rate private and updates it with `nonlocal` |
| Regular expressions | Validation of IDs, names, emails, phone numbers, and dates |
| Custom exceptions | Nine business-specific errors, such as paying more than is owed |
| Iterator protocol | `ProjectIterator` walks through projects one at a time |
| `map`, `filter`, `reduce` | Reports, totals, and filtered lists |

## Business rules

- A project needs an assigned freelancer before it can be invoiced, and it is invoiced only once.
- A freelancer can hold up to three active projects.
- Milestones cannot add up to more than the project budget.
- Login allows three attempts.

## Project structure

```
SIC-Freelance-Project-Hub/
├── main.py            # entry point
├── classes.py         # domain classes and exceptions
├── manager.py         # business logic and storage
├── validators.py      # input validation
├── menus/             # one module per role or feature
├── data/              # JSON storage and sample data
└── reports/           # exported reports
```

## Limitations

- One user at a time. Sharing the same `data/` folder between running copies is not supported.
- Skill matching needs the exact skill name.
- Passwords are stored as plain text, so use demo data only.
- There is no automated test suite yet.

## Contributors

[Adam Ahmed Abdelbaset](https://github.com/CybrAdm) and [everyone who contributed](https://github.com/CybrAdm/SIC-Freelance-Project-Hub/graphs/contributors).
