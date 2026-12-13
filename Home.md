# E-Commerce Operations Intelligence & Decision Support Suite

**Project Status: Development and Testing — Not Ready for Industrial or Production Use**

Welcome to the official documentation of `ecommerce-ops-intelligence`.

An operational analytics and decision-support platform built with Django, designed to help e-commerce businesses monitor sales performance, profitability, inventory health, order fulfilment, returns, and customer activity.

The system combines modular business operations, analytical dashboards, schema-validated data exchange, and a read-only AI Business Analyst into a unified application.

Its design prioritises modularity, data integrity, operational visibility, and privacy-conscious data handling.

**Current scope:** Portfolio and academic project, undergoing development, testing, and refinement.

## System Architecture & Design Philosophy

The platform is engineered around four core architectural pillars:

1. **Historical Financial Accuracy (Immutable Snapshots):** Order line items capture `unit_cost_at_sale` and `unit_price_at_sale` at transaction time. Retroactive catalog price or supplier cost edits never corrupt historical gross profit or margin reporting.
2. **Concurrency-Safe Inventory & Order Mutations:** All stock movements and order creations execute inside `transaction.atomic()` blocks with `select_for_update()` row-level locking, preventing race conditions and negative inventory states while recording an immutable `StockMovement` audit ledger.
3. **Strict Non-PII Governance:** Customer full names and email addresses are stripped at the service, dashboard, CSV export, and AI agent layers. Operational ledgers identify cohorts strictly via anonymized `customer_code` identifiers, segments, and regions.
4. **Deterministic Read-Only AI Decision Support:** Natural-language queries route through a deterministic intent recognizer (`ask_agent()`) bound strictly to an allowlisted `TOOL_REGISTRY`. The AI assistant has zero write permissions and transparently surfaces diagnostic status codes (`SUCCESS`, `AMBIGUOUS`, `UNSUPPORTED`, `INVALID_ARGUMENT`) rather than fabricating metrics.

---

## Core Relational Data Model

| Domain App | Model | Primary Role & Integrity Rules |
| :--- | :--- | :--- |
| **`catalog`** | `Category` | Product taxonomy (`name`, unique `slug`, `description`). |
| **`catalog`** | `Supplier` | Vendor lead times (`lead_time_days`), contact info, and `reliability_score`. |
| **`catalog`** | `Product` | SKU master record linking category & supplier with `unit_cost` and `selling_price`. |
| **`inventory`** | `InventoryRecord` | Real-time warehouse state (`quantity_on_hand`, `reorder_point`, `safety_stock`). |
| **`inventory`** | `StockMovement` | Immutable audit log of every stock inflow, outbound order deduction, return, or adjustment. |
| **`orders`** | `Customer` | CRM cohort profile (`customer_code`, `region`, `segment`: `RETAIL`, `VIP`, `WHOLESALE`). |
| **`orders`** | `Order` | Order lifecycle header (`PENDING`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`, `RETURNED`). |
| **`orders`** | `OrderItem` | Line-item ledger storing `quantity`, `unit_price_at_sale`, and `unit_cost_at_sale`. |

---

## Operational Workspaces & Routes

### 1. Executive & Financial Analytics
* **Overview (`/`):** Live executive KPIs, system health status, top-performing SKUs, critical reorder alerts, and inline read-only AI Q&A.
* **Sales & Revenue (`/sales/`):** Interactive GET filtering (date range, category, product SKU) paired with Chart.js revenue trends and order status distributions.
* **Profitability (`/profitability/`):** Realized gross profit, COGS, and margin percentage breakdowns across categories and individual SKUs.

### 2. Supply Chain, Orders & Cohort Intelligence
* **Orders & Fulfilment (`/orders/`):** End-to-end order pipeline metrics, delivery SLA hours, open backlog tracking, and non-PII order ledger.
* **Products & Categories (`/products/`):** Catalog velocity, supplier lead-time exposure, and per-SKU realized margin performance.
* **Inventory Intelligence (`/inventory/`):** Warehouse stock health classification (`HEALTHY`, `LOW`, `OUT`), reorder-point deficits, stock valuation, and recent `StockMovement` audit entries.
* **Customers & Segments (`/customers/`):** Privacy-safe cohort analytics comparing order frequency and revenue across `RETAIL`, `VIP`, and `WHOLESALE` segments and regions.
* **Returns Analysis (`/returns/`):** Recorded `RETURNED` order and unit rates evaluated against non-cancelled order denominators with small-sample statistical disclosures.

### 3. AI Operations Analyst (`/analyst/`)
* **Session-Bounded Conversational Console:** Uses a Post/Redirect/Get (PRG) workflow backed by Django session storage (`ai_analyst_history`, capped at 12 turns) so browser refreshes never duplicate queries.
* **Transparency & Diagnostics:** Displays the exact invoked `TOOL_REGISTRY` function, parsed arguments, and execution status alongside a 1-click categorized prompt library.

### 4. Schema-Validated Data Exchange (`/data-exchange/`) & Dark Admin (`/admin/`)
* **Atomic Multi-Format Ingestion:** Upload `.csv`, `.json`, or SQL `INSERT INTO ... VALUES (...);` scripts across 6 relational schemas (`categories`, `suppliers`, `products`, `inventory`, `customers`, `orders`). Every upload runs inside `transaction.atomic()`—if a single row fails schema, type, or foreign-key validation, the entire transaction rolls back cleanly.
* **One-Click Non-PII CSV Exports:** Download UTF-8 operational snapshots for Products, Inventory Alerts, Orders Ledger, Unit Economics, and Stock Movements.
* **Custom Dark-Mode Django Admin (`/admin/`):** Styled in `#090e1a` dark navy and `#38bdf8` cyan to match the main analytics suite, complete with direct navigation pills back to the dashboard and Data Exchange.

---

## Quick Start & Verification

```bash
# 1. Clone the repository & activate virtual environment
git clone [https://github.com/](https://github.com/)<your-username>/ecommerce-ops-intelligence.git
cd ecommerce-ops-intelligence
python -m venv .venv
source .venv/bin/activate  # On Windows PowerShell: .\.venv\Scripts\Activate.ps1

# 2. Install dependencies & run database migrations
pip install -r requirements.txt
python manage.py migrate

# 3. Seed realistic demo catalog, inventory, and orders
python manage.py seed_demo_data

# 4. Run the 41-test automated verification suite
python manage.py check
python manage.py test

# 5. Launch the local server
python manage.py runserver