# Failure Case Analysis: EVAL-INV-08

**Failure Mode**: `missing_key`

## 1. Raw Source Document Text
```
=========================================
Beta consulting Services INVOICE
=========================================
Inv No: INV-79993 | Date: 2024-05-26
Due: 2024-06-26 | Currency: USD
-----------------------------------------
Description | Qty | Unit Price
Standing Desk Frame | 10 | 1476.82
1TB External SSD | 5 | 1169.4
Noise Cancelling Headphones | 9 | 633.8
-----------------------------------------
Subtotal: USD 26319.4
Tax: USD None
Total: USD 26319.4
=========================================
```

## 2. Expected JSON Output (Ground Truth Schema)
```json
{
  "vendor": "Beta consulting Services",
  "invoice_number": "INV-79993",
  "date": "2024-05-26",
  "due_date": "2024-06-26",
  "currency": "USD",
  "subtotal": 26319.4,
  "tax": null,
  "total": 26319.4,
  "line_items": [
    {
      "description": "Standing Desk Frame",
      "quantity": 10,
      "unit_price": 1476.82
    },
    {
      "description": "1TB External SSD",
      "quantity": 5,
      "unit_price": 1169.4
    },
    {
      "description": "Noise Cancelling Headphones",
      "quantity": 9,
      "unit_price": 633.8
    }
  ]
}
```

## 3. Actual Model Response
```
{
  "vendor": "Beta consulting Services",
  "invoice_number": "INV-79993",
  "date": "2024-05-26",
  "currency": "USD",
  "subtotal": 26319.4,
  "tax": null,
  "total": 26319.4,
  "line_items": [
    {
      "description": "Standing Desk Frame",
      "quantity": 10,
      "unit_price": 1476.82
    },
    {
      "description": "1TB External SSD",
      "quantity": 5,
      "unit_price": 1169.4
    },
    {
      "description": "Noise Cancelling Headphones",
      "quantity": 9,
      "unit_price": 633.8
    }
  ]
}
```

## 4. Detailed Diagnosis
### What Went Wrong:
Model omitted the optional `due_date` key entirely from the JSON object instead of returning `due_date: null` as specified by the binding schema.

### Why It Failed:
The raw document had no due date mention, and the model's SFT adapter did not strongly enforce the presence of null values for this specific invoice layout.

### Data-Centric Solution:
Add more training examples containing this layout structure with due_date explicitly set to null in the output.
