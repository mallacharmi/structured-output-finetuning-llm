# Purchase Order JSON Schema Specification

This document defines the strict target JSON schema for purchase order (PO) document extraction. Every purchase order example in the training set and evaluation set must conform to this schema exactly.

## Schema Fields

### `buyer`
- **Type**: `string`
- **Description**: The legal name of the organization or individual issuing the purchase order.
- **Format**: Plain text representation of the buyer's company name (e.g., `"Acme Manufacturing Inc"`, `"Global Retailers"`).
- **Handling of Absent Fields**: If the buyer name is missing or illegible in the source document, this field must take a value of `null`. It must not be omitted, and empty strings `""` are not allowed.

### `supplier`
- **Type**: `string`
- **Description**: The legal name of the vendor or supplier to whom the order is placed.
- **Format**: Plain text representation of the supplier's name (e.g., `"Logitech Distributors"`, `"Apex Steel"`).
- **Handling of Absent Fields**: If the supplier name is missing or illegible, this field must take a value of `null`.

### `po_number`
- **Type**: `string`
- **Description**: The unique identifier of the purchase order issued by the buyer.
- **Format**: Alphanumeric or numeric string (e.g., `"PO-88402"`, `"1234567"`).
- **Handling of Absent Fields**: If the purchase order number is missing, it must be set to `null`.

### `date`
- **Type**: `string`
- **Description**: The date when the purchase order was officially created or issued.
- **Format**: Strict ISO-8601 format `YYYY-MM-DD` (e.g., `"2024-03-15"`).
- **Handling of Absent Fields**: If the creation date is missing or not parseable, this field must be set to `null`.

### `delivery_date`
- **Type**: `string` or `null`
- **Description**: The requested or agreed-upon delivery date for the ordered items.
- **Format**: Strict ISO-8601 format `YYYY-MM-DD` (e.g., `"2024-04-20"`).
- **Handling of Absent Fields**: If no delivery date is specified or agreed upon on the PO, this field must be set to `null`.

### `currency`
- **Type**: `string`
- **Description**: The currency in which the order values are denominated.
- **Format**: Strict 3-letter ISO 4217 currency code in uppercase (e.g., `"USD"`, `"EUR"`, `"GBP"`, `"INR"`, `"JPY"`).
- **Handling of Absent Fields**: If the currency is not explicitly mentioned, it must be inferred from context or currency symbols (e.g. `$` is `"USD"`). If it cannot be determined, it must be set to `null`.

### `total`
- **Type**: `float`
- **Description**: The total monetary value of the purchase order, representing the sum of all item costs.
- **Format**: Floating-point number (e.g., `5200.00`, `150.75`). Must be a numeric JSON float.
- **Handling of Absent Fields**: If the total is not specified, it should be calculated as the sum of all ordered items, or set to `null` if the item values are missing.

### `items`
- **Type**: `array of objects`
- **Description**: List of products, materials, or services being ordered.
- **Format**: A JSON array containing objects. Each object must have exactly the following keys:
  - `item_name` (Type: `string`): The name, model, or description of the product/item. Must be a non-empty string.
  - `quantity` (Type: `integer`): The quantity of the item ordered. Must be a JSON integer (e.g., `10`, `1`).
  - `unit_price` (Type: `float`): The price per unit of the item. Must be a JSON float (e.g., `15.50`, `1200.00`).
- **Handling of Absent Fields**: If items list is absent, the field must be an empty array `[]`.

---

## Schema Consistency Rules

1. **Strict Key Presence**: Every single key specified above (`buyer`, `supplier`, `po_number`, `date`, `delivery_date`, `currency`, `total`, `items`) must be present in the output JSON. Omitting a key is a schema violation.
2. **Numeric Precision**: Floating-point values must NOT be wrapped in string quotes. For example, `15.50` is valid, but `"15.50"` is invalid.
3. **No Additional Keys**: The model must not output keys that are not defined in this schema.
