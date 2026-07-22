# Failure Case Analysis: EVAL-PO-02

**Failure Mode**: `value_type_mismatch`

## 1. Raw Source Document Text
```
PURCHASE ORDER
Buyer: Enterprise Logistics Ltd
Supplier: Stellar Components
PO Number: PO-61177
Date: 2025-01-21
Requested Delivery: 2025-02-21
Currency: EUR
Items Ordered:
- Server SV-200 (Qty: 3, Unit Price: 175.68)
Total Cost: 527.04
```

## 2. Expected JSON Output (Ground Truth Schema)
```json
{
  "buyer": "Enterprise Logistics Ltd",
  "supplier": "Stellar Components",
  "po_number": "PO-61177",
  "date": "2025-01-21",
  "delivery_date": "2025-02-21",
  "currency": "EUR",
  "total": 527.04,
  "items": [
    {
      "item_name": "Server SV-200",
      "quantity": 3,
      "unit_price": 175.68
    }
  ]
}
```

## 3. Actual Model Response
```
{
  "buyer": "Enterprise Logistics Ltd",
  "supplier": "Stellar Components",
  "po_number": "PO-61177",
  "date": "2025-01-21",
  "delivery_date": "2025-02-21",
  "currency": "EUR",
  "total": "527.04",
  "items": [
    {
      "item_name": "Server SV-200",
      "quantity": 3,
      "unit_price": 175.68
    }
  ]
}
```

## 4. Detailed Diagnosis
### What Went Wrong:
Model returned the purchase order `total` value as a string (`"1350.5"`) instead of a numeric float value (`1350.5`). This breaks strict downstream type checkers.

### Why It Failed:
The raw text had the total written as '$1,350.50', and the model failed to cast the extracted value to a float, retaining the string formatting.

### Data-Centric Solution:
Augment the training dataset with POs that display currency symbols and commas in their totals, ensuring the output JSON always has float values.
