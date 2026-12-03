# SahanProcure Direct

**SahanProcure Direct** is an institutional-grade B2B procurement and supplier tendering exchange designed for commercial corridors across Somaliland (**Hargeisa HQ**, **Berbera Free Zone**, **Burao Hub**, and **Borama Depot**). It provides structured Request for Quotation (RFQ) comparison matrices, dual-currency financial tracking (USD / SLSH), Somaliland Chamber of Commerce supplier verification, Berbera Port customs manifest tracking, and multi-signatory Purchase Order authorization workflows.

---

## Core Capabilities

- **Requisition Pipeline & 7-Stage Lifecycle Tracking**
  - End-to-end requisition monitoring across 7 operational stages: `Draft` → `Open` → `Under Review` → `Approved` → `Awarded` → `Processing` → `Delivered`.
  - Filterable by commercial hub, procurement category, status, and keyword search.
  - Interactive creation modal for issuing new RFQs with itemized line specifications, Chamber audit mandates, and Berbera Customs Fast-Track flags.

- **Multi-Vendor RFQ Comparison Matrix**
  - Side-by-side evaluation of competing vendor bids against itemized requisition specifications.
  - Real-time budget variance calculation (`%`), lead-time comparisons, warranty terms, and Berbera Port handling inclusion indicators.
  - One-click bid shortlisting and contract awarding with automatic Purchase Order generation.

- **Dual-Currency Financial Precision (USD / SLSH)**
  - Live toggle and dual-display support for United States Dollars (**USD**) and Somaliland Shillings (**SLSH**) using configurable institutional exchange rate indexing (`1 USD = 8,550 SLSH`).
  - Tabular numeric formatting across all financial summaries, line items, and purchase orders.

- **Berbera Port Customs & DP World Manifest Tracking**
  - Dedicated customs manifest view tracking vessel arrivals, Bills of Lading, container IDs, berth assignments, duty assessment statuses (`Exempt`, `Duty Settled`, `Assessment Pending`, `Inspection Cleared`), DP World gate passes, and inland convoy dispatches along the Berbera–Hargeisa–Burao corridor.

- **Purchase Order Authorization & Multi-Signatory Ledger**
  - Digital signature workflow requiring cryptographic sign-off from the **Procurement Officer**, **Financial Controller**, and **Managing Director**.
  - Printable/exportable institutional PO layout with vendor Chamber registration verification and SLSH/USD totals.

- **Somaliland Chamber of Commerce Supplier Directory**
  - Vetted registry of regional suppliers with Chamber registration numbers (`SL-COC-*`), bonded warehouse capacities (`m²`), performance ratings, and completed tender counts.

- **Immutable Compliance & Audit Trail**
  - Slide-out audit drawer recording timestamped actions across Chamber verification, customs clearance, financial approvals, and bid awards.

---

## Technology Stack

- **Framework:** [Angular 21](https://angular.dev/) (Standalone Components, Signals, `OnPush` Change Detection, Server-Side Rendering via `@angular/ssr`)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/) + Angular Material Icons (`@angular/material`)
- **Typography:** `Hanken Grotesk` with `tabular-nums` financial precision rules
- **Backend / SSR Runtime:** Node.js & Express 5 (`src/server.ts`)
- **Testing & Linting:** Vitest & Angular ESLint

---

## Project Structure

```text
├── public/
│   └── favicon.ico
├── src/
│   ├── app/
│   │   ├── components/
│   │   │   ├── audit-drawer/          # Compliance & activity audit log drawer
│   │   │   ├── create-rfq-modal/      # Modal for publishing new RFQ tenders
│   │   │   ├── customs-manifests/     # Berbera Port & inland convoy tracker
│   │   │   ├── header/                # Top navigation, hub selector & currency toggle
│   │   │   ├── metrics-bar/           # Real-time KPI summary strip
│   │   │   ├── po-modal/              # Multi-signatory Purchase Order authorization modal
│   │   │   ├── purchase-orders/       # Ledger of issued & pending Purchase Orders
│   │   │   ├── requisition-list/      # Left-pane filterable requisition queue
│   │   │   ├── rfq-comparison/        # Detailed RFQ bid comparison matrix & award engine
│   │   │   └── supplier-directory/    # Chamber of Commerce verified vendor registry
│   │   ├── models/
│   │   │   └── procurement.models.ts  # TypeScript interfaces for RFQs, Bids, POs & Manifests
│   │   ├── services/
│   │   │   └── procurement.service.ts # Signal-based state management & business logic
│   │   ├── app.config.ts
│   │   ├── app.config.server.ts
│   │   ├── app.routes.ts
│   │   ├── app.html
│   │   └── app.ts
│   ├── index.html
│   ├── main.ts
│   ├── main.server.ts
│   ├── server.ts
│   └── styles.css
├── angular.json
├── package.json
└── tsconfig.json
```

---

## Getting Started

### Prerequisites

- **Node.js** `>= 20.x`
- **npm** `>= 10.x`

### Installation

```bash
npm install
```

### Development Server

Run the development server on port `3000`:

```bash
npm run dev
```

The application will be available at `http://localhost:3000/`.

### Building for Production

Compile the browser and SSR server bundles:

```bash
npm run build
```

Build artifacts are output to the `dist/app/` directory. To run the compiled SSR production server:

```bash
npm run serve:ssr:app
```

### Code Quality & Testing

```bash
# Run Angular ESLint across TypeScript and HTML templates
npm run lint

# Execute unit tests with Vitest
npm test
```
