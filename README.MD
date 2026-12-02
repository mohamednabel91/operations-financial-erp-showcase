# Integrated Procurement, Finance & Fleet Management System

**Integrated Operations Workspace | Python & Flask | V3.5.1**

An independently developed web application that brings local procurement, petty cash, fleet maintenance and operational reporting into one workspace for multi-project teams.

> Portfolio and product showcase. The source code is closed-source. All screenshots use fictional demonstration data and neutral branding. Live demonstrations and custom deployment inquiries are welcome.

![Financial overview](screenshots/01_financial_overview.png)

## Overview

The project grew out of practical procurement and financial reconciliation workflows. It is designed to reduce repetitive spreadsheet work, improve visibility across departments and connect material requests with purchasing, receiving and financial records.

Potential use cases include oilfield services, contracting, logistics and other multi-project operational environments.

## Key modules

| Module | Capabilities |
| --- | --- |
| Operations workspace | Overview, approval center, department monitoring and notifications |
| Treasury & petty cash | Invoice tracking, bank and cash reconciliation, treasury cycles, advances, pending payables, partial settlements and outstanding balances |
| Procurement | Material requests, supervisor and administrator reviews, item-level approvals, purchase queues, shopping lists, purchase batches and partial purchasing |
| Receiving & returns | Partial deliveries, accepted quantities, material issues, replacements, supplier returns and actual refund tracking |
| Material catalog | Material codes, reusable records, aliases, historical purchase prices and supplier records |
| Fleet management | Vehicle records, driver assignments, maintenance expenses, mileage, workshop history and vehicle registration/transfer requests |
| Reporting & analytics | Historical search, spending charts, project and department filters, Excel and PDF exports, gross and net procurement spending |
| Access & governance | Administrator, supervisor and employee roles, employee registration approval, temporary supervisor delegation and audit history |
| Backup & recovery | Manual backups, backup verification and offline restoration tools; scheduled backups require hosting configuration |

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

### Example: from request to refund

The demonstration includes a request for 100 safety gloves, of which 60 are purchased at KWD 1.500 per unit. The receiving workspace shows 40 accepted, 5 with reported issues and 15 awaiting delivery. A return is recorded for the 5 affected units, with KWD 7.500 pending refund. This illustrates how procurement, receiving and financial records relate to one another.

## Interface showcase

The following screenshots illustrate selected workflows using fictional data. The complete gallery is available in the [screenshots folder](screenshots/).

### Finance and operations

| Treasury reconciliation | Fleet management |
| --- | --- |
| ![Treasury reconciliation](screenshots/04_treasury_reconciliation.png) | ![Fleet management](screenshots/06_fleet_management.png) |

### Procurement and receiving

| Material requests | Purchase queue |
| --- | --- |
| ![Material requests](screenshots/10_material_requests.png) | ![Purchase queue](screenshots/11_purchase_queue.png) |

| Receiving and partial delivery | Returns and refunds |
| --- | --- |
| ![Receiving](screenshots/12_receiving.png) | ![Returns and refunds](screenshots/16_returns_refunds.png) |

### Catalog and reporting

| Material catalog | Procurement reports |
| --- | --- |
| ![Material catalog — dark mode](screenshots/13_material_catalog_dark.png) | ![Procurement reports](screenshots/15_procurement_reports.png) |

### Access and system administration

| Employee registration | Backup center |
| --- | --- |
| ![Employee registration](screenshots/22_employee_registration.png) | ![Backup center](screenshots/20_backup_restore.png) |

The interface also supports light and dark themes.

## Technology stack

| Layer | Technology |
| --- | --- |
| Backend | Python, Flask |
| Database | SQLite, SQL |
| Frontend | HTML, Jinja2, CSS, JavaScript |
| Charts | Chart.js |
| Excel and PDF reporting | OpenPyXL, ReportLab |
| Deployment | WSGI; tested on PythonAnywhere |

## Project status and repository scope

**Version:** V3.5.1 — Portfolio demonstration of the current application.

The system remains under active development. Core workflows have been tested in a hosted preview environment. The portfolio demonstration is separate from operational data and does not imply formal organizational adoption.

This repository contains documentation and demonstration screenshots only. Full source code, databases, credentials, production configuration, real employee and supplier records, and company financial data are excluded from the showcase.

## Contact

For a demonstration, custom workflow automation or commercial deployment inquiries:

- **Author:** Mohamed Nabel — Procurement, Operations & Python Application Development
- **LinkedIn:** [Mohamed Abdeldayem](https://www.linkedin.com/in/mohamed-abdeldayem-b80174a5)
- **GitHub:** [MidoNabil91](https://github.com/MidoNabil91)
- **Location:** Kuwait (GCC & remote inquiries welcome)

© 2026 Mohamed Nabel. All rights reserved.
