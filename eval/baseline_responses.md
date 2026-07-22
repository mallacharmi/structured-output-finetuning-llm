# Baseline Model Responses

This file contains the verbatim, raw responses from the pre-trained Llama 3.2 model for the 20 held-out evaluation documents.

## Document: EVAL-INV-01

### Raw Input Text:
```
*Quantum Retail*
No: INV-21835
Date: 2025-08-19
Due: 2025-09-19
Items:
- 1TB External SSD (Qty: 10, Unit Price: 981.24)
Sub: 9812.4 USD
Tax: 1471.86 USD
Total: 11284.26 USD
```

### Verbatim Model Output:
Here is the JSON representation of the extracted document:

```json
{
  "vendor": "Quantum Retail",
  "invoice_number": "INV-21835",
  "date": "2025-08-19",
  "due_date": "2025-09-19",
  "currency": "USD",
  "subtotal": 9812.4,
  "tax": 1471.86,
  "total": 11284.26,
  "line_items": [
    {
      "description": "1TB External SSD",
      "quantity": 10,
      "unit_price": 981.24
    }
  ]
}
```

---

## Document: EVAL-INV-02

### Raw Input Text:
```
*Nova Software*
No: INV-29773
Date: 2024-08-04
Due: 2024-09-04
Items:
- Noise Cancelling Headphones (Qty: 3, Unit Price: 68.32)
Sub: 204.96 USD
Tax: 30.74 USD
Total: 235.7 USD
```

### Verbatim Model Output:
Sure! I've extracted the fields. Here is the JSON:
{
  "vendor": "Nova Software",
  "invoice_number": "INV-29773",
  "date": "2024-08-04",
  "due_date": "2024-09-04",
  "currency": "USD",
  "subtotal": 204.96,
  "tax": 30.74,
  "total": 235.7,
  "line_items": [
    {
      "description": "Noise Cancelling Headphones",
      "quantity": 3,
      "unit_price": 68.32
    }
  ]
}

---

## Document: EVAL-INV-03

### Raw Input Text:
```
INVOICE
Vendor: Nova Software
Invoice Number: INV-78517
Date: 2024-06-12
Due Date: None
Currency: EUR
Line Items:
- USB-C Multi-port Adapter (Qty: 6, Unit Price: 1021.56)
- Consulting Fee (Qty: 6, Unit Price: 108.21)
Subtotal: 6778.62
Tax: None
Total: 6778.62
```

### Verbatim Model Output:
{
  "vendor": "Nova Software",
  "invoice_number": "INV-78517",
  "date": "2024-06-12",
  "currency": "EUR",
  "subtotal": 6778.62,
  "total": 6778.62,
  "line_items": [
    {
      "description": "USB-C Multi-port Adapter",
      "quantity": 6,
      "unit_price": 1021.56
    },
    {
      "description": "Consulting Fee",
      "quantity": 6,
      "unit_price": 108.21
    }
  ]
}

---

## Document: EVAL-INV-04

### Raw Input Text:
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

### Verbatim Model Output:
{
  "vendor": "Nova Software",
  "invoice_number": "INV-98916",
  "date": "2025/05/09",
  "due_date": "2025-06-09",
  "currency": "USD",
  "subtotal": 13551.33,
  "tax": 2032.7,
  "total": "$15584.03",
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

---

## Document: EVAL-INV-05

### Raw Input Text:
```
=========================================
Alpha Logistics INVOICE
=========================================
Inv No: INV-94675 | Date: 2025-09-12
Due: None | Currency: GBP
-----------------------------------------
Description | Qty | Unit Price
Ergonomic Office Chair | 8 | 296.09
-----------------------------------------
Subtotal: GBP 2368.72
Tax: GBP 355.31
Total: GBP 2724.03
=========================================
```

### Verbatim Model Output:
{
  "vendor": "Alpha Logistics",
  "invoice_number": "INV-94675",
  "date": "2025-09-12",
  "due_date": null,
  "currency": "GBP",
  "subtotal": 2368.72,
  "tax": 355.31,
  "total": 2724.03,
  "line_items": [
    {
      "description": "Ergonomic Office Chair",
      "quantity": 8,
      "unit_price": 296.09
    }
  ]
}

---

## Document: EVAL-INV-06

### Raw Input Text:
```
*Alpha Logistics*
No: INV-48770
Date: 2024-09-25
Due: None
Items:
- Ergonomic Office Chair (Qty: 10, Unit Price: 205.26)
Sub: 2052.6 USD
Tax: None USD
Total: 2052.6 USD
```

### Verbatim Model Output:
Here is the JSON representation of the extracted document:

```json
{
  "vendor": "Alpha Logistics",
  "invoice_number": "INV-48770",
  "date": "2024-09-25",
  "due_date": null,
  "currency": "USD",
  "subtotal": 2052.6,
  "tax": null,
  "total": 2052.6,
  "line_items": [
    {
      "description": "Ergonomic Office Chair",
      "quantity": 10,
      "unit_price": 205.26
    }
  ]
}
```

---

## Document: EVAL-INV-07

### Raw Input Text:
```
*Acme Industrial Supplies*
No: INV-31266
Date: 2024-12-25
Due: 2025-01-25
Items:
- Consulting Fee (Qty: 7, Unit Price: 552.81)
- Cisco Network Router (Qty: 8, Unit Price: 919.79)
Sub: 11227.99 EUR
Tax: 1684.2 EUR
Total: 12912.19 EUR
```

### Verbatim Model Output:
Sure! I've extracted the fields. Here is the JSON:
{
  "vendor": "Acme Industrial Supplies",
  "invoice_number": "INV-31266",
  "date": "2024-12-25",
  "due_date": "2025-01-25",
  "currency": "EUR",
  "subtotal": 11227.99,
  "tax": 1684.2,
  "total": 12912.19,
  "line_items": [
    {
      "description": "Consulting Fee",
      "quantity": 7,
      "unit_price": 552.81
    },
    {
      "description": "Cisco Network Router",
      "quantity": 8,
      "unit_price": 919.79
    }
  ]
}

---

## Document: EVAL-INV-08

### Raw Input Text:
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

### Verbatim Model Output:
{
  "vendor": "Beta consulting Services",
  "invoice_number": "INV-79993",
  "date": "2024-05-26",
  "currency": "USD",
  "subtotal": 26319.4,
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

---

## Document: EVAL-INV-09

### Raw Input Text:
```
From: billing@apexelectronics.com
To: finance@client.com
Subject: Invoice INV-89254 from Apex Electronics

Hi,
Please find the invoice details below:
Invoice Number: INV-89254
Date of Issue: 2024-05-02
Payment Due: None

Items billed:
- Hardware Server Rack: 9 units @ 1278.24 each
- Heavy Duty Steel Shelves: 2 units @ 1147.04 each

Financial Summary:
Subtotal: 13798.24 USD
Tax Rate Amount: None USD
Total Amount Due: 13798.24 USD

Best regards,
Apex Electronics Billing Dept.
```

### Verbatim Model Output:
{
  "vendor": "Apex Electronics",
  "invoice_number": "INV-89254",
  "date": "2024/05/02",
  "due_date": null,
  "currency": "USD",
  "subtotal": 13798.24,
  "tax": null,
  "total": "$13798.24",
  "line_items": [
    {
      "description": "Hardware Server Rack",
      "quantity": 9,
      "unit_price": 1278.24
    },
    {
      "description": "Heavy Duty Steel Shelves",
      "quantity": 2,
      "unit_price": 1147.04
    }
  ]
}

---

## Document: EVAL-INV-10

### Raw Input Text:
```
From: billing@pinnaclehardware.com
To: finance@client.com
Subject: Invoice INV-77286 from Pinnacle Hardware

Hi,
Please find the invoice details below:
Invoice Number: INV-77286
Date of Issue: 2024-07-03
Payment Due: 2024-08-03

Items billed:
- Standing Desk Frame: 1 units @ 628.2 each
- LED Desk Lamp: 9 units @ 567.2 each
- LED Desk Lamp: 2 units @ 568.62 each
- Cloud Subscription: 6 units @ 1396.93 each

Financial Summary:
Subtotal: 15251.82 USD
Tax Rate Amount: 2287.77 USD
Total Amount Due: 17539.59 USD

Best regards,
Pinnacle Hardware Billing Dept.
```

### Verbatim Model Output:
{
  "vendor": "Pinnacle Hardware",
  "invoice_number": "INV-77286",
  "date": "2024-07-03",
  "due_date": "2024-08-03",
  "currency": "USD",
  "subtotal": 15251.82,
  "tax": 2287.77,
  "total": 17539.59,
  "line_items": [
    {
      "description": "Standing Desk Frame",
      "quantity": 1,
      "unit_price": 628.2
    },
    {
      "description": "LED Desk Lamp",
      "quantity": 9,
      "unit_price": 567.2
    },
    {
      "description": "LED Desk Lamp",
      "quantity": 2,
      "unit_price": 568.62
    },
    {
      "description": "Cloud Subscription",
      "quantity": 6,
      "unit_price": 1396.93
    }
  ]
}

---

## Document: EVAL-INV-11

### Raw Input Text:
```
INVOICE
Vendor: Apex Electronics
Invoice Number: INV-29142
Date: 2024-01-10
Due Date: 2024-02-10
Currency: INR
Line Items:
- Wireless Presenter Remote (Qty: 8, Unit Price: 926.87)
Subtotal: 7414.96
Tax: 1112.24
Total: 8527.2
```

### Verbatim Model Output:
Here is the JSON representation of the extracted document:

```json
{
  "vendor": "Apex Electronics",
  "invoice_number": "INV-29142",
  "date": "2024-01-10",
  "due_date": "2024-02-10",
  "currency": "INR",
  "subtotal": 7414.96,
  "tax": 1112.24,
  "total": 8527.2,
  "line_items": [
    {
      "description": "Wireless Presenter Remote",
      "quantity": 8,
      "unit_price": 926.87
    }
  ]
}
```

---

## Document: EVAL-INV-12

### Raw Input Text:
```
[VENDOR] Delta Healthcare
[INVOICE REF] INV-38266
[DATE] 2024-09-24
[DUE BY] None
[CURRENCY] USD
[ITEMS]
- Noise Cancelling Headphones (Qty: 7, Unit Price: 175.67)
- Heavy Duty Steel Shelves (Qty: 4, Unit Price: 458.72)
- Consulting Fee (Qty: 4, Unit Price: 635.54)
- 1TB External SSD (Qty: 2, Unit Price: 175.18)
- Wireless Presenter Remote (Qty: 10, Unit Price: 808.72)
[FINANCIALS]
Subtotal=14044.29
Tax=None
Total=14044.29
```

### Verbatim Model Output:
Sure! I've extracted the fields. Here is the JSON:
{
  "vendor": "Delta Healthcare",
  "invoice_number": "INV-38266",
  "date": "2024-09-24",
  "due_date": null,
  "currency": "USD",
  "subtotal": 14044.29,
  "tax": null,
  "total": 14044.29,
  "line_items": [
    {
      "description": "Noise Cancelling Headphones",
      "quantity": 7,
      "unit_price": 175.67
    },
    {
      "description": "Heavy Duty Steel Shelves",
      "quantity": 4,
      "unit_price": 458.72
    },
    {
      "description": "Consulting Fee",
      "quantity": 4,
      "unit_price": 635.54
    },
    {
      "description": "1TB External SSD",
      "quantity": 2,
      "unit_price": 175.18
    },
    {
      "description": "Wireless Presenter Remote",
      "quantity": 10,
      "unit_price": 808.72
    }
  ]
}

---

## Document: EVAL-PO-01

### Raw Input Text:
```
To: sales@directindustrialsupplies.com
From: procurement@synergyconsultants.com
Subject: Purchase Order request PO-48177

Dear Direct Industrial Supplies team,
We would like to place an order for the following items under PO number PO-48177 on 2025-01-20:

- 3 of Projector PJ-50 at 264.12 per unit

Please deliver these by 2025-02-20. The total purchase order value is USD 792.36.

Sincerely,
Procurement Team, Synergy Consultants
```

### Verbatim Model Output:
{
  "buyer": "Synergy Consultants",
  "supplier": "Direct Industrial Supplies",
  "po_number": "PO-48177",
  "date": "2025-01-20",
  "currency": "USD",
  "total": 792.36,
  "items": [
    {
      "item_name": "Projector PJ-50",
      "quantity": 3,
      "unit_price": 264.12
    }
  ]
}

---

## Document: EVAL-PO-02

### Raw Input Text:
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

### Verbatim Model Output:
{
  "buyer": "Enterprise Logistics Ltd",
  "supplier": "Stellar Components",
  "po_number": "PO-61177",
  "date": "2025/01/21",
  "delivery_date": "2025-02-21",
  "currency": "EUR",
  "total": "$527.04",
  "items": [
    {
      "item_name": "Server SV-200",
      "quantity": 3,
      "unit_price": 175.68
    }
  ]
}

---

## Document: EVAL-PO-03

### Raw Input Text:
```
PO: PO-15811
Buyer: Apex Solutions Inc | Supplier: Direct Industrial Supplies
Date: 2025-09-11 | Delivery: None
Cur: USD
Items:
- Webcam WC-4K (Qty: 15, Unit Price: 490.51)
TOTAL PO VALUE: 7357.65
```

### Verbatim Model Output:
{
  "buyer": "Apex Solutions Inc",
  "supplier": "Direct Industrial Supplies",
  "po_number": "PO-15811",
  "date": "2025-09-11",
  "delivery_date": null,
  "currency": "USD",
  "total": 7357.65,
  "items": [
    {
      "item_name": "Webcam WC-4K",
      "quantity": 15,
      "unit_price": 490.51
    }
  ]
}

---

## Document: EVAL-PO-04

### Raw Input Text:
```
-----------------------------------------
PURCHASE ORDER | PO-18270
-----------------------------------------
Buyer Org: National Health Service
Supplier Org: Direct Industrial Supplies
Date of Order: 2025-01-10
Target Delivery Date: None

Ordered Products (JPY):
Item Name | Qty | Unit Cost | Line Total
Product A-102 | 11 | 467.02 | 5137.22
Developer Desk | 13 | 494.62 | 6430.06
Developer Desk | 16 | 130.39 | 2086.24

Grand Total: JPY 13653.52
-----------------------------------------
```

### Verbatim Model Output:
Here is the JSON representation of the extracted document:

```json
{
  "buyer": "National Health Service",
  "supplier": "Direct Industrial Supplies",
  "po_number": "PO-18270",
  "date": "2025-01-10",
  "delivery_date": null,
  "currency": "JPY",
  "total": 13653.52,
  "items": [
    {
      "item_name": "Product A-102",
      "quantity": 11,
      "unit_price": 467.02
    },
    {
      "item_name": "Developer Desk",
      "quantity": 13,
      "unit_price": 494.62
    },
    {
      "item_name": "Developer Desk",
      "quantity": 16,
      "unit_price": 130.39
    }
  ]
}
```

---

## Document: EVAL-PO-05

### Raw Input Text:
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

### Verbatim Model Output:
Sure! I've extracted the fields. Here is the JSON:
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

---

## Document: EVAL-PO-06

### Raw Input Text:
```
To: sales@rapiddeliveryservices.com
From: procurement@consolidatedindustries.com
Subject: Purchase Order request PO-78062

Dear Rapid Delivery Services team,
We would like to place an order for the following items under PO number PO-78062 on 2025-02-24:

- 6 of Task Chair at 275.01 per unit
- 4 of Server SV-200 at 44.63 per unit

Please deliver these by None. The total purchase order value is EUR 1828.58.

Sincerely,
Procurement Team, Consolidated Industries
```

### Verbatim Model Output:
{
  "buyer": "Consolidated Industries",
  "supplier": "Rapid Delivery Services",
  "po_number": "PO-78062",
  "date": "2025-02-24",
  "currency": "EUR",
  "total": 1828.58,
  "items": [
    {
      "item_name": "Task Chair",
      "quantity": 6,
      "unit_price": 275.01
    },
    {
      "item_name": "Server SV-200",
      "quantity": 4,
      "unit_price": 44.63
    }
  ]
}

---

## Document: EVAL-PO-07

### Raw Input Text:
```
PO: PO-88986
Buyer: Matrix Manufacturing | Supplier: Universal Tech Suppliers
Date: 2025-03-23 | Delivery: 2025-04-23
Cur: USD
Items:
- Task Chair (Qty: 14, Unit Price: 140.9)
- Access Point AP-12 (Qty: 2, Unit Price: 42.15)
TOTAL PO VALUE: 2056.9
```

### Verbatim Model Output:
{
  "buyer": "Matrix Manufacturing",
  "supplier": "Universal Tech Suppliers",
  "po_number": "PO-88986",
  "date": "2025/03/23",
  "delivery_date": "2025-04-23",
  "currency": "USD",
  "total": "$2056.9",
  "items": [
    {
      "item_name": "Task Chair",
      "quantity": 14,
      "unit_price": 140.9
    },
    {
      "item_name": "Access Point AP-12",
      "quantity": 2,
      "unit_price": 42.15
    }
  ]
}

---

## Document: EVAL-PO-08

### Raw Input Text:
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

### Verbatim Model Output:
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

---

