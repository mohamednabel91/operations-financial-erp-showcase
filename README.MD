# Integrated Procurement, Finance & Fleet Management System

## Integrated Operations Workspace | Python & Flask | V3.8.3

An independently developed web application that brings local procurement, petty cash, fleet maintenance and operational reporting into one workspace for multi-project teams.

> Portfolio and product showcase. The source code is closed-source. All screenshots use fictional demonstration data and neutral branding. Live demonstrations and custom deployment inquiries are welcome.

![Administrator overview](screenshots/00_overview.png)

## Overview

The project grew out of practical procurement and financial reconciliation workflows. It is designed to reduce repetitive spreadsheet work, improve visibility across departments and connect material requests with purchasing, receiving and financial records.

Potential use cases include oilfield services, contracting, logistics and other multi-project operational environments.

## Key modules

| Module | Capabilities |
| --- | --- |
| Operations workspace | Administrator overview, approval center, department monitoring and notifications |
| Treasury & petty cash | Invoice tracking, bank and cash reconciliation, treasury cycles, advances, pending payables, partial settlements and outstanding balances |
| Procurement | Material requests, supervisor and administrator reviews, item-level approvals, purchase queues, shopping lists, purchase batches and partial purchasing |
| Receiving & returns | Partial deliveries, accepted quantities, material issues, replacements, supplier returns and actual refund tracking |
| Material catalog | Material codes, reusable records, aliases, historical purchase prices and supplier records |
| Fleet management | Vehicle records, driver assignments, maintenance expenses, workshop history, a per-vehicle repair tracker export and vehicle registration/transfer requests |
| Reporting & analytics | Historical search, spending charts, project and department filters, Excel and PDF exports, gross and net procurement spending |
| Access & governance | Administrator, supervisor and employee roles, employee registration approval, temporary supervisor delegation and audit history |
| Backup & recovery | Manual backups, backup verification and offline restoration tools; scheduled backups require hosting configuration |

## mn Brand and About Window (V3.8.1 - V3.8.3)

The workspace now carries the author's mn brand from brand kit v1.2: the mn mark in the sidebar, the mn lockup on the sign-in page, an mn favicon on every page, and the mark on the developer card in the About window, switching with the light and dark theme.

The About window lists the main features and four contact buttons: GitHub, LinkedIn, WhatsApp and Website. Project names across the interface are neutral ("Project A & Project B").

![About window](screenshots/26_about.png)

## Slate & Khaki Interface (V3.8.0)

A new slate and khaki palette: slate for structure and main actions, khaki for highlights. Light and dark themes both keep WCAG AA text contrast.

- **Sidebar:** collapsible groups, an icon rail with small flyouts for each group, and **Jump to page** (Ctrl K) to filter the links.
- **Pending counts:** links with work waiting show a count, taken from the same figures as the overview.
- **Tables:** amounts right-aligned, project tags and one status badge style across every page.
- **Drop-down lists** follow the selected theme in Chrome and Edge.

## Design System (V3.7.0)

Colours, spacing, type and radius come from one set of design tokens with a light and a dark value for each. Buttons, fields, tables, badges, dialogs and empty states share one component set. The theme follows the system setting until the user picks one, and the choice is remembered.

## Administrator Overview (V3.6.0)

Administrators land on an overview after signing in: bank and cash balances, this month's spending against the same days last month, and how many days the balance lasts at the recent rate. A **Needs your action** list counts everything waiting for a decision and links to each page. A monthly chart splits spending by project, with cards for top categories, fleet maintenance and the procurement pipeline.

The same release added an invoice dialog with calendar date pickers, an **Unpaid to Staff** card and a per-vehicle repair tracker export.

## Procurement workflow

```mermaid
flowchart TD
    A[Employee material request] --> B[Supervisor review]
    B --> C[Administrator review]
    C --> D[Purchase queue]
    D --> E[Purchase batch and invoice]
    E --> F[Receiving]
    F --> G[Accepted materials]
    F --> H[Material issue]
    H --> I[Replacement or return]
    I --> J[Refund tracking where applicable]
```

Requested, approved, purchased and received quantities are tracked separately. Estimated costs are distinguished from actual financial transactions. Refunds are tracked separately from purchases until received.

For example, a request for 100 safety gloves can be purchased 60 at a time. Receiving then records how many were accepted, how many had issues and how many are still awaiting delivery, and a return for the affected units stays as a pending refund until the money arrives.

## Interface showcase

The following screenshots illustrate selected workflows using fictional data. The complete gallery is available in the [screenshots folder](screenshots/).

### Finance and operations

| Invoices | Bank and cash |
| --- | --- |
| ![Invoices](screenshots/01_financial_overview.png) | ![Bank and cash](screenshots/04_treasury_reconciliation.png) |

| Fleet management | Analytics |
| --- | --- |
| ![Fleet management](screenshots/06_fleet_management.png) | ![Analytics and charts](screenshots/09_analytics_charts.png) |

### Procurement

| Material requests | Purchase queue |
| --- | --- |
| ![Material requests](screenshots/10_material_requests.png) | ![Purchase queue](screenshots/11_purchase_queue.png) |

### Access and administration

| User management | Audit history |
| --- | --- |
| ![User management](screenshots/17_user_management.png) | ![Audit history](screenshots/19_audit_history.png) |

| Sign in | Dark theme |
| --- | --- |
| ![Sign in](screenshots/21_login_screen.png) | ![Overview in the dark theme](screenshots/24_overview_dark.png) |

## Technology stack

| Layer | Technology |
| --- | --- |
| Backend | Python, Flask |
| Database | SQLite, SQL |
| Frontend | HTML, Jinja2, CSS, JavaScript, Tailwind CSS (layout) |
| Charts | Chart.js |
| Excel and PDF reporting | OpenPyXL, ReportLab |
| Testing | pytest smoke tests with seeded demo data |
| Deployment | WSGI; hosted trial on PythonAnywhere |

## Project status and repository scope

**Version:** V3.8.3 - Portfolio demonstration of the current application.

The system remains under active development. Core workflows have been tested in a hosted trial environment. The portfolio demonstration is separate from operational data and does not imply formal organizational adoption.

This repository contains documentation and demonstration screenshots only. Full source code, databases, credentials, production configuration, real employee and supplier records, and company financial data are excluded from the showcase.

## Version History

### V3.8.3 - About links

- Four contact buttons in the About window (GitHub, LinkedIn, WhatsApp, Website), a new developer title and neutral project naming in the top bar, Overview and tab titles

### V3.8.2 - mn brand logo

- mn logo in the sidebar, sign-in page and About window, and an mn favicon on every page

### V3.8.1 - Developer logo

- Developer logo in the About window, matching the light and dark themes

### V3.8.0 - Slate & Khaki

- Slate and khaki palette, collapsible sidebar with an icon rail, page search and pending counts, cleaner tables and themed drop-down lists

### V3.7.0 - Design System

- Design tokens with light and dark values, shared components and WCAG AA contrast across pages

### V3.6.0 - Workspace Refresh

- Administrator overview, invoice dialog with date pickers, Unpaid to Staff card, vehicle repair tracker export and automated smoke tests

### V3.5.1 - Final polish preview

- Refined material cards, receiving and refund progress, purchase quantity visibility and procurement report summaries

### V3.5.0 - Interface update

- Consistent summary cards, status indicators, search filters and tables across procurement, staff and account pages; light and dark themes

## Contact

For a demo, custom workflow automation or commercial inquiries:

- **Author:** Mohamed Nabel - Procurement, Operations & Python Application Development
- **LinkedIn:** [Mohamed Nabel Abdeldayem](https://www.linkedin.com/in/mohamed-nabel-abdeldayem-b80174a5)
- **GitHub:** [mohamednabel91](https://github.com/mohamednabel91)
- **Website:** [mohamed-nabel.pages.dev](https://mohamed-nabel.pages.dev)
- **Location:** Kuwait (GCC & remote inquiries welcome)

© 2026 Mohamed Nabel. All rights reserved.
