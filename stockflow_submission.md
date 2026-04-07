# StockFlow — Take-Home Case Study

---

## Part 1: Code Review & Debugging

### Issues I Found

**1. Zero input validation**

The code does `data['name']`, `data['sku']`, etc. directly without checking if those keys even exist. If a client sends a POST without one of those fields, Python throws a `KeyError` and the whole endpoint crashes with a 500. The requirements mention some fields might be optional too, so we definitely can't just blindly access them.

*Production impact:* Any malformed request from the frontend (or a webhook) crashes the server. Users see a cryptic error page with no clue what went wrong.

**2. Two separate commits — no atomicity**

This one's probably the most critical. The code commits the Product first, then creates the Inventory record and commits again separately. If the second commit fails for whatever reason (missing `initial_quantity`, constraint violation, DB timeout), the product row is already saved but has no inventory record tied to it.

*Production impact:* Orphaned products start piling up. Warehouse staff see items with no stock info. Queries that join products with inventory start returning unexpected nulls. Somebody has to go through and manually clean them up.

**3. `warehouse_id` on the Product model**

The requirements clearly state products can exist in multiple warehouses. But the code sets `warehouse_id` directly on the Product object, which locks each product to a single warehouse. The warehouse-product mapping should be handled entirely through the Inventory table — that's the entire reason it exists.

*Production impact:* Multi-warehouse support is fundamentally broken. When a business tries to stock the same product in warehouse #2, the system either overwrites the first warehouse link or throws an error.

**4. No duplicate SKU handling**

SKUs must be unique across the platform. The DB probably has a unique constraint on that column already. But with no try/except around the insert, a duplicate SKU causes an unhandled `IntegrityError` and a raw 500 error.

*Production impact:* Instead of a friendly "that SKU is already taken" message, users get an internal server error. Support ticket volume goes up for no good reason.

**5. Wrong HTTP status code**

The return statement doesn't specify a status code, so Flask sends 200. For creating a resource, the right code is 201 Created. Minor but important if any API consumer is checking status codes programmatically.

**6. No rollback on failure**

After the first commit goes through, if anything breaks, the session is left dirty. There's no rollback call anywhere. Depending on how session scoping is configured, this can leak into later requests and cause really confusing, hard-to-reproduce bugs.

---

### Corrected Version

```python
from flask import request, jsonify
from sqlalchemy.exc import IntegrityError

@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.get_json()

    if not data:
        return jsonify({"error": "Request body must be valid JSON"}), 400

    # check that the basics are present
    required_fields = ['name', 'sku', 'warehouse_id', 'initial_quantity']
    missing = [f for f in required_fields if f not in data]
    if missing:
        return jsonify({
            "error": f"Missing required fields: {', '.join(missing)}"
        }), 400

    try:
        # build the product — notice no warehouse_id here
        # price is optional so we use .get() which returns None if absent
        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=data.get('price')
        )
        db.session.add(product)

        # flush sends the INSERT to the DB so we get product.id back
        # but importantly does NOT commit yet
        db.session.flush()

        # now create the inventory record using the generated id
        inventory = Inventory(
            product_id=product.id,
            warehouse_id=data['warehouse_id'],
            quantity=data['initial_quantity']
        )
        db.session.add(inventory)

        # single commit — both go in together or neither does
        db.session.commit()

        return jsonify({
            "message": "Product created",
            "product_id": product.id
        }), 201

    except IntegrityError:
        db.session.rollback()
        return jsonify({
            "error": "A product with this SKU already exists"
        }), 409

    except Exception:
        db.session.rollback()
        return jsonify({
            "error": "Something went wrong while creating the product"
        }), 500
```

### What Changed and Why

- **Added input validation** at the top so we fail fast with a useful error instead of crashing halfway through
- **Removed `warehouse_id` from the Product model** — products shouldn't know which warehouse they're in; that's the inventory table's job
- **Used `data.get('price')` instead of `data['price']`** — `.get()` returns None if the key is missing, which handles optional fields cleanly
- **Swapped the first `commit()` for `flush()`** — this is the main fix. Flush pushes the insert to the DB (so we get the auto-generated `product.id`) but keeps the transaction open. Only one commit at the end, making the whole thing atomic
- **Wrapped DB operations in try/except** — catches duplicate SKU (`IntegrityError` → 409) specifically, plus a general fallback with rollback
- **Added 201 status code** on success

---
---

## Part 2: Database Design

### Schema

Using PostgreSQL DDL. I'll walk through each table and then explain the thinking at the end.

#### Companies

```sql
CREATE TABLE companies (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(255) NOT NULL,
    created_at  TIMESTAMP DEFAULT now()
);
```

Every business using StockFlow gets a row here. Nothing fancy.

#### Warehouses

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

Each warehouse belongs to one company. Indexed `company_id` because "give me all warehouses for this company" is going to be one of the most common queries.

#### Suppliers

```sql
CREATE TABLE suppliers (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(255) NOT NULL,
    contact_email VARCHAR(255),
    created_at  TIMESTAMP DEFAULT now()
);
```

#### Company ↔ Supplier (many-to-many)

```sql
CREATE TABLE company_suppliers (
    company_id  UUID NOT NULL REFERENCES companies(id),
    supplier_id UUID NOT NULL REFERENCES suppliers(id),
    PRIMARY KEY (company_id, supplier_id)
);
```

A supplier works with many companies. A company works with many suppliers.

#### Products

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

Notes:
- `sku` has a unique constraint — requirements say so
- `price` is DECIMAL(10,2) because money should never be a float
- `supplier_id` is nullable — not every product has a tracked supplier
- `is_bundle` flag to quickly distinguish bundles from regular items

#### Product Bundles (self-referencing join)

```sql
CREATE TABLE product_bundles (
    bundle_id       UUID NOT NULL REFERENCES products(id),
    component_id    UUID NOT NULL REFERENCES products(id),
    quantity        INT NOT NULL DEFAULT 1,
    PRIMARY KEY (bundle_id, component_id),

    -- prevent a product from containing itself
    CONSTRAINT chk_no_self_ref CHECK (bundle_id != component_id)
);
```

Bill of Materials table. A "Starter Kit" bundle might contain 2x Widget A + 1x Widget B. `quantity` tracks how many of each component goes into one bundle unit.

#### Inventory (current stock levels)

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

Each row = "how many of product X are in warehouse Y right now." The composite unique constraint is critical here — without it, concurrent requests could accidentally create duplicate rows and stock counts would be wrong. The CHECK constraint stops quantity from going negative, which doesn't make physical sense.

#### Inventory Ledger (audit trail)

```sql
CREATE TABLE inventory_ledger (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id      UUID NOT NULL REFERENCES products(id),
    warehouse_id    UUID NOT NULL REFERENCES warehouses(id),
    quantity_change  INT NOT NULL,
    reason          VARCHAR(50) NOT NULL,
    notes           TEXT,
    created_at      TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_ledger_product ON inventory_ledger(product_id);
CREATE INDEX idx_ledger_created ON inventory_ledger(created_at);
```

This is intentionally separate from the inventory table. Inventory tells you the current count. The ledger tells you how it got there.

Every stock change (sale, restock, transfer, manual adjustment) appends a row. We never update or delete ledger rows — it's append-only. When the warehouse manager asks "where did 50 units go last Tuesday?" we can actually answer that.

---

### ERD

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

### Questions for the Product Team

1. **Bundle inventory — physical or calculated?** When someone orders a bundle, do we decrement the bundle's own stock, or dynamically calculate availability from component stock and decrement those? Completely different implementation.

2. **Multi-supplier products?** I put `supplier_id` on the product table for now, but if a company sources the same SKU from multiple vendors, I'd need a `product_suppliers` join table.

3. **Decimal quantities?** For packaged goods, integers work. If they're tracking raw materials (10.5 kg of something), we'd need DECIMAL instead.

4. **Warehouse-to-warehouse transfers?** Should those be tracked as a first-class entity (with a transfers table), or just logged as two ledger entries (one negative, one positive)?

5. **User tracking on changes?** Should the ledger capture who made each change? For B2B audit compliance this is usually mandatory.

6. **Soft delete vs hard delete?** When a product is discontinued, do we delete the row or flag it inactive? Almost certainly the latter, but good to confirm.

---

### Design Decisions

**UUIDs over auto-increment:** Sequential IDs leak info in multi-tenant SaaS. If my company is ID 47, I can infer there are at least 46 others. UUIDs avoid that, and they're easier to work with during data migrations.

**Inventory + Ledger (two tables):** I could calculate current stock by summing all ledger deltas, but that'd get expensive with thousands of ledger rows. Keeping a denormalized inventory table for the "right now" snapshot and a separate append-only ledger gives us fast reads plus full audit history.

**CHECK constraint on quantity:** `quantity >= 0` is a database-level safety net. The app code should prevent negative stock, but if there's a race condition, the DB rejects it. Defense in depth.

**Indexes:** Added them on the foreign keys that'll appear most in WHERE clauses — `company_id` on products, `warehouse_id`/`product_id` on inventory, `created_at` on the ledger for date-range reports.

---
---

## Part 3: API Implementation

### Assumptions

I need to document these upfront since the requirements are somewhat open-ended:

1. **Products have a `low_stock_threshold` column** — thresholds vary by product type per the spec, so I'm storing it on the product itself. If they wanted category-level thresholds I'd need a product_types or categories table, but that wasn't mentioned.

2. **"Recent sales activity" = at least one outgoing ledger entry in the last 30 days.** "Recent" isn't defined anywhere, so I'm using 30 days as a sensible default and making it configurable via query parameter.

3. **`days_until_stockout` = current stock / average daily sales rate.** Rough estimate based on the lookback period. Not perfect but way more actionable than just "stock is low."

4. **A product can appear multiple times in the response** — once per warehouse where it's below threshold. Product might be fine in NYC but critical in LA.

5. **Supplier info can be null.** Not every product has one linked.

### Schema Addition

One extra column on the products table:

```sql
ALTER TABLE products ADD COLUMN low_stock_threshold INT NOT NULL DEFAULT 10;
```

### Implementation

Using Flask + SQLAlchemy to stay consistent with the existing codebase from Part 1.

```python
from flask import Blueprint, jsonify, request
from datetime import datetime, timedelta
from sqlalchemy import func, and_

alerts_bp = Blueprint('alerts', __name__)


@alerts_bp.route('/api/companies/<company_id>/alerts/low-stock', methods=['GET'])
def get_low_stock_alerts(company_id):
    """
    Returns products below their reorder threshold in any of the
    company's warehouses — but only those with recent sales activity.
    No point alerting on dead stock nobody's buying.
    """

    # validate the company exists first
    company = Company.query.get(company_id)
    if not company:
        return jsonify({"error": "Company not found"}), 404

    # configurable lookback window, defaults to 30 days
    days_lookback = request.args.get('days', 30, type=int)
    if days_lookback < 1:
        days_lookback = 30

    cutoff_date = datetime.utcnow() - timedelta(days=days_lookback)

    # grab all warehouse IDs for this company
    warehouse_ids = db.session.query(Warehouse.id).filter(
        Warehouse.company_id == company_id
    ).all()
    warehouse_ids = [w[0] for w in warehouse_ids]

    if not warehouse_ids:
        # new company, no warehouses yet — empty response is fine
        return jsonify({"alerts": [], "total_alerts": 0}), 200

    # figure out which products actually had recent sales.
    # "sales" = negative quantity_change entries in the ledger.
    # also sum up units sold so we can estimate days_until_stockout.
    recent_sales = db.session.query(
        InventoryLedger.product_id,
        InventoryLedger.warehouse_id,
        func.sum(func.abs(InventoryLedger.quantity_change)).label('total_sold')
    ).filter(
        InventoryLedger.warehouse_id.in_(warehouse_ids),
        InventoryLedger.quantity_change < 0,
        InventoryLedger.created_at >= cutoff_date
    ).group_by(
        InventoryLedger.product_id,
        InventoryLedger.warehouse_id
    ).subquery()

    # main query — pull together inventory, product details,
    # warehouse names, supplier info, and the sales data
    results = db.session.query(
        Product.id.label('product_id'),
        Product.name.label('product_name'),
        Product.sku,
        Warehouse.id.label('warehouse_id'),
        Warehouse.name.label('warehouse_name'),
        Inventory.quantity.label('current_stock'),
        Product.low_stock_threshold.label('threshold'),
        recent_sales.c.total_sold,
        Supplier.id.label('supplier_id'),
        Supplier.name.label('supplier_name'),
        Supplier.contact_email.label('supplier_email')
    ).join(
        Product, Inventory.product_id == Product.id
    ).join(
        Warehouse, Inventory.warehouse_id == Warehouse.id
    ).join(
        recent_sales, and_(
            recent_sales.c.product_id == Inventory.product_id,
            recent_sales.c.warehouse_id == Inventory.warehouse_id
        )
    ).outerjoin(
        Supplier, Product.supplier_id == Supplier.id
    ).filter(
        Warehouse.company_id == company_id,
        Inventory.quantity <= Product.low_stock_threshold
    ).order_by(
        Inventory.quantity.asc()  # most urgent first
    ).all()

    # build the JSON response
    alerts = []
    for row in results:
        daily_avg = row.total_sold / days_lookback if days_lookback > 0 else 0

        if daily_avg > 0:
            days_left = round(row.current_stock / daily_avg)
        else:
            days_left = None

        alert_item = {
            "product_id": str(row.product_id),
            "product_name": row.product_name,
            "sku": row.sku,
            "warehouse_id": str(row.warehouse_id),
            "warehouse_name": row.warehouse_name,
            "current_stock": row.current_stock,
            "threshold": row.threshold,
            "days_until_stockout": days_left,
            "supplier": None
        }

        if row.supplier_id:
            alert_item["supplier"] = {
                "id": str(row.supplier_id),
                "name": row.supplier_name,
                "contact_email": row.supplier_email
            }

        alerts.append(alert_item)

    return jsonify({
        "alerts": alerts,
        "total_alerts": len(alerts)
    }), 200
```

---

### Edge Cases

**Company doesn't exist** — 404 early. Don't silently return an empty list for a bad ID, that's misleading.

**Company has no warehouses** — Return empty alerts array. Brand new company, totally valid state.

**Products with no recent sales are excluded** — The inner join on `recent_sales` handles this automatically. Dead stock shouldn't generate alerts.

**Products with no supplier** — Left join on suppliers, so they still appear. The `supplier` field is just `null` in the JSON.

**Division by zero on stockout calc** — If `daily_avg` rounds to 0 (very low sales volume), I return `null` for `days_until_stockout` instead of crashing.

**Bad `days` query parameter** — Negative or zero values get clamped to the default 30.

**Per-warehouse granularity** — A product can be fine in one warehouse and critical in another. The query operates at the inventory (product + warehouse) level so both situations are handled correctly.

---

### How `days_until_stockout` Works

Quick example to make the math clear:

Product X in Warehouse Y has 10 units left. Over the past 30 days, the ledger shows 60 units went out.

```
daily_avg = 60 / 30 = 2.0 units/day
days_until_stockout = 10 / 2.0 = 5 days
```

It's an approximation — demand isn't perfectly linear in real life. But for alerting purposes, "you've got maybe 5 days" is a lot more useful than just "stock is low."

---

### What I'd Add With More Time

- **Caching** — This query joins several tables. For companies with thousands of products, a short TTL cache (5–10 min) or a background job precomputing alerts would help.
- **Pagination** — Right now it dumps everything at once. I'd add `?page=1&per_page=50` for larger datasets.
- **Severity levels** — "Critical" if under 3 days of stock, "warning" under 7, "low" otherwise. Frontend can color-code based on this.
- **Bundle awareness** — A bundle's effective availability depends on its component stock levels. That's a deeper calculation I'm skipping here.
