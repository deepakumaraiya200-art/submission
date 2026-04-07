# Part 2 — Database Design

## Schema

I went with PostgreSQL-flavored DDL since that's what most teams use for this kind of B2B product. I'll walk through each table and then explain the reasoning below.

---

### Companies

```sql
CREATE TABLE companies (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(255) NOT NULL,
    created_at  TIMESTAMP DEFAULT now()
);
```

Pretty straightforward. Every business using StockFlow gets a row here.

---

### Warehouses

```sql
CREATE TABLE warehouses (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id  UUID NOT NULL REFERENCES companies(id),
    name        VARCHAR(255) NOT NULL,
    address     TEXT,
    created_at  TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_warehouses_company ON warehouses(company_id);
```

Each warehouse belongs to exactly one company. Added an index on `company_id` because we'll be querying "show me all warehouses for company X" constantly.

---

### Suppliers

```sql
CREATE TABLE suppliers (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(255) NOT NULL,
    contact_email VARCHAR(255),
    created_at  TIMESTAMP DEFAULT now()
);
```

---

### Company ↔ Supplier relationship

```sql
CREATE TABLE company_suppliers (
    company_id  UUID NOT NULL REFERENCES companies(id),
    supplier_id UUID NOT NULL REFERENCES suppliers(id),
    PRIMARY KEY (company_id, supplier_id)
);
```

A supplier can work with many companies, and a company can work with many suppliers. Classic many-to-many.

---

### Products

```sql
CREATE TABLE products (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id  UUID NOT NULL REFERENCES companies(id),
    supplier_id UUID REFERENCES suppliers(id),
    sku         VARCHAR(100) NOT NULL,
    name        VARCHAR(255) NOT NULL,
    price       DECIMAL(10, 2),
    is_bundle   BOOLEAN DEFAULT FALSE,
    created_at  TIMESTAMP DEFAULT now(),

    CONSTRAINT uq_sku UNIQUE (sku)
);

CREATE INDEX idx_products_company ON products(company_id);
```

A few things to note:
- `sku` has a unique constraint since the requirements say SKUs must be unique across the platform
- `price` is DECIMAL(10,2) because money should never be stored as a float
- `supplier_id` is nullable — not every product necessarily comes from a tracked supplier
- `is_bundle` flag lets us quickly tell if a product is a regular item or a bundle without having to join another table

---

### Product Bundles (self-referencing join table)

```sql
CREATE TABLE product_bundles (
    bundle_id       UUID NOT NULL REFERENCES products(id),
    component_id    UUID NOT NULL REFERENCES products(id),
    quantity        INT NOT NULL DEFAULT 1,
    PRIMARY KEY (bundle_id, component_id),

    -- a product can't contain itself, that would be weird
    CONSTRAINT chk_no_self_ref CHECK (bundle_id != component_id)
);
```

This is essentially a Bill of Materials table. A "Starter Kit" bundle product might contain 2x Widget A and 1x Widget B. The `quantity` column tracks how many of each component go into one unit of the bundle.

---

### Inventory (current stock snapshot)

```sql
CREATE TABLE inventory (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id      UUID NOT NULL REFERENCES products(id),
    warehouse_id    UUID NOT NULL REFERENCES warehouses(id),
    quantity        INT NOT NULL DEFAULT 0,
    updated_at      TIMESTAMP DEFAULT now(),

    CONSTRAINT uq_product_warehouse UNIQUE (product_id, warehouse_id),
    CONSTRAINT chk_qty_positive CHECK (quantity >= 0)
);

CREATE INDEX idx_inventory_warehouse ON inventory(warehouse_id);
CREATE INDEX idx_inventory_product ON inventory(product_id);
```

This is the core table. Each row represents "how many units of product X are sitting in warehouse Y right now."

The unique constraint on `(product_id, warehouse_id)` is critical — there should only ever be one row per product-warehouse combination. Without this, concurrent requests could accidentally create duplicate rows and the stock counts would be wrong.

The CHECK constraint prevents quantity from going negative, which would make no physical sense.

---

### Inventory Ledger (the audit trail)

```sql
CREATE TABLE inventory_ledger (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id      UUID NOT NULL REFERENCES products(id),
    warehouse_id    UUID NOT NULL REFERENCES warehouses(id),
    quantity_change  INT NOT NULL,      -- positive = stock in, negative = stock out
    reason          VARCHAR(50) NOT NULL,  -- 'restock', 'sale', 'transfer', 'adjustment', etc.
    notes           TEXT,
    created_at      TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_ledger_product ON inventory_ledger(product_id);
CREATE INDEX idx_ledger_created ON inventory_ledger(created_at);
```

This is separate from the inventory table on purpose. The inventory table tells you *what the current count is*. The ledger tells you *how it got there*.

Every time stock changes — whether it's a sale, a manual recount, a transfer between warehouses, or a restock from a supplier — a row gets appended here. We never update or delete ledger rows. It's append-only.

This way if a warehouse manager says "we had 200 units last week, now we have 150, where did they go?" — you can actually answer that question.

---

## ERD (text version)

```
companies ──< warehouses
    │
    ├──< products ──< inventory >── warehouses
    │       │              │
    │       │        inventory_ledger
    │       │
    │       ├── product_bundles (self-ref)
    │       │
    └──< company_suppliers >── suppliers
```

---

## Questions I'd Ask the Product Team

1. **How do bundle inventory levels work?** When someone buys a bundle, do we decrement the bundle's own stock count, or do we dynamically check if all the component products are available and decrement those instead? This fundamentally changes how we handle orders for bundles.

2. **Can a product belong to multiple suppliers?** I put a single `supplier_id` on the product for now, but if the business sources the same SKU from different vendors (maybe for price comparison or backup sourcing), we'd need a `product_suppliers` join table instead.

3. **Are quantities always whole numbers?** For things like hardware or packaged goods, integers are fine. But if they're tracking raw materials (10.5 kg of steel), we'd need to switch to DECIMAL.

4. **Do we need warehouse-to-warehouse transfers?** If products move between warehouses, should we track that as a first-class concept (with a transfers table linking two ledger entries), or just log it as two independent ledger events?

5. **Who can make inventory changes?** Should we be tracking user_id on the ledger entries for accountability? In a B2B setting this is usually a must-have for audit purposes.

6. **Soft delete or hard delete?** If a company discontinues a product, do we actually delete the row (and cascade-delete all its inventory and ledger history) or just mark it as inactive? Almost certainly the latter, but worth confirming.

---

## Design Decisions — Why I Did What I Did

**UUIDs over auto-increment IDs:** In multi-tenant SaaS, sequential integer IDs leak information. If my company is ID 47, I can guess there are at least 46 other companies. UUIDs prevent that. They also make data migration and merging way easier down the road.

**Separate Inventory vs Ledger tables:** I could have just had the ledger and calculated current stock by summing all the deltas. But that gets expensive fast — every "what's the current stock?" query would need to aggregate potentially thousands of ledger rows. Having a denormalized `inventory` table for the current snapshot and an append-only ledger for history gives us the best of both worlds: fast reads and full auditability.

**The CHECK constraint on quantity:** `quantity >= 0` in the inventory table is a safety net. The application code should never let stock go negative, but if there's a race condition or a bug, the database itself will reject the update. Defense in depth.

**Indexes:** I added indexes on the foreign keys that will show up most often in WHERE clauses — company_id on products, warehouse_id and product_id on inventory, and created_at on the ledger (for time-range queries like "show me all changes in the last 7 days").
