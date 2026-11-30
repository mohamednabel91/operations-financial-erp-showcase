# 🏢 Operations & Financial ERP Workspace

## Integrated Petty Cash, Procurement, Fleet Maintenance & Reporting System

![Financial Overview Dashboard](screenshots/01_financial_dashboard.png)

> **Note:** This repository serves as a product showcase and architectural overview. The source code is proprietary and closed-source. For live demonstrations, custom deployments, or licensing inquiries, please see the contact section below.

---

## 🎯 Overview

**Operations & Financial ERP Workspace** is a Python (Flask) web application designed to bring day-to-day procurement, petty cash, employee requests, and fleet expenses into a single centralized platform for multi-project operational environments.

Built with practical operational workflows in mind—especially for **Oil & Gas, Contracting, Logistics, and Multi-Project Teams**—the system reduces repetitive spreadsheet work and improves visibility from initial request through approval, purchase, receipt, and settlement.

**Current Release:** v3.4.6 (Active UI/UX & Workflow Preview)

---

## ✨ Key Modules & Capabilities

* **Treasury & Petty Cash:** Invoice entry, cost-center/category allocations, bank and cash-on-hand reconciliation, advances, pending payables, invoice splitting, and partial settlements.
* **Procurement Workflow:** Material requests, item-level reviews/approvals, purchase queues, shopping lists, purchase batches, purchase invoices, and partial purchasing.
* **Receiving & Returns:** Partial deliveries, material issues, replacements, supplier returns, and separate refund tracking.
* **Material Catalog:** Reusable material records, item details, pricing reference, and operational history.
* **Fleet & Operations:** Vehicle expense history tied to plate numbers, vehicle requests, project cost routing, and maintenance records.
* **Access & Governance:** Administrator, supervisor, and employee roles, project/department access controls, temporary acting supervisor assignment, and audit history.
* **Reporting & Analytics:** Formatted Excel accounting exports (`openpyxl`), internal reporting, search across historical records, and interactive charts (`Chart.js`).
* **System Operations:** Notifications, structured database backups, and restoration tools.

---

## 🔄 Procurement & Settlement Workflow

```mermaid
flowchart LR
    A[Employee Request] --> B[Supervisor Review]
    B --> C[Admin Approval]
    C --> D[Purchase Queue & Batch]
    D --> E[Purchase Invoice]
    E --> F[Receiving]
    F --> G[Completion]
    F --> H[Issue / Return]
    H --> I[Replacement or Refund]
```

The system separates requested quantities and estimated costs from actual purchasing and financial posting, while tracking refunds and adjustments cleanly against original records.

---

## 🖼️ Interface Showcase

| Fleet & Vehicle Maintenance | Search & Historical Records |
| :---: | :---: |
| ![Fleet & Vehicles](screenshots/02_fleet_maintenance.png) | ![Search & History](screenshots/03_search_history.png) |

| Material Requests & Timeline | Purchase Workspace & Partial Delivery |
| :---: | :---: |
| ![Material Requests](screenshots/04_material_requests.png) | ![Purchase Workspace](screenshots/05_purchase_workspace.png) |

---

## 🛠️ Technology Stack

| Layer | Technology |
| --- | --- |
| Backend | Python, Flask |
| Database | SQLite / Relational SQL |
| Frontend | HTML, Jinja2, CSS, JavaScript |
| Charts & Analytics | Chart.js |
| Excel & Document Exports | `openpyxl`, ReportLab |
| Hosting & Deployment | WSGI-ready (Tested on PythonAnywhere) |

---

## 📌 Project Status & Repository Scope

The application is under active development with core workflows and role-based access tested in a hosted preview environment, with ongoing enhancements to UI/UX, reporting, and operational testing prior to broader rollout.

This repository is strictly a **portfolio and product showcase**. Live company data, real employee/supplier records, credentials, production secrets, and full source code are excluded; all visible data is demonstration data only.

---

## 🤝 Demo, Custom Solutions & Contact

Interested in a live walkthrough, custom workflow automation, or commercial deployment inquiries?

* **Author:** Mohamed Nabel — Procurement, Operations & Python Application Development
* **LinkedIn:** [linkedin.com/in/mohamed-abdeldayem-b80174a5](https://www.linkedin.com/in/mohamed-abdeldayem-b80174a5)
* **GitHub:** [github.com/MidoNabil91](https://github.com/MidoNabil91)
* **Location:** Kuwait (GCC & Remote Inquiries Welcome)

© 2026 Mohamed Nabel. All rights reserved.
