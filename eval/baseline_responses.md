# Baseline Model Responses

## Test Case 1

Input: Invoice from ABC Corp INV001 dated 2024-01-01 total 500 USD.
Output: The invoice is from ABC Corp with total 500 USD.

## Test Case 2

Input: Invoice INV002 from XYZ Ltd dated 2024-02-01 total 800 USD.
Output: `json { "vendor": "XYZ Ltd", "total": 800 } `

## Test Case 3

Input: Purchase order PO001 by ABC Corp total 2000 USD.
Output: ABC Corp placed an order of 2000 USD.

## Observation

Outputs are inconsistent:

* Sometimes JSON
* Sometimes plain text
* Sometimes markdown
