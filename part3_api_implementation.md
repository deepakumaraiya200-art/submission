# Part 3 — API Implementation

## My Assumptions

Before jumping into the code, here's what I'm assuming about the schema and business rules. I'm building on top of the schema from Part 2 but adding a couple columns that the requirements here imply.

1. **Products have a `low_stock_threshold` column** — since the prompt says thresholds vary by product type, this needs to live somewhere. I'm putting it on the product itself rather than creating a whole product_types table, because the prompt doesn't mention product categories as a concept. If they wanted category-level thresholds, I'd need more info.

2. **"Recent sales activity" means at least one outgoing inventory_ledger entry in the last 30 days.** The prompt doesn't define "recent" so I'm picking a reasonable default and making it configurable via a query param.

3. **`days_until_stockout` is calculated from average daily sales over the recent period.** If a product sold 60 units in the last 30 days, that's 2/day, and if there are 10 left, that's roughly 5 days until stockout.

4. **A product can appear multiple times in the response** — once per warehouse where it's running low. A product might be fine in the NYC warehouse but critically low in the LA one.

5. **Supplier info can be null.** Not every product has a supplier linked to it.

---

## Updated Schema Additions

To make this work, I need one extra column on the products table:

```sql
ALTER TABLE products ADD COLUMN low_stock_threshold INT NOT NULL DEFAULT 10;
```

And confirming the inventory_ledger from Part 2 has what we need — specifically `quantity_change` (negative values = outgoing/sold) and `created_at`.

---

## Implementation

Sticking with Flask + SQLAlchemy since that's what the codebase already uses based on Part 1.

```python
from flask import Blueprint, jsonify, request
from datetime import datetime, timedelta
from sqlalchemy import func, and_

alerts_bp = Blueprint('alerts', __name__)


@alerts_bp.route('/api/companies/<company_id>/alerts/low-stock', methods=['GET'])
def get_low_stock_alerts(company_id):
    """
    Returns a list of products that are below their reorder threshold
    in any of the company's warehouses, but ONLY if those products
    have actually been selling recently (no point alerting on dead stock).
    """

    # ---- Step 0: Validate the company actually exists ----
    company = Company.query.get(company_id)
    if not company:
        return jsonify({"error": "Company not found"}), 404

    # let the caller tweak what "recent" means, default to 30 days
    days_lookback = request.args.get('days', 30, type=int)

    # sanity check — don't let someone pass days=0 or negative
    if days_lookback < 1:
        days_lookback = 30

    cutoff_date = datetime.utcnow() - timedelta(days=days_lookback)

    # ---- Step 1: Find all warehouse IDs belonging to this company ----
    warehouse_ids = db.session.query(Warehouse.id).filter(
        Warehouse.company_id == company_id
    ).all()

    # flatten the list of tuples into a plain list
    warehouse_ids = [w[0] for w in warehouse_ids]

    if not warehouse_ids:
        # company has no warehouses set up yet, nothing to alert on
        return jsonify({"alerts": [], "total_alerts": 0}), 200

    # ---- Step 2: Figure out which products had recent sales ----
    #
    # "Sales activity" = negative quantity_change entries in the ledger.
    # We also sum up total units sold per product per warehouse
    # so we can estimate days_until_stockout later.

    recent_sales = db.session.query(
        InventoryLedger.product_id,
        InventoryLedger.warehouse_id,
        func.sum(func.abs(InventoryLedger.quantity_change)).label('total_sold')
    ).filter(
        InventoryLedger.warehouse_id.in_(warehouse_ids),
        InventoryLedger.quantity_change < 0,          # only outgoing movements
        InventoryLedger.created_at >= cutoff_date
    ).group_by(
        InventoryLedger.product_id,
        InventoryLedger.warehouse_id
    ).subquery()

    # ---- Step 3: Main query — join everything together ----
    #
    # We need: inventory (for current stock), products (for name/sku/threshold),
    # warehouses (for warehouse name), suppliers (for reorder contact info),
    # and the sales subquery (to filter + calculate burn rate).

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
        Supplier, Product.supplier_id == Supplier.id   # left join — supplier might be null
    ).filter(
        Warehouse.company_id == company_id,
        Inventory.quantity <= Product.low_stock_threshold  # THE key filter
    ).order_by(
        Inventory.quantity.asc()   # most urgent (lowest stock) first
    ).all()

    # ---- Step 4: Build the response ----
    alerts = []
    for row in results:
        # calculate daily burn rate and estimate when we hit zero
        daily_avg = row.total_sold / days_lookback if days_lookback > 0 else 0

        if daily_avg > 0:
            days_left = round(row.current_stock / daily_avg)
        else:
            # technically they had sales (they passed the join) but
            # the math might round to zero for very low volume — just say unknown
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

        # only include supplier block if one is actually linked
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

## Edge Cases I'm Handling

**1. Company doesn't exist**
Early return with a 404. Don't want to silently return an empty list if someone fat-fingers the company ID — that's misleading.

**2. Company has zero warehouses**
Return an empty alerts array instead of crashing. This is a valid state for a brand new company that hasn't set up their warehouses yet.

**3. Products with no recent sales get filtered out**
The `INNER JOIN` on the `recent_sales` subquery naturally excludes products with no outgoing ledger entries in the lookback window. This is by design — the spec says "only alert for products with recent sales activity." Dead stock sitting untouched for months shouldn't trigger alerts.

**4. Products with no supplier**
Used an `OUTER JOIN` (left join) on the suppliers table so those products still show up in the results. The supplier field just comes back as `null` in the JSON, which is fine — the frontend can show a "no supplier assigned" message.

**5. Division by zero on days_until_stockout**
If `daily_avg` somehow rounds to 0 (e.g., 1 unit sold over 30 days with integer math), I catch that and return `null` for `days_until_stockout` instead of crashing.

**6. Negative or zero `days` query param**
Clamped to the default 30. Someone passing `?days=-5` shouldn't break anything.

**7. Products low in one warehouse but fine in another**
Handled naturally because the query operates at the inventory level (which is per-warehouse). A product could have stock of 100 in Warehouse A and 3 in Warehouse B — only the Warehouse B row shows up as an alert.

---

## How the days_until_stockout Calculation Works

This is probably the trickiest part so I want to walk through it clearly.

Say Product X in Warehouse Y has 10 units on hand. Over the last 30 days, the ledger shows 60 units went out (sum of all negative `quantity_change` entries). That gives us:

```
daily_avg = 60 / 30 = 2.0 units/day
days_until_stockout = 10 / 2.0 = 5 days
```

It's a rough estimate obviously — real demand isn't perfectly linear. But for alert purposes, knowing "you've got maybe 5 days of stock left" is a lot more useful than just "stock is low."

---

## Things I'd Improve With More Time

- **Caching:** This query hits several tables with joins. For companies with thousands of products, I'd slap a short TTL cache on it (even 5 minutes would help) or pre-compute the alerts in a background job.
- **Pagination:** The response currently dumps everything at once. For large datasets I'd add `?page=1&per_page=50` params.
- **Severity levels:** Right now every alert is treated equally. I'd probably add a `severity` field — "critical" if stock covers less than 3 days, "warning" if less than 7, "low" otherwise. Makes it easier for the frontend to color-code things.
- **Bundle awareness:** If a product is a bundle, its effective stock depends on the component inventory. That's a whole separate calculation I'm not tackling here.
