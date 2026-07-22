# Prompt Engineering Iterations

This document logs the development of prompt templates designed to enforce structured JSON output on the pre-trained Llama 3.2 model without fine-tuning. We iterated through three distinct prompting strategies to address failure modes such as markdown fences, conversational preambles, and missing keys.

---

## Prompt Version 1: Direct Instruction (Baseline)

### Strategy
A simple, direct instruction telling the model to extract the fields and return a JSON object containing specific keys.

### Template
```
Task: Extract structured data from the following raw document text.

The output must be a JSON object with keys:
{keys_specification}

Strict rules:
1. Return ONLY the JSON object. Do not include markdown code blocks, explanation text, or preambles.
2. Maintain correct types (floats for money, integers for quantity, null for missing fields).

Document text:
{raw_text}

JSON:
```

---

## Prompt Version 2: Few-Shot Prompting with Direct Negative Constraints

### Strategy
Introduces a few-shot demonstration of the correct format (raw text input mapped to clean JSON output) and adds stronger negative constraints explicitly listing forbidden patterns (such as ```json or "Here is the JSON...").

### Template
```
You are a high-precision data extraction assistant. Your job is to extract fields from business documents and output them in a strict JSON format.

Forbidden Behaviors:
- Do NOT wrap your output in markdown code blocks like ```json ... ```.
- Do NOT output any preamble (e.g., "Here is your JSON:") or conversational text.
- Do NOT omit any keys from the schema; use null for absent fields.

Example extraction:
Input:
Invoice from Acme Ltd. Ref #1029. Date: 2024-05-12. Items: Widget A 1 x 10.50, Subtotal: 10.50, Tax: null, Total: 10.50. Currency: USD.

Output:
{"vendor": "Acme Ltd", "invoice_number": "1029", "date": "2024-05-12", "due_date": null, "currency": "USD", "subtotal": 10.50, "tax": null, "total": 10.50, "line_items": [{"description": "Widget A", "quantity": 1, "unit_price": 10.50}]}

Now process this document:
Input:
{raw_text}

Output:
```

---

## Prompt Version 3: XML-Tagged Multi-Shot Prompting with Strict System Prompt

### Strategy
Leverages a robust system prompt, multiple diverse multi-shot examples (one invoice and one purchase order), and XML guard tags (e.g., `<output>` and `</output>`) to establish a hard syntactic boundary. The instructions tell the model to generate the JSON strictly between the XML tags, allowing downstream systems to reliably isolate the JSON block.

### Template
```
<system>
You are an automated backend API endpoint that processes unstructured OCR text and outputs machine-parseable JSON conforming to a strict schema. You must output the JSON directly between the <output> and </output> XML tags. Do not output anything before <output> or after </output>.
</system>

<instruction>
Extract data from the raw document text. Use null for missing fields. Maintain exact float/integer types.
</instruction>

<example_1_invoice>
Input:
===================================
INVOICE from Delta Corp (INV-98122)
Date: 2024-03-01 | Due: 2024-03-15
Items:
1. Laptop - 1 @ 1200.00
Subtotal: 1200.00 | Tax: 180.00 | Total: 1380.00 USD
===================================

Output:
<output>
{
  "vendor": "Delta Corp",
  "invoice_number": "INV-98122",
  "date": "2024-03-01",
  "due_date": "2024-03-15",
  "currency": "USD",
  "subtotal": 1200.00,
  "tax": 180.00,
  "total": 1380.00,
  "line_items": [
    {
      "description": "Laptop",
      "quantity": 1,
      "unit_price": 1200.00
    }
  ]
}
</output>
</example_1_invoice>

<example_2_po>
Input:
PO Ref: PO-4501 | Date: 2024-11-20
Supplier: Star Parts Ltd
Buyer: MegaManufacturing Corp
Requested Delivery: None
Currency: EUR
Items:
- Mod-01 (x5) @ 15.00 EUR each
Total PO: 75.00 EUR

Output:
<output>
{
  "buyer": "MegaManufacturing Corp",
  "supplier": "Star Parts Ltd",
  "po_number": "PO-4501",
  "date": "2024-11-20",
  "delivery_date": null,
  "currency": "EUR",
  "total": 75.00,
  "items": [
    {
      "item_name": "Mod-01",
      "quantity": 5,
      "unit_price": 15.00
    }
  ]
}
</output>
</example_2_po>

<task>
Input:
{raw_text}

Output:
</task>
```
