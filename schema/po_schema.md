# Purchase Order Schema

buyer (string)
→ Name of the buyer placing the order.

supplier (string)
→ Name of the supplier providing goods.

po_number (string)
→ Unique purchase order number.

date (YYYY-MM-DD string)
→ Date of order creation.

delivery_date (YYYY-MM-DD string or null)
→ Expected delivery date. If missing → null.

currency (string)
→ Currency code (USD, INR, EUR, etc.).

total (float)
→ Total cost of all items.

items (array of objects)
Each item contains:

- item_name (string) → Name of product
- quantity (integer) → Quantity ordered
- unit_price (float) → Price per item

NOTE:

- All keys must be present.
- Missing fields must be null.
- Maintain consistent format across all examples.
