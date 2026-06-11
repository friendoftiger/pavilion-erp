Reviewed the project doc. Here is a tighter design doc you can paste into README if you like.

**Design Doc: Pavilion ERP**

**Overview**

Pavilion ERP is an internal management system for Pavilion’s retail and wholesale operations. It centralizes product, customer, inventory, purchase order, and sales order data that was previously scattered across WooCommerce, Google Sheets, Make.com automations, offline sales, and B2B channels such as Faire.

The goal is to make the ERP the source of truth for operational data, while supporting future synchronization with external sales channels.

**Problem**

Before this system, Pavilion relied on several disconnected tools:

- WooCommerce for website sales
- Google Sheets for operational tracking
- Make.com for limited automation
- Manual processes for offline and B2B sales

This created several problems:

- Product, customer, order, and inventory data lived in different places.
- Inventory updates required manual or fragile automation.
- Customer purchase history was hard to analyze.
- Adding new sales channels required repeated manual work.
- WooCommerce was not flexible enough to serve as the central operations system.

**Goals**

The MVP focuses on building a centralized operational database and internal web app for:

- Product and product variant management
- Customer management and purchase history
- Sales order management
- Purchase order management
- Inventory visibility by variant and location
- Basic internal authentication
- Future synchronization with WooCommerce and Faire

Longer-term modules may include accounting, HR/payroll, production, supply chain, and POS support.

**Tech Stack**

- Frontend: React, TypeScript, Vite
- Backend: Python, Django, Django REST Framework
- Database: PostgreSQL
- API Format: REST-style JSON APIs
- Deployment: Docker, Nginx, EC2
- Documentation: OpenAPI / Swagger
- Monitoring target: CloudWatch
- Backup target: S3

**Architecture**

Pavilion ERP uses a separated frontend/backend architecture with a single Django backend service.

```text
React Frontend
    |
    | JSON over HTTP
    v
Django REST API
    |
    v
Service Layer
    |
    v
Django Models / PostgreSQL
```

The backend is structured as a monolith because the system is for internal use, has low concurrency requirements, and benefits from simple deployment and maintainability.

**Backend Design**

The backend separates API handling from business logic.

```text
API View -> Serializer / Command -> Service -> Model -> Response DTO
```

Key backend responsibilities:

- Validate API input
- Enforce domain rules
- Store operational records in PostgreSQL
- Calculate inventory from purchase and sales activity
- Provide consistent REST endpoints for the frontend
- Support future sync logs for external integrations

**Frontend Design**

The frontend is organized by operational feature area:

- Products
- Customers
- Suppliers
- Inventory locations
- Purchase orders
- Sales orders

Each feature contains its own pages, API client functions, and TypeScript types. Shared layout, routing, authentication, and API client logic are separated into common modules.

**Core Domain Model**

Main entities:

- Product
- ProductVariant
- InventoryLocation
- Supplier
- PurchaseOrder
- PurchaseOrderItem
- Customer
- CustomerAddress
- SalesOrder
- SalesOrderItem
- SalesOrderAddress

Important relationships:

- One product has many variants.
- One supplier has many purchase orders.
- One customer has many sales orders.
- Purchase order items increase inventory.
- Sales order items reduce inventory.
- Product variants connect purchasing, sales, and inventory.

Inventory is treated as an operational result of stock movements rather than only a manually edited number.

**API Design**

The API is versioned under:

```text
/api/v1/
```

Example resources:

```text
/products
/product-variants
/inventory-locations
/suppliers
/purchase-orders
/customers
/sales-orders
```

Common operations include list, detail, create, update, archive, and delete.

API docs are available at:

```text
/api/v1/swagger/
/api/v1/schema/
```

**Integration Design**

Future external integrations should not be mixed directly into core domain tables. Instead, sync activity should be tracked separately.

Planned sync log concept:

```text
sync_log
- entity_type
- entity_id
- external_id
- channel
- action
- status
- metadata
```

Target channels:

- WooCommerce
- Faire
- Offline/manual import
- Google Sheets or CSV import/export

The long-term strategy is eventual consistency: Pavilion ERP remains the source of truth, and external channels sync into or out of it.

**Non-Functional Requirements**

- Internal use only
- Up to roughly 10 concurrent users
- Common operations should respond within 2 seconds
- Short deployment downtime is acceptable
- Database backups should be retained for 30 days
- Important entities should track `created_at` and `updated_at`
- Important state changes should be logged
- HTTPS should be used in production
- Access should require authenticated internal users
- Role-based access control is planned

**Current MVP Scope**

Implemented or targeted in the first version:

- Core database schema
- Django REST APIs
- React internal UI
- Product/customer/order management
- Purchase and sales order workflows
- Inventory visibility
- Docker-based local development
- Basic deployment structure

Out of scope for the MVP:

- Full accounting
- Payroll
- POS
- Advanced production planning
- Fully automated external sync
- Complex multi-role permission workflows

**Future Improvements**

- Add demo seed data for portfolio review
- Add screenshots and architecture diagram
- Add CI for backend tests and frontend builds
- Add frontend tests
- Add role-based permissions
- Add WooCommerce order import
- Add Faire integration when API access is available
- Add sync logs and retry handling
- Add dashboard analytics for sales, customers, and inventory
- Add production backup and monitoring documentation