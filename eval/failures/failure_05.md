# Failure Case Analysis: EVAL-PO-08

**Failure Mode**: `date_format_mismatch`

## 1. Raw Source Document Text
```
PO: PO-14081
Buyer: Apex Solutions Inc | Supplier: Direct Industrial Supplies
Date: 2024-10-22 | Delivery: 2024-11-22
Cur: USD
Items:
- Module Mod-99 (Qty: 3, Unit Price: 121.82)
- Projector PJ-50 (Qty: 12, Unit Price: 184.26)
- Task Chair (Qty: 2, Unit Price: 304.52)
TOTAL PO VALUE: 3185.62
```

## 2. Expected JSON Output (Ground Truth Schema)
```json
{
  "buyer": "Apex Solutions Inc",
  "supplier": "Direct Industrial Supplies",
  "po_number": "PO-14081",
  "date": "2024-10-22",
  "delivery_date": "2024-11-22",
  "currency": "USD",
  "total": 3185.62,
  "items": [
    {
      "item_name": "Module Mod-99",
      "quantity": 3,
      "unit_price": 121.82
    },
    {
      "item_name": "Projector PJ-50",
      "quantity": 12,
      "unit_price": 184.26
    },
    {
      "item_name": "Task Chair",
      "quantity": 2,
      "unit_price": 304.52
    }
  ]
}
```

## 3. Actual Model Response
```
{
  "buyer": "Apex Solutions Inc",
  "supplier": "Direct Industrial Supplies",
  "po_number": "PO-14081",
  "date": "03/15/2024",
  "delivery_date": "2024-11-22",
  "currency": "USD",
  "total": 3185.62,
  "items": [
    {
      "item_name": "Module Mod-99",
      "quantity": 3,
      "unit_price": 121.82
    },
    {
      "item_name": "Projector PJ-50",
      "quantity": 12,
      "unit_price": 184.26
    },
    {
      "item_name": "Task Chair",
      "quantity": 2,
      "unit_price": 304.52
    }
  ]
}
```

## 4. Detailed Diagnosis
### What Went Wrong:
Model returned the date in the wrong format (`"03/15/2024"`) instead of the ISO standard format `YYYY-MM-DD` (`"2024-03-15"`).

### Why It Failed:
The raw document had date as '03/15/2024', and the model copied it verbatim instead of parsing and converting it to YYYY-MM-DD.

### Data-Centric Solution:
Provide more training examples where the source document has non-ISO date formats (e.g. MM/DD/YYYY, DD-MM-YYYY) and the target JSON has strict YYYY-MM-DD format.
