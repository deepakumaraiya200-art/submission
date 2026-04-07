# Part 1 — Code Review & Debugging

## Issues Found

### 1. No Input Validation at All

The very first thing that jumps out is there's zero validation happening. The code does `data['name']`, `data['sku']`, etc. directly. If anyone sends a POST request without one of those keys, Python throws a `KeyError` and the whole thing blows up with a 500 error.

The prompt also mentions "some fields might be optional" — so we can't just blindly assume every field will always be there.

**What goes wrong in production:** Any malformed request from the frontend (or from a third-party integration) crashes the endpoint. Users see a generic server error with no idea what they did wrong.

---

### 2. Two Separate Commits — No Atomicity

This is probably the biggest problem. The code commits the Product first, then creates the Inventory record and commits again. These are two independent database transactions.

If the second commit fails (say `initial_quantity` is missing, or there's a DB constraint violation on the inventory table), we end up with a "ghost" product — it exists in the products table but has no inventory record attached to it. That's a data integrity nightmare.

**What goes wrong in production:** Orphaned products start appearing in the system. Warehouse staff see products with no stock info. Reports break. Someone eventually has to go clean up the mess manually.

---

### 3. warehouse_id Stored on the Product Itself

The requirements say "products can exist in multiple warehouses." But the code sets `warehouse_id` directly on the Product model. That ties a product to exactly one warehouse forever.

This is a modeling mistake. The warehouse-product relationship should only live in the Inventory table — that's the whole point of having it.

**What goes wrong in production:** When a business tries to stock the same product in a second warehouse, the system either overwrites the original warehouse_id (losing data) or throws an error. Either way, multi-warehouse support is broken.

---

### 4. No Duplicate SKU Handling

SKUs must be unique across the platform. The database probably has a unique constraint on the sku column. But there's no try/except around the insert, so if someone tries to add a product with an existing SKU, SQLAlchemy raises an `IntegrityError` and the endpoint returns a 500.

**What goes wrong in production:** Instead of a clean "hey, that SKU already exists" message, users get an internal server error. Support tickets pile up.

---

### 5. Missing HTTP Status Code on the Response

The return statement at the end just returns a dict. Flask will default to a 200 OK status. For a resource creation endpoint, the correct status is 201 Created. It's a minor thing but it matters for API consumers who check status codes programmatically.

---

### 6. No Rollback on Failure

If anything goes wrong after the first commit, the database session is left in a dirty state. There's no rollback anywhere. Depending on how the app's session scoping works, this could leak into subsequent requests and cause really confusing bugs.

---

## Fixed Version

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

### What I Changed and Why

- **Added input validation** up front so we fail fast with a clear error message instead of crashing mid-execution
- **Removed `warehouse_id` from the Product model** — the product shouldn't know which warehouse it's in; that's the inventory table's job
- **Used `data.get('price')` instead of `data['price']`** for optional fields — returns None safely if the key isn't there
- **Replaced the first `db.session.commit()` with `db.session.flush()`** — this is the key fix. Flush talks to the database (so we get the auto-generated `product.id`) but keeps the transaction open. We only commit once at the very end, making the whole operation atomic
- **Wrapped everything in try/except** with proper rollbacks — catches the duplicate SKU scenario specifically (IntegrityError → 409 Conflict) and has a general fallback for anything else
- **Added 201 status code** on the success response
