# Failure Case Analysis: EVAL-INV-04

**Failure Mode**: `markdown_code_fence`

## 1. Raw Source Document Text
```
[VENDOR] Nova Software
[INVOICE REF] INV-98916
[DATE] 2025-05-09
[DUE BY] 2025-06-09
[CURRENCY] USD
[ITEMS]
- Dell 24-inch Monitor (Qty: 6, Unit Price: 131.44)
- Dell 24-inch Monitor (Qty: 6, Unit Price: 472.25)
- LED Desk Lamp (Qty: 3, Unit Price: 896.61)
- Database License (Qty: 5, Unit Price: 842.79)
- Ergonomic Office Chair (Qty: 3, Unit Price: 1008.47)
[FINANCIALS]
Subtotal=13551.33
Tax=2032.7
Total=15584.03
```

## 2. Expected JSON Output (Ground Truth Schema)
```json
{
  "vendor": "Nova Software",
  "invoice_number": "INV-98916",
  "date": "2025-05-09",
  "due_date": "2025-06-09",
  "currency": "USD",
  "subtotal": 13551.33,
  "tax": 2032.7,
  "total": 15584.03,
  "line_items": [
    {
      "description": "Dell 24-inch Monitor",
      "quantity": 6,
      "unit_price": 131.44
    },
    {
      "description": "Dell 24-inch Monitor",
      "quantity": 6,
      "unit_price": 472.25
    },
    {
      "description": "LED Desk Lamp",
      "quantity": 3,
      "unit_price": 896.61
    },
    {
      "description": "Database License",
      "quantity": 5,
      "unit_price": 842.79
    },
    {
      "description": "Ergonomic Office Chair",
      "quantity": 3,
      "unit_price": 1008.47
    }
  ]
}
```

## 3. Actual Model Response
```
```json
{
  "vendor": "Nova Software",
  "invoice_number": "INV-98916",
  "date": "2025-05-09",
  "due_date": "2025-06-09",
  "currency": "USD",
  "subtotal": 13551.33,
  "tax": 2032.7,
  "total": 15584.03,
  "line_items": [
    {
      "description": "Dell 24-inch Monitor",
      "quantity": 6,
      "unit_price": 131.44
    },
    {
      "description": "Dell 24-inch Monitor",
      "quantity": 6,
      "unit_price": 472.25
    },
    {
      "description": "LED Desk Lamp",
      "quantity": 3,
      "unit_price": 896.61
    },
    {
      "description": "Database License",
      "quantity": 5,
      "unit_price": 842.79
    },
    {
      "description": "Ergonomic Office Chair",
      "quantity": 3,
      "unit_price": 1008.47
    }
  ]
}
```
```

## 4. Detailed Diagnosis
### What Went Wrong:
Model wrapped the valid JSON object inside markdown code fences (```json ... ```) despite explicit system instructions not to do so. This results in a parse success rate of 0% for automated pipelines that do not strip fences.

### Why It Failed:
Model fell back to pre-trained behavior of wrapping code blocks, likely due to layout similarity to developer tutorial snippets in the base training data.

### Data-Centric Solution:
Inject training examples into the dataset where the instruction explicitly forbids code fences and the output is strictly bare JSON.
