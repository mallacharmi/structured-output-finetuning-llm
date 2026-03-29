# Fine-Tuned Model Outputs

## Test Case 1

Input:
Invoice from ABC Corp INV001 dated 2024-01-01 total 500 USD.

Output:
{
"vendor": "ABC Corp",
"invoice_number": "INV001",
"date": "2024-01-01",
"due_date": null,
"currency": "USD",
"subtotal": 400.0,
"tax": 100.0,
"total": 500.0,
"line_items": [
{
"description": "Item",
"quantity": 5,
"unit_price": 100.0
}
]
}

---

## Observation

The model initially produced plain text outputs. After applying structured prompts and training, it improved in understanding invoice structure, although full JSON consistency is still limited due to small dataset size and lightweight model.
