# CEC ERP

An in-house ERP I designed and built for **Cambridge Engineering Consultants (CEC)**, an engineering consultancy. It runs the firm's day-to-day work in one place: projects and clients, business development, task and rework tracking, finance, and company documents. The interface is bilingual (English / Arabic) and has a dark mode.

This repository is a **showcase**. It holds screenshots and a feature overview, not the source code.

> **Note:** the screenshots come from a demo session.

---

## Modules

| Area | What it does |
|---|---|
| **Dashboard** | Live counts for projects, staff, tasks, invoices and issues; personal task list, active timer, daily hours vs. target, KPIs, pending approvals and quick actions. |
| **Projects & Clients** | Project register with auto-generated IDs (`CEC-YYYY-P-nnn`), status filters, card and list views, and free-ID tracking. Client directory with bid, project and reference counts. Searchable client references. |
| **CRM / BD** | Bid management with follow-up alerts: bids that sit too long without a status change are flagged by configurable warning days. Excel export. |
| **Work Management** | Task register across every project, with building/floor, system, drawing type and revision, planned vs. actual dates, priority and weight. Includes a task matrix, rework tracking, work hours and minutes of meeting. |
| **Issue Log** | Rework is logged against affected systems and floors, as Information or a VO request. It reports drawings, man-days and percentage impact, and exports a PDF. |
| **Energy & Sustainability** | PV calculator for on-grid solar design: enter 12 months of bills, weather and equipment data sheets, get pass/fail checks and a printable client offer. |
| **Financial** | Invoices with a day/upcoming/overdue calendar, multi-currency totals (JOD / SAR), per-project account statements showing invoiced vs. outstanding, financial plans and assets. |
| **Company** | Secure pre-qualification library (company papers, profile, CVs, org charts, templates, certifications) served through short-lived protected links, plus an organization chart. |

## Tech stack

A full-stack web application. Next.js (React and TypeScript) serves both the screens and the server logic, and talks to a PostgreSQL database. There is no separate back-end service.

### Front end

| | |
|---|---|
| **Framework** | Next.js 16, React 19, TypeScript |
| **Styling and UI** | Tailwind CSS 4, shadcn/ui and Base UI components, Lucide icons |
| **Forms and data** | React Hook Form with Zod validation, TanStack Query |
| **Internationalization** | next-intl for English and Arabic, including right-to-left layout |
| **Visuals** | React Flow with dagre for the org chart, next-themes for dark mode |

### Back end and database

| | |
|---|---|
| **Server** | Next.js server actions and API routes |
| **Database** | PostgreSQL through the `pg` driver, with a small in-house query layer |
| **Access control** | Enforced in the database itself through row-level security and admin-only functions |
| **Schema** | Ordered SQL migration files, applied automatically by the release script |
| **Authentication** | Custom sessions stored in the database |

### Documents and files

| | |
|---|---|
| **PDF** | `@react-pdf/renderer` for invoices and account statements, `jspdf` for some exports |
| **Excel** | `exceljs` for reading and writing spreadsheets, such as budget import and bid exports |
| **Images** | `html-to-image` for image exports |

## Screenshots

### Dashboard
![Dashboard](docs/screenshots/01-dashboard.png)

### Projects
![Projects](docs/screenshots/02-projects.png)

### Clients
![Clients](docs/screenshots/03-clients.png)

### Invoices
![Invoices](docs/screenshots/04-invoices.png)

### Account statements
![Account statements](docs/screenshots/05-account-statements.png)

### Bid follow-up
![Bid follow-up](docs/screenshots/06-bids.png)

### Tasks
![Tasks](docs/screenshots/07-tasks.png)

### Minutes of meeting
![Meetings](docs/screenshots/08-meetings.png)

### Issue log
![Issue log](docs/screenshots/09-issues.png)

### PV calculator (Energy & Sustainability)
![PV calculator](docs/screenshots/10-energy-audit.png)

### Company library
![Company library](docs/screenshots/11-company.png)

### References
![References](docs/screenshots/12-references.png)

---

## Highlights

- **Built for the firm's real workflow:** from winning a bid, to project delivery, to invoicing and collection.
- **Bilingual UI:** English and Arabic with a one-click toggle.
- **Multi-currency finance:** JOD and SAR handled side by side.
- **Operational control:** rework and issue logging with man-day impact, bid follow-up alerts and per-project statements.
- **Engineering tooling built in:** PV solar calculator with validation checks and printable reports.
