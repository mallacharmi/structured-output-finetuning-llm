# Invoice JSON Schema Specification

This document defines the strict target JSON schema for invoice document extraction. Every invoice example in the training set and evaluation set must conform to this schema exactly.

## Schema Fields

### `vendor`
- **Type**: `string`
- **Description**: The legal name of the company/vendor issuing the invoice.
- **Format**: Plain text representation of the vendor name (e.g., `"ACME Corp"`, `"Delta Services Ltd"`).
- **Handling of Absent Fields**: If the vendor name is completely missing or illegible in the source document, this field must take a value of `null`. It must not be omitted, and empty strings `""` are not allowed.

### `invoice_number`
- **Type**: `string`
- **Description**: The unique alphanumeric identifier assigned to the invoice by the vendor.
- **Format**: Numeric or alphanumeric string (e.g., `"INV-2024-001"`, `"987654"`).
- **Handling of Absent Fields**: If the invoice number is not present in the document, it must be set to `null`.

### `date`
- **Type**: `string`
- **Description**: The date when the invoice was issued by the vendor.
- **Format**: Strict ISO-8601 format `YYYY-MM-DD` (e.g., `"2024-03-15"`).
- **Handling of Absent Fields**: If the issue date is missing or not parseable, this field must be set to `null`.

### `due_date`
- **Type**: `string` or `null`
- **Description**: The deadline for payment of the invoice.
- **Format**: Strict ISO-8601 format `YYYY-MM-DD` (e.g., `"2024-04-15"`).
- **Handling of Absent Fields**: If no due date is specified on the invoice, this field must be set to `null`.

### `currency`
- **Type**: `string`
- **Description**: The currency in which the invoice amounts are denominated.
- **Format**: Strict 3-letter ISO 4217 currency code in uppercase (e.g., `"USD"`, `"EUR"`, `"GBP"`, `"INR"`, `"JPY"`).
- **Handling of Absent Fields**: If the currency is not explicitly mentioned, it must be inferred from the symbol (e.g., `$` is `"USD"`, `€` is `"EUR"`, `£` is `"GBP"`, `₹` is `"INR"`, `¥` is `"JPY"`). If it is completely ambiguous, it must default to `null`.

### `subtotal`
- **Type**: `float`
- **Description**: The sum of all line item costs before taxes, discounts, or other adjustments are applied.
- **Format**: Floating-point number (e.g., `1250.50`, `400.0`). Do not wrap in quotes (i.e. must be a numeric JSON float, not a string).
- **Handling of Absent Fields**: If not explicitly specified, it must be calculated as the sum of all line items, or set to `null` if line item pricing is unavailable.

### `tax`
- **Type**: `float` or `null`
- **Description**: The total tax amount applied to the invoice (e.g., VAT, GST, Sales Tax).
- **Format**: Floating-point number (e.g., `125.05`, `0.0`). Must be a numeric JSON float.
- **Handling of Absent Fields**: If tax is not specified, or if it is explicitly zero, it must be set to `null`.

### `total`
- **Type**: `float`
- **Description**: The final payable amount of the invoice, which equals subtotal plus tax (and any other charges).
- **Format**: Floating-point number (e.g., `1375.55`, `400.0`). Must be a numeric JSON float.
- **Handling of Absent Fields**: Must be set to `null` if the final total cannot be extracted or calculated.

### `line_items`
- **Type**: `array of objects`
- **Description**: List of individual items, goods, or services billed in the invoice.
- **Format**: A JSON array containing objects. Each object must have exactly the following keys:
  - `description` (Type: `string`): The name, description, or SKU of the line item. Must be a non-empty string.
  - `quantity` (Type: `integer`): The quantity of the item purchased. Must be a JSON integer (e.g., `5`, `1`).
  - `unit_price` (Type: `float`): The price per unit of the item. Must be a JSON float (e.g., `250.10`, `400.0`).
- **Handling of Absent Fields**: If line items are not present or cannot be parsed, the field must be an empty array `[]`.

---

## Schema Consistency Rules

1. **Strict Key Presence**: Every single key specified above (`vendor`, `invoice_number`, `date`, `due_date`, `currency`, `subtotal`, `tax`, `total`, `line_items`) must be present in the output JSON. Omitting a key is a schema violation.
2. **Numeric Precision**: Floating-point values must NOT be wrapped in string quotes. For example, `1200.00` is valid, but `"1200.00"` is invalid.
3. **No Additional Keys**: The model must not output keys that are not defined in this schema.
