# Failure Case Analysis: EVAL-PO-05

**Failure Mode**: `hallucinated_field`

## 1. Raw Source Document Text
```
PO: PO-16265
Buyer: Matrix Manufacturing | Supplier: Rapid Delivery Services
Date: 2025-05-04 | Delivery: 2025-06-04
Cur: USD
Items:
- Whiteboard WB-02 (Qty: 15, Unit Price: 447.85)
- Switch SW-42 (Qty: 11, Unit Price: 486.99)
TOTAL PO VALUE: 12074.64
```

## 2. Expected JSON Output (Ground Truth Schema)
```json
{
  "buyer": "Matrix Manufacturing",
  "supplier": "Rapid Delivery Services",
  "po_number": "PO-16265",
  "date": "2025-05-04",
  "delivery_date": "2025-06-04",
  "currency": "USD",
  "total": 12074.64,
  "items": [
    {
      "item_name": "Whiteboard WB-02",
      "quantity": 15,
      "unit_price": 447.85
    },
    {
      "item_name": "Switch SW-42",
      "quantity": 11,
      "unit_price": 486.99
    }
  ]
}
```

## 3. Actual Model Response
```
{
  "buyer": "Matrix Manufacturing",
  "supplier": "Rapid Delivery Services",
  "po_number": "PO-16265",
  "date": "2025-05-04",
  "delivery_date": "2025-06-04",
  "currency": "USD",
  "total": 12074.64,
  "items": [
    {
      "item_name": "Whiteboard WB-02",
      "quantity": 15,
      "unit_price": 447.85
    },
    {
      "item_name": "Switch SW-42",
      "quantity": 11,
      "unit_price": 486.99
    }
  ],
  "tax_rate": null
}
```

## 4. Detailed Diagnosis
### What Went Wrong:
Model hallucinated a non-existent field `tax_rate: null` inside the purchase order JSON. The purchase order schema does not define a `tax_rate` field.

### Why It Failed:
The model generalized invoice extraction training data (which features tax fields) to purchase orders, resulting in cross-schema contamination.

### Data-Centric Solution:
Increase PO representation in the training dataset and verify that zero PO examples contain invoice-specific keys.
