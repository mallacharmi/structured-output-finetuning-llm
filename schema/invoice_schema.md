# Invoice Schema

vendor (string)
→ Name of the company issuing the invoice.

invoice_number (string)
→ Unique identifier of the invoice.

date (YYYY-MM-DD string)
→ Date when the invoice was issued.

due_date (YYYY-MM-DD string or null)
→ Payment due date. If not available → null.

currency (string)
→ Currency code in ISO format (USD, INR, EUR, GBP, etc.).

subtotal (float)
→ Total amount before tax.

tax (float or null)
→ Tax amount. If tax is not mentioned → null.

total (float)
→ Final payable amount including tax.

line_items (array of objects)
Each item contains:

- description (string) → Item name or description
- quantity (integer) → Number of items
- unit_price (float) → Price per unit

NOTE:

- All keys must always be present.
- Missing values must be null.
- Numbers must NOT be in string format.
