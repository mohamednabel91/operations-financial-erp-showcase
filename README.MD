# Integrated Procurement, Finance & Fleet Management System

## Integrated Operations Workspace | Python & Flask | V4.1.1

An independently developed web application that brings local procurement, petty cash, fleet maintenance and operational reporting into one workspace for multi-project teams.

> Portfolio and product showcase. The source code is closed-source. All screenshots use fictional demonstration data and neutral branding. Custom deployment inquiries are welcome.

**[Open the live demo](https://mohamednabel91.pythonanywhere.com/?from=github)**: pick one of seven roles and look around. No account or password, sample data, read-only.

[![First page of the live demo with a card for each of the seven roles](screenshots/35_demo_roles.png)](https://mohamednabel91.pythonanywhere.com/?from=github)

## Overview

The project grew out of practical procurement and financial reconciliation workflows. It is designed to reduce repetitive spreadsheet work, improve visibility across departments and connect material requests with purchasing, receiving and financial records.

Potential use cases include oilfield services, contracting, logistics and other multi-project operational environments.

## Key modules

| Module | Capabilities |
| --- | --- |
| Operations workspace | A first page for each role, approval center, department monitoring and notifications |
| Petty cash fund | Authorized fund with a balanced journal, invoices, expense reports, cheques and replenishment, advances, pending payables, partial settlements and reconciliation with the bank and the cash |
| Procurement | Material requests, supervisor and project manager approval, supplier register, central queue with assignment to officers, quotations with price comparison, spending limit, external purchase orders and partial purchasing |
| Receiving & returns | Partial deliveries, accepted quantities, material issues, replacements, supplier returns and actual refund tracking |
| Material catalog | Material codes, reusable records, aliases and historical purchase prices |
| Fleet management | Vehicle records, driver assignments, maintenance expenses, workshop history, a per-vehicle repair tracker export and vehicle registration/transfer requests |
| Reporting & analytics | Historical search, spending charts, project and department filters, supplier performance, Excel and PDF exports, and a reconciliation of purchasing with the expense ledger |
| Access & governance | Seven roles, authenticator sign-in for management accounts, project and department access, temporary delegation between managers and audit history |
| Backup & recovery | Manual backups, backup verification and a restore that closes every account until the CEO signs in again; scheduled backups require hosting configuration |

## Public Demo (V4.1.0 - V4.1.1)

The [live demo](https://mohamednabel91.pythonanywhere.com/?from=github) opens on a card for each role, and one click enters the application as that person: Procurement Manager, CEO, Project Manager, Procurement Officer, Supervisor, Employee or IT Administrator.

- **Nothing can be saved:** the server refuses every save in one place, and the database itself is opened read-only. Excel and PDF downloads work.
- **Sample data for the main pages:** about ten weeks of requests, quotations, purchases, petty cash and vehicle records, all invented.
- **Separate from a working installation:** the demo has its own kind of database, and a normal installation refuses to open it.
- **Visits are counted as daily totals only,** without names or addresses.

V4.1.0 also cancels an employee request when its invoice is deleted, with a required reason the employee can see, and fits every page to a phone screen.

V4.1.1 polishes the demo: the current month always has expenses to look at, forms can be tried without an authenticator code, and each role starts with a short list of notifications. The fleet list shows the project under the plate number.

## Enterprise Workflow (V4.0.0)

The largest change since the first version. Three roles became seven, each with its own pages and authority, and nobody approves their own transaction without a recorded exception.

**Quotations.** An officer collects quotations for the items assigned to them, three suppliers for each item by default. The application compares them by item and for the whole request, and marks the lowest price. The Procurement Manager reviews, the Project Manager decides, and the purchase is then held to the approved supplier, prices and quantities.

![Quotations of three suppliers compared by item, with the lowest and the chosen one marked](screenshots/28_quotation_comparison.png)

**Petty cash fund.** The CEO sets an authorized amount. Every payment, advance and refund is a balanced entry, and amounts are stored as whole fils, so totals agree to the last one. Expense reports are decided expense by expense and replenished by cheques.

![Petty cash fund with balances, open items and the journal reconciliation](screenshots/30_petty_cash_fund.png)

- **Spending limit:** one cumulative limit for each material request. Above it, the CEO authorizes the purchase or it moves to an external purchase order.
- **Suppliers:** an officer proposes a supplier, and the Procurement Manager decides.
- **Delegation:** a manager can hand over named approvals for a limited time. The CEO approves it and can revoke it.
- **Authenticator sign-in** for the five management roles, with a fresh code for sensitive changes.
- **Projects** are added, renamed, closed and archived in the application.

## mn Brand and About Window (V3.8.1 - V3.8.3)

The workspace now carries the author's mn brand from brand kit v1.2: the mn mark in the sidebar, the mn lockup on the sign-in page, an mn favicon on every page, and the mark on the developer card in the About window, switching with the light and dark theme.

The About window lists the main features and four contact buttons: GitHub, LinkedIn, WhatsApp and Website. Project names across the interface are neutral.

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

An overview became the first page after signing in, and since V4.0.0 each role has its own. It shows bank and cash balances, this month's spending against the same days last month, and how many days the balance lasts at the recent rate. A **Needs your action** list counts everything waiting for a decision and links to each page. A monthly chart splits spending by project, with cards for top categories, fleet maintenance and the procurement pipeline.

The same release added an invoice dialog with calendar date pickers, an **Unpaid to Staff** card and a per-vehicle repair tracker export.

## Procurement workflow

```mermaid
flowchart TD
    A[Employee material request] --> B[Supervisor review]
    B --> C[Project Manager approval]
    C --> D[Central queue, assigned to an officer]
    D --> E[Quotations, review and approval]
    E --> F{Within the spending limit?}
    F -->|Yes, or authorized by the CEO| G[Purchase invoice and financial approval]
    F -->|No| H[External purchase order]
    G --> I[Receiving]
    I --> J[Accepted materials]
    I --> K[Material issue]
    K --> L[Replacement or return]
    L --> M[Refund tracking where applicable]
```

Requested, approved, purchased and received quantities are tracked separately. Estimated costs are distinguished from actual financial transactions. Refunds are tracked separately from purchases until received.

For example, a request for 100 safety gloves can be purchased 60 at a time. Receiving then records how many were accepted, how many had issues and how many are still awaiting delivery, and a return for the affected units stays as a pending refund until the money arrives.

## Interface showcase

The following screenshots illustrate selected workflows using fictional data. The complete gallery is available in the [screenshots folder](screenshots/).

### A first page for each role

| Procurement Manager | CEO |
| --- | --- |
| ![Overview of the Procurement Manager](screenshots/00_overview.png) | ![Overview of the CEO](screenshots/34_ceo_overview.png) |

### Finance and operations

| Invoices | Expense reports |
| --- | --- |
| ![Invoices](screenshots/01_financial_overview.png) | ![Expense reports with their decisions](screenshots/29_expense_reports.png) |

| Fund reconciliation | Analytics |
| --- | --- |
| ![Fund reconciliation](screenshots/04_treasury_reconciliation.png) | ![Analytics and charts](screenshots/09_analytics_charts.png) |

| Approval center | Fleet management |
| --- | --- |
| ![Approval center](screenshots/02_approval_center.png) | ![Fleet list with the repair history of one vehicle](screenshots/06_fleet_management.png) |

### Procurement

| Material requests | Central queue |
| --- | --- |
| ![Material requests](screenshots/10_material_requests.png) | ![Central queue with assignment to officers](screenshots/32_central_queue.png) |

| Receiving | Procurement reports |
| --- | --- |
| ![Receiving](screenshots/12_receiving.png) | ![Procurement reports](screenshots/15_procurement_reports.png) |

### Access and administration

| User management | Audit history |
| --- | --- |
| ![User management](screenshots/17_user_management.png) | ![Audit history](screenshots/19_audit_history.png) |

| Delegations | Dark theme |
| --- | --- |
| ![Delegations waiting for the CEO and in force](screenshots/18_delegations.png) | ![Overview in the dark theme](screenshots/24_overview_dark.png) |

## Technology stack

| Layer | Technology |
| --- | --- |
| Backend | Python, Flask |
| Database | SQLite, SQL |
| Frontend | HTML, Jinja2, CSS, JavaScript, Tailwind CSS (layout) |
| Charts | Chart.js |
| Excel and PDF reporting | OpenPyXL, ReportLab |
| Testing | pytest with synthetic data, Ruff, and GitHub Actions on Windows and Ubuntu |
| Deployment | WSGI; public demo on PythonAnywhere |

## Project status and repository scope

**Version:** V4.1.1 - Portfolio demonstration of the current application.

The system remains under active development. Core workflows are tested with synthetic data, and the public demo runs on PythonAnywhere. The portfolio demonstration is separate from operational data and does not imply formal organizational adoption.

This repository contains documentation and demonstration screenshots only. Full source code, databases, credentials, production configuration, real employee and supplier records, and company financial data are excluded from the showcase.

## Version History

### V4.1.1 - Demo Polish

- Demo data with expenses in the current month, demo forms that can be sent without an authenticator code, fewer unread notifications and a clearer fleet list

### V4.1.0 - Public Demo

- Live read-only demo with a card for each of the seven roles, invented data and an anonymous visit counter; deleting an invoice that came from a request cancels the request with a reason; every page fits a phone

### V4.0.0 - Enterprise Workflow

- Seven roles with authenticator sign-in, projects managed in the application, supplier register, quotations with price comparison and approval, spending limit, external purchase orders, petty cash fund with a journal in whole fils, expense reports, delegation and a secure restore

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
